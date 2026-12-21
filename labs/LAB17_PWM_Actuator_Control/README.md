# LAB17. PWM & Actuator Control

## 1. Objective

STM32의 Hardware Timer를 이용하여 PWM 신호를 생성하고, PWM 주파수 변경을 통해 외부 수동 부저를 제어한다.

FreeRTOS Message Queue를 활용하여 명령 생성 Task와 하드웨어 제어 Task를 분리하고, 계층화된 장치 제어 구조를 구현한다.

### Key Concepts

- PWM (Pulse Width Modulation)
- Duty Cycle
- Frequency
- Capture Compare Register (CCR)
- Actuator Control
- Hardware Abstraction Layer
- Queue-based Device Control
- Task Decoupling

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
| APB1 Timer Clock | 72 MHz |

## 3. Requirements

| ID | Description |
|---|---|
| REQ-01 | TIM4 Channel 3을 활용한 PWM 생성 |
| REQ-02 | PWM 신호를 통한 수동 부저 제어 |
| REQ-03 | PWM 주파수를 1000Hz, 2000Hz, 4000Hz로 변경 |
| REQ-04 | PWM 활성화 시 Duty Cycle을 50%로 유지 |
| REQ-05 | Message Queue를 통한 제어 명령 전달 |
| REQ-06 | 명령 생성 Task와 하드웨어 제어 Task 분리 |

## 4. System Architecture

```mermaid
flowchart TD
    A[CommandTask]
    B[Frequency Command]
    C[Message Queue]
    D[ActuatorTask]
    E[Buzzer_SetFrequency]
    F[TIM4 CH3 PWM]
    G[PB8 GPIO Alternate Function]
    H[Passive Buzzer]
    I[Green LED]

    A --> B --> C --> D --> E
    E --> F --> G --> H
    D --> I
```

| Component | Description |
|---|---|
| CommandTask | PWM 주파수 제어 명령 생성 |
| buzzerQueue | 주파수 명령 저장 및 전달 |
| ActuatorTask | 명령 수신 및 하드웨어 제어 |
| Buzzer_SetFrequency() | PWM 제어 함수 |
| TIM4 Channel 3 | Hardware PWM 생성 |
| Passive Buzzer | PWM 신호에 따른 음향 출력 |
| Green LED | 명령 처리 동작 표시 |

명령 생성 영역과 하드웨어 제어 영역을 분리하여 Task 간 직접적인 의존성을 줄인다.

## 5. Task Configuration

| Parameter | CommandTask | ActuatorTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityHigh |
| Stack Size | 256 Words | 256 Words |
| Entry Function | StartCommandTask | StartActuatorTask |
| Allocation | Dynamic | Dynamic |

ActuatorTask는 별도의 반복적인 하드웨어 상태 확인 없이 Message Queue의 명령을 기다린다.

## 6. Hardware & RTOS Configuration

### Hardware Components

- STM32F429I-DISC1
- Passive Buzzer
- Jumper Wires

### GPIO Configuration

| GPIO | Function |
|---|---|
| PB8 | TIM4_CH3 PWM Output |
| PG13 | Green LED |

### Hardware Connection

| STM32 | Buzzer Connection |
|---|---|
| PB8 | PWM Signal |
| GND | Common Ground |

3.3V GPIO 직접 구동이 가능한 저전류 피에조 부저를 사용하는 것을 전제로 한다.

전류 사양을 알 수 없는 부저 또는 전자기식 부저를 사용하는 경우에는 적절한 외부 구동 회로를 구성해야 한다.

PB8과 핀을 공유하는 LCD 기능은 사용하지 않는다.

### TIM4 PWM Configuration

| Parameter | Value |
|---|---|
| Clock Source | Internal Clock |
| Channel | PWM Generation CH3 |
| Timer Clock | 72 MHz |
| Prescaler | 71 |
| Counter Mode | Up |
| Counter Period (ARR) | 999 |
| Auto-reload Preload | Disable |
| PWM Mode | PWM Mode 1 |
| Pulse (CCR) | 0 |
| Channel Polarity | High |
| TIM4 Interrupt | Not Required |

