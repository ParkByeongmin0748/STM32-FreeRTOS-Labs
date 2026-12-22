
# LAB 09. Counting Semaphore & Resource Management

## 1. Objective

Counting Semaphore를 활용하여 여러 이벤트의 누적 및
제한된 공유 자원의 개수 관리 방식을 이해한다.

Binary Semaphore와 Counting Semaphore의 이벤트 저장 능력을 비교하고,
자원 획득, 자원 고갈 및 반환 동작을 확인한다.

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
| REQ-01 | Counting Semaphore 생성 |
| REQ-02 | 여러 개의 Token 저장 및 획득 |
| REQ-03 | Producer와 Consumer의 처리 속도 차이 구현 |
| REQ-04 | 최대 Count 도달 시 Release 실패 확인 |
| REQ-05 | Binary Semaphore와 이벤트 저장 능력 비교 |
| REQ-06 | 제한된 자원의 획득 및 반환 동작 확인 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU[Cortex-M4 CPU] --> Scheduler[FreeRTOS Scheduler]

    Scheduler --> Producer[ProducerTask]
    Scheduler --> Consumer[ConsumerTask]

    Producer -->|osSemaphoreRelease| Semaphore[Counting Semaphore - Max Count 5]
    Semaphore -->|osSemaphoreAcquire| Consumer

    Producer --> Green[PG13 Green LED]
    Consumer --> Red[PG14 Red LED]
```

LAB08과 동일한 Producer-Consumer 구조를 사용하지만,
Counting Semaphore를 활용하여 여러 Token을 누적할 수 있도록 구성한다.

## 5. Task Configuration

| Parameter | ProducerTask | ConsumerTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| Entry Function | StartProducerTask | StartConsumerTask |
| GPIO | PG13 | PG14 |
| Role | Event Generation | Event Processing |

## 6. Semaphore Configuration

| Parameter | Value |
|---|---|
| Semaphore Name | countSemaphore |
| Semaphore Type | Counting |
| Maximum Count | 5 |
| Initial Count | 0 |
| Allocation | Dynamic |

### Semaphore Handle

```c
osSemaphoreId_t countSemaphoreHandle;
```

### Semaphore Attributes

```c
const osSemaphoreAttr_t countSemaphore_attributes = {
    .name = "countSemaphore"
};
```

### Semaphore Creation

```c
countSemaphoreHandle = osSemaphoreNew(
    5,
    0,
    &countSemaphore_attributes
);
```

이벤트 누적 실험에서는 초기 Count를 0으로 설정한다.

최대 5개의 처리되지 않은 이벤트를 Token 형태로 저장할 수 있다.

## 7. Implementation

### Experiment 01. Event Counting & Semaphore Full

ProducerTask의 이벤트 발생 속도를
ConsumerTask의 처리 속도보다 빠르게 설정한다.

#### Global Variables

```c
volatile uint32_t releaseSuccess = 0;
volatile uint32_t releaseFail = 0;
volatile uint32_t acquireSuccess = 0;
volatile uint32_t semaphoreCount = 0;
```

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    for (;;)
    {
        osStatus_t status;

        status = osSemaphoreRelease(
            countSemaphoreHandle
        );

        if (status == osOK)
        {
            releaseSuccess++;

            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
        else
        {
            releaseFail++;
        }

        semaphoreCount =
            osSemaphoreGetCount(countSemaphoreHandle);

        osDelay(100);
    }
}
```

#### ConsumerTask

```c
void StartConsumerTask(void *argument)
{
    for (;;)
    {
        if (osSemaphoreAcquire(
                countSemaphoreHandle,
                osWaitForever
            ) == osOK)
        {
            acquireSuccess++;

            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);

            osDelay(1000);
        }
    }
}
```

| Parameter | Value |
|---|---|
| Producer Period | 100 ms |
| Consumer Processing Delay | 1000 ms |
| Release Attempt Rate | Approximately 10 times/s |
| Acquire Rate | Approximately 1 time/s |
| Maximum Count | 5 |
| Initial Count | 0 |

ProducerTask의 이벤트 발생 속도가 ConsumerTask의
처리 속도보다 빠르므로 Token이 누적된다.

최대 Count에 도달하면 추가 Release 요청에 실패하고
osErrorResource가 반환된다.

```mermaid
flowchart TD
    A[Producer Release] --> B{Count below 5?}

    B -->|Yes| C[Count Increment]
    C --> D[releaseSuccess++]

    B -->|No| E[osErrorResource]
    E --> F[releaseFail++]

    G[Consumer Acquire] --> H[Count Decrement]
```

#### Debug Monitoring

| Variable | Expected Behavior |
|---|---|
| releaseSuccess | Increment |
| releaseFail | Increment after Semaphore Full |
| acquireSuccess | Approximately 1 increment/s |
| semaphoreCount | 0 to 5 |

### Experiment 02. Accumulated Event Processing

