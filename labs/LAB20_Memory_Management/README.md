# LAB20. Stack & Heap Memory Management

## 1. Objective

FreeRTOS Task의 Stack 사용량과 동적 메모리 할당에 따른 Heap 사용량 변화를 측정한다.

Stack High Water Mark와 최소 잔여 Heap 크기를 확인하여 임베디드 시스템의 메모리 사용량을 분석하고, 적절한 메모리 크기를 설정하는 방법을 이해한다.

### Key Concepts

- Stack Memory
- Heap Memory
- Stack High Water Mark
- Dynamic Memory Allocation
- Memory Fragmentation
- Memory Optimization
- Runtime Memory Analysis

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
| Flash Memory | 2 MB |
| SRAM | 256 KB |
| Heap Scheme | heap_4 |

## 3. Requirements

| ID | Description |
|---|---|
| REQ-01 | Task별 Stack 공간 확인 |
| REQ-02 | 지역 배열 생성에 따른 Stack 사용량 변화 확인 |
| REQ-03 | Stack High Water Mark 측정 |
| REQ-04 | FreeRTOS의 잔여 Heap 크기 측정 |
| REQ-05 | 동적 메모리 할당 및 해제 |
| REQ-06 | 최소 잔여 Heap 크기 확인 |

## 4. System Architecture

### Stack Measurement Architecture

```mermaid
flowchart TD
    A[MemoryTask]
    B[Measure Stack High Water Mark]
    C[Call StackTest]
    D[Allocate Local Array - 256 Bytes]
    E[Return from StackTest]
    F[Measure Stack High Water Mark Again]
    G[Compare Minimum Free Stack]

    A --> B --> C --> D --> E --> F --> G
```

### Heap Measurement Architecture

```mermaid
flowchart TD
    A[MemoryTask]
    B[Measure Free Heap]
    C[pvPortMalloc - 1024 Bytes]
    D{Allocation Success?}
    E[Measure Heap After Allocation]
    F[vPortFree]
    G[Measure Heap After Free]
    H[Read Minimum Ever Free Heap]
    I[Red LED ON]
    J[Green LED ON]

    A --> B --> C --> E --> D
    D -->|Yes| F --> J --> G --> H
    D -->|No| I --> G
```

| Component | Description |
|---|---|
| MemoryTask | Stack 및 Heap 사용량 측정 |
| StackTest() | 지역 배열을 통한 Stack 사용량 증가 |
| FreeRTOS Heap | 동적 메모리 할당 및 해제 |
| Green LED | 메모리 할당 성공 표시 |
| Red LED | 메모리 할당 실패 표시 |
| Debugger | 메모리 측정값 확인 |

## 5. Task Configuration

| Parameter | Value |
|---|---|
| Task Name | memoryTask |
| Priority | osPriorityNormal |
| Initial Stack Size | 512 Words |
| Entry Function | StartMemoryTask |
| Allocation | Dynamic |

기존 GreenTask와 RedTask는 제거하고 MemoryTask를 생성한다.

defaultTask는 유지하며 불필요한 주변장치 기능은 메모리 비교에 영향을 줄이도록 비활성화하는 것을 권장한다.

## 6. Hardware & RTOS Configuration

### GPIO Configuration

| GPIO | Function |
|---|---|
| PG13 | Memory Allocation Success |
| PG14 | Memory Allocation Failure |

### FreeRTOS Configuration

| Parameter | Value |
|---|---|
| Memory Management Scheme | heap_4 |
| TOTAL_HEAP_SIZE | Existing Configuration |
| Dynamic Allocation | Enabled |
| Stack High Water Mark | Enabled |

```c
#define configSUPPORT_DYNAMIC_ALLOCATION 1
#define INCLUDE_uxTaskGetStackHighWaterMark 1
```

### Stack Size Configuration

STM32F429의 FreeRTOS 환경에서 StackType_t의 크기는 4 Bytes이다.

| Stack Size | Allocated Memory |
|---:|---:|
| 128 Words | 512 Bytes |
| 256 Words | 1024 Bytes |
| 512 Words | 2048 Bytes |
| 1024 Words | 4096 Bytes |

동적으로 생성된 Task의 Stack과 TCB는 FreeRTOS Heap에서 할당된다.

