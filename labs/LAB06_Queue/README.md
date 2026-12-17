
# LAB 06. Queue & Inter-Task Communication

## 1. Objective

FreeRTOS의 Message Queue를 활용하여 Task 간 데이터 전달 및
동기화 방식을 이해한다.

Producer-Consumer 구조를 구현하고 Queue의 FIFO 데이터 처리,
Blocking 및 Queue Full 상태에서의 동작을 확인한다.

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
| REQ-02 | Queue를 활용한 Task 간 데이터 전달 |
| REQ-03 | 수신한 명령에 따른 LED 제어 |
| REQ-04 | FIFO 기반 데이터 처리 |
| REQ-05 | Queue Empty 상태에서 Blocking 동작 확인 |
| REQ-06 | Queue Full 상태에서 데이터 전송 실패 확인 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU[Cortex-M4 CPU] --> Scheduler[FreeRTOS Scheduler]
    Scheduler --> Producer[ProducerTask]
    Scheduler --> Consumer[ConsumerTask]

    Producer -->|osMessageQueuePut| Queue[Message Queue - 5 Elements]
    Queue -->|osMessageQueueGet| Consumer

    Consumer -->|Command 1| Green[PG13 Green LED]
    Consumer -->|Command 2| Red[PG14 Red LED]
```

ProducerTask는 LED 제어 명령을 생성하고,
ConsumerTask는 Queue를 통해 명령을 수신하여 LED를 제어한다.

Queue를 활용하여 데이터 생성과 처리 역할을 분리한다.

## 5. Task Configuration

| Parameter | ProducerTask | ConsumerTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| Entry Function | StartProducerTask | StartConsumerTask |
| Role | Command Generation | Command Processing |

## 6. Queue Configuration

| Parameter | Value |
|---|---|
| Queue Name | ledQueue |
| Queue Length | 5 |
| Item Type | uint32_t |
| Item Size | 4 Bytes |
| Message Storage | 20 Bytes |
| Allocation | Dynamic |
| Message Priority | 0 |

Queue 관리에 필요한 별도의 메모리가 추가로 할당된다.

### Queue Handle

```c
osMessageQueueId_t ledQueueHandle;
```

### Queue Attributes

```c
const osMessageQueueAttr_t ledQueue_attributes = {
    .name = "ledQueue"
};
```

### Queue Creation

```c
ledQueueHandle = osMessageQueueNew(
    5,
    sizeof(uint32_t),
    &ledQueue_attributes
);
```

### Command Definition

| Command | Green LED (PG13) | Red LED (PG14) |
|---|---|---|
| 1 | ON | OFF |
| 2 | OFF | ON |

## 7. Implementation

### Experiment 01. Inter-Task Communication

ProducerTask에서 1과 2를 번갈아 생성하여
1000ms마다 Queue에 전달한다.

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    uint32_t command = 1;

    for (;;)
    {
        osMessageQueuePut(
            ledQueueHandle,
            &command,
            0,
            osWaitForever
        );

        if (command == 1)
        {
            command = 2;
        }
        else
        {
            command = 1;
        }

        osDelay(1000);
    }
}
```

#### ConsumerTask

```c
void StartConsumerTask(void *argument)
{
    uint32_t receivedCommand;

    for (;;)
    {
        if (osMessageQueueGet(
                ledQueueHandle,
                &receivedCommand,
                NULL,
                osWaitForever
            ) == osOK)
        {
            if (receivedCommand == 1)
            {
                HAL_GPIO_WritePin(
                    GPIOG, GPIO_PIN_13, GPIO_PIN_SET);

                HAL_GPIO_WritePin(
                    GPIOG, GPIO_PIN_14, GPIO_PIN_RESET);
            }
            else if (receivedCommand == 2)
            {
                HAL_GPIO_WritePin(
                    GPIOG, GPIO_PIN_13, GPIO_PIN_RESET);

                HAL_GPIO_WritePin(
                    GPIOG, GPIO_PIN_14, GPIO_PIN_SET);
            }
        }
    }
}
```

ProducerTask는 명령을 생성하고,
ConsumerTask는 수신한 명령에 따라 LED를 제어한다.

두 Task는 Queue를 통해 데이터를 전달하며,
초록색과 빨간색 LED가 교대로 점등된다.

### Experiment 02. Queue Empty & Blocking

ProducerTask의 전송 주기를 5000ms로 변경한다.

```c
osDelay(5000);
```

ConsumerTask의 코드는 Experiment 01과 동일하게 유지한다.

```c
osMessageQueueGet(
    ledQueueHandle,
    &receivedCommand,
    NULL,
    osWaitForever
);
```

Queue가 비어 있으면 ConsumerTask는 Blocked 상태로 전환된다.

ProducerTask가 새로운 데이터를 전송하면
ConsumerTask는 다시 Ready 상태로 전환되어
스케줄러에 의해 실행될 수 있다.

