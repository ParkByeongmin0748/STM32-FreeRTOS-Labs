# LAB 02. Task State & Lifecycle

## 1. Objective

FreeRTOS의 Task 상태 및 상태 전이 과정을 이해하고,
특정 Task의 실행 중단 및 재개 기능을 구현한다.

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
| REQ-01 | GreenTask, RedTask, ControlTask 생성 |
| REQ-02 | Green LED를 500ms마다 반전 |
| REQ-03 | Red LED를 1000ms마다 반전 |
| REQ-04 | GreenTask를 5초 간격으로 중단 및 재개 |
| REQ-05 | GreenTask 중단 중에도 RedTask 독립 실행 |

## 4. System Architecture

```mermaid
flowchart TD
    CPU["Cortex-M4 CPU"] --> S["FreeRTOS Scheduler"]
    S --> G["GreenTask"]
    S --> R["RedTask"]
    S --> C["ControlTask"]
    G --> LED1["PG13 / 500ms"]
    R --> LED2["PG14 / 1000ms"]
    C -. Suspend / Resume .-> G
    style G fill:#16a34a,color:#fff
    style R fill:#dc2626,color:#fff
    style C fill:#2563eb,color:#fff
```

## 5. Task Configuration

| Parameter | GreenTask | RedTask | ControlTask |
|---|---|---|---|
| Priority | Normal | Normal | Normal |
| Stack Size | 512 Bytes | 512 Bytes | 512 Bytes |
| Allocation | Dynamic | Dynamic | Dynamic |
| Delay | 500ms | 1000ms | 5000ms |

## 6. Task State Diagram

```mermaid
stateDiagram-v2
    Ready --> Running : Dispatch
    Running --> Ready : Preemption
    Running --> Blocked : osDelay
    Blocked --> Ready : Timeout
    Running --> Suspended : Suspend
    Ready --> Suspended : Suspend
    Blocked --> Suspended : Suspend
    Suspended --> Ready : Resume
```

## 7. Implementation

### 7.1 GreenTask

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

### 7.2 RedTask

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

### 7.3 ControlTask

```c
void StartControlTask(void *argument)
{
    for (;;)
    {
        osDelay(5000);

        osThreadSuspend(greenTaskHandle);

        osDelay(5000);

        osThreadResume(greenTaskHandle);
    }
}
```

## 8. Core RTOS Concepts

| State | Description |
|---|---|
| Running | CPU에서 실행 중인 상태 |
| Ready | CPU 할당을 기다리는 상태 |
| Blocked | 시간 또는 이벤트를 기다리는 상태 |
| Suspended | 명시적으로 실행이 중단된 상태 |

### Core APIs

| API | Description |
|---|---|
| osThreadSuspend() | 특정 Task 실행 중단 |
| osThreadResume() | 중단된 Task 실행 재개 |
| osDelay() | 현재 Task를 Blocked 상태로 전환 |

## 9. Expected Results

| Time | GreenTask | RedTask |
|---|---|---|
| 0-5s | Active | Active |
| 5-10s | Suspended | Active |
| 10-15s | Active | Active |
| 15-20s | Suspended | Active |

Task가 Suspended 상태로 전환되더라도
LED는 마지막 GPIO 출력 상태를 유지한다.

## 10. Troubleshooting

### RTOS Scheduler Initialization

- Problem: LED가 점멸하지 않는 현상
- Suspected Cause: RTOS 초기화 및 Scheduler 시작 코드 누락
- Solution: osKernelInitialize() 및 osKernelStart() 추가
- Verification: 재실행 결과 확인 필요

## 11. Experimental Evidence

### Task Configuration

![Task Configuration](images/01_task_configuration.png)

### Build Result

![Build Result](images/02_build_result.png)

### Execution Result

https://github.com/user-attachments/assets/b1633ffb-72f6-4bab-b58f-b013c7ae98ae



## 12. Key Takeaways

- FreeRTOS Task State 및 Lifecycle
- Task State Transition
- Task Handle 기반 실행 제어
- Suspend와 Blocked 상태의 차이
- 독립적인 Task 실행 및 제어
- RTOS Kernel 초기화 및 Scheduler 시작

## 13. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
| [LAB02](labs/LAB02_Task_States) | Task State & Lifecycle | Completed |
