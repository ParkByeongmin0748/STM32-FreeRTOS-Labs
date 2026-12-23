# LAB14. NVIC & Interrupt Priority

## 1. Objective

ARM Cortex-M4의 NVIC 인터럽트 우선순위를 설정하고, 서로 다른 우선순위를 가진 인터럽트의 선점 및 중첩 동작을 확인한다.

동일한 우선순위와 서로 다른 우선순위의 인터럽트 실행 순서를 비교하고, FreeRTOS 환경에서 인터럽트 우선순위 관리의 중요성을 이해한다.

### Key Concepts

- NVIC (Nested Vectored Interrupt Controller)
- Interrupt Priority
- Interrupt Preemption
- Interrupt Nesting
- Pending / Active State
- Software-generated Interrupt
- BASEPRI
- FreeRTOS Interrupt Priority Management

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
| REQ-01 | EXTI0 및 EXTI9_5 인터럽트 활용 |
| REQ-02 | 서로 다른 인터럽트 우선순위 설정 |
| REQ-03 | 높은 우선순위 인터럽트의 선점 확인 |
| REQ-04 | 동일 우선순위 인터럽트의 실행 순서 확인 |
| REQ-05 | 인터럽트 중첩 여부를 LED로 표시 |
| REQ-06 | FreeRTOS ISR 호출 가능 우선순위 이해 |

## 4. System Architecture

```mermaid
flowchart TD
    A[USER Button - PA0] --> B[EXTI0 Interrupt]
    B --> C[First ISR]
    C -->|Software Interrupt| D[EXTI8]
    D --> E[NVIC]
    E --> F[EXTI9_5 ISR]
    F --> G[Check EXTI0 Active State]
    G --> H[Binary Semaphore]
    H --> I[ButtonTask]
    I --> J{Interrupt Nested?}
    J -->|Yes| K[Green LED]
    J -->|No| L[Red LED]
```

| Component | Description |
|---|---|
| PA0 | 보드 내장 USER 버튼 |
| PC8 | 두 번째 EXTI 인터럽트 라인 |
| EXTI0 | 첫 번째 인터럽트 |
| EXTI9_5 | 두 번째 인터럽트 |
| NVIC | 인터럽트 우선순위 및 선점 관리 |
| irqTrace | 인터럽트 실행 순서 기록 |
| Binary Semaphore | ISR 처리 결과를 Task에 전달 |
| ButtonTask | 인터럽트 중첩 여부 확인 |
| Green LED | 인터럽트 중첩 발생 표시 |
| Red LED | 인터럽트 중첩 미발생 표시 |

두 번째 인터럽트는 소프트웨어로 발생시키므로 외부 버튼이나 추가 하드웨어가 필요하지 않다.

## 5. Task Configuration

| Parameter | ButtonTask |
|---|---|
| Priority | osPriorityHigh |
| Entry Function | StartButtonTask |
| Synchronization | Binary Semaphore |

LAB13의 ButtonTask와 Binary Semaphore를 재사용한다.

기존 HeartbeatTask의 LED 제어 코드는 실험 결과에 영향을 주지 않도록 제거한다.

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Configuration |
|---|---|
| PA0 | GPIO_EXTI0 / Rising Edge |
| PC8 | GPIO_EXTI8 / Falling Edge / Pull-up |
| PG13 | GPIO_Output / Green LED |
| PG14 | GPIO_Output / Red LED |

PC8에 외부 버튼이 연결되어 있다면 실험 전에 분리한다.

### NVIC Configuration

#### Experiment 01. Different Interrupt Priorities

| Interrupt | Enabled | Preemption Priority | Sub Priority |
|---|---|---:|---:|
| EXTI0 | Yes | 7 | 0 |
| EXTI9_5 | Yes | 5 | 0 |

#### Experiment 02. Same Interrupt Priority

| Interrupt | Enabled | Preemption Priority | Sub Priority |
|---|---|---:|---:|
| EXTI0 | Yes | 7 | 0 |
| EXTI9_5 | Yes | 7 | 0 |

### Priority Grouping

| Parameter | Value |
|---|---|
| Preemption Priority Bits | 4 |
| Sub Priority Bits | 0 |
| Logical Priority Range | 0 - 15 |
| Highest Interrupt Priority | 0 |
| Lowest Interrupt Priority | 15 |

Cortex-M의 NVIC에서는 우선순위 숫자가 작을수록 더 높은 인터럽트 긴급도를 가진다.

### Binary Semaphore Configuration

| Parameter | Value |
|---|---|
| Name | buttonSemaphore |
| Type | Binary Semaphore |
| Max Count | 1 |
| Initial Count | 0 |

### FreeRTOS Interrupt Priority Configuration

