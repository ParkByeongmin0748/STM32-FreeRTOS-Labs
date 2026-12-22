# LAB11. Priority Inversion & Priority Inheritance

## 1. Objective

서로 다른 우선순위를 가진 세 개의 Task를 이용하여 Priority Inversion을 재현하고, Mutex의 Priority Inheritance 기능을 통해 우선순위 역전에 따른 추가 지연을 완화한다.

Binary Semaphore와 Mutex 환경에서 HighTask의 자원 획득 대기 시간을 측정하고 스케줄링 동작을 비교한다.

### Key Concepts

- Priority Inversion
- Priority Inheritance
- Preemptive Scheduling
- Resource Contention
- Blocking Time
- Response Time Analysis
- Conditional Compilation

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
| REQ-01 | 서로 다른 우선순위의 Task 3개 생성 |
| REQ-02 | Binary Semaphore를 이용한 공유 자원 보호 |
| REQ-03 | Priority Inversion 재현 |
| REQ-04 | Mutex를 이용한 Priority Inheritance 확인 |
| REQ-05 | HighTask의 자원 획득 대기 시간 측정 |
| REQ-06 | Binary Semaphore와 Mutex의 성능 비교 |

## 4. System Architecture

```mermaid
flowchart TD
    H["HighTask<br/>High Priority"]
    M["MediumTask<br/>Normal Priority"]
    L["LowTask<br/>Low Priority"]

    H --> S["Binary Semaphore / Mutex"]
    L --> S
    S --> R[Shared Resource]

    M --> C[CPU Workload]
    L --> C

    L --> G[Green LED]
    H --> E[Red LED]

    H --> T[Blocking Time Measurement]
```

| Component | Description |
|---|---|
| HighTask | 공유 자원 요청 및 대기 시간 측정 |
| MediumTask | CPU 연산을 통한 LowTask 선점 |
| LowTask | 공유 자원 획득 및 CPU 연산 수행 |
| Binary Semaphore | Priority Inheritance 미지원 |
| Mutex | Priority Inheritance 지원 |
| Green LED | LowTask의 공유 자원 사용 표시 |
| Red LED | HighTask의 자원 획득 완료 표시 |

## 5. Task Configuration

| Parameter | LowTask | MediumTask | HighTask |
|---|---|---|---|
| Priority | osPriorityLow | osPriorityNormal | osPriorityHigh |
| Stack Size | 128 Words | 128 Words | 128 Words |
| Entry Function | StartLowTask | StartMediumTask | StartHighTask |
| Allocation | Dynamic | Dynamic | Dynamic |

기존 defaultTask의 우선순위는 실험에 영향을 줄이지 않도록 osPriorityIdle로 설정한다.

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Function |
|---|---|
| PG13 | Green LED |
| PG14 | Red LED |

### FreeRTOS Configuration

```c
#define configUSE_PREEMPTION    1
#define configUSE_TIME_SLICING   1
#define configUSE_MUTEXES        1
#define configTICK_RATE_HZ       ((TickType_t)1000)
```

### Binary Semaphore Configuration

| Parameter | Value |
|---|---|
| Semaphore Name | resourceSemaphore |
| Max Count | 1 |
| Initial Count | 1 |
| Allocation | Dynamic |

```c
resourceSemaphoreHandle = osSemaphoreNew(
    1,
    1,
    &resourceSemaphore_attributes
);
```

### Mutex Configuration

| Parameter | Value |
|---|---|
| Mutex Name | resourceMutex |
| Mutex Type | Normal |
| Allocation | Dynamic |
| Initial State | Unlocked |

```c
resourceMutexHandle = osMutexNew(
    &resourceMutex_attributes
);
```

## 7. Implementation

### Global Variables

```c
#define USE_MUTEX 0

volatile uint32_t highRequestTime = 0;
volatile uint32_t highAcquireTime = 0;
volatile uint32_t highWaitTime = 0;

volatile uint32_t lowReleaseTime = 0;
volatile uint32_t lowWorkCount = 0;
volatile uint32_t mediumWorkCount = 0;

volatile uint32_t lowLocked = 0;
volatile uint32_t highDone = 0;
```

