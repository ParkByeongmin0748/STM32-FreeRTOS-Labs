# LAB18. ADC & Sensor Data Acquisition

## 1. Objective

ADC를 활용하여 외부 하드웨어의 아날로그 신호를 디지털 데이터로 변환하고, FreeRTOS Message Queue를 통해 데이터 수집 Task와 처리 Task를 분리한다.

주기적인 센서 데이터 수집 및 처리 구조를 구현하고, ADC 변환 실패와 Queue 전송 실패를 관리한다.

### Key Concepts

- ADC (Analog-to-Digital Converter)
- Sampling
- Resolution
- Quantization
- Sensor Data Acquisition
- Producer-Consumer Architecture
- Periodic Task Scheduling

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
| ADC Resolution | 12 bits |

## 3. Requirements

| ID | Description |
|---|---|
| REQ-01 | ADC1을 활용한 아날로그 데이터 수집 |
| REQ-02 | 12-bit ADC Resolution 사용 |
| REQ-03 | 100ms 주기로 데이터 샘플링 |
| REQ-04 | Queue를 통한 센서 데이터 전달 |
| REQ-05 | ADC 측정값에 따른 LED 제어 |
| REQ-06 | ADC 변환 실패 및 Queue 전송 실패 관리 |

## 4. System Architecture

```mermaid
flowchart TD
    A[Potentiometer]
    B[PA5 Analog Input]
    C[ADC1]
    D[SensorTask]
    E[Message Queue]
    F[MonitorTask]
    G{ADC Value >= 2048?}
    H[Red LED ON]
    I[Green LED ON]

    A --> B --> C --> D --> E --> F --> G
    G -->|Yes| H
    G -->|No| I
```

| Component | Description |
|---|---|
| Potentiometer | 가변 아날로그 전압 생성 |
| ADC1 | 아날로그 신호를 디지털 데이터로 변환 |
| SensorTask | 주기적인 ADC 데이터 수집 |
| sensorQueue | ADC 측정값 전달 |
| MonitorTask | 데이터 분석 및 LED 제어 |
| Green LED | ADC 값이 2048 미만일 때 점등 |
| Red LED | ADC 값이 2048 이상일 때 점등 |

SensorTask는 데이터 수집만 담당하고 MonitorTask는 데이터 처리 및 출력 제어를 담당한다.

## 5. Task Configuration

| Parameter | SensorTask | MonitorTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityHigh |
| Stack Size | 256 Words | 256 Words |
| Entry Function | StartSensorTask | StartMonitorTask |
| Allocation | Dynamic | Dynamic |

## 6. Hardware & RTOS Configuration

### Hardware Components

- STM32F429I-DISC1
- 10kΩ Potentiometer
- Breadboard
- Jumper Wires

### Hardware Connection

| Potentiometer | STM32 |
|---|---|
| Outer Pin 1 | 3.3V |
| Center Pin | PA5 |
| Outer Pin 2 | GND |

```text
3.3V
  |
[ Potentiometer ]
  |       |
 GND     PA5 (ADC1_IN5)
```

ADC 입력 전압은 본 실습의 0~3.3V 범위를 유지한다.

ADC 입력에 5V를 직접 연결하지 않는다.

### GPIO Configuration

| GPIO | Function |
|---|---|
| PA5 | ADC1_IN5 |
| PG13 | Green LED |
| PG14 | Red LED |

### ADC1 Configuration

| Parameter | Value |
|---|---|
| Clock Prescaler | PCLK2 divided by 4 |
| Resolution | 12 bits |
| Data Alignment | Right |
| Scan Conversion Mode | Disabled |
| Continuous Conversion Mode | Disabled |
| Discontinuous Conversion Mode | Disabled |
| Number of Conversion | 1 |
| External Trigger | Software Start |
| Channel | Channel 5 |
| Rank | 1 |
| Sampling Time | 144 Cycles |
| ADC Interrupt | Disabled |
| DMA | Disabled |

### Message Queue Configuration

| Parameter | Value |
|---|---|
| Queue Name | sensorQueue |
| Queue Size | 5 |
| Item Size | uint32_t |
| Allocation | Dynamic |

### ADC Resolution

```text
Resolution = 12 bits

Number of Levels = 2^12
                 = 4096

ADC Output Range = 0 ~ 4095

Voltage Resolution = 3.3V / 4096
                   = Approximately 0.806 mV
```

3.3V 기준 전압에서의 이론적인 분해능이며, 실제 ADC 측정값에는 노이즈와 변환 오차가 존재한다.

## 7. Implementation

### Global Variables