## 7. Implementation

### Header Files

```c
#include "FreeRTOS.h"
#include "task.h"
```

기존 CMSIS-RTOS V2 API와 함께 FreeRTOS Native API를 사용한다.

### Global Variables

```c
volatile uint32_t stackBefore = 0;
volatile uint32_t stackAfter = 0;

volatile uint32_t heapBefore = 0;
volatile uint32_t heapAfterAlloc = 0;
volatile uint32_t heapAfterFree = 0;
volatile uint32_t heapMinEver = 0;

volatile uint32_t heapAllocSuccess = 0;
```

| Variable | Description |
|---|---|
| stackBefore | StackTest 실행 전 최소 잔여 Stack |
| stackAfter | StackTest 실행 후 최소 잔여 Stack |
| heapBefore | 동적 할당 전 잔여 Heap |
| heapAfterAlloc | 동적 할당 후 잔여 Heap |
| heapAfterFree | 메모리 해제 후 잔여 Heap |
| heapMinEver | 실행 이후 최소 잔여 Heap |
| heapAllocSuccess | 동적 메모리 할당 성공 여부 |

### Stack Usage Test Function

```c
__attribute__((noinline))
void StackTest(void)
{
    volatile uint8_t buffer[256];

    for (uint32_t i = 0; i < 256; i++)
    {
        buffer[i] = 0x3C;
    }
}
```

| Configuration | Purpose |
|---|---|
| buffer[256] | 256 Bytes 지역 배열 생성 |
| volatile | 배열 접근 생략 방지 |
| noinline | 함수 인라인 최적화 방지 |

함수 실행 시 지역 배열의 Stack 공간이 사용되며 함수 종료 후 해당 공간은 다시 사용할 수 있다.

실제 Stack 사용량에는 지역 배열 외에도 함수 호출 정보와 컴파일러가 생성한 추가 데이터가 포함될 수 있다.

### MemoryTask

```c
void StartMemoryTask(void *argument)
{
    stackBefore =
        uxTaskGetStackHighWaterMark(NULL)
        * sizeof(StackType_t);

    StackTest();

    stackAfter =
        uxTaskGetStackHighWaterMark(NULL)
        * sizeof(StackType_t);

    heapBefore =
        xPortGetFreeHeapSize();

    void *ptr = pvPortMalloc(1024);

    heapAfterAlloc =
        xPortGetFreeHeapSize();

    if (ptr != NULL)
    {
        heapAllocSuccess = 1;

        vPortFree(ptr);

        HAL_GPIO_WritePin(
            GPIOG,
            GPIO_PIN_13,
            GPIO_PIN_SET
        );
    }
    else
    {
        HAL_GPIO_WritePin(
            GPIOG,
            GPIO_PIN_14,
            GPIO_PIN_SET
        );
    }

    heapAfterFree =
        xPortGetFreeHeapSize();

    heapMinEver =
        xPortGetMinimumEverFreeHeapSize();

    for (;;)
    {
        osDelay(1000);
    }
}
```

### Experiment 01. Stack High Water Mark Measurement

```c
stackBefore =
    uxTaskGetStackHighWaterMark(NULL)
    * sizeof(StackType_t);

StackTest();

stackAfter =
    uxTaskGetStackHighWaterMark(NULL)
    * sizeof(StackType_t);
```

uxTaskGetStackHighWaterMark(NULL)은 현재 실행 중인 Task의 최소 잔여 Stack 공간을 반환한다.

반환값은 Stack Word 단위이므로 sizeof(StackType_t)를 곱하여 Byte 단위로 변환한다.

```text
Expected Relationship:

stackAfter <= stackBefore
```

Stack High Water Mark는 과거 최대 Stack 사용 기록을 기반으로 하므로 함수가 반환되더라도 이전 값으로 복구되지 않는다.

이미 이전 실행 과정에서 더 많은 Stack을 사용한 기록이 있다면 StackTest 실행 후에도 측정값이 동일할 수 있다.

### Experiment 02. Stack Size Optimization

MemoryTask의 Stack Size를 변경하고 동일한 코드를 다시 실행한다.