LAB13에서 사용한 설정을 유지한다.

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
```

본 설정에서는 FreeRTOS API 호출이 허용된 ISR이 논리적 우선순위 5~15 범위에 있도록 구성한다.

## 7. Implementation

### Global Variables

```c
volatile uint32_t irqTrace[3] = {0};
volatile uint32_t traceIndex = 0;

volatile uint32_t nestedDetected = 0;
volatile uint32_t experimentArmed = 0;
volatile uint32_t experimentStarted = 0;
```

| Variable | Description |
|---|---|
| irqTrace | ISR 실행 순서 기록 |
| traceIndex | 실행 순서 기록 위치 |
| nestedDetected | 인터럽트 중첩 발생 여부 |
| experimentArmed | 실험 준비 완료 여부 |
| experimentStarted | 중복 실험 방지 |

### ISR Callback

Location: `Core/Src/main.c`

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0 &&
        experimentArmed && !experimentStarted)
    {
        experimentStarted = 1;

        irqTrace[traceIndex++] = 1;

        // Generate EXTI8 interrupt
        __HAL_GPIO_EXTI_GENERATE_SWIT(GPIO_PIN_8);

        __DSB();
        __ISB();

        irqTrace[traceIndex++] = 3;
    }
    else if (GPIO_Pin == GPIO_PIN_8 &&
             experimentStarted && traceIndex < 3)
    {
        irqTrace[traceIndex++] = 2;

        nestedDetected = NVIC_GetActive(EXTI0_IRQn);

        osSemaphoreRelease(buttonSemaphoreHandle);
    }
}
```

PA0 인터럽트 처리 도중 소프트웨어를 이용하여 EXTI8 인터럽트를 발생시킨다.

EXTI8은 EXTI9_5 인터럽트 벡터를 사용한다.

### Interrupt Trace Configuration

| Trace Value | Description |
|---|---|
| 1 | EXTI0 Callback 실행 시작 |
| 2 | EXTI9_5 Callback 실행 |
| 3 | EXTI0 Callback의 소프트웨어 인터럽트 요청 이후 실행 재개 |

`irqTrace` 배열을 이용하여 두 ISR의 실행 순서를 확인할 수 있다.

### Software-generated Interrupt

```c
__HAL_GPIO_EXTI_GENERATE_SWIT(GPIO_PIN_8);
```

외부 GPIO 신호 변화 없이 EXTI8의 소프트웨어 인터럽트 요청을 발생시킨다.

이를 통해 반복 가능한 인터럽트 선점 실험 환경을 구성할 수 있다.

### Interrupt Active State Detection

```c
nestedDetected = NVIC_GetActive(EXTI0_IRQn);
```

EXTI9_5 인터럽트가 실행되는 시점에 EXTI0 인터럽트가 Active 상태인지 확인한다.

| Return Value | Meaning |
|---|---|
| 0 | EXTI0 is not Active |
| 1 | EXTI0 is Active |

EXTI0이 Active 상태인 동안 EXTI9_5 ISR이 실행된다면 인터럽트 중첩이 발생한 것으로 판단할 수 있다.

### ButtonTask

```c
void StartButtonTask(void *argument)
{
    HAL_GPIO_WritePin(
        GPIOG,
        GPIO_PIN_13 | GPIO_PIN_14,
        GPIO_PIN_RESET
    );

    experimentArmed = 1;

    for (;;)
    {
        if (osSemaphoreAcquire(
                buttonSemaphoreHandle,
                osWaitForever
            ) == osOK)
        {
            if (nestedDetected)
            {
                HAL_GPIO_WritePin(
                    GPIOG,
                    GPIO_PIN_13,
                    GPIO_PIN_SET
                );
            }
            else
            {
                HAL_GPIO_WritePin(
                    GPIOG,
                    GPIO_PIN_14,
                    GPIO_PIN_SET
                );
            }
        }
    }
}
```

ISR에서 인터럽트 실행 상태를 기록하고 Semaphore를 Release한다.

ButtonTask는 Semaphore를 획득한 후 중첩 여부에 따라 LED를 제어한다.

### Experiment 01. Interrupt Preemption & Nesting

EXTI9_5의 우선순위를 EXTI0보다 높게 설정한다.

| Interrupt | Priority |
|---|---:|
| EXTI0 | 7 |
| EXTI9_5 | 5 |

#### Execution Sequence

```mermaid
sequenceDiagram
    participant B as USER Button
    participant A as EXTI0 ISR - Priority 7
    participant C as EXTI9_5 ISR - Priority 5
    participant T as ButtonTask

    B->>A: Interrupt Request
    Note over A: irqTrace = 1

    A->>C: Generate Software Interrupt
    Note over A,C: Interrupt Preemption

    Note over C: irqTrace = 2
    Note over C: EXTI0 Active = 1
    C-->>T: Release Semaphore

    C-->>A: Return from Nested ISR
    Note over A: irqTrace = 3
    Note over A: ISR Return

    T->>T: Turn On Green LED
```