| Variable | Description |
|---|---|
| USE_MUTEX | 실험 모드 선택 |
| highRequestTime | HighTask 자원 요청 시점 |
| highAcquireTime | HighTask 자원 획득 시점 |
| highWaitTime | HighTask 자원 획득 대기 시간 |
| lowReleaseTime | LowTask 자원 반환 직전 시점 |
| lowWorkCount | LowTask 연산 횟수 |
| mediumWorkCount | MediumTask 연산 횟수 |
| lowLocked | LowTask의 최초 자원 획득 완료 표시 |
| highDone | HighTask 실험 완료 여부 |

### Resource Abstraction

조건부 컴파일을 통해 동일한 Task 코드에서 Binary Semaphore와 Mutex를 선택할 수 있도록 구성한다.

```c
static osStatus_t ResourceAcquire(void)
{
#if USE_MUTEX
    return osMutexAcquire(
        resourceMutexHandle,
        osWaitForever
    );
#else
    return osSemaphoreAcquire(
        resourceSemaphoreHandle,
        osWaitForever
    );
#endif
}

static osStatus_t ResourceRelease(void)
{
#if USE_MUTEX
    return osMutexRelease(
        resourceMutexHandle
    );
#else
    return osSemaphoreRelease(
        resourceSemaphoreHandle
    );
#endif
}
```

| USE_MUTEX | Synchronization Object |
|---|---|
| 0 | Binary Semaphore |
| 1 | Mutex |

### LowTask

```c
void StartLowTask(void *argument)
{
    if (ResourceAcquire() == osOK)
    {
        HAL_GPIO_WritePin(
            GPIOG, GPIO_PIN_13, GPIO_PIN_SET);

        lowLocked = 1;

        for (uint32_t i = 0; i < 5000000; i++)
        {
            lowWorkCount++;
        }

        HAL_GPIO_WritePin(
            GPIOG, GPIO_PIN_13, GPIO_PIN_RESET);

        lowReleaseTime = osKernelGetTickCount();

        ResourceRelease();
    }

    for (;;)
    {
        osDelay(1000);
    }
}
```

LowTask는 공유 자원을 획득한 상태에서 5,000,000회의 증가 연산을 수행한다.

osDelay() 대신 CPU 연산을 사용하여 MediumTask에 의한 선점 및 실행 지연을 관찰한다.

### MediumTask

```c
void StartMediumTask(void *argument)
{
    while (lowLocked == 0)
    {
        osDelay(1);
    }

    osDelay(50);

    uint32_t startTime = osKernelGetTickCount();

    while ((osKernelGetTickCount() - startTime) < 3000)
    {
        mediumWorkCount++;
    }

    for (;;)
    {
        osDelay(1000);
    }
}
```

MediumTask는 LowTask가 자원을 획득한 이후 약 50ms 뒤부터 실행을 시작한다.

3000 Tick의 경과 시간 동안 반복 연산을 수행하며, 공유 자원에는 직접 접근하지 않는다.

하지만 LowTask보다 높은 우선순위를 가지므로 LowTask의 실행을 지연시킬 수 있다.

### HighTask

```c
void StartHighTask(void *argument)
{
    while (lowLocked == 0)
    {
        osDelay(1);
    }

    osDelay(100);

    highRequestTime = osKernelGetTickCount();

    if (ResourceAcquire() == osOK)
    {
        highAcquireTime = osKernelGetTickCount();

        highWaitTime =
            highAcquireTime - highRequestTime;

        HAL_GPIO_WritePin(
            GPIOG, GPIO_PIN_14, GPIO_PIN_SET);

        ResourceRelease();

        highDone = 1;
    }

    for (;;)
    {
        osDelay(1000);
    }
}
```

HighTask는 LowTask가 공유 자원을 획득한 약 100ms 이후 동일한 자원을 요청한다.

자원 요청 시점과 획득 시점의 Tick 차이를 계산하여 실제 대기 시간을 측정한다.

### Experiment 01. Priority Inversion

```c
#define USE_MUTEX 0
```

Binary Semaphore를 공유 자원 보호 목적으로 사용한다.

Binary Semaphore는 Priority Inheritance를 지원하지 않으므로 HighTask가 자원을 기다리더라도 LowTask의 우선순위는 변경되지 않는다.