| Parameter | Experiment A | Experiment B |
|---|---:|---:|
| Stack Size | 512 Words | 256 Words |
| Allocated Stack | 2048 Bytes | 1024 Bytes |
| Local Array | 256 Bytes | 256 Bytes |
| Allocated Stack Reduction | - | 50% |

첫 번째 실험의 최소 잔여 Stack 공간이 충분한지 확인한 후 Stack Size를 변경한다.

Stack 사용량과 안전 여유 공간을 고려하여 적절한 Task Stack 크기를 설정한다.

### Experiment 03. Dynamic Heap Allocation

```c
heapBefore = xPortGetFreeHeapSize();

void *ptr = pvPortMalloc(1024);

heapAfterAlloc = xPortGetFreeHeapSize();

if (ptr != NULL)
{
    vPortFree(ptr);
}

heapAfterFree = xPortGetFreeHeapSize();

heapMinEver =
    xPortGetMinimumEverFreeHeapSize();
```

1024 Bytes를 동적으로 할당하고, 메모리 할당 전후와 해제 이후의 잔여 Heap 크기를 비교한다.

실제 Heap 감소량에는 메모리 관리 정보 및 정렬을 위한 추가 공간이 포함될 수 있다.

## 8. Core RTOS Concepts

### Stack vs Heap

| Feature | Stack | Heap |
|---|---|---|
| Main Purpose | Local Variables / Function Calls | Dynamic Allocation |
| Management | Function Call / Return | Allocation / Free |
| RTOS Usage | Task-specific Stack | Dynamic RTOS Objects |
| Lifetime | Function or Task Lifetime | Until Released |
| Main Risk | Stack Overflow | Memory Leak / Fragmentation |

### Stack High Water Mark

Task가 생성된 이후 관찰된 최소 잔여 Stack 공간을 의미한다.

High Water Mark가 작을수록 과거 실행 중 Stack 공간을 많이 사용했다는 의미이다.

```text
Estimated Peak Stack Usage
= Allocated Stack - Stack High Water Mark
```

High Water Mark는 지금까지 관찰된 실행 경로의 결과이다.

아직 실행되지 않은 코드 경로 및 최악의 실행 조건까지 안전하다는 것을 보장하지 않는다.

### Dynamic Memory Allocation

```c
void *ptr = pvPortMalloc(1024);
```

FreeRTOS Heap에서 메모리를 동적으로 할당한다.

```c
vPortFree(ptr);
```

할당된 메모리를 반환하여 이후 다른 객체가 사용할 수 있도록 한다.

메모리 할당 성공 여부를 확인한 뒤 사용하거나 해제해야 한다.

### Heap Management Schemes

| Scheme | Description |
|---|---|
| heap_1 | Allocation Only |
| heap_2 | Allocation and Free without Adjacent Block Coalescing |
| heap_3 | Standard C malloc() and free() |
| heap_4 | Allocation and Free with Adjacent Block Coalescing |
| heap_5 | Multiple Non-contiguous Memory Regions |

본 실습에서는 인접한 빈 메모리 블록을 병합할 수 있는 heap_4를 사용한다.

### Memory Fragmentation

메모리 할당 및 해제가 반복되면서 빈 공간이 작은 블록으로 나뉘는 현상이다.

전체 잔여 Heap 크기가 충분하더라도 연속된 메모리 공간이 부족하면 할당에 실패할 수 있다.

heap_4는 인접한 빈 블록을 병합하여 Fragmentation을 완화하지만 모든 Fragmentation을 제거하는 것은 아니다.

### Core API

| API | Description |
|---|---|
| uxTaskGetStackHighWaterMark() | 최소 잔여 Stack 측정 (Words) |
| osThreadGetStackSpace() | 최소 잔여 Stack 측정 (Bytes) |
| pvPortMalloc() | FreeRTOS Heap 메모리 할당 |
| vPortFree() | 동적 메모리 해제 |
| xPortGetFreeHeapSize() | 현재 잔여 Heap 크기 |
| xPortGetMinimumEverFreeHeapSize() | 역대 최소 잔여 Heap 크기 |

## 9. Experimental Comparison

### Stack Allocation Comparison

