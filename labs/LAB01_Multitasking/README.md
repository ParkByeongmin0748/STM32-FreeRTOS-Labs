# LAB 01. Task Creation & Multitasking

## 1. Objective

FreeRTOS 기반의 독립적인 Task를 생성하고,
Scheduler를 활용한 멀티태스킹 동작을 검증한다.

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
| REQ-01 | 독립적인 LED 제어 Task 2개 생성 |
| REQ-02 | Green LED를 500ms 간격으로 반전 |
| REQ-03 | Red LED를 1000ms 간격으로 반전 |
| REQ-04 | 동일한 Task Priority 설정 |
| REQ-05 | Blocking Delay를 통한 CPU 사용권 반환 |

## 4. System Architecture

```mermaid
graph TD
    CPU["Cortex-M4 CPU"]
    CPU --> Scheduler["FreeRTOS Scheduler"]
    Scheduler --> Green["GreenTask"]
    Scheduler --> Red["RedTask"]
    Green --> LD3["PG13 / 500ms"]
    Red --> LD4["PG14 / 1000ms"]
```

## 5. Task Configuration

| Parameter | GreenTask | RedTask |
|---|---|---|
| Task Name | greenTask | redTask |
| Priority | Normal | Normal |
| Stack Size | 512 Bytes | 512 Bytes |
| Entry Function | StartGreenTask | StartRedTask |
| Allocation | Dynamic | Dynamic |

기존 defaultTask는 시스템 초기화를 위해 유지하였다.

## 6. Implementation

### 6.1 GreenTask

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

### 6.2 RedTask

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

### 6.3 Task Creation

```c
greenTaskHandle = osThreadNew(
    StartGreenTask,
    NULL,
    &greenTask_attributes
);

redTaskHandle = osThreadNew(
    StartRedTask,
    NULL,
    &redTask_attributes
);

osKernelStart();
```

## 7. Core RTOS Concepts

| Concept | Description |
|---|---|
| Task | 독립적인 실행 단위 |
| Task Handle | Task 식별 및 제어 |
| Task Attributes | 이름, Stack, Priority 설정 |
| Scheduler | 실행 가능한 Task 선택 |
| Blocking Delay | 대기 중 CPU 사용권 반환 |
| Multitasking | 단일 CPU에서 여러 Task 관리 |

## 8. Test Results

| Test ID | Test Case | Result |
|---|---|---|
| TC-01 | Task 생성 | PASS |
| TC-02 | Green LED 제어 | PASS |
| TC-03 | Red LED 제어 | PASS |
| TC-04 | 멀티태스킹 동작 | PASS |

### Expected Timing

| Parameter | Green LED | Red LED |
|---|---|---|
| Toggle Interval | 500 ms | 1000 ms |
| Blink Period | 1000 ms | 2000 ms |
| Frequency | 1 Hz | 0.5 Hz |

두 LED의 동작을 육안으로 확인하였다.
정밀한 실행 주기 측정은 추후 실습에서 수행한다.

## 9. Experimental Evidence

### Task Configuration

![Task Configuration](images/01_task_configuration.png)

### Build Result

![Build Result](images/02_build_result.png)

### Execution Result

https://github.com/user-attachments/assets/d36aa045-1719-4cc7-b533-c99b8e974919



## 10. Key Takeaways

- CMSIS-RTOS V2 기반 Task 생성
- Task별 독립적인 Stack 할당
- Task Handle 및 Attributes 이해
- Scheduler 기반 멀티태스킹
- Blocking Delay를 활용한 CPU 사용권 반환

## 11. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
