# LAB16. Software Timer & Callback

## 1. Objective

FreeRTOS의 Software Timer를 활용하여 별도의 Hardware Timer 설정 없이 시간 기반 이벤트를 구현한다.

Periodic Timer와 One-shot Timer의 동작 차이를 확인하고, Timer Service Task의 Callback 실행 및 Timer 제어 방식을 이해한다.

### Key Concepts

- Software Timer
- Periodic Timer
- One-shot Timer
- Timer Service Task
- Timer Command Queue
- Timer Callback
- Timer Lifecycle Management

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
| REQ-01 | Software Timer 2개 생성 |
| REQ-02 | Periodic Timer를 활용하여 500ms마다 Green LED 반전 |
| REQ-03 | One-shot Timer를 활용하여 3000ms 후 Red LED 점등 |
| REQ-04 | Timer 시작 및 정지 기능 구현 |
| REQ-05 | Periodic Timer와 One-shot Timer 실행 횟수 비교 |
| REQ-06 | Hardware Timer와 Software Timer의 차이 분석 |

## 4. System Architecture

```mermaid
flowchart TD
    A[GreenTask - Timer Control]
    B[Timer Command Queue]
    C[Timer Service Task]
    D[Periodic Timer - 500ms]
    E[One-shot Timer - 3000ms]
    F[PeriodicCallback]
    G[OneShotCallback]
    H[Green LED]
    I[Red LED]

    A --> B --> C
    C --> D --> F --> H
    C --> E --> G --> I
```

| Component | Description |
|---|---|
| GreenTask | Software Timer 시작 및 제어 |
| Timer Command Queue | Timer 제어 명령 관리 |
| Timer Service Task | Timer 만료 관리 및 Callback 실행 |
| periodicTimer | 500ms마다 반복 실행 |
| oneShotTimer | 3000ms 후 한 번 실행 |
| Green LED | Periodic Timer 실행 표시 |
| Red LED | One-shot Timer 실행 표시 |

Software Timer의 Callback은 FreeRTOS Timer Service Task의 Context에서 실행된다.

별도의 Hardware Timer ISR을 구현하지 않는다.

## 5. Task Configuration

| Component | Configuration |
|---|---|
| greenTask | Timer Control Task |
| redTask | Removed |
| defaultTask | Optional |
| Timer Service Task | Managed by FreeRTOS |

기존 greenTask는 Timer 시작 및 제어 역할을 수행한다.

LED 제어는 Software Timer Callback에서 직접 수행한다.

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Function |
|---|---|
| PG13 | Green LED |
| PG14 | Red LED |

### FreeRTOS Configuration

```c
#define configUSE_TIMERS    1
#define configTICK_RATE_HZ   ((TickType_t)1000)
```

### Software Timer Configuration

| Parameter | Timer 1 | Timer 2 |
|---|---|---|
| Name | periodicTimer | oneShotTimer |
| Timer Type | Periodic | Once |
| Callback | PeriodicCallback | OneShotCallback |
| Allocation | Dynamic | Dynamic |
| Initial Period | 500 Tick | 3000 Tick |

### Timer Initialization

```c
periodicTimerHandle = osTimerNew(
    PeriodicCallback,
    osTimerPeriodic,
    NULL,
    &periodicTimer_attributes
);
```

```c
oneShotTimerHandle = osTimerNew(
    OneShotCallback,
    osTimerOnce,
    NULL,
    &oneShotTimer_attributes
);
```

Software Timer의 실행 간격은 Timer 시작 시 설정한다.

## 7. Implementation

### Global Variables

```c
volatile uint32_t periodicCount = 0;
volatile uint32_t oneShotCount = 0;
```

| Variable | Description |
|---|---|
| periodicCount | Periodic Timer Callback 실행 횟수 |
| oneShotCount | One-shot Timer Callback 실행 횟수 |

### Experiment 01. Periodic & One-shot Timer

#### Timer Control Task