| Metric | Before Optimization | After Optimization |
|---|---:|---:|
| Configured Stack | 512 Words | 256 Words |
| Allocated Stack | 2048 Bytes | 1024 Bytes |
| Local Test Array | 256 Bytes | 256 Bytes |
| Allocated Stack Reduction | - | 1024 Bytes |
| Reduction Rate | - | 50% |

```text
Memory Reduction
= 2048 - 1024
= 1024 Bytes

Reduction Rate
= (1024 / 2048) × 100
= 50%
```

이는 설정된 Task Stack 할당량의 감소율이며, 실제 시스템의 전체 메모리 사용량 감소율과는 구분된다.

### Stack Measurement

| Metric | 512 Words | 256 Words |
|---|---|---|
| Stack Before | TBD | TBD |
| Stack After | TBD | TBD |
| Estimated Peak Stack Usage | TBD | TBD |
| Safety Margin | TBD | TBD |

### Expected Heap Behavior

| Measurement | Expected Behavior |
|---|---|
| heapBefore | 초기 잔여 Heap 확인 |
| heapAfterAlloc | 메모리 할당 성공 시 감소 |
| heapAfterFree | 다른 할당 및 해제가 없다면 기존 값으로 복구 |
| heapMinEver | 과거 최소값 유지 |
| heapAllocSuccess | 할당 성공 시 1 |

### Memory Analysis

```text
Heap Allocation Cost
= heapBefore - heapAfterAlloc

Recovered Heap
= heapAfterFree - heapAfterAlloc

Heap Difference After Free
= heapBefore - heapAfterFree
```

정상적으로 메모리가 할당 및 해제되고 다른 Task의 메모리 사용량에 변화가 없다면 Heap Difference After Free는 0에 가까워야 한다.

## 10. Experimental Evidence

### Experiment 01. Stack High Water Mark

![Stack High Water Mark](images/01_Stack_Measurement.png)

### Experiment 02. Stack Size Comparison

![Stack Size Comparison](images/02_Stack_Optimization.png)

### Experiment 03. Heap Allocation & Free

![Heap Memory Debug Result](images/03_Heap_Measurement.png)

### Debugging Variables

| Variable | Unit |
|---|---|
| stackBefore | Bytes |
| stackAfter | Bytes |
| heapBefore | Bytes |
| heapAfterAlloc | Bytes |
| heapAfterFree | Bytes |
| heapMinEver | Bytes |
| heapAllocSuccess | Flag |

### Expected LED Behavior

| Condition | LED |
|---|---|
| Memory Allocation Success | Green LED ON |
| Memory Allocation Failure | Red LED ON |

### Measurement Results

| Metric | Measured Value |
|---|---|
| Stack Before | TBD |
| Stack After | TBD |
| Heap Before | TBD |
| Heap After Allocation | TBD |
| Heap After Free | TBD |
| Minimum Ever Free Heap | TBD |

실제 디버깅 측정값을 기록하여 메모리 사용량과 최적화 가능성을 분석한다.

## 11. Key Takeaways

- FreeRTOS Task는 각각 독립적인 Stack 공간을 사용한다.
- Stack High Water Mark를 활용하여 Task의 과거 최대 Stack 사용량을 분석할 수 있다.
- 지역 배열 및 함수 호출은 Task의 Stack 사용량에 영향을 준다.
- Stack 크기를 적절하게 설정하여 불필요한 메모리 할당을 줄일 수 있다.
- pvPortMalloc()과 vPortFree()를 활용하여 FreeRTOS Heap 메모리를 관리할 수 있다.
- xPortGetFreeHeapSize()를 통해 현재 잔여 Heap을 확인할 수 있다.
- 최소 잔여 Heap은 메모리를 해제하더라도 이전 값으로 복구되지 않는다.
- heap_4는 인접 빈 메모리 블록을 병합하여 Fragmentation을 완화한다.
- 임베디드 시스템의 안정성을 확보하기 위해서는 Stack 및 Heap의 사용량을 지속적으로 분석하고 충분한 메모리 여유를 확보해야 한다.

## 12. References

- FreeRTOS Kernel
- FreeRTOS Memory Management
- FreeRTOS Task Stack Utilities
- ARM CMSIS-RTOS V2
- [Technical Blog - LAB20](https://gyleemk1126.tistory.com/118)
