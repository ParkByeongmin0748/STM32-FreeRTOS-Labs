# LAB15. Hardware Timer & Timer Interrupt

## 1. Objective

STM32의 Hardware Timer를 활용하여 일정한 시간 간격으로 인터럽트를 발생시키고, Binary Semaphore를 통해 FreeRTOS Task를 실행하는 구조를 구현한다.

Prescaler와 Auto Reload Register의 관계를 이해하고, Timer 설정 변경에 따른 인터럽트 발생 주기를 비교한다.

### Key Concepts

- Hardware Timer
- Prescaler (PSC)
- Auto Reload Register (ARR)
- Counter Register (CNT)
- Timer Interrupt
- Update Event
- ISR-to-Task Synchronization

## 2. Development Environment

| Item | Configuration |
|---|---|
| Board | STM32F429I-DISC1 |
| MCU | STM32F429ZIT6 |
| Architecture | ARM Cortex-M4F |
| IDE | STM32CubeIDE 2.3.0 |
| RTOS | FreeRTOS |
| Interface | CMSIS-RTOS V2 |
| Language | C |
| Tick Rate | 1000 Hz |
| APB1 Timer Clock | 72 MHz |

## 3. Requirements

| ID | Description |
|---|---|
| REQ-01 | TIM2 Hardware Timer 사용 |
| REQ-02 | 500ms마다 Timer Interrupt 발생 |
| REQ-03 | ISR에서 Binary Semaphore Release |
| REQ-04 | GreenTask에서 Semaphore 획득 후 LED 반전 |
| REQ-05 | ARR 변경에 따른 인터럽트 주기 변화 확인 |
| REQ-06 | osDelay() 방식과 Hardware Timer 방식 비교 |

## 4. System Architecture

```mermaid
flowchart TD
    A[72MHz Timer Clock] --> B[TIM2 Hardware Timer]
    B --> C[Update Event]
    C --> D[TIM2 Interrupt]
    D --> E[Timer ISR Callback]
    E -->|Release| F[Binary Semaphore]
    F -->|Acquire| G[GreenTask]
    G --> H[Green LED - PG13]
    I[RedTask] --> J[osDelay 1000]
    J --> K[Red LED - PG14]
```

| Component | Description |
|---|---|
| TIM2 | 주기적인 하드웨어 이벤트 발생 |
| TIM2 ISR | Semaphore Release |
| timerSemaphore | 인터럽트 실행 신호 전달 |
| GreenTask | Timer 이벤트 수신 및 LED 반전 |
| RedTask | osDelay() 기반 주기적 LED 제어 |
| TIM6 | 기존 HAL Timebase 유지 |

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Priority | osPriorityHigh | osPriorityNormal |
| Stack Size | 128 Words | 128 Words |
| Entry Function | StartGreenTask | StartRedTask |
| Allocation | Dynamic | Dynamic |

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Function |
|---|---|
| PG13 | Green LED |
| PG14 | Red LED |

### TIM2 Configuration

| Parameter | Value |
|---|---|
| Clock Source | Internal Clock |
| Timer Clock | 72 MHz |
| Prescaler | 7199 |
| Counter Mode | Up |
| Counter Period | 4999 |
| Clock Division | No Division |
| Auto-reload Preload | Disable |

### Timer Period Calculation

Counter Frequency = Timer Clock / (PSC + 1)

Timer Frequency = Timer Clock / ((PSC + 1) × (ARR + 1))

Timer Period = ((PSC + 1) × (ARR + 1)) / Timer Clock

#### 500ms Configuration

```text
Counter Frequency = 72,000,000 / 7200
                  = 10,000 Hz

Timer Period = 5000 / 10,000
             = 0.5 seconds
```

#### 250ms Configuration

```text
Timer Period = 2500 / 10,000
             = 0.25 seconds
```

### NVIC Configuration