ProducerTask가 100ms 간격으로 5개의 이벤트를 발생시킨 후
이벤트 생성을 중단하도록 구성한다.

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    for (uint32_t i = 0; i < 5; i++)
    {
        if (osSemaphoreRelease(
                countSemaphoreHandle) == osOK)
        {
            releaseSuccess++;

            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
        else
        {
            releaseFail++;
        }

        osDelay(100);
    }

    for (;;)
    {
        osDelay(1000);
    }
}
```

#### ConsumerTask

```c
void StartConsumerTask(void *argument)
{
    osDelay(1000);

    for (;;)
    {
        if (osSemaphoreAcquire(
                countSemaphoreHandle,
                osWaitForever
            ) == osOK)
        {
            acquireSuccess++;

            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);

            semaphoreCount =
                osSemaphoreGetCount(countSemaphoreHandle);

            osDelay(1000);
        }
    }
}
```

ConsumerTask는 최초 1000ms 동안 대기하므로
ProducerTask가 발생시킨 5개의 Token을 누적할 수 있다.

### Expected Event Processing Sequence

| Elapsed Time | Release Count | Acquire Count | Semaphore Count |
|---|---|---|---|
| 0.5 s | 5 | 0 | 5 |
| 1 s | 5 | 1 | 4 |
| 2 s | 5 | 2 | 3 |
| 3 s | 5 | 3 | 2 |
| 4 s | 5 | 4 | 1 |
| 5 s | 5 | 5 | 0 |

위 시간은 이상적인 스케줄링을 가정한 예상값이다.

Semaphore Count는 실제 Token의 개수를 의미하며,
디버깅 변수 semaphoreCount는 해당 API를 호출한 시점에 갱신된다.

```mermaid
sequenceDiagram
    participant P as ProducerTask
    participant S as Counting Semaphore
    participant C as ConsumerTask

    Note over S: Initial Count = 0

    P->>S: Release 1
    P->>S: Release 2
    P->>S: Release 3
    P->>S: Release 4
    P->>S: Release 5

    Note over S: Count = 5
    Note over P: Event Generation Finished

    C->>S: Acquire
    Note over S: Count = 4

    C->>S: Acquire
    Note over S: Count = 3

    C->>S: Acquire
    Note over S: Count = 2

    C->>S: Acquire
    Note over S: Count = 1

    C->>S: Acquire
    Note over S: Count = 0
```

ProducerTask가 이벤트 발생을 중단하더라도
ConsumerTask는 누적된 이벤트를 모두 처리할 수 있다.

동일한 조건에서 Binary Semaphore를 사용하면
최대 하나의 Token만 저장할 수 있다.

### Experiment 03. Resource Management

제한된 공유 자원 3개가 존재하는 상황을 가정한다.

Counting Semaphore의 Maximum Count와
Initial Count를 모두 3으로 변경한다.

#### Semaphore Configuration

| Parameter | Experiment 01/02 | Experiment 03 |
|---|---|---|
| Maximum Count | 5 | 3 |
| Initial Count | 0 | 3 |
| Purpose | Event Counting | Resource Management |

```c
countSemaphoreHandle = osSemaphoreNew(
    3,
    3,
    &countSemaphore_attributes
);
```

#### Global Variable

```c
volatile uint32_t acquireFail = 0;
```

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    // Resource Acquisition
    for (uint32_t i = 0; i < 4; i++)
    {
        if (osSemaphoreAcquire(
                countSemaphoreHandle,
                0
            ) == osOK)
        {
            acquireSuccess++;
        }
        else
        {
            acquireFail++;
        }

        semaphoreCount =
            osSemaphoreGetCount(countSemaphoreHandle);

        osDelay(1000);
    }

    // Resource Release
    for (uint32_t i = 0; i < 3; i++)
    {
        if (osSemaphoreRelease(
                countSemaphoreHandle) == osOK)
        {
            releaseSuccess++;
        }

        semaphoreCount =
            osSemaphoreGetCount(countSemaphoreHandle);

        osDelay(1000);
    }

    for (;;)
    {
        osDelay(1000);
    }
}
```

#### ConsumerTask

```c
void StartConsumerTask(void *argument)
{
    for (;;)
    {
        osDelay(1000);
    }
}
```

ConsumerTask는 이번 실험에서 Semaphore에 접근하지 않는다.

### Resource Allocation Sequence

```mermaid
flowchart TD
    A[Initial Resources - 3]
    A --> B[Acquire 1 - Count 2]
    B --> C[Acquire 2 - Count 1]
    C --> D[Acquire 3 - Count 0]
    D --> E[Acquire 4 - Failed]
    E --> F[Release 1 - Count 1]
    F --> G[Release 2 - Count 2]
    G --> H[Release 3 - Count 3]
```

| Operation | Semaphore Count | Expected Result |
|---|---|---|
| Initial State | 3 | All Resources Available |
| Acquire 1 | 2 | Success |
| Acquire 2 | 1 | Success |
| Acquire 3 | 0 | Success |
| Acquire 4 | 0 | Failure |
| Release 1 | 1 | Success |
| Release 2 | 2 | Success |
| Release 3 | 3 | Success |