높은 우선순위를 가진 EXTI9_5가 EXTI0의 실행을 선점한다.

EXTI9_5 처리가 완료되면 중단되었던 EXTI0의 실행이 재개된다.

#### Expected Result

| Variable | Expected Value |
|---|---|
| irqTrace | {1, 2, 3} |
| traceIndex | 3 |
| nestedDetected | 1 |
| Green LED | ON |
| Red LED | OFF |

### Experiment 02. Same Interrupt Priority

EXTI0과 EXTI9_5의 Preemption Priority를 동일하게 설정한다.

| Interrupt | Priority |
|---|---:|
| EXTI0 | 7 |
| EXTI9_5 | 7 |

#### Execution Sequence

```mermaid
sequenceDiagram
    participant B as USER Button
    participant A as EXTI0 ISR - Priority 7
    participant C as EXTI9_5 ISR - Priority 7
    participant T as ButtonTask

    B->>A: Interrupt Request
    Note over A: irqTrace = 1

    A->>C: Generate Software Interrupt
    Note over C: Pending

    Note over A: irqTrace = 3
    Note over A: ISR Return

    Note over C: Execute Pending Interrupt
    Note over C: irqTrace = 2
    Note over C: EXTI0 Active = 0

    C-->>T: Release Semaphore
    Note over C: ISR Return

    T->>T: Turn On Red LED
```

동일한 Preemption Priority를 가진 EXTI9_5는 현재 실행 중인 EXTI0을 선점할 수 없다.

따라서 Pending 상태로 대기한 후 EXTI0의 처리가 완료되면 실행된다.

#### Expected Result

| Variable | Expected Value |
|---|---|
| irqTrace | {1, 3, 2} |
| traceIndex | 3 |
| nestedDetected | 0 |
| Green LED | OFF |
| Red LED | ON |

각 실험은 보드를 Reset한 후 한 번씩 수행한다.

## 8. Core RTOS Concepts

### Interrupt Priority

NVIC는 인터럽트의 우선순위를 기반으로 CPU의 인터럽트 처리 순서를 결정한다.

STM32F429에서는 우선순위 값이 작을수록 더 높은 인터럽트 긴급도를 가진다.

### Interrupt Preemption

현재 실행 중인 ISR보다 높은 우선순위를 가진 인터럽트가 발생하여 기존 ISR의 실행을 일시적으로 중단시키는 동작이다.

### Interrupt Nesting

ISR 실행 중 다른 ISR이 실행되는 중첩 구조를 의미한다.

높은 우선순위의 ISR이 종료되면 이전 ISR의 실행을 재개할 수 있다.

### Pending vs Active

| State | Description |
|---|---|
| Inactive | 인터럽트 실행 또는 대기 상태가 아님 |
| Pending | 인터럽트 요청이 발생했지만 아직 처리되지 않음 |
| Active | 인터럽트 처리 중 |
| Active and Pending | 인터럽트 처리 중 추가 요청이 Pending된 상태 |

선점된 ISR도 처리가 완료되기 전까지 Active 상태를 유지한다.

### Data Synchronization Barrier

```c
__DSB();
```

이전의 명시적인 메모리 접근이 완료되도록 동기화한다.

### Instruction Synchronization Barrier

```c
__ISB();
```

명령어 실행 환경을 동기화하여 이후 명령어가 갱신된 실행 상태를 반영하도록 한다.

본 실험에서는 소프트웨어 인터럽트 요청 이후 동작 순서를 관찰하기 위한 목적으로 사용한다.

Barrier 자체가 인터럽트 선점을 강제로 발생시키는 것은 아니다.

### BASEPRI

BASEPRI는 Cortex-M 프로세서에서 특정 우선순위 이하의 인터럽트 실행을 제한하는 레지스터이다.

FreeRTOS는 Critical Section 등에서 BASEPRI를 활용하여 커널 자료구조를 보호한다.

BASEPRI가 설정되어 있는 동안에도 마스킹 범위보다 높은 긴급도의 인터럽트는 실행될 수 있다.

