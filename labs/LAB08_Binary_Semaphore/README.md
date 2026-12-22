# LAB 08. Binary Semaphore & Task Synchronization

## 1. Objective

Binary Semaphore를 활용하여 Task 간 동기화 및
이벤트 기반 실행 방식을 이해한다.

Semaphore의 Acquire, Release, Blocking 및 Timeout 동작과
최대 Token 저장 개수에 따른 동작을 확인한다.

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
| REQ-01 | ProducerTask와 ConsumerTask 생성 |
| REQ-02 | Binary Semaphore 생성 및 초기값 설정 |
| REQ-03 | ProducerTask에서 실행 신호 발생 |
| REQ-04 | ConsumerTask에서 신호 수신 후 LED 제어 |
| REQ-05 | Semaphore가 없을 때 Blocking 동작 확인 |
| REQ-06 | Binary Semaphore의 최대 저장 개수 확인 |
| REQ-07 | Timeout에 따른 동작 차이 확인 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU[Cortex-M4 CPU] --> Scheduler[FreeRTOS Scheduler]

    Scheduler --> Producer[ProducerTask]
    Scheduler --> Consumer[ConsumerTask]

    Producer -->|osSemaphoreRelease| Semaphore[Binary Semaphore - Max Count 1]
    Semaphore -->|osSemaphoreAcquire| Consumer

    Producer --> Green[PG13 Green LED]
    Consumer --> Red[PG14 Red LED]
```

ProducerTask는 실행 신호를 발생시키고,
ConsumerTask는 Semaphore를 획득한 이후 LED를 제어한다.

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
| Semaphore Name | ledSemaphore |
| Semaphore Type | Binary |
| Maximum Count | 1 |
| Initial Count | 0 |
| Initial State | Empty |
| Allocation | Dynamic |

### Semaphore Handle

```c
osSemaphoreId_t ledSemaphoreHandle;
```

### Semaphore Attributes

```c
const osSemaphoreAttr_t ledSemaphore_attributes = {
    .name = "ledSemaphore"
};
```

### Semaphore Creation

```c
ledSemaphoreHandle = osSemaphoreNew(
    1,
    0,
    &ledSemaphore_attributes
);
```

초기 Count가 0이므로 ProducerTask가 실행 신호를
발생시키기 전까지 ConsumerTask는 Token을 획득할 수 없다.

## 7. Implementation

### Experiment 01. Task Synchronization

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    for (;;)
    {
        osDelay(1000);

        if (osSemaphoreRelease(
                ledSemaphoreHandle) == osOK)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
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
                ledSemaphoreHandle,
                osWaitForever
            ) == osOK)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);
        }
    }
}
```

ProducerTask는 1000ms마다 실행 신호를 발생시킨다.

ConsumerTask는 별도의 실행 주기를 설정하지 않고
Semaphore를 획득한 이후 LED를 반전시킨다.

```mermaid
sequenceDiagram
    participant P as ProducerTask
    participant S as Binary Semaphore
    participant C as ConsumerTask

    Note over S: Initial Count = 0

    C->>S: Acquire
    Note over C: Blocked State

    P->>P: osDelay(1000)
    P->>S: Release
    S-->>C: Token Available

    Note over C: Ready to Running
    C->>C: Toggle Red LED
    C->>S: Acquire
    Note over C: Blocked State
```

### Experiment 02. Blocking

ProducerTask의 실행 주기를 5000ms로 변경한다.

```c
void StartProducerTask(void *argument)
{
    for (;;)
    {
        osDelay(5000);

        if (osSemaphoreRelease(
                ledSemaphoreHandle) == osOK)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
    }
}
```

ConsumerTask는 Experiment 01과 동일하게 유지한다.

```c
osSemaphoreAcquire(
    ledSemaphoreHandle,
    osWaitForever
);
```

Semaphore에 Token이 없으면 ConsumerTask는
Blocked 상태로 전환된다.

ProducerTask가 Release를 호출하면 ConsumerTask는
실행 가능한 상태로 전환된다.

```mermaid
flowchart TD
    A[ConsumerTask Running] --> B{Token Available?}

    B -->|No| C[Blocked State]
    C -->|Semaphore Release| D[Ready State]
    D -->|Scheduled| A

    B -->|Yes| E[Acquire Token]
    E --> F[Toggle Red LED]
    F --> A
```

Blocked 상태에서는 ConsumerTask가 CPU를 지속적으로
사용하면서 신호를 확인하지 않는다.

### Experiment 03. Semaphore Full

ProducerTask의 신호 발생 속도를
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
            ledSemaphoreHandle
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
            osSemaphoreGetCount(ledSemaphoreHandle);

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
                ledSemaphoreHandle,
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
| Maximum Semaphore Count | 1 |
| Producer Attempt Rate | Approximately 10 times/s |
| Consumer Acquire Rate | Approximately 1 time/s |

Binary Semaphore는 최대 하나의 Token만 저장한다.

이미 Count가 1인 상태에서 추가 Release를 호출하면
osErrorResource가 반환된다.

```mermaid
flowchart TD
    A[ProducerTask] --> B{Semaphore Count}

    B -->|0| C[Release Success]
    C --> D[Count = 1]

    B -->|1| E[osErrorResource]
    E --> F[releaseFail++]

    D --> G[Consumer Acquire]
    G --> H[Count = 0]
```

#### Debug Monitoring

| Variable | Description |
|---|---|
| releaseSuccess | Token 제공 성공 횟수 |
| releaseFail | Token 제공 실패 횟수 |
| acquireSuccess | Token 획득 성공 횟수 |
| semaphoreCount | 현재 획득 가능한 Token 개수 |

### Experiment 04. Semaphore Timeout