Acquire의 Timeout이 0이므로 사용 가능한 자원이 없으면
대기하지 않고 osErrorResource를 반환한다.

이번 실험은 실제 하드웨어 자원이 아닌
가상의 자원 3개를 이용한 자원 관리 실험이다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Counting Semaphore | 여러 Token의 개수를 관리하는 동기화 객체 |
| Event Counting | 처리되지 않은 이벤트 개수 관리 |
| Resource Management | 사용 가능한 자원 개수 관리 |
| Resource Exhaustion | 사용 가능한 자원이 모두 소진된 상태 |
| Acquire | Token 또는 자원 획득 |
| Release | Token 제공 또는 자원 반환 |
| Blocking | Token 획득 가능 시까지 대기 |

### Semaphore API

| API | Description |
|---|---|
| osSemaphoreNew() | Semaphore 생성 |
| osSemaphoreRelease() | Token 추가 |
| osSemaphoreAcquire() | Token 획득 |
| osSemaphoreGetCount() | 현재 사용 가능한 Token 개수 확인 |

### Semaphore Initialization

| Initialization | Purpose |
|---|---|
| osSemaphoreNew(1, 0, NULL) | Binary Semaphore Event Signaling |
| osSemaphoreNew(5, 0, NULL) | Counting Semaphore Event Counting |
| osSemaphoreNew(3, 3, NULL) | Resource Management |

Maximum Count는 저장할 수 있는 Token의 최대 개수이며,
Initial Count는 시스템 시작 시 사용 가능한 Token의 개수이다.

### Queue vs Binary Semaphore vs Counting Semaphore

| Parameter | Queue | Binary Semaphore | Counting Semaphore |
|---|---|---|---|
| Purpose | Data Transfer | Event Signaling | Event and Resource Management |
| Stored Item | Message | Token | Token |
| Maximum Capacity | N | 1 | N |
| Data Transfer | Yes | No | No |
| Blocking | Yes | Yes | Yes |
| Ownership | No | No | No |
| Priority Inheritance | No | No | No |

Counting Semaphore는 자원 개수를 관리할 수 있지만,
Mutex와 달리 자원의 소유권이나 Priority Inheritance를 제공하지 않는다.

## 9. Experimental Comparison

| Experiment | Max Count | Initial Count | Expected Behavior |
|---|---|---|---|
| 01 | 5 | 0 | Semaphore Full and Release Failure |
| 02 | 5 | 0 | Processing of 5 Accumulated Events |
| 03 | 3 | 3 | Resource Acquisition and Release |

### Binary vs Counting Semaphore

Experiment 02와 동일한 조건에서
ConsumerTask가 초기 대기 중일 때 5개의 이벤트를 발생시키는 경우:

| Parameter | Binary Semaphore | Counting Semaphore |
|---|---|---|
| Maximum Count | 1 | 5 |
| Release Attempts | 5 | 5 |
| Successful Releases | 1 | 5 |
| Failed Releases | 4 | 0 |
| Event Retention Rate | 20% | 100% |

위 수치는 Consumer가 모든 Release 완료 전까지
Token을 획득하지 않는 조건에서의 이론적인 비교 결과이다.

### Expected Resource Management Results

| Variable | Expected Value |
|---|---|
| acquireSuccess | 3 |
| acquireFail | 1 |
| releaseSuccess | 3 |
| releaseFail | 0 |
| semaphoreCount | 3 |

## 10. Experimental Evidence

### Experiment 01. Event Counting & Semaphore Full



<img width="1920" height="1020" alt="01  Debug(Ex01)" src="https://github.com/user-attachments/assets/528a5c64-7f9d-4e1c-9638-00cd284b5160" />

Producer는 100ms마다 이벤트를 생성하지만 Consumer는 약 1000ms마다 이벤트를 처리한다. 따라서 이벤트 생성 속도가 처리 속도보다 빠르기 때문에 Semaphore가 최대 용량인 5에 도달하고, 이후 추가적인 이벤트 전달은 실패한다.


### Experiment 02. Accumulated Event Processing



<img width="546" height="460" alt="02  Debug(Ex02)" src="https://github.com/user-attachments/assets/1e91544f-d082-42cc-a7dc-717bda3554f5" />

Producer가 생성한 5개의 이벤트가 손실 없이 누적되었으며, Consumer가 모든 이벤트를 처리하여 Semaphore Count가 0으로 감소하였다.

### Experiment 03. Resource Management



<img width="1920" height="1020" alt="03  Debug(Ex03)" src="https://github.com/user-attachments/assets/c9af0376-480a-4114-b5e7-5635677590d3" />


초기 사용 가능한 자원은 3개이며, 총 4번의 자원 획득을 시도하였다.

## 11. Key Takeaways

- Counting Semaphore
- Event Counting
- Resource Management
- Resource Allocation and Release
- Resource Exhaustion
- Semaphore Capacity Management
- Producer-Consumer Architecture
- Runtime Debug Monitoring

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LAB09 Technical Blog](https://gyleemk1126.tistory.com/107)

