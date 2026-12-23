# LAB13. GPIO Interrupt & ISR

## 1. Objective

GPIO 외부 인터럽트를 이용하여 물리적인 버튼 입력을 처리하고, ISR과 Binary Semaphore를 활용한 이벤트 기반 Task 실행 구조를 구현한다.

Polling 방식과 Interrupt 방식의 동작 차이를 비교하고, Software Debouncing을 적용하여 기계식 스위치의 불필요한 반복 입력을 방지한다.

### Key Concepts

- GPIO Interrupt
- EXTI (External Interrupt)
- ISR (Interrupt Service Routine)
- NVIC (Nested Vectored Interrupt Controller)
- Polling vs Interrupt
- Software Debouncing
- ISR-to-Task Synchronization
- Event-driven Architecture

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

## 3. Requirements

| ID | Description |
|---|---|
| REQ-01 | GPIO 버튼 입력 처리 |
| REQ-02 | Polling 방식의 버튼 제어 구현 |
| REQ-03 | EXTI 기반 하드웨어 인터럽트 구현 |
| REQ-04 | ISR에서 Binary Semaphore Release |
| REQ-05 | Semaphore 획득 후 Task에서 LED 제어 |
| REQ-06 | 버튼 입력 Software Debouncing 구현 |
| REQ-07 | 인터럽트 발생 횟수 및 처리 횟수 확인 |
| REQ-08 | 외부 TACT 스위치 연동 |

## 4. System Architecture

### Interrupt-driven Architecture

```mermaid
flowchart TD
    A[USER Button - PA0]
    B[GPIO External Interrupt]
    C[EXTI0]
    D[NVIC]
    E[ISR]
    F[Binary Semaphore]
    G[ButtonTask]
    H[Green LED - PG13]
    I[HeartbeatTask]
    J[Red LED - PG14]

    A --> B --> C --> D --> E
    E -->|Release| F
    F -->|Acquire| G
    G --> H
    I --> J
```

| Component | Description |
|---|---|
| USER Button | 물리적인 입력 신호 발생 |
| EXTI | GPIO 신호 변화 감지 |
| NVIC | 인터럽트 활성화 및 우선순위 관리 |
| ISR | 하드웨어 인터럽트 처리 |
| Binary Semaphore | ISR에서 Task로 실행 신호 전달 |
| ButtonTask | 버튼 이벤트 처리 및 Green LED 제어 |
| HeartbeatTask | 시스템 정상 동작 표시 |
| Green LED | 버튼 이벤트 발생 시 반전 |
| Red LED | 500ms마다 반전 |

ISR에서는 이벤트 신호만 전달하고 실제 LED 제어는 Task에서 수행하는 구조로 설계한다.

## 5. Task Configuration

| Parameter | ButtonTask | HeartbeatTask |
|---|---|---|
| Priority | osPriorityHigh | osPriorityNormal |
| Stack Size | 128 Words | 128 Words |
| Allocation | Dynamic | Dynamic |
| Entry Function | StartButtonTask | StartHeartbeatTask |

ButtonTask는 버튼 입력에 빠르게 대응할 수 있도록 높은 우선순위로 설정한다.

HeartbeatTask는 주기적으로 LED를 반전하여 RTOS의 정상적인 실행 상태를 표시한다.

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Function |
|---|---|
| PA0 | On-board USER Button |
| PG13 | Green LED |
| PG14 | Red LED |
| PC8 | External TACT Switch |

### Polling Configuration

| Parameter | Value |
|---|---|
| GPIO Pin | PA0 |
| GPIO Mode | GPIO_Input |
| Pull-up / Pull-down | No Pull |
| Polling Interval | 10 ms |

### EXTI Configuration

| Parameter | Value |
|---|---|
| GPIO Pin | PA0 |
| GPIO Mode | GPIO_EXTI0 |
| Trigger | Rising Edge |
| Pull-up / Pull-down | No Pull |
| User Label | USER_BUTTON |

### NVIC Configuration

