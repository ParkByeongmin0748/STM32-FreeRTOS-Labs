
# LAB 07. Race Condition & Critical Section

## 1. Objective

두 Task가 하나의 공유 변수에 접근하도록 구성하여
Race Condition을 재현한다.

Critical Section을 적용하여 Read-Modify-Write 연산을 보호하고,
공유 데이터의 무결성을 확보한다.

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
| REQ-02 | 두 Task가 하나의 전역 변수에 접근 |
| REQ-03 | Race Condition 재현 |
| REQ-04 | 예상 연산 결과와 실제 연산 결과 비교 |
| REQ-05 | Critical Section을 활용한 문제 해결 |
| REQ-06 | 동기화 적용 전후 데이터 무결성 비교 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU[Cortex-M4 CPU] --> Scheduler[FreeRTOS Scheduler]
    Scheduler --> Green[GreenTask - Normal]
    Scheduler --> Red[RedTask - Normal]

    Green -->|10000 Increment Operations| Shared[Shared Resource - sharedCount]
    Red -->|10000 Increment Operations| Shared

    Green --> LED1[PG13 - Completion Indicator]
    Red --> LED2[PG14 - Completion Indicator]

    Shared --> Result[Expected Value - 20000]
```

두 Task가 하나의 공유 변수인 sharedCount를
각각 10,000회 증가시킨다.

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| GPIO | PG13 | PG14 |
| Iteration Count | 10,000 | 10,000 |
| Shared Resource | sharedCount | sharedCount |

## 6. FreeRTOS Configuration

```c
#define configUSE_PREEMPTION    1
#define configUSE_TIME_SLICING  1
#define configTICK_RATE_HZ      ((TickType_t)1000)
```

Time Slicing 및 osThreadYield()를 활용하여
동일 우선순위 Task 간 Context Switching을 유도한다.

## 7. Implementation

### Global Variables

```c
volatile uint32_t sharedCount = 0;
volatile uint32_t greenCount = 0;
volatile uint32_t redCount = 0;
```

| Variable | Description |
|---|---|
| sharedCount | 두 Task가 접근하는 공유 변수 |
| greenCount | GreenTask의 반복 횟수 |
| redCount | RedTask의 반복 횟수 |

### Experiment 01. Race Condition

#### GreenTask

```c
void StartGreenTask(void *argument)
{
    for (uint32_t i = 0; i < 10000; i++)
    {
        uint32_t temp = sharedCount;

        osThreadYield();

        sharedCount = temp + 1;

        greenCount++;
    }

    HAL_GPIO_WritePin(
        GPIOG, GPIO_PIN_13, GPIO_PIN_SET);

    for (;;)
    {
        osDelay(1000);
    }
}
```

#### RedTask

```c
void StartRedTask(void *argument)
{
    for (uint32_t i = 0; i < 10000; i++)
    {
        uint32_t temp = sharedCount;

        osThreadYield();

        sharedCount = temp + 1;

        redCount++;
    }

    HAL_GPIO_WritePin(
        GPIOG, GPIO_PIN_14, GPIO_PIN_SET);

    for (;;)
    {
        osDelay(1000);
    }
}
```

Read와 Write 사이에 osThreadYield()를 삽입하여
공유 변수의 연산 도중 Task 전환을 유도한다.

### Race Condition Sequence

```mermaid
sequenceDiagram
    participant G as GreenTask
    participant S as sharedCount
    participant R as RedTask

    Note over S: Initial Value = 0

    G->>S: Read 0
    Note over G: osThreadYield()
    R->>S: Read 0
    Note over R: osThreadYield()
    G->>S: Write 1
    R->>S: Write 1

    Note over S: Expected = 2, Actual = 1
```

두 Task가 동일한 값을 읽은 후 각자의 연산 결과를
같은 변수에 저장하면서 Lost Update가 발생한다.

### Experiment 02. Critical Section

#### Header Files

```c
#include "FreeRTOS.h"
#include "task.h"
```

#### GreenTask

```c
void StartGreenTask(void *argument)
{
    for (uint32_t i = 0; i < 10000; i++)
    {
        taskENTER_CRITICAL();

        uint32_t temp = sharedCount;
        sharedCount = temp + 1;

        taskEXIT_CRITICAL();

        osThreadYield();

        greenCount++;
    }

    HAL_GPIO_WritePin(
        GPIOG, GPIO_PIN_13, GPIO_PIN_SET);

    for (;;)
    {
        osDelay(1000);
    }
}
```

#### RedTask

```c
void StartRedTask(void *argument)
{
    for (uint32_t i = 0; i < 10000; i++)
    {
        taskENTER_CRITICAL();

        uint32_t temp = sharedCount;
        sharedCount = temp + 1;

        taskEXIT_CRITICAL();

        osThreadYield();

        redCount++;
    }

    HAL_GPIO_WritePin(
        GPIOG, GPIO_PIN_14, GPIO_PIN_SET);

    for (;;)
    {
        osDelay(1000);
    }
}
```

Read-Modify-Write 연산을 Critical Section으로 보호하고,
연산이 완료된 이후 CPU 사용권을 양보한다.

### Critical Section Sequence

```mermaid
sequenceDiagram
    participant G as GreenTask
    participant S as sharedCount
    participant R as RedTask

    Note over S: Initial Value = 0

    G->>G: Enter Critical Section
    G->>S: Read 0
    G->>S: Write 1
    G->>G: Exit Critical Section

    Note over G: osThreadYield()

    R->>R: Enter Critical Section
    R->>S: Read 1
    R->>S: Write 2
    R->>R: Exit Critical Section

    Note over S: Expected = 2, Actual = 2
