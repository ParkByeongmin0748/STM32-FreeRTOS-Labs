# LAB12. Event Group & Task Notification

## 1. Objective

Event Group과 Task Notification을 활용하여 이벤트 기반 Task 실행 구조를 구현한다.

여러 이벤트를 조합한 실행 조건을 구성하고, 별도의 동기화 객체를 사용하는 방식과 특정 Task에 직접 신호를 전달하는 방식의 차이를 이해한다.

### Key Concepts

- Event Group
- Event Flags
- Bit Masking
- Wait All / Wait Any
- Direct-to-Task Notification
- Event-driven Architecture
- Task Synchronization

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
| REQ-01 | Event Group 생성 |
| REQ-02 | 서로 다른 Task에서 Event Flag 설정 |
| REQ-03 | 모든 이벤트 발생 시 Task 실행 |
| REQ-04 | 하나 이상의 이벤트 발생 시 Task 실행 |
| REQ-05 | Task Notification을 활용한 직접 신호 전달 |
| REQ-06 | Semaphore, Event Group, Task Notification 비교 |

## 4. System Architecture

### Event Group Architecture

```mermaid
flowchart TD
    A[SensorTask] -->|SENSOR_READY| C[Event Group]
    B[CommTask] -->|COMM_READY| C
    C -->|Wait All / Wait Any| D[ControlTask]
    A --> E[Green LED]
    D --> F[Red LED]
```

| Component | Description |
|---|---|
| SensorTask | 센서 측정 완료 이벤트 발생 |
| CommTask | 통신 완료 이벤트 발생 |
| ControlTask | 이벤트 조건 충족 시 실행 |
| Event Group | 여러 이벤트 상태 관리 |
| Green LED | 센서 이벤트 발생 표시 |
| Red LED | ControlTask 실행 표시 |

실제 센서 및 통신 기능 대신 osDelay()를 사용하여 이벤트 발생을 모의한다.

### Task Notification Architecture

```mermaid
flowchart TD
    A[SensorTask] -->|Direct Notification| C[ControlTask]
    B[CommTask] -->|Direct Notification| C
    A --> D[Green LED]
    C --> E[Red LED]
```

Task Notification은 별도의 Event Group 객체를 사용하지 않고 특정 Task에 직접 이벤트를 전달한다.

## 5. Task Configuration

| Parameter | SensorTask | CommTask | ControlTask |
|---|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal | osPriorityHigh |
| Stack Size | 128 Words | 128 Words | 128 Words |
| Allocation | Dynamic | Dynamic | Dynamic |
| Entry Function | StartSensorTask | StartCommTask | StartControlTask |

ControlTask는 이벤트 발생 시 빠르게 처리할 수 있도록 높은 우선순위로 설정한다.

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Function |
|---|---|
| PG13 | Green LED |
| PG14 | Red LED |

### Event Group Configuration

| Parameter | Value |
|---|---|
| Event Group Name | systemEvent |
| Allocation | Dynamic |
| Initial Flags | 0 |

### Event Group Initialization

```c
osEventFlagsId_t systemEventHandle;

const osEventFlagsAttr_t systemEvent_attributes = {
    .name = "systemEvent"
};

systemEventHandle = osEventFlagsNew(
    &systemEvent_attributes
);
```

### Event Bit Configuration

```c
#define SENSOR_READY  (1U << 0)
#define COMM_READY    (1U << 1)
```

| Event | Binary | Hexadecimal | Decimal |
|---|---|---|---:|
| No Event | 0000 | 0x00 | 0 |
| SENSOR_READY | 0001 | 0x01 | 1 |
| COMM_READY | 0010 | 0x02 | 2 |
| Both Events | 0011 | 0x03 | 3 |

Bitwise OR 연산을 이용하여 여러 이벤트를 하나의 Bit Mask로 표현할 수 있다.

```c
SENSOR_READY | COMM_READY
```

## 7. Implementation

### Global Variables