| Parameter | Value |
|---|---|
| Interrupt | EXTI line0 interrupt |
| Interrupt Status | Enabled |
| Preemption Priority | 5 |
| Sub Priority | 0 |

### FreeRTOS Configuration

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
```

Cortex-M의 NVIC에서는 인터럽트 우선순위 값이 작을수록 더 높은 긴급도를 의미한다.

FreeRTOS API를 호출하는 ISR은 커널에서 설정한 인터럽트 우선순위 제한을 준수해야 한다.

### Binary Semaphore Configuration

| Parameter | Value |
|---|---|
| Name | buttonSemaphore |
| Max Count | 1 |
| Initial Count | 0 |
| Allocation | Dynamic |

```c
buttonSemaphoreHandle = osSemaphoreNew(
    1,
    0,
    &buttonSemaphore_attributes
);
```

초기 Count를 0으로 설정하여 버튼 인터럽트가 발생하기 전까지 ButtonTask가 Blocked 상태로 대기하도록 구성한다.

## 7. Implementation

### Experiment 01. GPIO Polling

ButtonTask에서 GPIO 입력 상태를 10ms마다 확인하고 상승 에지를 감지하여 LED를 반전시킨다.

#### Global Variables

```c
volatile uint32_t pollCount = 0;
volatile uint32_t buttonCount = 0;
```

#### ButtonTask

```c
void StartButtonTask(void *argument)
{
    GPIO_PinState previousState = GPIO_PIN_RESET;

    for (;;)
    {
        GPIO_PinState currentState =
            HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0);

        pollCount++;

        if (currentState == GPIO_PIN_SET &&
            previousState == GPIO_PIN_RESET)
        {
            buttonCount++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_13);
        }

        previousState = currentState;

        osDelay(10);
    }
}
```

#### HeartbeatTask

```c
void StartHeartbeatTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(
            GPIOG, GPIO_PIN_14);

        osDelay(500);
    }
}
```

#### Execution Flow

```mermaid
flowchart TD
    A[Read GPIO State] --> B{Rising Edge Detected?}
    B -->|Yes| C[Increment buttonCount]
    C --> D[Toggle Green LED]
    B -->|No| E[Update Previous State]
    D --> E
    E --> F[Delay 10ms]
    F --> A
```

버튼 입력 여부와 관계없이 GPIO 상태를 주기적으로 확인한다.

10ms의 대기 간격을 사용하므로 초당 약 100회의 Polling이 발생한다.

### Experiment 02. GPIO Interrupt

GPIO 입력을 반복적으로 확인하는 대신 EXTI를 사용하여 하드웨어 이벤트를 처리한다.

#### Global Variables

```c
volatile uint32_t isrCount = 0;
volatile uint32_t releaseSuccess = 0;
volatile uint32_t releaseFail = 0;
```

#### EXTI Interrupt Handler

Location: `Core/Src/stm32f4xx_it.c`

```c
void EXTI0_IRQHandler(void)
{
    HAL_GPIO_EXTI_IRQHandler(GPIO_PIN_0);
}
```

해당 코드는 STM32CubeMX에서 자동 생성된다.

#### ISR Callback

Location: `Core/Src/main.c`

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0)
    {
        isrCount++;

        if (buttonSemaphoreHandle != NULL &&
            osKernelGetState() == osKernelRunning)
        {
            if (osSemaphoreRelease(
                    buttonSemaphoreHandle
                ) == osOK)
            {
                releaseSuccess++;
            }
            else
            {
                releaseFail++;
            }
        }
    }
}
```

ISR에서 Binary Semaphore를 Release하여 ButtonTask에 실행 신호를 전달한다.

#### ButtonTask

```c
void StartButtonTask(void *argument)
{
    for (;;)
    {
        if (osSemaphoreAcquire(
                buttonSemaphoreHandle,
                osWaitForever
            ) == osOK)
        {
            buttonCount++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_13);
        }
    }
}
```

HeartbeatTask는 Experiment 01과 동일하게 유지한다.

#### Interrupt Execution Sequence