```c
volatile uint32_t adcValue = 0;
volatile uint32_t sampleCount = 0;
volatile uint32_t monitorCount = 0;
volatile uint32_t adcErrorCount = 0;
volatile uint32_t queueDropCount = 0;
```

| Variable | Description |
|---|---|
| adcValue | MonitorTask에서 수신한 ADC 값 |
| sampleCount | ADC 데이터 수집 성공 횟수 |
| monitorCount | 데이터 처리 완료 횟수 |
| adcErrorCount | ADC 시작 및 변환 실패 횟수 |
| queueDropCount | Queue 전송 실패 횟수 |

### SensorTask

```c
void StartSensorTask(void *argument)
{
    uint32_t rawValue;
    uint32_t nextWakeTime = osKernelGetTickCount();

    for (;;)
    {
        if (HAL_ADC_Start(&hadc1) == HAL_OK)
        {
            if (HAL_ADC_PollForConversion(
                    &hadc1, 10
                ) == HAL_OK)
            {
                rawValue = HAL_ADC_GetValue(&hadc1);

                sampleCount++;

                if (osMessageQueuePut(
                        sensorQueueHandle,
                        &rawValue,
                        0,
                        0
                    ) != osOK)
                {
                    queueDropCount++;
                }
            }
            else
            {
                adcErrorCount++;
            }

            HAL_ADC_Stop(&hadc1);
        }
        else
        {
            adcErrorCount++;
        }

        nextWakeTime += 100;

        osDelayUntil(nextWakeTime);
    }
}
```

SensorTask는 100 Tick 간격으로 ADC 변환을 시작한다.

osDelayUntil()을 이용하여 ADC 데이터 처리에 소요된 시간이 다음 샘플링 주기에 누적되는 것을 줄인다.

### Data Acquisition Flow

```mermaid
flowchart TD
    A[Start ADC] --> B{ADC Start Success?}
    B -->|No| C[Increment adcErrorCount]
    B -->|Yes| D[Poll for Conversion]
    D --> E{Conversion Success?}
    E -->|Yes| F[Read ADC Value]
    F --> G[Increment sampleCount]
    G --> H[Send Data to Queue]
    H --> I{Queue Send Success?}
    I -->|No| J[Increment queueDropCount]
    I -->|Yes| K[Stop ADC]
    J --> K
    E -->|No| L[Increment adcErrorCount]
    L --> K
    K --> M[Delay Until Next Sampling Time]
    C --> M
    M --> A
```

### MonitorTask

```c
void StartMonitorTask(void *argument)
{
    uint32_t receivedValue;

    for (;;)
    {
        if (osMessageQueueGet(
                sensorQueueHandle,
                &receivedValue,
                NULL,
                osWaitForever
            ) == osOK)
        {
            adcValue = receivedValue;

            monitorCount++;

            if (adcValue >= 2048)
            {
                HAL_GPIO_WritePin(
                    GPIOG,
                    GPIO_PIN_13,
                    GPIO_PIN_RESET
                );

                HAL_GPIO_WritePin(
                    GPIOG,
                    GPIO_PIN_14,
                    GPIO_PIN_SET
                );
            }
            else
            {
                HAL_GPIO_WritePin(
                    GPIOG,
                    GPIO_PIN_13,
                    GPIO_PIN_SET
                );

                HAL_GPIO_WritePin(
                    GPIOG,
                    GPIO_PIN_14,
                    GPIO_PIN_RESET
                );
            }
        }
    }
}
```

MonitorTask는 Queue에 새로운 ADC 데이터가 들어오기 전까지 Blocked 상태로 대기한다.

### Experiment 01. ADC Data Acquisition

가변저항을 조절하여 입력 전압에 따른 ADC 측정값 변화를 확인한다.

| Input Voltage | Approximate ADC Value |
|---:|---:|
| 0 V | 0 |
| 0.825 V | 1024 |
| 1.65 V | 2048 |
| 2.475 V | 3072 |
| 3.3 V | 4095 |

### Experiment 02. Threshold-based LED Control

수집된 ADC 값을 기준값 2048과 비교하여 LED를 제어한다.

| Condition | Green LED | Red LED |
|---|---|---|
| adcValue < 2048 | ON | OFF |
| adcValue >= 2048 | OFF | ON |

### Experiment 03. Periodic Sampling & Error Monitoring

| Parameter | Value |
|---|---|
| Sampling Period | 100 ms |
| Nominal Sampling Frequency | 10 Hz |
| ADC Polling Timeout | 10 ms |
| Queue Send Timeout | 0 Tick |
| Queue Receive Timeout | osWaitForever |

ADC 변환 실패 또는 Queue 전송 실패가 발생하면 해당 카운터에 기록한다.

## 8. Core RTOS Concepts

