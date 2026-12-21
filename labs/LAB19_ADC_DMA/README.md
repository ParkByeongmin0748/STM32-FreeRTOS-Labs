# LAB19. DMA & Interrupt-driven Data Acquisition

## 1. Objective

Hardware Timer, ADC, DMA, Interrupt 및 FreeRTOS Message Queue를 통합하여 주기적인 센서 데이터 수집 시스템을 구현한다.

DMA를 활용하여 ADC 데이터를 메모리로 자동 전송하고, Half Transfer 및 Transfer Complete Interrupt를 통해 블록 단위 데이터 처리 구조를 구성한다.

기존 ADC Polling 방식과 DMA 기반 데이터 수집 방식의 차이를 분석한다.

### Key Concepts

- DMA (Direct Memory Access)
- Peripheral-to-Memory Transfer
- Circular Buffer
- Half Transfer Interrupt
- Transfer Complete Interrupt
- Hardware Trigger (TRGO)
- ISR-to-Task Synchronization
- Block Averaging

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
| ADC Resolution | 12 bits |

## 3. Requirements

| ID | Description |
|---|---|
| REQ-01 | TIM2를 활용한 10ms 주기 ADC 변환 |
| REQ-02 | ADC 데이터를 DMA를 통해 메모리로 전송 |
| REQ-03 | Circular Mode를 활용한 연속 데이터 수집 |
| REQ-04 | DMA Half/Full Transfer Interrupt 처리 |
| REQ-05 | Queue를 통한 데이터 전달 |
| REQ-06 | 10개 샘플의 평균값 계산 |
| REQ-07 | ADC 오류 및 Queue 전송 실패 관리 |

## 4. System Architecture

```mermaid
flowchart TD
    A[TIM2 Hardware Timer]
    B[TRGO - 10ms]
    C[ADC1]
    D[ADC Data Register]
    E[DMA2 Stream0]
    F[Circular Buffer - 20 Samples]
    G[Half Transfer Callback]
    H[Full Transfer Callback]
    I[Message Queue]
    J[MonitorTask]
    K[10-Sample Block Averaging]
    L[Green / Red LED]
    M[Potentiometer - PA5]

    A --> B --> C
    M --> C
    C --> D --> E --> F
    F --> G --> I
    F --> H --> I
    I --> J --> K --> L
```

| Component | Description |
|---|---|
| TIM2 | 10ms 주기 Hardware Trigger 생성 |
| ADC1 | 아날로그 신호 변환 |
| DMA2 Stream0 | ADC 데이터를 메모리로 자동 전송 |
| adcDmaBuffer | 20개의 ADC 샘플 저장 |
| Half Transfer Callback | 앞쪽 10개 샘플 전달 |
| Full Transfer Callback | 뒤쪽 10개 샘플 전달 |
| adcBlockQueue | 샘플 블록 복사 및 전달 |
| MonitorTask | 평균값 계산 및 LED 제어 |

### Integration of Previous Labs

| LAB | Integrated Concept |
|---|---|
| LAB06 | Message Queue |
| LAB13 | ISR-to-Task Synchronization |
| LAB14 | NVIC Interrupt Priority |
| LAB15 | Hardware Timer |
| LAB18 | ADC Data Acquisition |

## 5. Task Configuration

| Parameter | MonitorTask |
|---|---|
| Priority | osPriorityHigh |
| Stack Size | 256 Words |
| Entry Function | StartMonitorTask |
| Allocation | Dynamic |

기존 LAB18의 SensorTask는 제거한다.

Hardware Timer와 DMA가 데이터 수집 역할을 담당하므로 별도의 Polling 기반 센서 수집 Task가 필요하지 않다.

## 6. Hardware & RTOS Configuration

### Hardware Connection

| Potentiometer | STM32 |
|---|---|
| Outer Pin 1 | 3.3V |
| Center Pin | PA5 |
| Outer Pin 2 | GND |

### GPIO Configuration

| GPIO | Function |
|---|---|
| PA5 | ADC1_IN5 |
| PG13 | Green LED |
| PG14 | Red LED |

ADC 입력에는 5V를 직접 연결하지 않는다.

### TIM2 Configuration

| Parameter | Value |
|---|---|
| Clock Source | Internal Clock |
| Timer Clock | 72 MHz |
| Prescaler | 7199 |
| Counter Mode | Up |
| Counter Period | 99 |
| Clock Division | No Division |
| Trigger Output | Update Event |
| TIM2 Interrupt | Disabled |