```

Critical Section 내부에서는 Blocking 또는 Yield를 유발하는
RTOS API를 호출하지 않는다.

인터럽트 응답 지연을 최소화하기 위해
Critical Section은 가능한 한 짧게 유지한다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Race Condition | 실행 순서에 따라 결과가 달라지는 동시성 문제 |
| Shared Resource | 여러 Task가 공동으로 접근하는 자원 |
| Critical Section | 동시 접근으로부터 보호해야 하는 코드 영역 |
| Atomic Operation | 다른 실행 흐름의 개입 없이 완료되는 연산 |
| Read-Modify-Write | 값을 읽고 수정하여 다시 저장하는 연산 |
| Lost Update | 다른 실행 흐름에 의해 연산 결과가 유실되는 현상 |
| Data Consistency | 공유 데이터의 일관성 |
| Data Integrity | 데이터의 정확성 및 무결성 |

### Critical Section API

| API | Description |
|---|---|
| taskENTER_CRITICAL() | Critical Section 진입 |
| taskEXIT_CRITICAL() | Critical Section 종료 |
| osThreadYield() | 동일 우선순위 Task에 CPU 사용권 양보 |

STM32F429의 Cortex-M4에서는 FreeRTOS가 BASEPRI를
활용하여 설정된 우선순위 기준으로 인터럽트를 마스킹한다.

이를 통해 일반적인 Task 전환을 방지하며,
모든 인터럽트를 비활성화하는 것은 아니다.

### volatile vs Atomic Operation

volatile은 컴파일러가 변수 접근을 임의로 생략하는 등의
최적화를 제한하지만 원자성이나 동기화를 보장하지 않는다.

sharedCount 증가 연산은 Read-Modify-Write 과정으로 구성되므로
Critical Section과 같은 보호 방법이 필요하다.

## 9. Experimental Comparison

| Parameter | Experiment 01 | Experiment 02 |
|---|---|---|
| GreenTask Iteration | 10,000 | 10,000 |
| RedTask Iteration | 10,000 | 10,000 |
| Critical Section | Disabled | Enabled |
| Expected Value | 20,000 | 20,000 |
| Actual sharedCount | 10,000 | 20,000 |
| Lost Updates | 10,000 | 0 |
| Data Loss Rate | 50% | 0% |
| Data Integrity | Failed | Passed |

### Lost Update Analysis

```text
Lost Updates = Expected Value - Actual Value

Experiment 01:

Lost Updates = 20000 - 10000
             = 10000

Data Loss Rate = (10000 / 20000) × 100
               = 50%

Experiment 02:

Lost Updates = 20000 - 20000
             = 0

Data Loss Rate = 0%
```

Critical Section 적용 후 공유 변수의 증가 연산 유실률이
50%에서 0%로 감소하였다.

Experiment 01의 sharedCount 값은
Task 실행 순서에 따라 달라질 수 있으며,
위 결과는 이번 디버깅에서 관찰된 값이다.

## 10. Experimental Evidence

### Experiment 01. Race Condition


<img width="576" height="456" alt="01_Debug" src="https://github.com/user-attachments/assets/ffece940-fb72-4f8f-a9d1-9a954bf84318" />

기대되는 shareCount값은 20000이지만 10000이 나왔다. Race Condition이 발생한 것을 확인 가능하다.


### Experiment 02. Critical Section

<img width="565" height="451" alt="02_Debug" src="https://github.com/user-attachments/assets/f2e9f89d-81bc-41e6-be3b-2ee9566ef097" />



## 11. Key Takeaways

- Race Condition Reproduction
- Shared Resource Management
- Critical Section Protection
- Read-Modify-Write Operation
- Atomicity and Data Consistency
- Context Switching
- Interrupt Masking
- Lost Update Analysis
- Runtime Debugging and Verification

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LAB07 Technical Blog](https://gyleemk1126.tistory.com/105)