### ADC

ADC는 연속적인 아날로그 전압을 MCU가 처리할 수 있는 디지털 값으로 변환한다.

### Sampling

연속적인 신호를 일정한 시간 간격으로 측정하는 과정이다.

본 실습에서는 100ms 간격으로 샘플링을 수행한다.

### Quantization

측정된 아날로그 값을 제한된 디지털 범위의 값으로 표현하는 과정이다.

12-bit ADC는 0부터 4095까지 총 4096단계의 값을 표현할 수 있다.

### Periodic Task Scheduling

```c
nextWakeTime += 100;
osDelayUntil(nextWakeTime);
```

상대 시간 지연 대신 절대 Tick 기준으로 다음 실행 시점을 설정하여 주기적인 데이터 수집에 활용한다.

단, 처리 시간이 샘플링 주기를 초과하면 일정한 샘플링 주기를 유지할 수 없다.

### Producer-Consumer Architecture

SensorTask는 Producer 역할을 수행하며 MonitorTask는 Consumer 역할을 수행한다.

Queue를 활용하여 데이터 수집 영역과 분석 영역을 분리한다.

### Core API

| API | Description |
|---|---|
| HAL_ADC_Start() | ADC 변환 시작 |
| HAL_ADC_PollForConversion() | ADC 변환 완료 대기 |
| HAL_ADC_GetValue() | 변환 결과 읽기 |
| HAL_ADC_Stop() | ADC 동작 정지 |
| osMessageQueuePut() | 센서 데이터 전송 |
| osMessageQueueGet() | 센서 데이터 수신 |
| osDelayUntil() | 절대 Tick 기준 주기 실행 |

## 9. Experimental Comparison

### Expected LED Behavior

| Potentiometer Position | ADC Value | Green LED | Red LED |
|---|---:|---|---|
| Minimum | 0 | ON | OFF |
| 25% | Approximately 1024 | ON | OFF |
| 50% | Approximately 2048 | OFF | ON |
| 75% | Approximately 3072 | OFF | ON |
| Maximum | Approximately 4095 | OFF | ON |

실제 입력값이 임계값 2048 부근에서 변동하면 LED가 반복 전환될 수 있다.

### Expected Data Acquisition Performance

| Metric | Expected Value |
|---|---|
| Sampling Period | 100 ms |
| Samples per Second | 10 |
| Samples per 10 Seconds | 100 |
| ADC Error Count | 0 |
| Queue Drop Count | 0 |

### ADC vs PWM

| Feature | ADC | PWM |
|---|---|---|
| LAB | LAB18 | LAB17 |
| Role | Input | Output |
| Data Direction | Peripheral to MCU | MCU to Peripheral |
| Main Purpose | Sensor Acquisition | Actuator Control |
| Core API | HAL_ADC_GetValue() | HAL_TIM_PWM_Start() |

### ADC Acquisition Methods

| Feature | Polling | Interrupt | DMA |
|---|---|---|---|
| Completion Detection | CPU Polling | ISR | DMA Completion Event |
| CPU Involvement | High | Medium | Lower |
| Complexity | Low | Medium | High |
| Application | Basic Acquisition | Event-driven Acquisition | Continuous Block Transfer |

LAB18에서는 기본적인 Polling 방식을 사용하고 LAB19에서는 DMA를 활용한 데이터 수집 방식으로 개선한다.

## 10. Experimental Evidence

### Hardware Connection

![ADC Hardware Connection](images/01_Hardware_Connection.png)

### ADC Debugging

![ADC Debug Result](images/02_ADC_Debug.png)

### Debugging Variables

- adcValue
- sampleCount
- monitorCount
- adcErrorCount
- queueDropCount

### Hardware Demonstration

[Execution Video](images/03_Result.mp4)

## 11. Key Takeaways

- ADC를 활용하여 외부 아날로그 전압을 디지털 데이터로 변환할 수 있다.
- ADC Resolution에 따라 표현 가능한 디지털 값의 범위가 결정된다.
- osDelayUntil()을 활용하여 일정한 샘플링 주기를 구성할 수 있다.
- Message Queue를 통해 센서 데이터 수집과 처리 Task를 분리할 수 있다.
- ADC 변환 실패 및 Queue 전송 실패를 카운터로 관리할 수 있다.
- Polling 방식에서는 CPU가 ADC 변환 완료 여부를 확인해야 한다.
- 다음 LAB에서는 DMA 및 Hardware Trigger를 활용하여 CPU의 데이터 수집 부담을 줄인다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32F429 Reference Manual
- STM32 HAL ADC Driver
- [Technical Blog - LAB18](https://gyleemk1126.tistory.com/116)
