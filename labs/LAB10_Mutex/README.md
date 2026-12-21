# LAB10. Mutex & Resource Protection

## 1. Objective

Mutex를 활용하여 여러 Task가 접근하는 공유 자원을 보호하고, Race Condition 해결 및 상호 배제의 동작 원리를 이해한다.

Critical Section과 달리 Context Switching을 허용하면서도 공유 자원의 데이터 무결성을 확보할 수 있는지 검증한다.

### Key Concepts

- Mutex (Mutual Exclusion)
- Resource Ownership
- Race Condition
- Lock & Unlock
- Blocking & Timeout
- Priority Inheritance
- Data Consistency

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
| REQ-01 | 동일한 우선순위의 Task 2개 생성 |
| REQ-02 | 공유 변수 접근에 따른 Race Condition 재현 |
| REQ-03 | Mutex를 활용한 공유 변수 보호 |
| REQ-04 | Mutex 획득 실패 시 Blocking 동작 확인 |
| REQ-05 | Mutex 적용 전후 데이터 유실률 비교 |
| REQ-06 | Binary Semaphore와 Mutex의 차이 분석 |
| REQ-07 | Critical Section과 Mutex의 차이 분석 |

## 4. System Architecture

```mermaid
flowchart TD
    A[GreenTask] --> C[countMutex]
    B[RedTask] --> C
    C --> D[Shared Resource]
    D --> E[sharedCount]
    A --> F[Green LED]
    B --> G[Red LED]
```

| Component | Description |
|---|---|
| GreenTask | 공유 변수 10,000회 증가 |
| RedTask | 공유 변수 10,000회 증가 |
| sharedCount | 두 Task가 접근하는 공유 변수 |
| countMutex | 공유 변수 접근 보호 |
| Green LED | GreenTask 연산 완료 표시 |
| Red LED | RedTask 연산 완료 표시 |
| Expected Value | 20,000 |

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal |
| Stack Size | 128 Words | 128 Words |
| Entry Function | StartGreenTask | StartRedTask |
| Allocation | Dynamic | Dynamic |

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
```

### Mutex Configuration

| Parameter | Value |
|---|---|
| Mutex Name | countMutex |
| Mutex Type | Normal / Non-recursive |
| Allocation | Dynamic |
| Initial State | Unlocked |

### Mutex Initialization

```c
osMutexId_t countMutexHandle;

const osMutexAttr_t countMutex_attributes = {
    .name = "countMutex"
};

countMutexHandle = osMutexNew(
    &countMutex_attributes
);
```

## 7. Implementation

### Experiment 01. Race Condition

두 Task가 동일한 공유 변수에 접근하도록 구성한다.

Read-Modify-Write 연산 사이에 `osThreadYield()`를 호출하여 의도적으로 Task 전환을 유도한다.

#### Global Variables

```c
volatile uint32_t sharedCount = 0;
volatile uint32_t greenCount = 0;
volatile uint32_t redCount = 0;
```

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

두 Task가 동일한 값을 읽고 각각 증가 연산을 수행하면, 한 Task의 연산 결과가 다른 Task에 의해 덮어써질 수 있다.

```mermaid
sequenceDiagram
    participant G as GreenTask
    participant S as sharedCount
    participant R as RedTask

    G->>S: Read 0
    Note over G,R: Context Switching
    R->>S: Read 0
    Note over G,R: Context Switching
    G->>S: Write 1
    R->>S: Write 1
    Note over S: Expected 2 / Actual 1
```

### Experiment 02. Mutex-based Resource Protection

공유 변수 접근 전에 Mutex를 획득하고 연산 완료 후 Mutex를 해제한다.

#### GreenTask

```c
void StartGreenTask(void *argument)
{
    for (uint32_t i = 0; i < 10000; i++)
    {
        if (osMutexAcquire(
                countMutexHandle,
                osWaitForever
            ) == osOK)
        {
            uint32_t temp = sharedCount;

            osThreadYield();

            sharedCount = temp + 1;

            osMutexRelease(countMutexHandle);

            greenCount++;
        }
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
        if (osMutexAcquire(
                countMutexHandle,
                osWaitForever
            ) == osOK)
        {
            uint32_t temp = sharedCount;

            osThreadYield();

            sharedCount = temp + 1;

            osMutexRelease(countMutexHandle);

            redCount++;
        }
    }

    HAL_GPIO_WritePin(
        GPIOG, GPIO_PIN_14, GPIO_PIN_SET);

    for (;;)
    {
        osDelay(1000);
    }
}
```

#### Mutex Execution Sequence

```mermaid
sequenceDiagram
    participant G as GreenTask
    participant M as Mutex
    participant R as RedTask

    G->>M: Acquire
    M-->>G: Success
    Note over G: Read sharedCount
    Note over G,R: Context Switching
    R->>M: Acquire
    Note over R: Blocked
    Note over G: Update sharedCount
    G->>M: Release
    M-->>R: Ready
    Note over R: Acquire on scheduling
    R->>M: Release after update