```mermaid
sequenceDiagram
    participant B as USER Button
    participant E as EXTI
    participant N as NVIC
    participant I as ISR
    participant S as Semaphore
    participant T as ButtonTask

    Note over T: Blocked

    B->>E: Rising Edge
    E->>N: Interrupt Request
    N->>I: Execute ISR
    I->>S: Release Semaphore
    S-->>T: Ready

    Note over I: ISR Return

    T->>T: Acquire Semaphore
    T->>T: Toggle Green LED
    Note over T: Blocked Again
```

ButtonTask는 버튼 이벤트가 발생하기 전까지 Blocked 상태에서 대기한다.

따라서 GPIO 상태를 반복적으로 확인하기 위한 CPU 작업이 필요하지 않다.

### Experiment 03. Software Debouncing

기계식 스위치의 접점 떨림으로 인해 하나의 버튼 입력에서 여러 인터럽트가 발생할 수 있다.

이를 Switch Bouncing이라고 한다.

최초로 허용된 이벤트 이후 50ms 이내에 발생하는 추가 인터럽트를 무시하도록 Software Debouncing을 구현한다.

#### Global Variables

```c
volatile uint32_t lastInterruptTick = 0;
volatile uint32_t debounceRejectCount = 0;
volatile uint8_t firstInterrupt = 1;
```

#### ISR Callback

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin != GPIO_PIN_0)
    {
        return;
    }

    isrCount++;

    if (buttonSemaphoreHandle == NULL ||
        osKernelGetState() != osKernelRunning)
    {
        return;
    }

    uint32_t currentTick = osKernelGetTickCount();

    if (firstInterrupt == 0U &&
        (currentTick - lastInterruptTick) < 50U)
    {
        debounceRejectCount++;
        return;
    }

    firstInterrupt = 0U;
    lastInterruptTick = currentTick;

    if (osSemaphoreRelease(
            buttonSemaphoreHandle
        ) == osOK)
    {
        releaseSuccess++;
    }
    else
    {
        releaseFail++;
    }
}
```

#### Debouncing Flow

```mermaid
flowchart TD
    A[GPIO Interrupt] --> B[Increment isrCount]
    B --> C{Kernel Ready?}
    C -->|No| R[Return]
    C -->|Yes| D[Read Current Tick]
    D --> E{First Interrupt?}
    E -->|Yes| G[Update Last Interrupt Tick]
    E -->|No| F{Elapsed Tick < 50?}
    F -->|Yes| H[Increment debounceRejectCount]
    H --> R
    F -->|No| G
    G --> I[Release Semaphore]
    I --> J[Wake ButtonTask if Waiting]
```

### Debounce Configuration

| Parameter | Value |
|---|---|
| Tick Rate | 1000 Hz |
| Debounce Threshold | 50 Tick |
| Debounce Time | 50 ms |
| Method | Software Time-based Filtering |

RTOS Kernel Tick을 이용하여 ISR 내부에서 별도의 Blocking 없이 이벤트 발생 간격을 검사한다.

50ms 이내의 입력은 무시되므로 의도적으로 빠르게 반복한 입력도 필터링될 수 있다.

### Experiment 04. External TACT Switch

내장 USER 버튼 대신 외부 TACT 스위치를 GPIO 인터럽트 입력으로 활용한다.

#### Hardware Components

- TACT Switch
- Breadboard
- Jumper Wires
- STM32F429I-DISC1

#### Circuit Configuration

```text
        STM32 Internal Pull-up
                 |
                 |
PC8 -------------+-------- TACT Switch
                                |
                               GND