#### Scheduling Sequence

```mermaid
sequenceDiagram
    participant L as LowTask
    participant M as MediumTask
    participant H as HighTask

    Note over L: Acquire Semaphore
    L->>L: CPU Work

    Note over M: Preempt LowTask
    M->>M: CPU Work

    Note over H: Request Semaphore
    Note over H: Blocked

    M->>M: Continue CPU Work
    Note over L: Cannot Run

    Note over M: Work Complete
    L->>L: Complete Remaining Work
    Note over L: Release Semaphore

    H->>H: Acquire Semaphore
    Note over H: Record Blocking Time
```

HighTask는 MediumTask보다 높은 우선순위를 가지지만, LowTask가 공유 자원을 반환하지 못하면 실행을 완료할 수 없다.

이로 인해 MediumTask에 의한 추가적인 대기 시간이 발생한다.

### Experiment 02. Priority Inheritance

```c
#define USE_MUTEX 1
```

동일한 Task 코드에서 동기화 객체만 Mutex로 변경한다.

HighTask가 Mutex 획득을 기다리면 LowTask는 HighTask의 우선순위를 일시적으로 상속받는다.

#### Scheduling Sequence

```mermaid
sequenceDiagram
    participant L as LowTask
    participant M as MediumTask
    participant H as HighTask

    Note over L: Acquire Mutex
    L->>L: CPU Work

    Note over M: Preempt LowTask
    M->>M: CPU Work

    Note over H: Request Mutex
    Note over H: Blocked

    Note over L: Inherit High Priority
    Note over M: Preempted

    L->>L: Complete Remaining Work
    Note over L: Release Mutex

    H->>H: Acquire Mutex
    Note over H: Record Blocking Time

    Note over L: Restore Original Priority
    M->>M: Resume Remaining Work
```

LowTask의 유효 우선순위가 상승하므로 MediumTask의 작업이 완료되기 전에도 LowTask가 공유 자원을 반환할 수 있다.

결과적으로 MediumTask에 의한 추가적인 Priority Inversion 지연을 줄일 수 있다.

## 8. Core RTOS Concepts

### Priority Inversion

높은 우선순위의 Task가 낮은 우선순위의 Task가 소유한 자원을 기다리는 상황에서, 중간 우선순위의 Task가 자원 소유 Task를 선점하여 높은 우선순위의 Task 실행을 지연시키는 현상이다.

### Priority Inheritance

Mutex를 소유한 Task가 자신보다 높은 우선순위의 Task를 대기시키는 경우, Mutex 소유 Task의 유효 우선순위를 일시적으로 높이는 방식이다.

이를 통해 낮은 우선순위의 자원 소유 Task가 중간 우선순위의 Task에 의해 불필요하게 선점되는 현상을 완화할 수 있다.

### Blocking Time Measurement

```c
highRequestTime = osKernelGetTickCount();

/* Resource Acquisition */

highAcquireTime = osKernelGetTickCount();

highWaitTime = highAcquireTime - highRequestTime;
```

Blocking Time을 측정하기 위해 RTOS Kernel Tick을 사용한다.

Tick Rate가 1000Hz이므로 다음과 같이 해석할 수 있다.

- 1 Tick = 1 ms
- 1000 Tick = 1000 ms

측정값은 Tick 해상도를 가지며 정확한 CPU 실행 시간과는 구분된다.

### Conditional Compilation

```c
#if USE_MUTEX
    // Mutex-based synchronization
#else
    // Semaphore-based synchronization
#endif
```

조건부 컴파일을 사용하면 동일한 실험 조건에서 동기화 객체만 변경하여 비교할 수 있다.

### Core API

| API | Description |
|---|---|
| osSemaphoreAcquire() | Semaphore 획득 |
| osSemaphoreRelease() | Semaphore 반환 |
| osMutexAcquire() | Mutex 획득 |
| osMutexRelease() | Mutex 해제 |
| osKernelGetTickCount() | 현재 Kernel Tick 반환 |
| osDelay() | Task를 지정된 Tick 동안 Blocked 상태로 전환 |

## 9. Experimental Comparison

### Binary Semaphore vs Mutex

