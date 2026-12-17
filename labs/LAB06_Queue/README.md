
# LAB 06. Queue & Inter-Task Communication

## 1. Objective

FreeRTOS의 Message Queue를 활용하여 Task 간
데이터 전달 및 동기화 방식을 이해한다.

Producer-Consumer 구조를 구현하고,
Queue Full 상태에서 발생하는 메시지 전송 실패와
Queue 사용량을 분석한다.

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
| REQ-01 | ProducerTask 및 ConsumerTask 생성 |
| REQ-02 | Message Queue를 활용한 데이터 전달 |
| REQ-03 | 명령 데이터에 따른 LED 제어 |
| REQ-04 | Queue Empty 상태에서 ConsumerTask Blocking |
| REQ-05 | Queue Full 상태에서 메시지 전송 실패 확인 |
| REQ-06 | Queue 사용량 및 전송 결과 모니터링 |

## 4. System Architecture

```mermaid
flowchart TD
    Scheduler[FreeRTOS Scheduler]
    Scheduler --> Producer[ProducerTask]
    Scheduler --> Consumer[ConsumerTask]
    Producer -->|osMessageQueuePut| Queue[Message Queue - 5 Elements]
    Queue -->|osMessageQueueGet| Consumer
    Consumer -->|Command 1| Green[PG13 Green LED]
    Consumer -->|Command 2| Red[PG14 Red LED]
    Producer --> Monitor[Queue Status Monitoring]
```

## 5. Task Configuration

| Parameter | ProducerTask | ConsumerTask |
|---|---|---|
| Priority | osPriorityLow | osPriorityLow |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| Role | Command Generation | Command Processing |
| API | osMessageQueuePut() | osMessageQueueGet() |

## 6. Queue Configuration

| Parameter | Value |
|---|---|
| Queue Name | ledQueue |
| Queue Length | 5 |
| Item Type | uint32_t |
| Item Size | 4 Bytes |
| Allocation | Dynamic |
| Message Priority | 0 |

```c
ledQueueHandle = osMessageQueueNew(
    5,
    sizeof(uint32_t),
    &ledQueue_attributes
);
```

### Command Definition

| Command | Green LED | Red LED |
|---|---|---|
| 1 | ON | OFF |
| 2 | OFF | ON |

## 7. Implementation

### Experiment 01. Basic Queue Communication

ProducerTask에서 1과 2를 번갈아 생성하여
Message Queue에 전달한다.

```c
void StartProducerTask(void *argument)
{
    uint32_t command = 1;

    for (;;)
    {
        if (osMessageQueuePut(
            ledQueueHandle,
            &command,
            0,
            osWaitForever) == osOK)
        {
            command = (command == 1) ? 2 : 1;
        }

        osDelay(1000);
    }
}
```

### ConsumerTask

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
            osWaitForever) == osOK)
        {
            if (receivedCommand == 1)
            {
                HAL_GPIO_WritePin(GPIOG, GPIO_PIN_13,
                                  GPIO_PIN_SET);

                HAL_GPIO_WritePin(GPIOG, GPIO_PIN_14,
                                  GPIO_PIN_RESET);
            }
            else if (receivedCommand == 2)
            {
                HAL_GPIO_WritePin(GPIOG, GPIO_PIN_14,
                                  GPIO_PIN_SET);

                HAL_GPIO_WritePin(GPIOG, GPIO_PIN_13,
                                  GPIO_PIN_RESET);
            }
        }
    }
}
```

Queue가 비어 있으면 ConsumerTask는
Blocked 상태에서 새로운 메시지를 기다린다.

### Experiment 02. Queue Full and Overflow Handling

#### Global Variables

```c
volatile uint32_t sendSuccess = 0;
volatile uint32_t sendFail = 0;
volatile uint32_t queueCount = 0;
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

        queueCount =
            osMessageQueueGetCount(ledQueueHandle);

        osDelay(100);
    }
}
```

ConsumerTask의 메시지 처리 이후
다음 Delay를 추가한다.

```c
osDelay(1000);
```

ProducerTask의 메시지 생성 속도가
ConsumerTask의 처리 속도보다 빠르므로
Queue가 가득 차는 상황을 재현할 수 있다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Message Queue | Task 간 메시지 전달 공간 |
| IPC | 실행 단위 간 데이터 전달 |
| Producer | 데이터를 생성하는 Task |
| Consumer | 데이터를 처리하는 Task |
| FIFO | 동일 메시지 우선순위에서 선입선출 |
| Blocking | 메시지 또는 자원을 기다리는 상태 |
| Queue Full | Queue의 저장 공간이 가득 찬 상태 |
| Queue Empty | Queue에 메시지가 없는 상태 |

### Core API

| API | Description |
|---|---|
| osMessageQueueNew() | Queue 생성 |
| osMessageQueuePut() | 메시지 전송 |
| osMessageQueueGet() | 메시지 수신 |
| osMessageQueueGetCount() | 현재 저장된 메시지 개수 |

### Blocking vs Non-blocking

| Timeout | Behavior |
|---|---|
| 0 | 즉시 반환 |
| Positive Value | 지정된 Tick 동안 대기 |
| osWaitForever | 작업이 가능할 때까지 대기 |

## 9. Experimental Comparison

| Parameter | Experiment 01 | Experiment 02 |
|---|---|---|
| Producer Period | 1000 ms | 100 ms |
| Consumer Processing Delay | None | 1000 ms |
| Queue Full | Unlikely | Expected |
| Send Failure | Unlikely | Expected |
| Send Timeout | osWaitForever | 0 |

### Debug Monitoring

| Variable | Description |
|---|---|
| sendSuccess | 메시지 전송 성공 횟수 |
| sendFail | 메시지 전송 실패 횟수 |
| queueCount | Queue 내부 메시지 개수 |

Producer와 Consumer의 처리 속도 차이에 의해
Queue Full 및 메시지 전송 실패가 발생할 수 있다.

## 10. Experimental Evidence

### Experiment 01. Basic Queue Communication




https://github.com/user-attachments/assets/77589c29-c606-4c4b-a5c2-fc443318aec8


### Experiment 02. Queue Full and Monitoring




https://github.com/user-attachments/assets/8adda600-ea10-4eaf-bc0e-4a717da40af7





https://github.com/user-attachments/assets/664c19a2-48b8-4681-8866-5e28ffab019f



## 11. Key Takeaways

- Inter-Task Communication
- Producer-Consumer Architecture
- Message Passing
- FIFO Queue Management
- Blocking and Non-blocking Operation
- Queue Full Handling
- Runtime Monitoring

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LAB06 Technical Blog](https://gyleemk1126.tistory.com/104)