| Parameter | Value |
|---|---|
| Interrupt | TIM2 Global Interrupt |
| Status | Enabled |
| Preemption Priority | 5 |
| Sub Priority | 0 |

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
```

### Binary Semaphore Configuration

| Parameter | Value |
|---|---|
| Name | timerSemaphore |
| Max Count | 1 |
| Initial Count | 0 |
| Allocation | Dynamic |

## 7. Implementation

### Global Variables

```c
volatile uint32_t timerIrqCount = 0;
volatile uint32_t taskWakeCount = 0;
volatile uint32_t releaseFailCount = 0;
```

| Variable | Description |
|---|---|
| timerIrqCount | TIM2 인터럽트 Callback 실행 횟수 |
| taskWakeCount | GreenTask 이벤트 처리 횟수 |
| releaseFailCount | Semaphore Release 실패 횟수 |

### Timer Interrupt Callback

```c
void HAL_TIM_PeriodElapsedCallback(
    TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM6)
    {
        HAL_IncTick();
    }

    /* USER CODE BEGIN Callback 2 */

    if (htim->Instance == TIM2)
    {
        timerIrqCount++;

        if (osSemaphoreRelease(
                timerSemaphoreHandle
            ) != osOK)
        {
            releaseFailCount++;
        }
    }

    /* USER CODE END Callback 2 */
}
```

TIM2 인터럽트가 발생하면 Semaphore를 Release하여 GreenTask에 이벤트를 전달한다.

기존 HAL Timebase인 TIM6의 HAL_IncTick() 처리는 유지한다.

### GreenTask

```c
void StartGreenTask(void *argument)
{
    __HAL_TIM_CLEAR_FLAG(
        &htim2, TIM_FLAG_UPDATE);

    if (HAL_TIM_Base_Start_IT(&htim2) != HAL_OK)
    {
        Error_Handler();
    }

    for (;;)
    {
        if (osSemaphoreAcquire(
                timerSemaphoreHandle,
                osWaitForever
            ) == osOK)
        {
            taskWakeCount++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_13);
        }
    }
}
```

GreenTask에서 초기 Update Flag를 제거하고 Hardware Timer를 시작한다.

Timer 이벤트가 발생하기 전까지 GreenTask는 Blocked 상태로 대기한다.

### RedTask

```c
void StartRedTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(
            GPIOG, GPIO_PIN_14);

        osDelay(1000);
    }
}
```

기존 RTOS Tick 기반 지연 방식과 Hardware Timer 방식의 동작 차이를 비교하기 위해 RedTask를 유지한다.

### Experiment 01. 500ms Timer Interrupt

| Parameter | Value |
|---|---|
| PSC | 7199 |
| ARR | 4999 |
| Counter Frequency | 10,000 Hz |
| Update Frequency | 2 Hz |
| Interrupt Period | 500 ms |

### Experiment 02. 250ms Timer Interrupt

ARR만 변경하여 인터럽트 발생 주기를 감소시킨다.

| Parameter | Value |
|---|---|
| PSC | 7199 |
| ARR | 2499 |
| Counter Frequency | 10,000 Hz |
| Update Frequency | 4 Hz |
| Interrupt Period | 250 ms |

### Execution Sequence

```mermaid
sequenceDiagram
    participant TIM as TIM2
    participant ISR as Timer ISR
    participant S as Semaphore
    participant G as GreenTask

    Note over G: Blocked

    TIM->>ISR: Update Interrupt
    ISR->>S: Release
    S-->>G: Ready
    Note over ISR: ISR Return
    G->>G: Acquire and Toggle LED
    Note over G: Blocked Again