```

Mutex를 소유한 Task에서 Context Switching이 발생하더라도 다른 Task는 동일한 Mutex를 획득하기 전까지 공유 자원에 접근할 수 없다.

따라서 Read-Modify-Write 연산을 안전하게 보호할 수 있다.

### Experiment 03. Mutex Blocking & Timeout

GreenTask가 Mutex를 5초 동안 소유하도록 구성하고, RedTask는 최대 1000 Tick 동안 Mutex 획득을 기다리도록 설정한다.

#### Global Variables

```c
volatile uint32_t acquireSuccess = 0;
volatile uint32_t timeoutCount = 0;
```

#### GreenTask

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        if (osMutexAcquire(
                countMutexHandle,
                osWaitForever
            ) == osOK)
        {
            HAL_GPIO_WritePin(
                GPIOG, GPIO_PIN_13, GPIO_PIN_SET);

            osDelay(5000);

            HAL_GPIO_WritePin(
                GPIOG, GPIO_PIN_13, GPIO_PIN_RESET);

            osMutexRelease(countMutexHandle);
        }

        osDelay(1000);
    }
}
```

#### RedTask

```c
void StartRedTask(void *argument)
{
    osDelay(100);

    for (;;)
    {
        osStatus_t status;

        status = osMutexAcquire(
            countMutexHandle,
            1000
        );

        if (status == osOK)
        {
            acquireSuccess++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_14);

            osMutexRelease(countMutexHandle);
        }
        else if (status == osErrorTimeout)
        {
            timeoutCount++;
        }

        osDelay(100);
    }
}
```

| Parameter | Value |
|---|---|
| Mutex Holding Time | 5000 ms |
| RedTask Timeout | 1000 Tick |
| GreenTask Release Interval | 1000 ms |
| RedTask Retry Delay | 100 ms |

| Variable | Expected Behavior |
|---|---|
| acquireSuccess | Mutex 획득 성공 시 증가 |
| timeoutCount | Mutex 획득 Timeout 발생 시 증가 |
| Green LED | 5초 점등 후 1초 소등 반복 |
| Red LED | Mutex 획득 성공 시 반전 |

본 실험에서는 Blocking 및 Timeout을 관찰하기 위해 의도적으로 Mutex를 장시간 소유한다.

실제 임베디드 시스템에서는 잠금 경합과 응답 지연을 최소화하기 위해 Mutex 소유 시간을 가능한 한 짧게 유지해야 한다.

## 8. Core RTOS Concepts

### Mutex API

| API | Description |
|---|---|
| osMutexNew() | Mutex 생성 |
| osMutexAcquire() | Mutex 획득 |
| osMutexRelease() | Mutex 해제 |
| osMutexGetOwner() | 현재 Mutex 소유 Task 확인 |
| osMutexDelete() | Mutex 삭제 |

### Timeout Configuration

| Timeout | Behavior |
|---|---|
| 0 | 대기하지 않고 즉시 반환 |
| 1000 | 최대 1000 Tick 대기 |
| osWaitForever | 획득할 수 있을 때까지 대기 |

### Resource Ownership

Mutex를 획득한 Task는 해당 Mutex의 소유자가 된다.

Mutex는 소유한 Task가 직접 해제해야 하며, 이러한 소유권을 기반으로 공유 자원의 접근을 관리한다.

### Priority Inheritance

낮은 우선순위의 Task가 Mutex를 소유하고 높은 우선순위의 Task가 해당 Mutex를 기다리는 경우, FreeRTOS Mutex는 소유 Task의 우선순위를 일시적으로 높일 수 있다.

이는 Priority Inversion으로 인한 스케줄링 지연을 완화하기 위한 기능이다.

Priority Inheritance의 실제 동작은 LAB11에서 분석한다.