```c
void StartGreenTask(void *argument)
{
    HAL_GPIO_WritePin(
        GPIOG,
        GPIO_PIN_13 | GPIO_PIN_14,
        GPIO_PIN_RESET
    );

    if (osTimerStart(
            periodicTimerHandle, 500
        ) != osOK)
    {
        Error_Handler();
    }

    if (osTimerStart(
            oneShotTimerHandle, 3000
        ) != osOK)
    {
        Error_Handler();
    }

    for (;;)
    {
        osDelay(1000);
    }
}
```

Tick Rate가 1000Hz이므로 다음과 같이 Timer 주기를 설정한다.

| Timer | Tick | Time |
|---|---:|---:|
| Periodic Timer | 500 | 500 ms |
| One-shot Timer | 3000 | 3000 ms |

#### Periodic Timer Callback

```c
void PeriodicCallback(void *argument)
{
    periodicCount++;

    HAL_GPIO_TogglePin(
        GPIOG, GPIO_PIN_13);
}
```

Periodic Timer는 설정된 시간이 만료될 때마다 Callback을 실행하고 다음 실행 주기를 시작한다.

#### One-shot Timer Callback

```c
void OneShotCallback(void *argument)
{
    oneShotCount++;

    HAL_GPIO_WritePin(
        GPIOG,
        GPIO_PIN_14,
        GPIO_PIN_SET
    );
}
```

One-shot Timer는 최초 만료 시 Callback을 한 번 실행하고 정지한다.

#### Execution Sequence

```mermaid
sequenceDiagram
    participant G as GreenTask
    participant Q as Timer Command Queue
    participant T as Timer Service Task
    participant P as PeriodicCallback
    participant O as OneShotCallback

    G->>Q: Start Periodic Timer
    G->>Q: Start One-shot Timer
    Q->>T: Process Commands

    loop Every 500ms
        T->>P: Execute Callback
        P-->>T: Return
    end

    Note over T,O: One-shot Timer expires after 3000ms
    T->>O: Execute Once
    O-->>T: Return
```

### Experiment 02. Timer Stop & Restart

기존 Timer 시작 코드 이후 for 반복문 전에 다음 코드를 추가한다.

```c
osDelay(5250);

osTimerStop(periodicTimerHandle);

osDelay(2000);

osTimerStart(periodicTimerHandle, 250);
```

Timer 실행 도중 정지한 후 새로운 주기로 재시작한다.

#### Expected Execution Timeline

| Time | Periodic Timer Status | Green LED |
|---|---|---|
| 0 ~ 5.25s | Running - 500ms | 500ms마다 반전 |
| 5.25 ~ 7.25s | Stopped | 기존 상태 유지 |
| After 7.25s | Running - 250ms | 250ms마다 반전 |

Software Timer는 Hardware Timer의 PSC 또는 ARR을 변경하지 않고 API를 통해 새로운 실행 간격을 설정할 수 있다.

실제 시스템에서는 osTimerStop()과 osTimerStart()의 반환값도 확인해야 한다.

## 8. Core RTOS Concepts

### Periodic Timer

설정된 시간이 만료될 때마다 자동으로 다음 실행 주기를 시작하는 Software Timer이다.

주기적인 상태 확인 및 시스템 모니터링에 활용할 수 있다.

### One-shot Timer

설정된 시간이 만료되면 Callback을 한 번 실행하고 정지하는 Software Timer이다.

Timeout 처리 및 지연 실행에 활용할 수 있다.

### Timer Service Task

FreeRTOS는 Software Timer를 관리하는 공통 Timer Service Task를 제공한다.

Timer 만료 여부를 관리하고 등록된 Callback을 Task Context에서 실행한다.

### Timer Command Queue

Timer 시작, 정지 및 주기 변경 요청을 Timer Service Task에 전달하기 위한 내부 Queue이다.

Timer 제어 API의 호출 성공과 실제 명령 처리 시점은 구분할 필요가 있다.

### Timer Callback Design

Software Timer Callback은 공통 Timer Service Task에서 실행되므로 다음과 같은 동작을 피해야 한다.