```mermaid
flowchart TD
    A[ConsumerTask Running] --> B{Queue Empty?}
    B -->|Yes| C[Blocked State]
    C -->|Message Arrival| D[Ready State]
    D -->|Scheduled| A
    B -->|No| E[Process Message]
    E --> A
```

ConsumerTask에 별도의 osDelay()가 없어도
Queue 수신 함수에서 메시지를 기다릴 수 있다.

### Experiment 03. Queue Full

ProducerTask의 데이터 생성 속도를
ConsumerTask의 처리 속도보다 빠르게 설정한다.

#### Global Variables

```c
volatile uint32_t sendSuccess = 0;
volatile uint32_t sendFail = 0;
```

#### ProducerTask

```c
void StartProducerTask(void *argument)
{
    uint32_t command = 1;

    for (;;)
    {
        osStatus_t status;

        status = osMessageQueuePut(
            ledQueueHandle,
            &command,
            0,
            0
        );

        if (status == osOK)
        {
            sendSuccess++;

            command = (command == 1) ? 2 : 1;
        }
        else
        {
            sendFail++;
        }

        osDelay(100);
    }
}
```

#### ConsumerTask

기존 LED 제어 코드를 유지하고
반복문의 마지막에 다음 코드를 추가한다.

```c
osDelay(1000);
```

| Parameter | Value |
|---|---|
| Producer Period | 100 ms |
| Consumer Processing Delay | 1000 ms |
| Producer Attempt Rate | Approximately 10 msg/s |
| Consumer Processing Rate | Approximately 1 msg/s |
| Queue Capacity | 5 |

ProducerTask의 전송 시도가 ConsumerTask의 처리 속도보다 빠르므로
Queue가 가득 차는 상황이 발생한다.

Queue가 가득 찬 상태에서 timeout이 0이면
osMessageQueuePut()은 대기하지 않고
osErrorResource를 반환한다.

sendFail 변수를 통해 메시지 전송 실패 횟수를 확인할 수 있다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Message Queue | Task 간 데이터 전달을 위한 저장 공간 |
| IPC | 실행 단위 간 데이터 전달 |
| Producer-Consumer | 데이터 생성과 처리 역할 분리 |
| FIFO | 동일 우선순위 메시지의 선입선출 처리 |
| Message Passing | 메시지를 통한 데이터 전달 |
| Blocking | 메시지 또는 자원을 기다리는 상태 |
| Timeout | 최대 대기 시간 |
| Queue Empty | 메시지가 존재하지 않는 상태 |
| Queue Full | Queue 저장 공간이 가득 찬 상태 |

### Message Queue API

| API | Description |
|---|---|
| osMessageQueueNew() | Queue 생성 |
| osMessageQueuePut() | Queue에 데이터 전송 |
| osMessageQueueGet() | Queue에서 데이터 수신 |
| osMessageQueueGetCount() | 저장된 메시지 개수 확인 |
| osMessageQueueGetSpace() | 남은 저장 공간 확인 |
| osMessageQueueGetCapacity() | 최대 메시지 저장 개수 확인 |
| osMessageQueueReset() | Queue 내부 메시지 초기화 |

### Timeout Comparison

| Timeout | Queue Full (Put) | Queue Empty (Get) |
|---|---|---|
| 0 | Immediate Failure | Immediate Failure |
| 100 | Wait up to 100 Ticks | Wait up to 100 Ticks |
| osWaitForever | Wait for Available Space | Wait for Message |

Queue는 데이터의 주소 자체가 아니라
지정된 주소에 위치한 데이터 값을 복사하여 저장한다.

## 9. Experimental Comparison

| Experiment | Producer Period | Consumer Delay | Expected Behavior |
|---|---|---|---|
| 01 | 1000 ms | None | Alternating LED Control |
| 02 | 5000 ms | None | ConsumerTask Blocking |
| 03 | 100 ms | 1000 ms | Queue Full and Send Failure |

### Debug Monitoring

| Variable | Description |
|---|---|
| sendSuccess | 메시지 전송 성공 횟수 |
| sendFail | 메시지 전송 실패 횟수 |

Experiment 03에서는 STM32CubeIDE의
Expressions 기능을 활용하여 전송 성공 및 실패 횟수를 확인한다.

## 10. Experimental Evidence

### Experiment 01. Inter-Task Communication




https://github.com/user-attachments/assets/23602856-a6c1-4f54-9ff1-b318cc0fd5f0


### Experiment 02. Queue Empty & Blocking





https://github.com/user-attachments/assets/1e06b3f5-e022-4ee4-a027-d71e5dc1c6f9



### Experiment 03. Queue Full




https://github.com/user-attachments/assets/c8392c3e-ed76-44e8-ad13-721a3274fd0d



## 11. Key Takeaways

- Inter-Task Communication
- Message Queue Management
- Producer-Consumer Architecture
- FIFO Message Processing
- Blocking and Timeout
- Queue Full Handling
- Message Passing
- Runtime Debug Monitoring

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LAB06 Technical Blog](https://gyleemk1126.tistory.com/104)