```

## 8. Core RTOS Concepts

### Hardware Timer

CPU의 반복 연산 없이 하드웨어 클럭을 기반으로 카운터를 증가시키는 주변장치이다.

| Register | Description |
|---|---|
| PSC | Timer 입력 클럭 분주 |
| CNT | 현재 카운터 값 |
| ARR | 카운터 주기 결정 |

### Update Event

Up-counting 방식에서는 카운터가 설정된 주기를 완료할 때 Update Event가 발생한다.

Update Interrupt가 활성화되어 있다면 해당 이벤트를 통해 CPU에 인터럽트 요청을 전달할 수 있다.

### ISR-to-Task Synchronization

ISR에서 Binary Semaphore를 Release하면 대기 중인 Task가 Ready 상태로 전환될 수 있다.

실제 Task 실행 시점은 인터럽트 처리 및 RTOS 스케줄링에 의해 결정된다.

### Event Loss

Binary Semaphore에는 최대 하나의 Token만 저장할 수 있다.

Task의 이벤트 처리 속도가 Timer 이벤트 발생 속도보다 느리면 Semaphore Release가 실패할 수 있다.

releaseFailCount를 이용하여 이러한 상황을 확인한다.

### Core API

| API | Description |
|---|---|
| HAL_TIM_Base_Start_IT() | Timer 인터럽트 방식으로 시작 |
| HAL_TIM_PeriodElapsedCallback() | Timer Update Interrupt Callback |
| HAL_IncTick() | HAL Timebase 증가 |
| osSemaphoreRelease() | ISR에서 실행 신호 전달 |
| osSemaphoreAcquire() | Task에서 이벤트 대기 |
| HAL_GPIO_TogglePin() | LED 출력 상태 반전 |

## 9. Experimental Comparison

### Timer Configuration Comparison

| Metric | Experiment 01 | Experiment 02 |
|---|---:|---:|
| PSC | 7199 | 7199 |
| ARR | 4999 | 2499 |
| Timer Period | 500 ms | 250 ms |
| Interrupt Frequency | 2 Hz | 4 Hz |
| Expected Interrupts in 10s | 20 | 40 |
| Green LED Toggle Interval | 500 ms | 250 ms |
| Red LED Toggle Interval | 1000 ms | 1000 ms |

ARR을 감소시키면 Timer 주기가 짧아지고 단위 시간당 인터럽트 발생 횟수가 증가한다.

### osDelay() vs Hardware Timer

| Feature | osDelay() | Hardware Timer |
|---|---|---|
| Time Reference | RTOS Tick | Hardware Clock |
| Control | RTOS Kernel | MCU Peripheral |
| Operation | Task Delay | Hardware Event |
| Resolution | Tick Rate Dependent | Timer Configuration Dependent |
| Periodic Interrupt | Not Dedicated | Supported |
| Typical Use | General Task Delay | Periodic Hardware Events |
| Application | LED, Status Update | Sensor Sampling, Motor Control |

Hardware Timer 자체의 이벤트 발생 주기가 일정하더라도 실제 ISR 실행 및 Task 처리 시점에는 지연이 발생할 수 있다.

## 10. Experimental Evidence

### Debugging Variables

| Variable | Expected Behavior |
|---|---|
| timerIrqCount | Timer 인터럽트 발생 시 증가 |
| taskWakeCount | GreenTask 이벤트 처리 시 증가 |
| releaseFailCount | Semaphore Release 실패 시 증가 |

Semaphore 이벤트가 정상적으로 처리되고 추가 이벤트가 대기 중이지 않다면 timerIrqCount와 taskWakeCount는 동일해야 한다.

실행 도중에는 아직 처리되지 않은 이벤트 또는 Release 실패로 인해 두 값에 차이가 발생할 수 있다.

### Experiment 01. 500ms Timer Interrupt

<img width="687" height="471" alt="02  Debug(Ex1)" src="https://github.com/user-attachments/assets/54a8bcd7-40bc-479d-a491-c67ed4edb270" />


### Experiment 02. 250ms Timer Interrupt

<img width="692" height="471" alt="03  Debug(Ex2)" src="https://github.com/user-attachments/assets/b4bc1ca9-dea2-49ef-b0a3-7ffa3bb0c062" />


### Hardware Demonstration



https://github.com/user-attachments/assets/a639505a-1809-47a3-8ada-84b572dd9eec


EXP02를 코드로 구현했을 때의 모습 

초록색 LED는 0.25초 간격으로 전환 (Hardware Timer방식)

빨간색 LED는 1초 간격으로 전환 (osDelay()방식)


## 11. Key Takeaways

- Hardware Timer는 CPU의 반복 연산 없이 독립적인 시간 이벤트를 생성할 수 있다.
- PSC와 ARR을 이용하여 원하는 Timer 주기를 설정할 수 있다.
- Timer Interrupt와 Binary Semaphore를 연동하여 이벤트 기반 Task 실행이 가능하다.
- GreenTask는 주기적인 osDelay() 호출 없이 인터럽트 발생을 기다릴 수 있다.
- ISR 발생 횟수와 Task 이벤트 처리 횟수는 항상 일치하지 않을 수 있다.
- Binary Semaphore의 저장 용량을 고려하여 이벤트 유실 가능성을 분석해야 한다.
- Hardware Timer의 이벤트 발생 주기와 실제 Task 실행 지연은 구분해야 한다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32F429 Reference Manual
- STM32 HAL Timer Driver
- [Technical Blog - LAB15](https://gyleemk1126.tistory.com/113)