```c
volatile uint32_t sensorCount = 0;
volatile uint32_t commCount = 0;
volatile uint32_t controlCount = 0;

volatile uint32_t receivedFlags = 0;
```

| Variable | Description |
|---|---|
| sensorCount | SensorTask 이벤트 발생 횟수 |
| commCount | CommTask 이벤트 발생 횟수 |
| controlCount | ControlTask 실행 횟수 |
| receivedFlags | 마지막으로 수신한 이벤트 비트 |

### Experiment 01. Event Group - Wait All

SensorTask와 CommTask의 이벤트가 모두 발생했을 때만 ControlTask를 실행한다.

#### SensorTask

```c
void StartSensorTask(void *argument)
{
    for (;;)
    {
        osDelay(1000);

        sensorCount++;

        HAL_GPIO_TogglePin(
            GPIOG, GPIO_PIN_13);

        osEventFlagsSet(
            systemEventHandle,
            SENSOR_READY
        );
    }
}
```

#### CommTask

```c
void StartCommTask(void *argument)
{
    for (;;)
    {
        osDelay(2000);

        commCount++;

        osEventFlagsSet(
            systemEventHandle,
            COMM_READY
        );
    }
}
```

#### ControlTask

```c
void StartControlTask(void *argument)
{
    for (;;)
    {
        uint32_t flags = osEventFlagsWait(
            systemEventHandle,
            SENSOR_READY | COMM_READY,
            osFlagsWaitAll,
            osWaitForever
        );

        if ((flags & osFlagsError) == 0U)
        {
            receivedFlags = flags;

            controlCount++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_14);
        }
    }
}
```

#### Execution Sequence

```mermaid
sequenceDiagram
    participant S as SensorTask
    participant E as Event Group
    participant C as CommTask
    participant T as ControlTask

    Note over T: Blocked - Wait All

    S->>E: SENSOR_READY
    Note over E: Flags = 0x01
    Note over T: Continue Waiting

    C->>E: COMM_READY
    Note over E: Flags = 0x03

    E-->>T: Wake Up
    Note over E: Auto Clear
    T->>T: Process Events
    Note over T: Wait Again
```

| Parameter | Value |
|---|---|
| Sensor Event Period | 1000 ms (Nominal) |
| Communication Event Period | 2000 ms (Nominal) |
| Execution Condition | All Events |
| Expected Control Period | Approximately 2000 ms |

ControlTask는 독립적인 실행 주기를 사용하지 않고 이벤트 조건에 의해 실행된다.

### Experiment 02. Event Group - Wait Any

이번에는 하나 이상의 이벤트가 발생하면 ControlTask가 실행되도록 설정한다.

#### ControlTask

```c
void StartControlTask(void *argument)
{
    for (;;)
    {
        uint32_t flags = osEventFlagsWait(
            systemEventHandle,
            SENSOR_READY | COMM_READY,
            osFlagsWaitAny,
            osWaitForever
        );

        if ((flags & osFlagsError) == 0U)
        {
            receivedFlags = flags;

            controlCount++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_14);
        }
    }
}
```

Experiment 01과 동일한 Task 구성을 유지하고 이벤트 대기 조건만 변경한다.

```c
// Experiment 01
osFlagsWaitAll

// Experiment 02
osFlagsWaitAny
```

#### Wait All vs Wait Any

| Sensor Flag | Comm Flag | Wait All | Wait Any |
|---:|---:|---|---|
| 0 | 0 | Blocked | Blocked |
| 1 | 0 | Blocked | Execute |
| 0 | 1 | Blocked | Execute |
| 1 | 1 | Execute | Execute |

Wait Any에서는 두 이벤트 중 하나만 발생해도 ControlTask가 실행 가능 상태로 전환된다.

따라서 일반적으로 Wait All보다 ControlTask의 실행 횟수가 증가한다.

### Experiment 03. Event Identification using Bit Masking

수신한 Event Flag를 Bitwise AND 연산으로 검사하여 발생한 이벤트 종류를 구분한다.