| Metric | Binary Semaphore | Mutex |
|---|---|---|
| Resource Protection | Supported | Supported |
| Priority Inheritance | No | Yes |
| Initial LowTask Priority | Low | Low |
| LowTask Priority During Contention | Low | Temporarily High |
| MediumTask Interference | Occurs | Mitigated |
| Expected Blocking Time | Longer | Shorter |
| Resource Ownership | No | Yes |

### Experimental Conditions

| Parameter | Value |
|---|---|
| LowTask Workload | 5,000,000 Iterations |
| MediumTask Start Delay | 50 ms |
| MediumTask Work Window | 3000 ms |
| HighTask Request Delay | 100 ms |
| Tick Rate | 1000 Hz |
| Measurement Resolution | 1 ms |

### Expected Results

| Experiment | Synchronization Object | Expected Behavior |
|---|---|---|
| 01 | Binary Semaphore | Priority Inversion 발생 |
| 02 | Mutex | Priority Inheritance를 통한 추가 지연 완화 |

### Blocking Time Analysis

Blocking Time = Acquire Time - Request Time

Reduction Rate (%) = (Semaphore Wait Time - Mutex Wait Time) / Semaphore Wait Time × 100

실제 디버깅에서 측정한 highWaitTime 값을 이용하여 두 동기화 방식의 대기 시간을 비교할 수 있다.

Priority Inheritance는 자원 소유 Task의 작업 시간 자체를 제거하는 것이 아니라 중간 우선순위 Task에 의한 추가적인 지연을 완화한다.

## 10. Experimental Evidence

### Debugging Variables

| Variable | Measurement |
|---|---|
| highRequestTime | HighTask 자원 요청 시점 |
| highAcquireTime | HighTask 자원 획득 시점 |
| highWaitTime | HighTask 자원 획득 대기 시간 |
| lowReleaseTime | LowTask 자원 반환 직전 시점 |
| lowWorkCount | LowTask 연산 횟수 |
| mediumWorkCount | MediumTask 연산 횟수 |
| highDone | 실험 완료 여부 |

### Experiment 01. Priority Inversion

Binary Semaphore 환경에서 HighTask의 대기 시간을 확인한다.

<img width="477" height="451" alt="01  Debug(Ex1)" src="https://github.com/user-attachments/assets/c927f033-7ad2-42c2-a3c2-4394eb23c86c" />

HighTask 대기시간이 약 4초로 오래 기다린다. 

### Experiment 02. Priority Inheritance

Mutex 환경에서 HighTask의 대기 시간을 확인한다.


<img width="477" height="450" alt="02  Debug(Ex2)" src="https://github.com/user-attachments/assets/fcc73b76-8da2-4e9f-94cd-e20cbb2d188f" />

HighTask 대기시간이 약 1.4초로 대폭 감소했다. 

### Measurement Results

| Metric | Binary Semaphore | Mutex |
|---|---|---|
| highWaitTime (ms) | TBD | TBD |
| Blocking Time Reduction (%) | Baseline | TBD |

실제 디버거에서 확인한 측정값을 기록하여 정량적인 성능 비교를 수행한다.

## 11. Key Takeaways

- 높은 우선순위의 Task도 공유 자원 경합으로 인해 실행이 지연될 수 있다.
- Priority Inversion은 실시간 시스템의 응답 시간에 영향을 줄 수 있다.
- Binary Semaphore는 Priority Inheritance를 지원하지 않는다.
- FreeRTOS Mutex는 Priority Inheritance를 통해 자원 소유 Task의 우선순위를 일시적으로 높일 수 있다.
- Priority Inheritance는 중간 우선순위 Task에 의한 추가적인 Blocking Time을 완화한다.
- Kernel Tick을 활용하여 Task의 자원 획득 대기 시간을 정량적으로 측정할 수 있다.
- 조건부 컴파일을 사용하면 실험 조건을 일관되게 유지하면서 동기화 객체를 비교할 수 있다.
- Priority Inheritance가 모든 Blocking이나 Deadlock을 해결하는 것은 아니다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32CubeIDE
- STM32F429I-DISC1
- [Technical Blog - LAB11](https://gyleemk1126.tistory.com/109)