### Sampling Frequency Calculation

```text
Counter Frequency = 72,000,000 / (7199 + 1)
                  = 10,000 Hz

Trigger Frequency = 10,000 / (99 + 1)
                  = 100 Hz

Sampling Period = 1 / 100
                = 10 ms
```

TIM2의 TRGO를 이용하여 CPU 개입 없이 주기적인 ADC 변환을 시작한다.

### ADC1 Configuration

| Parameter | Value |
|---|---|
| Resolution | 12 bits |
| Continuous Conversion Mode | Disabled |
| DMA Continuous Requests | Enabled |
| External Trigger Source | TIM2 Trigger Out Event |
| External Trigger Edge | Rising Edge |
| Channel | Channel 5 |
| Sampling Time | 144 Cycles |
| Number of Conversion | 1 |

### DMA Configuration

| Parameter | Value |
|---|---|
| DMA Request | ADC1 |
| Stream | DMA2 Stream0 |
| Channel | Channel 0 |
| Direction | Peripheral To Memory |
| Mode | Circular |
| Priority | High |
| Peripheral Increment | Disabled |
| Memory Increment | Enabled |
| Peripheral Data Width | Half Word |
| Memory Data Width | Half Word |
| FIFO Mode | Disabled |

### NVIC Configuration

| Interrupt | Enabled | Preemption Priority |
|---|---|---:|
| DMA2 Stream0 Global Interrupt | Yes | 5 |
| ADC Global Interrupt | Yes | 5 |
| TIM2 Global Interrupt | No | - |

```c
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5
```

### DMA Buffer & Queue Configuration

| Parameter | Value |
|---|---|
| DMA Buffer Length | 20 Samples |
| DMA Data Type | uint16_t |
| DMA Buffer Size | 40 Bytes |
| Block Length | 10 Samples |
| Queue Item Size | 20 Bytes |
| Queue Capacity | 5 Blocks |
| Queue Payload Capacity | 100 Bytes |

Queue는 데이터 처리 Task에서 직접 생성한다.

## 7. Implementation

### Global Variables

```c
static uint16_t adcDmaBuffer[20]
    __attribute__((aligned(4)));

static osMessageQueueId_t adcBlockQueueHandle;

volatile uint32_t averageValue = 0;

volatile uint32_t dmaHalfCount = 0;
volatile uint32_t dmaFullCount = 0;
volatile uint32_t processCount = 0;

volatile uint32_t queueDropCount = 0;
volatile uint32_t adcErrorCount = 0;
volatile uint32_t timeoutCount = 0;
```

adcDmaBuffer는 DMA가 접근할 수 있는 SRAM에 배치해야 한다.

STM32F429의 DMA가 접근할 수 없는 CCM RAM에는 배치하지 않는다.

### DMA Half Transfer Callback

```c
void HAL_ADC_ConvHalfCpltCallback(
    ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        dmaHalfCount++;

        if (osMessageQueuePut(
                adcBlockQueueHandle,
                &adcDmaBuffer[0],
                0,
                0
            ) != osOK)
        {
            queueDropCount++;
        }
    }
}
```

DMA Buffer의 첫 번째 영역인 0~9번 샘플이 저장되면 Half Transfer Callback이 실행된다.

### DMA Full Transfer Callback

```c
void HAL_ADC_ConvCpltCallback(
    ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        dmaFullCount++;

        if (osMessageQueuePut(
                adcBlockQueueHandle,
                &adcDmaBuffer[10],
                0,
                0
            ) != osOK)
        {
            queueDropCount++;
        }
    }
}
```

DMA Buffer의 두 번째 영역인 10~19번 샘플이 저장되면 Full Transfer Callback이 실행된다.

Queue의 Item Size를 20 Bytes로 설정하였으므로 배열의 주소가 아닌 10개 샘플의 데이터 복사본이 저장된다.

이를 통해 Queue 전송이 완료된 데이터는 DMA가 원본 버퍼를 다시 사용하더라도 유지된다.

ISR에서 Queue 전송을 수행할 때 Timeout은 0으로 설정한다.

### ADC Error Callback

```c
void HAL_ADC_ErrorCallback(
    ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        adcErrorCount++;
    }
}
```

ADC 오류 발생 횟수를 기록하여 데이터 수집 상태를 확인한다.

### MonitorTask