### Binary Semaphore vs Mutex

| Feature | Binary Semaphore | Mutex |
|---|---|---|
| Purpose | Event Synchronization | Resource Protection |
| Ownership | No | Yes |
| Release by Other Task | Yes | No |
| Blocking | Yes | Yes |
| Timeout | Yes | Yes |
| Priority Inheritance | No | Yes (FreeRTOS) |
| Release from ISR | Supported | Not Supported |

### Critical Section vs Mutex

| Feature | Critical Section | Mutex |
|---|---|---|
| Protection | Interrupt Masking | Lock & Ownership |
| Context Switching | Restricted | Allowed |
| Interrupt Masking During Protection | Yes | Not Required Throughout |
| Task Blocking | No | Yes |
| Priority Inheritance | No | Yes (FreeRTOS) |
| Interrupt Latency | Can Increase | Not Increased for the Entire Lock Duration |
| Main Risk | Interrupt Response Delay | Deadlock / Lock Contention |
| Use Case | Short Atomic Operations | Shared Peripheral Resources |

Critical Section은 짧은 공유 데이터 연산을 보호하는 데 적합하며, Mutex는 UART, SPI, I2C 등 여러 Task가 접근하는 공유 자원을 보호하는 데 적합하다.

## 9. Experimental Comparison

### Race Condition vs Mutex

| Metric | Without Mutex | With Mutex |
|---|---:|---:|
| GreenTask Iterations | 10,000 | 10,000 |
| RedTask Iterations | 10,000 | 10,000 |
| Expected Count | 20,000 | 20,000 |
| Observed Count | 10,000 | 20,000 |
| Lost Updates | 10,000 | 0 |
| Data Loss Rate | 50.00% | 0.00% |
| Data Consistency | Failed | Passed |

### Data Loss Rate

Data Loss Rate (%) = (Expected Count - Actual Count) / Expected Count × 100

- Without Mutex: 50.00%
- With Mutex: 0.00%
- Reduction: 50 percentage points

Mutex를 적용한 결과, 본 실험에서 관찰된 증가 연산 유실 10,000회를 제거하였다.

Race Condition의 발생 결과는 Task 스케줄링 순서에 따라 달라질 수 있다.

### Experimental Summary

| Experiment | Description | Result / Expected Behavior |
|---|---|---|
| 01 | Race Condition | Data Loss Observed |
| 02 | Mutex Protection | No Lost Updates |
| 03 | Blocking & Timeout | Timeout Counter Increases |

## 10. Experimental Evidence

### Experiment 01. Without Mutex

- sharedCount: 10,000
- greenCount: 10,000
- redCount: 10,000

<img width="1920" height="1020" alt="01  Debug(Ex1)" src="https://github.com/user-attachments/assets/ebc97c80-350e-4ff0-bdb9-a1bcc7e65d49" />


### Experiment 02. With Mutex

- sharedCount: 20,000
- greenCount: 10,000
- redCount: 10,000
<img width="1920" height="1020" alt="01  Debug(Ex2)" src="https://github.com/user-attachments/assets/120a9f0b-0db9-4369-8a95-c9d3a4d506f3" />



### Experiment 03. Blocking & Timeout

확인 대상:

- acquireSuccess
- timeoutCount

<img width="550" height="457" alt="03  Debug(Ex03)" src="https://github.com/user-attachments/assets/75d990f1-0e68-44e7-ae4a-20f81c0ee7a1" />


## 11. Key Takeaways

- 공유 변수의 Read-Modify-Write 연산은 원자성이 보장되지 않는다.
- volatile만으로는 Race Condition을 해결할 수 없다.
- Mutex를 활용하여 공유 자원에 대한 상호 배제를 구현할 수 있다.
- Mutex는 Context Switching을 허용하면서 공유 자원을 보호한다.
- Mutex는 Binary Semaphore와 달리 소유권을 가지는 동기화 객체이다.
- Mutex 획득 대기 과정에서 Blocking 및 Timeout이 발생할 수 있다.
- Mutex 적용을 통해 본 실험의 데이터 유실률을 50%에서 0%로 감소시켰다.
- Mutex 소유 시간을 최소화하여 Lock Contention과 응답 지연을 줄여야 한다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32CubeIDE
- STM32F429I-DISC1
- [Technical Blog - LAB10](https://gyleemk1126.tistory.com/108)