### PWM Frequency Calculation

Counter Frequency = Timer Clock / (PSC + 1)

PWM Frequency = Counter Frequency / (ARR + 1)

Duty Cycle (%) = CCR / (ARR + 1) × 100

위 식은 Edge-aligned PWM Mode 1, Active High 설정을 기준으로 한다.

```text
Counter Frequency = 72,000,000 / (71 + 1)
                  = 1,000,000 Hz
```

### PWM Register Configuration

| Frequency | PSC | ARR | CCR | Duty Cycle |
|---:|---:|---:|---:|---:|
| 1000 Hz | 71 | 999 | 500 | 50% |
| 2000 Hz | 71 | 499 | 250 | 50% |
| 4000 Hz | 71 | 249 | 125 | 50% |
| OFF | 71 | 999 | 0 | 0% |

### Message Queue Configuration

| Parameter | Value |
|---|---|
| Queue Name | buzzerQueue |
| Queue Size | 5 |
| Item Size | uint32_t |
| Allocation | Dynamic |

## 7. Implementation

### Global Variables

```c
volatile uint32_t commandCount = 0;
volatile uint32_t actuatorCount = 0;
volatile uint32_t currentFrequency = 0;
```

| Variable | Description |
|---|---|
| commandCount | Queue 명령 전송 성공 횟수 |
| actuatorCount | 하드웨어 제어 완료 횟수 |
| currentFrequency | 현재 적용된 주파수 명령값 |

### PWM Control Function

```c
void Buzzer_SetFrequency(uint32_t frequency)
{
    uint32_t period = 1000;
    uint32_t pulse = 0;

    if (frequency != 0)
    {
        period = 1000000 / frequency;
        pulse = period / 2;
    }

    HAL_TIM_PWM_Stop(
        &htim4,
        TIM_CHANNEL_3
    );

    __HAL_TIM_SET_AUTORELOAD(
        &htim4,
        period - 1
    );

    __HAL_TIM_SET_COMPARE(
        &htim4,
        TIM_CHANNEL_3,
        pulse
    );

    __HAL_TIM_SET_COUNTER(
        &htim4,
        0
    );

    HAL_TIM_GenerateEvent(
        &htim4,
        TIM_EVENTSOURCE_UPDATE
    );

    if (HAL_TIM_PWM_Start(
            &htim4,
            TIM_CHANNEL_3
        ) != HAL_OK)
    {
        Error_Handler();
    }

    currentFrequency = frequency;
}
```

입력된 주파수에 따라 ARR과 CCR을 변경한다.

주파수 명령이 0인 경우 CCR을 0으로 설정하여 Duty Cycle을 0%로 유지한다.

이는 PWM Timer 자체를 정지하는 것이 아니라 출력의 HIGH 구간을 제거하여 부저를 무음 상태로 만드는 방식이다.

본 함수는 실습에서 정의한 0, 1000, 2000, 4000Hz 명령을 대상으로 구현하였다.

### PWM Control Sequence

```mermaid
flowchart TD
    A[Receive Frequency] --> B{Frequency = 0?}
    B -->|Yes| C[Period = 1000 / Pulse = 0]
    B -->|No| D[Calculate Period and Pulse]
    C --> E[Stop PWM]
    D --> E
    E --> F[Update ARR]
    F --> G[Update CCR]
    G --> H[Reset Counter]
    H --> I[Generate Update Event]
    I --> J[Start PWM]
    J --> K[Update Current Frequency]
```

### CommandTask

```c
void StartCommandTask(void *argument)
{
    uint32_t frequencies[] = {
        1000, 2000, 4000, 0
    };

    uint32_t index = 0;

    for (;;)
    {
        uint32_t frequency = frequencies[index];

        if (osMessageQueuePut(
                buzzerQueueHandle,
                &frequency,
                0,
                osWaitForever
            ) == osOK)
        {
            commandCount++;

            index = (index + 1) % 4;
        }

        osDelay(1000);
    }
}
```