```c
void StartMonitorTask(void *argument)
{
    uint16_t receivedData[10];

    adcBlockQueueHandle = osMessageQueueNew(
        5,
        10 * sizeof(uint16_t),
        NULL
    );

    if (adcBlockQueueHandle == NULL)
    {
        Error_Handler();
    }

    if (HAL_ADC_Start_DMA(
            &hadc1,
            (uint32_t *)adcDmaBuffer,
            20
        ) != HAL_OK)
    {
        Error_Handler();
    }

    if (HAL_TIM_Base_Start(&htim2) != HAL_OK)
    {
        Error_Handler();
    }

    for (;;)
    {
        if (osMessageQueueGet(
                adcBlockQueueHandle,
                receivedData,
                NULL,
                500
            ) == osOK)
        {
            uint32_t sum = 0;

            for (uint32_t i = 0; i < 10; i++)
            {
                sum += receivedData[i];
            }

            averageValue = sum / 10;

            processCount++;

            if (averageValue >= 2048)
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
        else
        {
            timeoutCount++;

            HAL_GPIO_WritePin(
                GPIOG,
                GPIO_PIN_13 | GPIO_PIN_14,
                GPIO_PIN_RESET
            );
        }
    }
}
```

Queue를 먼저 생성하고 ADC DMA를 시작한 뒤 TIM2를 시작하여 데이터 수집을 활성화한다.

Queue 수신이 실패하면 timeoutCount를 증가시키고 두 LED를 소등한다.

### Initialization Sequence

```mermaid
flowchart TD
    A[Start MonitorTask]
    B[Create Message Queue]
    C[Start ADC DMA]
    D[Start TIM2]
    E[Wait for Data Block]
    F[Calculate Average]
    G[Control LED]

    A --> B --> C --> D --> E --> F --> G
    G --> E
```

### Experiment 01. Hardware-triggered ADC Acquisition

TIM2에서 10ms마다 TRGO를 발생시켜 ADC 변환을 시작한다.

기존 LAB18의 HAL_ADC_PollForConversion() 및 osDelayUntil()을 사용하지 않는다.

### Experiment 02. Circular DMA Transfer

```text
DMA Buffer: 20 Samples

Index 0 ~ 9
[ Sample 0 ... Sample 9 ]
          |
          +--> Half Transfer Callback

Index 10 ~ 19
[ Sample 10 ... Sample 19 ]
          |
          +--> Full Transfer Callback

After Index 19
          |
          +--> Return to Index 0
```

### Experiment 03. Block Averaging

```c
uint32_t sum = 0;

for (uint32_t i = 0; i < 10; i++)
{
    sum += receivedData[i];
}

averageValue = sum / 10;
```

10개 샘플의 평균값을 계산하여 순간적인 입력 노이즈의 영향을 줄인다.

단, 블록 평균을 사용하면 급격한 입력 변화에 대한 응답이 늦어질 수 있다.

## 8. Core RTOS Concepts

### DMA

DMA는 CPU를 대신하여 주변장치와 메모리 사이의 데이터 전송을 수행하는 하드웨어 장치이다.

CPU가 ADC Data Register를 매번 읽는 대신 DMA가 변환 결과를 SRAM으로 전송한다.

### Circular DMA

| Feature | Normal Mode | Circular Mode |
|---|---|---|
| End of Transfer | Stop | Restart |
| Automatic Repeat | No | Yes |
| Application | One-time Transfer | Continuous Acquisition |

### Half Transfer & Transfer Complete

| Event | Buffer Region | Samples |
|---|---|---:|
| Half Transfer | Index 0 ~ 9 | 10 |
| Transfer Complete | Index 10 ~ 19 | 10 |

각 DMA 완료 이벤트에서 데이터 블록을 Queue에 복사하여 MonitorTask에 전달한다.

Callback의 데이터 복사는 DMA가 해당 버퍼 영역을 다시 사용하기 전에 완료되어야 한다.

### Hardware Trigger

TIM2 TRGO는 Timer Update Event를 ADC에 전달하여 하드웨어 기반 샘플링 주기를 구성한다.

### Block Averaging

```text
Average Value = Sum of 10 Samples / 10
```

원시 ADC 데이터의 순간적인 변동을 줄이기 위한 단순 평균 처리 방식이다.

### Core API

| API | Description |
|---|---|
| HAL_ADC_Start_DMA() | ADC DMA 전송 시작 |
| HAL_TIM_Base_Start() | Hardware Timer 시작 |
| HAL_ADC_ConvHalfCpltCallback() | DMA Half Transfer Callback |
| HAL_ADC_ConvCpltCallback() | DMA Transfer Complete Callback |
| HAL_ADC_ErrorCallback() | ADC 오류 처리 |
| osMessageQueueNew() | 데이터 블록 Queue 생성 |
| osMessageQueuePut() | ISR에서 데이터 블록 전달 |
| osMessageQueueGet() | Task에서 데이터 블록 수신 |