#### Global Variables

```c
volatile uint32_t sensorEventCount = 0;
volatile uint32_t commEventCount = 0;
```

#### ControlTask

```c
void StartControlTask(void *argument)
{
    for (;;)
    {
        uint32_t flags = osEventFlagsWait(
            systemEventHandle,
            SENSOR_READY | COMM_READY,
            osFlagsWaitAny,
            osWaitForever
        );

        if ((flags & osFlagsError) != 0U)
        {
            continue;
        }

        receivedFlags = flags;

        if ((flags & SENSOR_READY) != 0U)
        {
            sensorEventCount++;
        }

        if ((flags & COMM_READY) != 0U)
        {
            commEventCount++;
        }

        controlCount++;

        HAL_GPIO_TogglePin(
            GPIOG, GPIO_PIN_14);
    }
}
```

#### Bit Masking

```c
if ((flags & SENSOR_READY) != 0U)
{
    // Process Sensor Event
}
```

```c
if ((flags & COMM_READY) != 0U)
{
    // Process Communication Event
}
```

| Received Flags | Sensor Event | Comm Event |
|---|---|---|
| 0x01 | Process | - |
| 0x02 | - | Process |
| 0x03 | Process | Process |

하나의 Event Group을 이용하여 서로 다른 이벤트를 구분하고 각 이벤트에 대응하는 처리 로직을 실행할 수 있다.

### Experiment 04. Direct-to-Task Notification

CMSIS-RTOS V2의 Thread Flags API를 활용하여 특정 Task에 직접 이벤트를 전달한다.

CMSIS-FreeRTOS에서 Thread Flags는 FreeRTOS의 Task Notification 기능을 이용하여 구현된다.

별도의 Event Group 객체 대신 기존 controlTaskHandle을 사용한다.

#### SensorTask

```c
void StartSensorTask(void *argument)
{
    for (;;)
    {
        osDelay(1000);

        sensorCount++;

        HAL_GPIO_TogglePin(
            GPIOG, GPIO_PIN_13);

        osThreadFlagsSet(
            controlTaskHandle,
            SENSOR_READY
        );
    }
}
```

#### CommTask

```c
void StartCommTask(void *argument)
{
    for (;;)
    {
        osDelay(2000);

        commCount++;

        osThreadFlagsSet(
            controlTaskHandle,
            COMM_READY
        );
    }
}
```

#### ControlTask

```c
void StartControlTask(void *argument)
{
    for (;;)
    {
        uint32_t flags = osThreadFlagsWait(
            SENSOR_READY | COMM_READY,
            osFlagsWaitAll,
            osWaitForever
        );

        if ((flags & osFlagsError) == 0U)
        {
            receivedFlags = flags;

            controlCount++;

            HAL_GPIO_TogglePin(
                GPIOG, GPIO_PIN_14);
        }
    }
}
```

#### Execution Sequence

```mermaid
sequenceDiagram
    participant S as SensorTask
    participant C as CommTask
    participant T as ControlTask

    Note over T: Blocked - Wait All

    S->>T: SENSOR_READY
    Note over T: Continue Waiting

    C->>T: COMM_READY
    Note over T: All Flags Received

    T->>T: Process Events
    Note over T: Clear Flags and Wait Again
```

Experiment 01과 동일한 이벤트 실행 조건을 구현하지만 별도의 동기화 객체를 사용하지 않는다는 차이가 있다.

## 8. Core RTOS Concepts

### Event Group API

| API | Description |
|---|---|
| osEventFlagsNew() | Event Flags 객체 생성 |
| osEventFlagsSet() | 이벤트 비트 설정 |
| osEventFlagsWait() | 이벤트 발생 대기 |
| osEventFlagsClear() | 지정된 이벤트 비트 제거 |
| osEventFlagsGet() | 현재 이벤트 상태 확인 |
| osEventFlagsDelete() | Event Flags 객체 삭제 |

