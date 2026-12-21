# LAB 03. Priority-based Preemptive Scheduling

## 1. Objective

서로 다른 우선순위를 가진 Task를 생성하고,
FreeRTOS의 선점형 스케줄링 동작을 이해한다.

높은 우선순위 Task의 CPU 점유에 따른
Starvation 발생 조건과 해결 방법을 학습한다.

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
| REQ-01 | 서로 다른 우선순위의 LED 제어 Task 생성 |
| REQ-02 | GreenTask의 우선순위를 High로 설정 |
| REQ-03 | RedTask의 우선순위를 Low로 설정 |
| REQ-04 | 선점형 스케줄링 동작 이해 |
| REQ-05 | Blocking Delay 유무에 따른 동작 비교 |
| REQ-06 | CPU Starvation 재현 및 해결 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU["Cortex-M4 CPU"] --> S["FreeRTOS Scheduler"]
    S --> G["GreenTask - High Priority"]
    S --> R["RedTask - Low Priority"]
    G --> LED1["PG13 / 500ms"]
    R --> LED2["PG14 / 1000ms"]
    style G fill:#16a34a,color:#fff
    style R fill:#dc2626,color:#fff
```

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Priority | osPriorityHigh | osPriorityLow |
| Stack Size | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic |
| Delay | 500ms | 1000ms |

### GreenTask Priority

![GreenTask Priority](images/01_greenTask_Priority.png)

### RedTask Priority

![RedTask Priority](images/02_redTask_Priority.png)

## 6. Implementation

### Experiment 01. Blocking Delay

**GreenTask**

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        osDelay(500);
    }
}
```

**RedTask**

```c
void StartRedTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);
        osDelay(1000);
    }
}
```

높은 우선순위의 GreenTask가 Blocked 상태로
전환되면 낮은 우선순위의 RedTask도 실행할 수 있다.

### Experiment 02. CPU Starvation

```c
void StartGreenTask(void *argument)
{
    for (;;)
    {
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_13,
                          GPIO_PIN_SET);
    }
}
```

높은 우선순위의 Task가 지속적으로 CPU를 점유하면
낮은 우선순위의 Task는 실행 기회를 얻지 못한다.

### Experiment 03. Starvation Recovery

GreenTask에 osDelay(500)를 다시 추가하여
낮은 우선순위의 Task가 실행될 수 있도록 한다.

## 7. FreeRTOS Configuration

```c
#define configUSE_PREEMPTION 1
```

선점형 스케줄링을 활성화한다.

높은 우선순위의 Task가 Ready 상태가 되면
낮은 우선순위의 Task를 선점할 수 있다.

## 8. Core RTOS Concepts

| Concept | Description |
|---|---|
| Task Priority | Task의 실행 우선순위 |
| Preemption | 높은 우선순위 Task의 CPU 선점 |
| Starvation | 낮은 우선순위 Task의 실행 기회 부족 |
| Blocking Delay | 대기 중 CPU 사용권 반환 |

## 9. Expected Results

| Experiment | GreenTask | RedTask |
|---|---|---|
| Blocking Delay | 정상 점멸 | 정상 점멸 |
| CPU Starvation | 계속 켜짐 | 실행되지 않음 |
| Recovery | 정상 점멸 | 정상 점멸 |

## 10. Experimental Evidence

### Execution Result





https://github.com/user-attachments/assets/fb449206-265b-409b-9eb4-de134f0f9990





## 11. Key Takeaways

- Priority-based Scheduling
- Preemptive Scheduling
- CPU Starvation
- Blocking Delay
- Task Priority Configuration

## 12. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
