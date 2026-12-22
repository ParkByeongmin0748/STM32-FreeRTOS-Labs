# LAB 04. Round Robin & Time Slicing

## 1. Objective

동일한 우선순위를 가진 Task를 생성하고,
Time Slicing 활성화 여부에 따른 CPU 사용권 전환 과정을 이해한다.

osThreadYield()를 활용하여 자발적인 CPU 사용권 양보와
Tick 기반 자동 스케줄링의 차이를 확인한다.

## 2. Development Environment

| Component | Specification |
|---|---|
| Board | STM32F429I-DISC1 |
| MCU | STM32F429ZIT6 |
| CPU Clock | 72 MHz |
| IDE | STM32CubeIDE 2.3.0 |
| RTOS | FreeRTOS |
| Interface | CMSIS-RTOS V2 |
| Tick Rate | 1000 Hz |
| Language | C |

## 3. Requirements

| ID | Requirement |
|---|---|
| REQ-01 | 동일한 우선순위의 Task 2개 생성 |
| REQ-02 | Blocking Delay 없이 Task 실행 |
| REQ-03 | Time Slicing 활성화 시 CPU 분배 확인 |
| REQ-04 | Time Slicing 비활성화 시 동작 비교 |
| REQ-05 | osThreadYield()를 통한 CPU 사용권 양보 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU["Cortex-M4 CPU"] --> S["FreeRTOS Scheduler"]
    T["SysTick - 1000Hz"] --> S
    S --> G["GreenTask - Normal"]
    S --> R["RedTask - Normal"]
    G --> GC["greenCount++"]
    R --> RC["redCount++"]
    GC --> LED1["PG13 LED Toggle"]
    RC --> LED2["PG14 LED Toggle"]
    style G fill:#16a34a,color:#fff
    style R fill:#dc2626,color:#fff
```

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| GPIO | PG13 | PG14 |
| Blocking Delay | None | None |
| Toggle Threshold | 1,000,000 | 1,000,000 |

기존 defaultTask의 우선순위는 Low로 설정한다.

## 6. FreeRTOS Configuration

```c
#define configUSE_PREEMPTION   1
#define configUSE_TIME_SLICING 1
#define configTICK_RATE_HZ     ((TickType_t)1000)
```

RTOS Tick Rate가 1000Hz이므로 Tick 간격은 1ms이다.

Tick은 반복문 실행 횟수가 아닌
RTOS의 시간 관리 및 스케줄링 기준이다.

configUSE_TIME_SLICING이 정의되지 않은 경우
FreeRTOS에서는 기본값으로 1을 사용한다.

## 7. Implementation

### Global Variables

```c
volatile uint32_t greenCount = 0;
volatile uint32_t redCount = 0;
```

### Experiment 01. Time Slicing Enabled

```c
#define configUSE_TIME_SLICING 1
```

**GreenTask**

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        greenCount++;

        if (greenCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
    }
}
```

**RedTask**

```c
void StartRedTask(void *argument)
{
    for (;;)
    {
        redCount++;

        if (redCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);
        }
    }
}
```

두 Task는 Blocking Delay 없이 지속적으로 실행된다.

Time Slicing이 활성화되어 있으므로
동일한 우선순위의 두 Task에 CPU 사용권이 분배된다.

```mermaid
flowchart LR
    G1["GreenTask"] --> R1["RedTask"]
    R1 --> G2["GreenTask"]
    G2 --> R2["RedTask"]
    R2 --> G1
    style G1 fill:#16a34a,color:#fff
    style G2 fill:#16a34a,color:#fff
    style R1 fill:#dc2626,color:#fff
    style R2 fill:#dc2626,color:#fff
```

### Experiment 02. Time Slicing Disabled

FreeRTOSConfig.h의 설정을 변경한다.

```c
#define configUSE_TIME_SLICING 0
```

Task 코드는 Experiment 01과 동일하게 유지한다.

Tick에 의한 동일 우선순위 Task의 자동 전환이
비활성화된다.

이번 실험에서는 RedTask가 CPU를 지속적으로
점유하여 Red LED만 점멸하였다.

### Experiment 03. Cooperative Yield

Time Slicing을 비활성화한 상태에서
각 Task에 osThreadYield()를 추가한다.

**GreenTask**

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        greenCount++;

        if (greenCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
            osThreadYield();
        }
    }
}
```

**RedTask**

```c
void StartRedTask(void *argument)
{
    for (;;)
    {
        redCount++;

        if (redCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);
            osThreadYield();
        }
    }
}
```

각 Task는 100만 회 반복 후 LED를 반전시키고,
osThreadYield()를 호출하여 CPU 사용권을 양보한다.

Time Slicing이 비활성화되어 있어도
두 Task가 순환하면서 실행될 수 있다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Round Robin | 동일 우선순위 Task의 순환 실행 |
| Time Slicing | Tick 기반 CPU 사용권 분배 |
| Time Quantum | Task에 할당되는 실행 시간 단위 |
| Context Switching | 실행 중인 Task의 문맥 교환 |
| Cooperative Yield | Task의 자발적인 CPU 사용권 양보 |

### osDelay() vs osThreadYield()

| Parameter | osDelay() | osThreadYield() |
|---|---|---|
| CPU Yield | Yes | Yes |
| Blocked State | Yes (Positive Delay) | No |
| Time Delay | Yes | No |
| Lower Priority Task Execution | Possible | Generally No |
| Purpose | Time Management | Cooperative Scheduling |

### volatile

```c
volatile uint32_t greenCount = 0;
```

컴파일러가 변수 접근을 임의로 생략하는 등의
최적화를 제한하기 위해 사용한다.

volatile 자체는 원자성 및 동기화를 보장하지 않는다.

## 9. Experimental Comparison

| Experiment | Time Slicing | Yield | LED Behavior |
|---|---|---|---|
| 01 | ON | X | Both LEDs Blinking |
| 02 | OFF | X | Red LED Only |
| 03 | OFF | O | Both LEDs Blinking |

LED 점멸을 통해 각 Task의 실행 여부를 확인하였다.

실제 Context Switching 간격과 CPU 사용률은
별도로 측정하지 않았다.

## 10. Experimental Evidence

### Experiment 01. Time Slicing Enabled

<img width="555" height="467" alt="image" src="https://github.com/user-attachments/assets/8d2d153f-3dde-4460-b70f-8e7b367227a4" />
### Experiment 02. Time Slicing Disabled
<img width="552" height="461" alt="02  Debug" src="https://github.com/user-attachments/assets/1ef6ab20-7d0e-499a-87a0-7a878699fb11" />
### Experiment 03. osThreadYield()
<img width="567" height="457" alt="03  Debug" src="https://github.com/user-attachments/assets/6f87bc6c-bdff-4ecd-a2e7-ca261d508ea8" />

## 11. Key Takeaways

- Round Robin Scheduling
- Tick-based Time Slicing
- Cooperative Yield
- Context Switching
- Task Execution without Blocking Delay
- FreeRTOS Scheduler Configuration

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
