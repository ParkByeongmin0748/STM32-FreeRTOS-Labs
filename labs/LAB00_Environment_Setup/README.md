# LAB 00. Development Environment Setup

## 1. Objective

STM32F429I-DISC1 기반 FreeRTOS 개발 환경을 구축하고
기본 태스크 실행 및 GPIO 제어를 검증한다.

## 2. Development Environment

| Component | Specification |
|---|---|
| Board | STM32F429I-DISC1 |
| MCU | STM32F429ZIT6 |
| Architecture | ARM Cortex-M4F |
| IDE | STM32CubeIDE 2.3.0 |
| Configuration Tool | STM32CubeMX |
| RTOS | FreeRTOS |
| Interface | CMSIS-RTOS V2 |
| Language | C |
| Compiler | ARM GNU GCC |
| Debugger | ST-LINK / GDB |

## 3. System Configuration

| Parameter | Value |
|---|---|
| Clock Source | HSE (8 MHz) |
| CPU Clock | 72 MHz |
| Debug Interface | Serial Wire |
| HAL Timebase | TIM6 |
| RTOS Timebase | SysTick |
| RTOS Tick Rate | 1000 Hz |
| Scheduling | Preemptive |
| GPIO | PG13, PG14 |
| GPIO Mode | Output Push Pull |

## 4. Implementation

FreeRTOS Default Task에서 GPIO 출력 상태를
반전하여 LED 점멸을 구현하였다.

```c
for (;;)
{
    HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
    osDelay(500);
}
```

- HAL_GPIO_TogglePin(): GPIO 출력 상태 반전
- osDelay(): 현재 태스크를 Blocked 상태로 전환
- 500 Tick 지연 (Tick Rate: 1000 Hz)

## 5. Test Results

| Test Case | Result |
|---|---|
| Project Generation | PASS |
| Build | PASS |
| Build Errors | 0 |
| Build Warnings | 0 |
| Firmware Execution | PASS |
| LED Blinking | PASS |

초록색 LED가 약 500ms 간격으로 반전되는 것을 확인하였다.

## 6. Experimental Evidence

### SYS Configuration
![SYS](images/02_sys_config.png)

### GPIO Configuration
![GPIO](images/03_gpio_config.png)

### Clock Configuration
![Clock](images/04_clock_config.png)

### FreeRTOS Configuration
![FreeRTOS](images/05_freertos_config.png)

### Build Result
![Build](images/06_build_result.png)

### Execution Result
https://github.com/user-attachments/assets/2c6679d4-4853-4149-89c0-d9ef2de5167b



## 7. Troubleshooting

### Previous Firmware Execution

- Problem: 이전 프로젝트의 LED 동작이 계속 실행됨
- Cause: 기존 펌웨어가 MCU의 Flash Memory에 저장되어 있음
- Solution: 새로운 펌웨어를 다운로드하여 기존 프로그램을 덮어씀

## 8. Key Takeaways

- STM32 개발 환경 구축
- FreeRTOS Kernel 초기화 및 태스크 실행
- CMSIS-RTOS API 활용
- HAL과 RTOS Timebase 분리
- GPIO 기반 하드웨어 제어
- Flash Programming 및 Debugging

## 9. References

- [FreeRTOS](https://www.freertos.org/)
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)