## 9. Experimental Comparison

### Expected Acquisition Performance

| Metric | Expected Value |
|---|---:|
| Sampling Period | 10 ms |
| Sampling Frequency | 100 Hz |
| ADC Samples per Second | 100 |
| Half Transfer Callbacks per Second | 5 |
| Full Transfer Callbacks per Second | 5 |
| Processed Blocks per Second | 10 |
| Samples per Block | 10 |
| Block Processing Interval | Approximately 100 ms |
| Queue Drop Count | 0 |
| ADC Error Count | 0 |
| Receive Failure Count | 0 |

전송 실패가 없고 모든 대기 메시지의 처리가 완료된 시점에서는 다음 관계가 성립한다.

```c
processCount == dmaHalfCount + dmaFullCount
```

Queue 전송 실패가 발생한 경우에는 실패한 블록 개수와 아직 처리되지 않은 블록을 고려해야 한다.

### LAB18 vs LAB19

| Feature | LAB18 - Polling | LAB19 - DMA |
|---|---|---|
| Acquisition Method | CPU Polling | DMA Transfer |
| Sampling Reference | RTOS Tick | Hardware Timer |
| Sampling Period | 100 ms | 10 ms |
| Samples per Second | 10 | 100 |
| Task Processing Interval | 100 ms | Approximately 100 ms |
| ADC Register Read | CPU | DMA |
| Data Processing | Single Sample | 10-Sample Average |
| CPU Involvement | Per Conversion | Per Block |
| Acquisition Task | Required | Removed |

### Sampling Rate Improvement

```text
LAB18 Sampling Rate = 10 Samples/s

LAB19 Sampling Rate = 100 Samples/s

Sampling Rate Ratio = 100 / 10
                    = 10x
```

설계상 샘플링 속도를 10배 높이면서도 데이터 처리 Task는 약 100ms마다 데이터 블록을 처리하도록 구성하였다.

실제 CPU 사용률 개선 효과는 별도의 성능 측정을 통해 검증해야 한다.

## 10. Experimental Evidence

### Hardware Setup

![ADC DMA Hardware Setup](images/01_Hardware_Setup.png)

### DMA Configuration

![DMA Configuration](images/02_DMA_Configuration.png)

### Debugging Result

![DMA Debug Result](images/03_Debug.png)

### Debugging Variables

| Variable | Description |
|---|---|
| averageValue | 10개 ADC 샘플 평균값 |
| dmaHalfCount | Half Transfer Callback 횟수 |
| dmaFullCount | Full Transfer Callback 횟수 |
| processCount | 데이터 블록 처리 횟수 |
| queueDropCount | Queue 전송 실패 횟수 |
| adcErrorCount | ADC 오류 횟수 |
| timeoutCount | Queue 수신 실패 횟수 |

### Hardware Demonstration

[Execution Video](images/04_Result.mp4)

## 11. Key Takeaways

- DMA를 이용하면 CPU의 반복적인 ADC Data Register 접근을 제거할 수 있다.
- Hardware Timer의 TRGO를 활용하여 주기적인 ADC 변환을 구성할 수 있다.
- Circular DMA를 활용하여 연속적인 블록 데이터 수집이 가능하다.
- Half Transfer와 Full Transfer Interrupt를 이용하여 두 버퍼 영역을 구분할 수 있다.
- Queue를 통해 DMA 데이터 블록의 복사본을 Task에 전달할 수 있다.
- 샘플링 속도를 10Hz에서 100Hz로 높이는 하드웨어 기반 수집 구조를 구현하였다.
- 데이터 블록 단위의 평균 연산을 통해 ADC 노이즈 영향을 줄일 수 있다.
- ADC 오류, Queue 전송 실패 및 수신 실패를 관리하는 데이터 수집 구조를 구성하였다.
- Timer, ADC, DMA, Interrupt 및 RTOS IPC를 하나의 시스템으로 통합하였다.

## 12. References

- FreeRTOS Kernel
- ARM CMSIS-RTOS V2
- STM32F429 Reference Manual
- STM32 HAL ADC Driver
- STM32 HAL DMA Driver
- [Technical Blog - LAB19](https://gyleemk1126.tistory.com/117)
