LAB03에서는 서로 다른 우선순위를 가진 Task의 실행 방식을 확인했다. LAB04에서는 동일한 우선순위의 Task가 CPU 사용권을 어떻게 나누어 사용하는지 실습한다.

1. 실습 목표
동일한 우선순위를 가진 Task를 생성하고, Time Slicing 활성화 여부에 따른 스케줄링 동작 차이를 확인한다.

핵심 학습 기술

Round Robin Scheduling (라운드 로빈 스케줄링)

Time Slicing (시분할)

Time Quantum (시간 할당량)

Context Switching (문맥 교환)

Cooperative Yield (자발적 CPU 양보)

2. 요구사항
ID	요구사항
REQ-01
동일한 우선순위의 Task 2개 생성
REQ-02
두 Task를 Blocked 상태로 전환하지 않고 실행
REQ-03
Time Slicing 활성화 시 CPU 분배 확인
REQ-04
Time Slicing 비활성화 시 동작 차이 확인
REQ-05
osThreadYield()를 통한 CPU 사용권 양보
REQ-06
각 Task의 반복 실행 횟수를 비교
3. 시스템 설계
두 Task의 우선순위는 동일하게 설정한다. Scheduler는 Time Slicing을 통해 동일한 우선순위의 실행 가능한 Task에 CPU 사용권을 순차적으로 할당한다.

4. Round Robin과 Time Slicing
Round Robin은 동일한 우선순위의 Task가 순환하면서 실행되는 스케줄링 방식이다.

Time Slicing은 실행 시간을 일정한 단위로 나누어 Task에 CPU 사용권을 할당하는 방식이다.




현재 RTOS Tick Rate는 1000Hz이므로 Tick 간격은 1ms이다.

5. 프로젝트 생성
STM32CubeMX에서 LAB01 프로젝트를 재사용한다.

File → Open Project → LAB01_Multitasking.ioc

File → Save Project As

항목	설정값
Project Name
LAB04_Round_Robin
Project Path
C:\STM32\LAB04_Round_Robin
Toolchain / IDE
STM32CubeIDE
Interface
CMSIS_V2
6. Task 설정
FreeRTOS → Tasks and Queues

Parameter	greenTask	redTask
Priority
osPriorityNormal
osPriorityNormal
Stack Size
128 Words
128 Words
Entry Function
StartGreenTask
StartRedTask
Allocation
Dynamic
Dynamic
기존 defaultTask는 유지하되 우선순위를 Low로 설정한다. 

FreeRTOS 설정
FreeRTOS → Config parameters

Parameter	Value
USE_PREEMPTION
Enabled
USE_TIME_SLICING
Enabled
TICK_RATE_HZ
1000
코드 생성 후 FreeRTOSConfig.h에서 설정을 확인한다.

#define configUSE_PREEMPTION  1
#define configUSE_TIME_SLICING 1
7. 코드 구현
Experiment 01. Time Slicing 활성화
이번에는 osDelay()를 사용하지 않고 두 Task가 지속적으로 실행되도록 한다.



전역 변수 선언

main.c의 USER CODE BEGIN PV 영역에 추가한다.

volatile uint32_t greenCount = 0;
volatile uint32_t redCount = 0;
GreenTask

void StartGreenTask(void *argument)
{
    for (;;)
    {
        greenCount++;

        if (greenCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);
        }
    }
}
RedTask

void StartRedTask(void *argument)
{
    for (;;)
    {
        redCount++;

        if (redCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);
        }
    }
}
두 Task 모두 무한 반복문을 실행하지만 Time Slicing이 활성화되어 있으므로 두 Task에 CPU 사용권이 분배된다.

LED의 반전 속도는 반복문 실행 속도에 따라 결정된다.

Experiment 02. Time Slicing 비활성화
FreeRTOSConfig.h에서 다음 설정을 변경한다.

#define configUSE_TIME_SLICING 0


나머지 코드는 Experiment 01과 동일하게 유지한다.

Tick에 의한 동일 우선순위 Task의 자동 순환 실행이 비활성화된다. 따라서 CPU 사용권을 양보하지 않는 Task가 계속 실행될 수 있다.

한쪽만 LED가 깜빡인다.

Experiment 03. Yield를 통한 CPU 사용권 양보
Time Slicing을 비활성화한 상태에서 두 Task에 osThreadYield()를 추가한다.

GreenTask

void StartGreenTask(void *argument)
{
    for (;;)
    {
        greenCount++;

        if (greenCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_13);

            osThreadYield();
        }
    }
}
RedTask

void StartRedTask(void *argument)
{
    for (;;)
    {
        redCount++;

        if (redCount % 1000000 == 0)
        {
            HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_14);

            osThreadYield();
        }
    }
}
osThreadYield()는 현재 실행 중인 Task가 CPU 사용권을 자발적으로 양보하는 함수

Time Slicing이 비활성화되어 있어도 Task가 명시적으로 CPU 사용권을 양보하므로 두 Task가 번갈아 실행될 수 있다.

8. 실행 결과

실험	Time Slicing	Yeild	실행 결과
Experiment 01
ON
X
두 Task 실행
Experiment 02
OFF
X
한 Task가 CPU를 지속 점유할 수 있음
Experiment 03
OFF
O
두 Task 순환 실행
9. 핵심 API 및 설정 분석
1. configUSE_TIME_SLICING
동일한 우선순위의 Task에 대한 Tick 기반 시분할 스케줄링을 설정하는 매크로이다. 기본값이 1이므로 사용안하고 싶을 때는 명시적으로 작성.

#define configUSE_TIME_SLICING 1
2. osThreadYield()
현재 Task가 다른 동일 우선순위의 실행 가능한 Task에 CPU 사용권을 양보하는 함수이다.

osThreadYield();
3. osDelay()와 osThreadYield()의 차이
구분osDelay()osThreadYield()
구분	osDelay	osThreadYield()
CPU 사용권 양보
O
O
Blocked 상태 전환
O (양수 지연)
X
시간 대기
O
X
낮은 우선순위 Task 실행 기회
제공 가능
일반적으로 제공하지 않음
주요 목적
시간 및 주기 관리
동일 우선순위 Task에 실행 기회 제공
4. volatile
volatile uint32_t greenCount = 0;
컴파일러가 해당 변수에 대한 접근을 임의로 생략하는 등의 최적화를 제한하기 위해 사용한다. volatile 자체가 동기화나 원자성을 보장하는 것은 아니다.