CommandTask는 약 1초마다 PWM 주파수 제어 명령을 생성하여 Queue에 전달한다.

하드웨어에 직접 접근하지 않는다.

### ActuatorTask

```c
void StartActuatorTask(void *argument)
{
    uint32_t frequency;

    for (;;)
    {
        if (osMessageQueueGet(
                buzzerQueueHandle,
                &frequency,
                NULL,
                osWaitForever
            ) == osOK)
        {
            Buzzer_SetFrequency(frequency);

            actuatorCount++;

            HAL_GPIO_TogglePin(
                GPIOG,
                GPIO_PIN_13
            );
        }
    }
}
```

ActuatorTask는 Queue에 새로운 명령이 들어올 때까지 Blocked 상태로 대기한다.

명령을 수신하면 PWM 제어 함수를 호출하여 하드웨어 설정을 변경한다.

### Experiment 01. PWM Frequency Control

| Command | Frequency | Expected Output |
|---|---:|---|
| 1 | 1000 Hz | Low Tone |
| 2 | 2000 Hz | Medium Tone |
| 3 | 4000 Hz | High Tone |
| 4 | 0 | Silence |

활성화된 PWM의 Duty Cycle을 50%로 유지하고 주파수만 변경하여 부저 출력의 음높이 차이를 확인한다.

### Experiment 02. Queue-based Actuator Control

```mermaid
sequenceDiagram
    participant C as CommandTask
    participant Q as Message Queue
    participant A as ActuatorTask
    participant T as TIM4 PWM
    participant B as Buzzer

    Note over A: Blocked
    C->>Q: Send Frequency
    Q-->>A: Receive Command
    A->>T: Configure ARR and CCR
    T->>B: Generate PWM
    Note over A: Wait for Next Command
```

CommandTask와 ActuatorTask의 실행 역할을 분리한다.

Queue에는 uint32_t 형태의 주파수 값이 복사되어 전달되므로 하드웨어 제어 Task는 해당 명령값을 독립적으로 처리할 수 있다.

## 8. Core RTOS Concepts

### Pulse Width Modulation

PWM은 디지털 신호의 HIGH 및 LOW 상태를 반복하면서 주파수와 HIGH 상태 유지 시간의 비율을 제어하는 방식이다.

| Parameter | Description |
|---|---|
| Frequency | 초당 신호 반복 횟수 |
| Period | 한 주기의 시간 |
| Duty Cycle | 전체 주기 중 HIGH 상태 비율 |
| PSC | Timer 입력 클럭 분주 |
| ARR | PWM 주기 결정 |
| CCR | PWM 출력의 Compare 값 설정 |

### Hardware PWM

Hardware Timer는 CPU가 GPIO를 반복적으로 제어하지 않아도 독립적으로 PWM 신호를 생성할 수 있다.

본 실습에서는 TIM4 Channel 3을 활용하여 PWM 출력 자체를 하드웨어에서 처리한다.

### Producer-Consumer Pattern

CommandTask는 Producer 역할을 수행하며 ActuatorTask는 Consumer 역할을 수행한다.

두 Task는 Message Queue를 통해 통신하므로 명령 생성 로직과 하드웨어 제어 로직을 분리할 수 있다.

### Device Control Abstraction

Buzzer_SetFrequency() 함수에 PWM 제어 코드를 집중시켜 Task가 Timer Register를 직접 제어하는 부분을 최소화한다.

이러한 구조는 장치 제어 코드의 재사용성과 유지보수성을 높일 수 있다.

### Core API