### Event Wait Options

| Option | Description |
|---|---|
| osFlagsWaitAll | 지정한 모든 이벤트가 발생할 때까지 대기 |
| osFlagsWaitAny | 하나 이상의 이벤트가 발생할 때까지 대기 |
| osFlagsNoClear | 대기 성공 이후에도 이벤트 비트 유지 |
| osWaitForever | 조건을 충족할 때까지 무한 대기 |

기본적으로 대기 조건이 충족되면 대기 대상 Flag는 자동으로 Clear된다.

osFlagsNoClear 옵션을 사용하면 자동 초기화를 방지할 수 있다.

### Event Flags and Event Counting

Event Group은 이벤트의 발생 상태를 비트 단위로 관리한다.

이미 설정된 이벤트 비트를 반복적으로 설정해도 이벤트 발생 횟수가 누적되지는 않는다.

따라서 모든 이벤트의 횟수를 보존해야 하는 시스템에서는 Counting Semaphore나 Queue 등의 사용을 고려해야 한다.

### Thread Flags API

| API | Description |
|---|---|
| osThreadFlagsSet() | 특정 Task에 직접 이벤트 전달 |
| osThreadFlagsWait() | 현재 Task에 전달된 이벤트 대기 |
| osThreadFlagsClear() | 현재 Task의 이벤트 비트 제거 |
| osThreadFlagsGet() | 현재 Task의 이벤트 비트 확인 |

### CMSIS-RTOS V2 vs FreeRTOS Native API

| Function | CMSIS-RTOS V2 | FreeRTOS Native |
|---|---|---|
| Event Group Creation | osEventFlagsNew() | xEventGroupCreate() |
| Event Set | osEventFlagsSet() | xEventGroupSetBits() |
| Event Wait | osEventFlagsWait() | xEventGroupWaitBits() |
| Event Clear | osEventFlagsClear() | xEventGroupClearBits() |
| Task Notification | osThreadFlagsSet() | xTaskNotify() |
| Notification Wait | osThreadFlagsWait() | xTaskNotifyWait() |

위 API들은 기능상 대응 관계를 나타낸다.

FreeRTOS Native xTaskNotifyWait()는 CMSIS의 osFlagsWaitAll과 같은 조건을 직접 제공하지 않으므로 세부 동작까지 동일하지는 않다.

## 9. Experimental Comparison

### Experimental Results

| Experiment | Method | Expected Behavior |
|---|---|---|
| 01 | Event Group - Wait All | 두 이벤트 모두 발생 시 실행 |
| 02 | Event Group - Wait Any | 하나 이상의 이벤트 발생 시 실행 |
| 03 | Bit Masking | 이벤트 종류별 처리 |
| 04 | Task Notification | 특정 Task에 직접 이벤트 전달 |

### Event Group vs Task Notification

| Feature | Event Group | Task Notification |
|---|---|---|
| Separate Object Required | Yes | No |
| Event Bit Masking | Yes | Yes |
| Blocking | Yes | Yes |
| Timeout | Yes | Yes |
| Multiple Receiving Tasks | Supported | One Target per Notification |
| Event Counting | No | Native Counting Mode Available |
| Additional Object Memory | Required | Not Required |
| Main Use Case | Multiple Event Conditions | Direct Event Notification |

Task Notification은 별도의 동기화 객체를 생성할 필요가 없어 특정 Task에 신호를 전달하는 구조에서 효율적으로 활용할 수 있다.

### RTOS Synchronization Overview

| Mechanism | Main Purpose | Managed Data |
|---|---|---|
| Queue | 데이터 전달 | Message |
| Binary Semaphore | 실행 신호 전달 | Token 0~1 |
| Counting Semaphore | 이벤트 및 자원 개수 관리 | Token 0~N |
| Mutex | 공유 자원 보호 | Ownership |
| Event Group | 복합 이벤트 조건 관리 | Event Bits |
| Task Notification | 특정 Task 직접 알림 | Notification State & Value |

