# LAB 05. Periodic Task & Tick Management

## 1. Objective

주기적으로 실행되는 Task를 구현하고,
osDelay()와 osDelayUntil()의 동작 차이를 이해한다.

Task 내부 작업 시간에 따른 Timing Drift의 발생 원인과
절대 시간 기반 주기 제어 방식을 확인한다.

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
| REQ-01 | 동일한 우선순위의 Task 2개 생성 |
| REQ-02 | osDelay() 기반 주기적 Task 구현 |
| REQ-03 | osDelayUntil() 기반 주기적 Task 구현 |
| REQ-04 | 두 Task에 동일한 모의 작업 시간 부여 |
| REQ-05 | 작업 시간에 따른 Timing Drift 비교 |
| REQ-06 | LED를 활용한 실행 주기 차이 확인 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU[Cortex-M4 CPU] --> Scheduler[FreeRTOS Scheduler]
    Tick[SysTick - 1000Hz] --> Scheduler
    Scheduler --> Green[GreenTask - Normal]
    Scheduler --> Red[RedTask - Normal]
    Green --> Relative[Relative Delay - osDelay]
    Red --> Absolute[Absolute Delay - osDelayUntil]
    Relative --> LED1[PG13 Green LED]
    Absolute --> LED2[PG14 Red LED]
```

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Priority | osPriorityNormal | osPriorityNormal |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| GPIO | PG13 | PG14 |
| Target Period | 1000 ms | 1000 ms |
| Simulated Work Time | 200 ms | 200 ms |
| Delay Method | osDelay() | osDelayUntil() |

## 6. FreeRTOS Configuration

```c
#define configUSE_PREEMPTION    1
#define configUSE_TIME_SLICING  1
#define configTICK_RATE_HZ      ((TickType_t)1000)
```

RTOS Tick Rate는 1000Hz로 설정하며,
1 Tick은 1ms에 해당한다.

## 7. Implementation

### Experiment 01. Periodic Execution without Workload

#### GreenTask

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);

        osDelay(1000);
    }
}
```

#### RedTask

```c
void StartRedTask(void *argument)
{
    uint32_t nextWakeTime = osKernelGetTickCount();

    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);

        nextWakeTime += 1000;

        osDelayUntil(nextWakeTime);
    }
}
```

별도의 작업 시간이 거의 없는 환경에서는
두 LED 모두 약 1000ms마다 반전된다.

### Experiment 02. Periodic Execution with Simulated Workload

#### GreenTask

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);

        osDelay(200);

        osDelay(1000);
    }
}
```

#### RedTask

```c
void StartRedTask(void *argument)
{
    uint32_t nextWakeTime = osKernelGetTickCount();

    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);

        osDelay(200);

        nextWakeTime += 1000;

        osDelayUntil(nextWakeTime);
    }
}
```

osDelay(200)을 활용하여 200ms의 작업 시간을 모의한다.
이는 실제 CPU 연산 부하를 발생시키는 코드는 아니다.

GreenTask는 작업 완료 후 1000ms를 추가로 대기하지만,
RedTask는 다음 목표 Tick까지 남은 시간만 대기한다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Periodic Task | 일정한 주기로 실행되는 Task |
| RTOS Tick | 커널의 시간 관리 기준 |
| Relative Delay | 현재 시점을 기준으로 대기 |
| Absolute Delay | 지정된 Tick 시점까지 대기 |
| Timing Drift | 반복 실행에 따른 누적 시간 오차 |
| Jitter | 실제 실행 시점의 시간 변동 |

### osDelay() vs osDelayUntil()

| Parameter | osDelay() | osDelayUntil() |
|---|---|---|
| Time Reference | Relative | Absolute |
| Blocking State | Yes | Yes (Future Wake Time) |
| Work Time Compensation | No | Yes |
| Timing Drift | Possible | Reduced |
| Periodic Control | Limited | Suitable |

osDelayUntil()은 누적 시간 오차를 줄이는 데
유리하지만 스케줄링 지연 및 인터럽트에 의한
Jitter까지 제거하는 것은 아니다.

## 9. Experimental Comparison

| Experiment | GreenTask | RedTask |
|---|---|---|
| 01 | Approximately 1000 ms | Approximately 1000 ms |
| 02 | Approximately 1200 ms | Approximately 1000 ms |

### Expected Timing Drift

| Cycle | GreenTask | RedTask | Difference |
|---|---|---|---|
| 1 | 1.2 s | 1.0 s | 0.2 s |
| 5 | 6.0 s | 5.0 s | 1.0 s |
| 10 | 12.0 s | 10.0 s | 2.0 s |
| 20 | 24.0 s | 20.0 s | 4.0 s |

위 수치는 이상적인 실행 환경을 가정한 이론값이다.

## 10. Experimental Evidence
- Experiment 01: Periodic Execution without Workload

LED가 같이 깜빡이는 것을 확인할 수 있다.

https://github.com/user-attachments/assets/93931e21-5f5f-47a3-9c33-e76b968b2847



- Experiment 02: Periodic Execution with Simulated Workload

Timing Drift가 생겨서 누적 시간 오차가 커진다.

https://github.com/user-attachments/assets/4e7439a6-56b4-47b9-890c-2c40197a7e29

## 11. Key Takeaways

- Periodic Task Scheduling
- RTOS Tick Management
- Relative and Absolute Delay
- Timing Drift and Jitter
- Time-based Task Control
- Real-Time Scheduling Fundamentals

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [LAB05 Technical Blog](https://gyleemk1126.tistory.com/103)