| API | Description |
|---|---|
| HAL_TIM_PWM_Stop() | 기존 PWM 출력 정지 |
| __HAL_TIM_SET_AUTORELOAD() | ARR 변경 |
| __HAL_TIM_SET_COMPARE() | CCR 변경 |
| __HAL_TIM_SET_COUNTER() | CNT 초기화 |
| HAL_TIM_GenerateEvent() | Update Event 발생 |
| HAL_TIM_PWM_Start() | PWM 출력 시작 |
| osMessageQueuePut() | 제어 명령 전송 |
| osMessageQueueGet() | 제어 명령 수신 |

## 9. Experimental Comparison

### PWM Frequency Comparison

| Metric | 1000 Hz | 2000 Hz | 4000 Hz |
|---|---:|---:|---:|
| PSC | 71 | 71 | 71 |
| ARR | 999 | 499 | 249 |
| CCR | 500 | 250 | 125 |
| PWM Period | 1000 us | 500 us | 250 us |
| HIGH Duration | 500 us | 250 us | 125 us |
| Duty Cycle | 50% | 50% | 50% |

### Expected Execution Timeline

| Elapsed Time | Frequency Command | Duty Cycle | Buzzer |
|---|---:|---:|---|
| 0 ~ 1s | 1000 Hz | 50% | Low Tone |
| 1 ~ 2s | 2000 Hz | 50% | Medium Tone |
| 2 ~ 3s | 4000 Hz | 50% | High Tone |
| 3 ~ 4s | OFF | 0% | Silence |
| After 4s | Repeat | - | Repeated Sequence |

### Direct Control vs Queue-based Control

| Feature | Direct Control | Queue-based Control |
|---|---|---|
| Command Generation | Combined | Separate Task |
| Hardware Access | Direct | Dedicated ActuatorTask |
| Task Coupling | Higher | Lower |
| Command Buffer | Not Required | Supported |
| Blocking-based Reception | Not Applicable | Supported |
| Maintainability | Simpler for Small Systems | Suitable for Modular Systems |

Queue를 활용하면 여러 명령을 순차적으로 저장할 수 있으며, 하드웨어 접근을 전담 Task로 집중시킬 수 있다.

## 10. Experimental Evidence

### Hardware Connection

![Buzzer Hardware Connection](images/01_Hardware_Connection.png)

### PWM Configuration

![TIM4 PWM Configuration](images/02_PWM_Configuration.png)

### Debugging Result

확인 대상:

| Variable | Expected Behavior |
|---|---|
| commandCount | 주파수 명령 전송 시 증가 |
| actuatorCount | 주파수 명령 처리 시 증가 |
| currentFrequency | 1000, 2000, 4000, 0 순환 |

![PWM Debug Result](images/03_Debug.png)

### Hardware Demonstration

[Execution Video](images/04_Result.mp4)

부저의 출력 주파수가 약 1초마다 변경되는 동작을 확인한다.

정확한 PWM 주파수와 Duty Cycle은 오실로스코프 또는 로직 애널라이저를 이용하여 별도로 검증할 수 있다.

## 11. Key Takeaways

- Hardware Timer를 활용하면 CPU의 GPIO 반복 제어 없이 PWM 신호를 생성할 수 있다.
- PSC와 ARR을 이용하여 PWM 주파수를 설정할 수 있다.
- CCR을 이용하여 PWM Duty Cycle을 제어할 수 있다.
- 수동 부저는 PWM 주파수 변경을 통해 서로 다른 음높이를 출력할 수 있다.
- Message Queue를 활용하여 명령 생성 Task와 하드웨어 제어 Task를 분리할 수 있다.
- ActuatorTask는 명령이 없는 동안 Blocked 상태로 대기할 수 있다.
- 하드웨어 제어 함수의 분리를 통해 코드의 재사용성과 유지보수성을 높일 수 있다.
- PWM 기반 Actuator 제어 구조는 부저뿐 아니라 다양한 외부 장치 제어 시스템의 기반으로 활용할 수 있다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32F429 Reference Manual
- STM32 HAL Timer Driver
- [Technical Blog - LAB17](https://gyleemk1126.tistory.com/115)