### Synchronization Feature Comparison

| Feature | Queue | Semaphore | Mutex | Event Group | Task Notification |
|---|---|---|---|---|---|
| Blocking | O | O | O | O | O |
| Timeout | O | O | O | O | O |
| Ownership | X | X | O | X | X |
| Priority Inheritance | X | X | O | X | X |
| Event Bit Masking | X | X | X | O | O |
| Separate Object | O | O | O | O | X |

## 10. Experimental Evidence

### Debugging Variables

| Variable | Description |
|---|---|
| sensorCount | 센서 이벤트 발생 횟수 |
| commCount | 통신 이벤트 발생 횟수 |
| controlCount | ControlTask 실행 횟수 |
| receivedFlags | 마지막으로 수신한 Event Flag |
| sensorEventCount | 센서 이벤트 처리 횟수 |
| commEventCount | 통신 이벤트 처리 횟수 |

### Experiment 01. Wait All

두 이벤트가 모두 발생할 때 ControlTask가 실행되는지 확인한다.

<img width="491" height="466" alt="01  Debug(Ex1)" src="https://github.com/user-attachments/assets/e72fcfeb-73a6-441e-83ea-57f84a1689f7" />

ControlTask는 osFlagWaitAll 조건을 사용하므로 Sensor와 Comm 이벤트가 모두 발생해야 실행.
60초 동안 Sensor 이벤트는 60회 Comm 이벤트는 30회
-> ControlTask는 30회 실행
receivedFlags가 3이라는 것은 Bit 0 과 Bit 1이 모두 설정된 이벤트를 수신했음을 의미

### Experiment 02. Wait Any

하나 이상의 이벤트가 발생하면 ControlTask가 실행되는지 확인한다.

<img width="496" height="462" alt="02  Debug(Ex2)" src="https://github.com/user-attachments/assets/4356f4f7-58aa-490d-aaf1-36de92ef1d92" />

둘 중 하나 이벤트만 발생해도 실행
ControlTask 실행 횟수가 60+30 = 90회가 되었다.


### Experiment 03. Bit Masking

수신한 Event Flag에 따라 이벤트 종류별로 처리 횟수가 증가하는지 확인한다.

<img width="480" height="461" alt="03  Debug(Ex3)" src="https://github.com/user-attachments/assets/1ed9b3c2-c411-4864-8984-d89da2895704" />


센서이벤트 60회와 통신 이벤트 30회가 각각 처리되었으며, 발생 횟수와 처리횟수가 일치.

### Experiment 04. Task Notification

<img width="562" height="462" alt="image" src="https://github.com/user-attachments/assets/e53aabc8-9e13-4a8d-bbd4-46cf733f24ba" />


위 EXP01과 동일하게 잘 나옴.

별도의 Event Group 없이 ControlTask에 직접 이벤트가 전달되는지 확인한다.



## 11. Key Takeaways

- Event Group은 여러 이벤트의 상태를 비트 단위로 관리할 수 있다.
- Wait All과 Wait Any를 활용하여 복합적인 Task 실행 조건을 구성할 수 있다.
- Bitwise AND 연산을 통해 발생한 이벤트의 종류를 구분할 수 있다.
- Event Group의 비트는 이벤트 발생 횟수를 누적하지 않는다.
- Task Notification은 별도의 동기화 객체 없이 특정 Task에 직접 이벤트를 전달할 수 있다.
- 이벤트 기반 Task는 조건이 충족되기 전까지 Blocked 상태에서 대기할 수 있다.
- 시스템 요구사항에 따라 Queue, Semaphore, Mutex, Event Group, Task Notification을 적절히 선택해야 한다.

본 LAB을 통해 FreeRTOS의 기본 Task Scheduling, IPC 및 Synchronization 실습을 마무리하였다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32CubeIDE
- STM32F429I-DISC1
- [Technical Blog - LAB12](https://gyleemk1126.tistory.com/110)