### FreeRTOS Interrupt Priority Management

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
```

| Logical NVIC Priority | FreeRTOS ISR API |
|---|---|
| 0 - 4 | Not Allowed |
| 5 - 15 | Allowed for ISR-safe APIs |

위 범위는 본 실험의 우선순위 설정을 기준으로 한다.

높은 긴급도를 가진 ISR에서 FreeRTOS API를 호출할 경우 커널의 인터럽트 우선순위 제약을 위반할 수 있다.

따라서 ISR에서 API 호출 가능 여부와 NVIC 우선순위를 함께 확인해야 한다.

### Core API

| API / Macro | Description |
|---|---|
| NVIC_GetActive() | 인터럽트 Active 상태 확인 |
| NVIC_GetPendingIRQ() | 인터럽트 Pending 상태 확인 |
| HAL_NVIC_SetPriority() | 인터럽트 우선순위 설정 |
| HAL_NVIC_EnableIRQ() | 인터럽트 활성화 |
| __HAL_GPIO_EXTI_GENERATE_SWIT() | EXTI 소프트웨어 인터럽트 발생 |
| __DSB() | Data Synchronization Barrier |
| __ISB() | Instruction Synchronization Barrier |
| osSemaphoreRelease() | ISR에서 Task에 실행 신호 전달 |

## 9. Experimental Comparison

### Different vs Same Interrupt Priorities

| Metric | Experiment 01 | Experiment 02 |
|---|---|---|
| EXTI0 Priority | 7 | 7 |
| EXTI9_5 Priority | 5 | 7 |
| Relative Priority | Different | Same |
| Interrupt Preemption | Yes | No |
| Interrupt Nesting | Yes | No |
| Expected irqTrace | {1, 2, 3} | {1, 3, 2} |
| Expected nestedDetected | 1 | 0 |
| Expected Green LED | ON | OFF |
| Expected Red LED | OFF | ON |

### Task Priority vs Interrupt Priority

| Feature | Task Priority | Interrupt Priority |
|---|---|---|
| Controller | FreeRTOS Scheduler | NVIC |
| Execution Context | Thread Mode | Handler Mode |
| Higher Priority | Higher Task Priority | Lower NVIC Priority Value |
| Preemption Target | Task | Task or Lower-priority ISR |
| Waiting State | Blocked / Ready | Pending |
| Management | RTOS Software | Processor Hardware |

Task Scheduling과 Interrupt Scheduling은 서로 다른 우선순위 체계와 실행 환경을 사용한다.

높은 우선순위의 Task라고 하더라도 활성화된 하드웨어 인터럽트의 처리를 선점할 수는 없다.

## 10. Experimental Evidence

### Debugging Variables

| Variable | Description |
|---|---|
| irqTrace[0] | 첫 번째 실행 기록 |
| irqTrace[1] | 두 번째 실행 기록 |
| irqTrace[2] | 세 번째 실행 기록 |
| traceIndex | 전체 실행 기록 수 |
| nestedDetected | 인터럽트 중첩 여부 |
| experimentArmed | 실험 준비 완료 여부 |
| experimentStarted | 실험 시작 여부 |

### Experiment 01. Different Priorities

Expected Trace:

```text
irqTrace[0] = 1
irqTrace[1] = 2
irqTrace[2] = 3

nestedDetected = 1
```

<img width="551" height="447" alt="01  Debug(EX1)" src="https://github.com/user-attachments/assets/a9787016-93f3-447f-a73b-185a04d0f692" />


Expected LED: Green LED ON

<img width="3060" height="4080" alt="01  result" src="https://github.com/user-attachments/assets/e09d102b-dd78-4d20-87f2-5b6d3e854557" />



### Experiment 02. Same Priority

Expected Trace:

```text
irqTrace[0] = 1
irqTrace[1] = 3
irqTrace[2] = 2

nestedDetected = 0
```

<img width="551" height="452" alt="02  Debug(EX2)" src="https://github.com/user-attachments/assets/2d428f9c-1937-4e02-a039-7077fb83afa7" />

Expected LED: Red LED ON

<img width="3060" height="4080" alt="02  result" src="https://github.com/user-attachments/assets/94535148-112e-42d6-aea4-f9b0a84f009c" />



## 11. Key Takeaways

- NVIC는 하드웨어 인터럽트의 우선순위를 관리한다.
- Cortex-M에서는 작은 NVIC 우선순위 값이 높은 인터럽트 긴급도를 의미한다.
- 높은 우선순위의 인터럽트는 낮은 우선순위의 ISR을 선점할 수 있다.
- 동일한 Preemption Priority의 인터럽트는 서로를 선점할 수 없다.
- 선점된 ISR은 중첩 ISR이 실행되는 동안 Active 상태를 유지한다.
- NVIC_GetActive()를 통해 인터럽트 중첩 여부를 확인할 수 있다.
- irqTrace 배열을 활용하여 ISR 실행 순서를 분석할 수 있다.
- FreeRTOS의 ISR 호출 가능 우선순위 범위를 준수해야 한다.
- Task Priority와 Interrupt Priority는 서로 다른 실행 환경에서 관리된다.

## 12. References

- ARM Cortex-M4 NVIC
- ARM CMSIS-Core
- ARM CMSIS-RTOS V2
- FreeRTOS Kernel
- STM32F429 Reference Manual
- [Technical Blog - LAB14](https://gyleemk1126.tistory.com/112)