```

| STM32 | External TACT Switch |
|---|---|
| PC8 | Switch Contact 1 |
| GND | Switch Contact 2 |

내부 Pull-up 저항을 사용한다.

외부 5V 전원은 연결하지 않으며, PC8이 다른 주변장치에 할당되어 있지 않은지 확인한다.

#### GPIO & NVIC Configuration

| Parameter | Value |
|---|---|
| GPIO Pin | PC8 |
| GPIO Mode | GPIO_EXTI8 |
| Pull-up / Pull-down | Pull-up |
| Trigger | Falling Edge |
| NVIC | EXTI line[9:5] interrupts |
| Preemption Priority | 5 |

| Button State | GPIO Signal |
|---|---|
| Released | HIGH |
| Pressed | LOW |

버튼을 누를 때 HIGH에서 LOW로 전환되므로 Falling Edge를 사용한다.

#### ISR Callback Modification

Experiment 03의 GPIO Pin 검사 조건을 변경한다.

```c
if (GPIO_Pin != GPIO_PIN_8)
{
    return;
}
```

나머지 Semaphore 및 Debouncing 로직은 동일하게 유지한다.

## 8. Core RTOS Concepts

### Interrupt

CPU가 현재 실행 중인 작업을 일시적으로 중단하고 하드웨어 이벤트를 처리하는 방식이다.

### EXTI

GPIO의 Rising Edge 또는 Falling Edge를 감지하여 인터럽트 요청을 발생시킨다.

### NVIC

인터럽트 활성화, 우선순위 및 선점 관계를 관리하는 Cortex-M의 인터럽트 컨트롤러이다.

### ISR

하드웨어 인터럽트가 발생했을 때 실행되는 처리 루틴이다.

ISR은 가능한 한 짧게 유지하고, 시간이 오래 걸리는 작업은 Task에서 처리하도록 설계한다.

### ISR-to-Task Synchronization

```c
// ISR Context
osSemaphoreRelease(buttonSemaphoreHandle);
```

```c
// Task Context
osSemaphoreAcquire(
    buttonSemaphoreHandle,
    osWaitForever
);
```

ISR에서 발생한 이벤트를 Semaphore를 통해 Task에 전달한다.

Binary Semaphore는 최대 하나의 Token만 저장하므로 이미 Token이 존재하면 추가 Release가 실패할 수 있다.

### Interrupt Trigger Types

| Trigger | Signal Transition |
|---|---|
| Rising Edge | LOW to HIGH |
| Falling Edge | HIGH to LOW |
| Both Edges | Both Transitions |

### Core API

| API | Description |
|---|---|
| HAL_GPIO_ReadPin() | GPIO 입력 상태 확인 |
| HAL_GPIO_TogglePin() | GPIO 출력 상태 반전 |
| HAL_GPIO_EXTI_IRQHandler() | EXTI 인터럽트 처리 |
| HAL_GPIO_EXTI_Callback() | EXTI 사용자 Callback |
| osSemaphoreRelease() | ISR에서 Task로 신호 전달 |
| osSemaphoreAcquire() | Task에서 신호 획득 |
| osKernelGetTickCount() | 현재 RTOS Kernel Tick 확인 |

## 9. Experimental Comparison

### Polling vs Interrupt

| Feature | Polling | Interrupt |
|---|---|---|
| Event Detection | Periodic GPIO Read | Hardware Event |
| CPU Activity Without Input | Periodic Checking | No Button Polling |
| Detection Latency | Depends on Polling Interval | Depends on Interrupt Latency |
| Task State While Waiting | Periodic Delay | Blocked on Semaphore |
| Hardware Interrupt | Not Required | Required |
| Complexity | Low | Relatively High |
| Application | Simple State Monitoring | Button, UART, DMA |

### Polling Frequency

Polling Interval = 10 ms

Nominal Polling Frequency = 1000 / 10 = 100 Hz

버튼 입력이 없는 상황에서도 Polling 방식에서는 초당 약 100회의 GPIO 상태 확인이 필요하다.

Interrupt 방식은 버튼 입력 감지를 위한 주기적인 GPIO 읽기를 제거한다.

실제 CPU 사용률 감소량은 별도로 측정해야 한다.

### Debouncing Comparison

| Feature | Without Debouncing | With Debouncing |
|---|---|---|
| Switch Bouncing | Multiple Events Possible | Short-interval Events Rejected |
| Input Filtering | No | Yes |
| Debounce Threshold | - | 50 ms |
| Expected Input Reliability | Lower | Improved |

### Experimental Summary

| Experiment | Description | Expected Behavior |
|---|---|---|
| 01 | GPIO Polling | 입력이 없어도 pollCount 증가 |
| 02 | GPIO Interrupt | 이벤트 발생 시 ISR 및 Task 실행 |
| 03 | Software Debouncing | 50ms 이내 반복 이벤트 필터링 |
| 04 | External TACT Switch | Falling Edge 기반 LED 제어 |

## 10. Experimental Evidence

### Debugging Variables

| Variable | Description |
|---|---|
| pollCount | GPIO Polling 실행 횟수 |
| isrCount | 대상 GPIO 인터럽트 Callback 실행 횟수 |
| releaseSuccess | Semaphore Release 성공 횟수 |
| releaseFail | Semaphore Release 실패 횟수 |
| buttonCount | ButtonTask의 이벤트 처리 횟수 |
| debounceRejectCount | Debouncing으로 제외된 이벤트 횟수 |

초기화 이후 안정적인 동작 상태에서 디버깅 변수들을 비교하여 인터럽트 발생, 필터링 및 Task 처리 과정을 분석한다.

Binary Semaphore가 가득 찬 경우 Release가 실패할 수 있으며, 디바운싱으로 제외된 이벤트는 Task에 전달되지 않는다.

### Experiment 01. GPIO Polling

<img width="501" height="452" alt="01  Debug(Ex1)" src="https://github.com/user-attachments/assets/efb3cd2d-3e1a-46af-9844-6f4ab98882a8" />

파란색 USER 버튼 누르면 Green LED가 반전된다.
Red LED는 500ms마다 반전된다.
버튼을 누르지 않아도 pollCount는 계속 증가한다.

10ms마다 버튼 상태를 확인하므로 초당 약 100회의 Polling이 발생한다.


### Experiment 02. GPIO Interrupt

<img width="680" height="460" alt="02  Debug(Ex2)" src="https://github.com/user-attachments/assets/91beda99-dbc7-4332-918a-075c51ac2a6f" />

GPIO 인터럽트가 20회 발생하였으며, ISR에서 Semaphore를 20회 정상적으로 전달.


### Experiment 03 & 04 Software Debouncing, External TACT Switch

외부 TACT스위치를 사용
<img width="2252" height="4000" alt="04  Hardware(EX4)" src="https://github.com/user-attachments/assets/2e9bd273-fa67-4fd1-8a10-1bdaa0000177" />




<img width="685" height="461" alt="03  Debug(EX4)" src="https://github.com/user-attachments/assets/22b3b6e0-2147-4749-8928-bf0e222a4c88" />

전체 ISR 호출 횟수는 33이지만 유효 이벤트 전달 횟수는31이다. -> 디바운싱으로 이벤트 2개가 제거되었다.




## 11. Key Takeaways

- Polling 방식은 입력 발생 여부와 관계없이 주기적인 GPIO 상태 확인이 필요하다.
- Interrupt 방식은 하드웨어 이벤트를 통해 필요한 시점에 작업을 처리할 수 있다.
- EXTI는 GPIO 신호 변화를 감지하고 NVIC는 인터럽트 우선순위를 관리한다.
- Binary Semaphore를 활용하여 ISR과 Task를 동기화할 수 있다.
- ISR에서는 처리 시간을 최소화하고 실제 작업을 Task로 위임하는 것이 중요하다.
- FreeRTOS API를 호출하는 ISR은 인터럽트 우선순위 제한을 준수해야 한다.
- Software Debouncing을 통해 기계식 스위치의 불필요한 반복 입력을 줄일 수 있다.
- Rising Edge와 Falling Edge를 회로의 입력 특성에 맞게 설정해야 한다.
- 디버깅 변수를 활용하여 인터럽트 발생과 Task 처리 사이의 관계를 분석할 수 있다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- ARM Cortex-M4 NVIC
- STM32F429 Reference Manual
- STM32F429I-DISC1
- [Technical Blog - LAB13](https://gyleemk1126.tistory.com/111)