- osDelay() 호출 등 Blocking 동작
- 장시간 반복문
- Semaphore 무한 대기
- 오래 걸리는 데이터 처리

Callback이 장시간 실행되거나 Blocked 상태로 전환되면 다른 Software Timer의 처리도 지연될 수 있다.

복잡한 작업은 별도의 Worker Task에 전달하도록 설계하는 것이 좋다.

### Core API

| API | Description |
|---|---|
| osTimerNew() | Software Timer 생성 |
| osTimerStart() | Timer 시작 또는 재시작 |
| osTimerStop() | Timer 정지 |
| osTimerIsRunning() | Timer 실행 상태 확인 |
| osTimerDelete() | Timer 삭제 |

## 9. Experimental Comparison

### Periodic Timer vs One-shot Timer

| Feature | Periodic Timer | One-shot Timer |
|---|---|---|
| Execution | Repeated | Once |
| Automatic Restart | Yes | No |
| Callback Context | Timer Service Task | Timer Service Task |
| Application | Periodic Monitoring | Timeout |
| Experimental Period | 500 ms | 3000 ms |

### Expected Callback Count

| Elapsed Time | periodicCount | oneShotCount |
|---|---:|---:|
| 1 second | 2 | 0 |
| 3 seconds | 6 | 1 |
| 5 seconds | 10 | 1 |
| 10 seconds | 20 | 1 |

위 결과는 Timer 시작 이후 Callback이 정상적으로 처리되었다는 가정에 따른 예상값이다.

Timer Service Task의 스케줄링 지연 등에 따라 실제 관찰값은 달라질 수 있다.

### Hardware Timer vs Software Timer

| Feature | Hardware Timer | Software Timer |
|---|---|---|
| Time Reference | Hardware Clock | RTOS Tick |
| Execution Context | ISR for Interrupt Mode | Task |
| Dedicated Peripheral | Required | No Additional Timer Required |
| Time Resolution | Hardware Configuration | RTOS Tick Rate |
| Period Configuration | PSC / ARR | API Parameter |
| Period Change | Register Configuration | Timer API |
| Common Use | Precise Hardware Events | Timeout / Periodic Monitoring |

## 10. Experimental Evidence

### Experiment 01. Periodic & One-shot Timer

확인 대상:

- periodicCount
- oneShotCount
- Green LED
- Red LED

<img width="702" height="452" alt="01  Debug(EX1)" src="https://github.com/user-attachments/assets/8e835287-c7b9-421a-ac16-46cff04ed8cf" />


### Experiment 02. Timer Stop & Restart

확인 대상:

- Timer 정지 구간
- Green LED 반전 정지
- 재시작 후 Timer 주기 변화


https://github.com/user-attachments/assets/d1f2b77b-fe5a-48a7-8dc8-0a9796082b73


초록색 LED가 500ms마다 반전

3초 후 빨간색 LED 점등 유지

5.25초 후 초록색 LED 반전 정지

2초 후 초록색 LED가 250ms 간격으로 반전 재개


## 11. Key Takeaways

- Software Timer는 별도의 전용 Hardware Timer 없이 시간 기반 이벤트를 구현할 수 있다.
- Periodic Timer는 반복 실행에 적합하며 One-shot Timer는 Timeout 처리에 적합하다.
- FreeRTOS의 Software Timer Callback은 Timer Service Task에서 실행된다.
- Timer Command Queue를 통해 Timer 제어 명령이 전달된다.
- Software Timer Callback은 ISR Context와 구분해야 한다.
- Callback 내부에서는 장시간 실행 및 Blocking 동작을 피해야 한다.
- Timer API를 활용하여 실행 중인 Timer를 정지하고 새로운 주기로 재시작할 수 있다.
- Software Timer의 실제 Callback 실행 시점은 RTOS 스케줄링의 영향을 받는다.

## 12. References

- FreeRTOS Kernel
- FreeRTOS Software Timers
- ARM CMSIS-RTOS V2
- STM32CubeIDE
- [Technical Blog - LAB16](https://gyleemk1126.tistory.com/114)