ConsumerTask의 Semaphore 대기 시간을
1000 Tick으로 제한한다.

#### Global Variable

```c
volatile uint32_t timeoutCount = 0;
```

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    for (;;)
    {
        osDelay(5000);

        if (osSemaphoreRelease(
                ledSemaphoreHandle) == osOK)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
    }
}
```

#### ConsumerTask

```c
void StartConsumerTask(void *argument)
{
    for (;;)
    {
        osStatus_t status;

        status = osSemaphoreAcquire(
            ledSemaphoreHandle,
            1000
        );

        if (status == osOK)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);
        }
        else if (status == osErrorTimeout)
        {
            timeoutCount++;
        }
    }
}
```

ConsumerTask는 최대 1000 Tick 동안
Semaphore를 기다린다.

지정된 시간 내에 Token을 획득하지 못하면
osErrorTimeout이 반환되며 timeoutCount가 증가한다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Binary Semaphore | 최대 Count가 1인 Semaphore |
| Task Synchronization | Task 간 실행 시점 동기화 |
| Token | Semaphore에서 획득 가능한 실행 신호 |
| Acquire | Token 획득 |
| Release | Token 제공 또는 반환 |
| Blocking | 자원이나 이벤트를 기다리는 상태 |
| Timeout | 최대 대기 시간 |
| Event-driven Execution | 이벤트 발생에 따른 Task 실행 |

### Semaphore API

| API | Description |
|---|---|
| osSemaphoreNew() | Semaphore 생성 |
| osSemaphoreRelease() | Token 제공 |
| osSemaphoreAcquire() | Token 획득 |
| osSemaphoreGetCount() | 현재 Token 개수 확인 |

### Binary Semaphore State

| Count | State | Description |
|---|---|---|
| 0 | Empty | 획득 가능한 Token 없음 |
| 1 | Available | 획득 가능한 Token 존재 |

### Timeout Comparison

| Timeout | Behavior |
|---|---|
| 0 | 대기하지 않고 즉시 반환 |
| 1000 | 최대 1000 Tick 동안 대기 |
| osWaitForever | Token 획득 가능 시까지 대기 |

### Queue vs Binary Semaphore

| Parameter | Queue | Binary Semaphore |
|---|---|---|
| Purpose | Data Transfer | Task Synchronization |
| Stored Item | Message | Token |
| Capacity | Configurable | Maximum 1 |
| Send API | osMessageQueuePut() | osSemaphoreRelease() |
| Receive API | osMessageQueueGet() | osSemaphoreAcquire() |
| Blocking | Supported | Supported |
| Timeout | Supported | Supported |

Queue는 데이터를 전달하는 데 사용하며,
Binary Semaphore는 데이터 없이 이벤트 발생 여부를
전달하는 동기화 수단으로 활용할 수 있다.

## 9. Experimental Comparison

| Experiment | Producer Period | Consumer Delay | Acquire Timeout | Expected Behavior |
|---|---|---|---|---|
| 01 | 1000 ms | None | osWaitForever | Task Synchronization |
| 02 | 5000 ms | None | osWaitForever | Consumer Blocking |
| 03 | 100 ms | 1000 ms | osWaitForever | Semaphore Full |
| 04 | 5000 ms | None | 1000 Ticks | Timeout |

### Expected Debug Results

| Variable | Expected Behavior |
|---|---|
| releaseSuccess | Increment |
| releaseFail | Increment when Semaphore is Full |
| acquireSuccess | Approximately 1 increment/s in Experiment 03 |
| semaphoreCount | 0 or 1 |
| timeoutCount | Increment on Acquire Timeout |

Binary Semaphore는 최대 하나의 미처리 Token만 저장하므로
ProducerTask의 이벤트 발생 속도가 ConsumerTask의
처리 속도보다 빠르면 이벤트 전달이 실패할 수 있다.

## 10. Experimental Evidence

### Experiment 01. Task Synchronization
https://github.com/user-attachments/assets/55951630-764d-444f-8dfd-c137c8034a7d

1. Producer가 1초마다 Semaphore를 전달한다.
2. Green LED가 반전된다.
3. Consumer가 Semaphore를 획득한다.
4. Red LED가 반전된다.
Consumer가 Producer의 신호에 맞춰 동작하는 Task Synchronization(동기화) 실험.


### Experiment 02. Blocking

https://github.com/user-attachments/assets/ece4a814-3d54-4302-b510-4ba0a4bdbae5

두 LED가 거의 동시에 5초마다 반전되는 것이 정상.
EXP01에서 Producer의 대기 시간을 변경.
osDelay(5000);


Consumer는 다음 코드에서 기다리고 있음.
osSemaphoreAcquire(semHandle, osWaitForever);




### Experiment 03. Semaphore Full

https://github.com/user-attachments/assets/2b002dd7-2f0a-4be6-8879-f937c4684079


초록색과 빨간색 LED가 대부분 약 1초 간격으로 반전되며, releaseFail이 계속 증가하면 정상.
Task	동작 속도
Producer	100ms마다 Semaphore 전달 시도
Consumer	약 1000ms마다 Semaphore 획득


### Experiment 04. Semaphore Timeout


https://github.com/user-attachments/assets/7d9b4347-a0ec-4a0a-977d-2a42b83e5288



두 LED는 약 5초마다 반전되고, 기다리는 동안 timeoutCount가 증가하면 정상.





## 11. Key Takeaways

- Binary Semaphore
- Task Synchronization
- Event-driven Execution
- Acquire and Release
- Blocking and Timeout
- Semaphore Capacity
- Semaphore Full Handling
- Runtime Debug Monitoring

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LAB08 Technical Blog](https://gyleemk1126.tistory.com/106)

