---
author: muioo
title: "【stm32】Bootloader问题解决方案"
date: 2026-12-01
description: "Bootloader跳转后App死循环的根因分析与修复方案"
tags: ["STM32", "嵌入式"]
categories: ["嵌入式"]
---

## Bootloader 跳转后 App 死循环修复

### 问题描述

**现象：** bootloader 烧录后 OLED 正常显示，再烧录 OTA_TEST 后 OLED 不亮。

**调试过程：**
1. 在 bootloader 工程调试，程序执行到 `Boot_JumpToApp`，`sp` 和 `pc` 值正常：
   - `sp = 0x200007EB`（SRAM 范围内）
   - `pc = 0x08004189`（App 区内，Thumb 地址）
2. 切换到 OTA_TEST 工程调试，程序卡在 `HAL_GetTick()` → `uwTick` 永远为 0 → 所有 HAL 超时函数死循环。

### 根因分析

bootloader 跳转前调用了 `__disable_irq()`，设置了 `PRIMASK = 1`（关闭全局中断）：

```c
/* bootloader/System/boot_jump.c - Boot_JumpToApp() */
void Boot_JumpToApp(uint32_t app_addr)
{
    /* ... */
    __disable_irq();          /* ← 关闭全局中断，PRIMASK = 1 */
    /* 清除所有 NVIC 中断挂起位 */
    NVIC->ICER[0] = 0xFFFFFFFF;
    NVIC->ICPR[0] = 0xFFFFFFFF;
    /* ... */
    __set_MSP(sp);
    entry();                  /* 跳转到 App，但 PRIMASK 仍为 1 */
}
```

跳转到 OTA_TEST 后，`HAL_Init()` 配置了 SysTick 但**不会清除 PRIMASK**：

```c
/* HAL_Init() 内部调用 HAL_InitTick() → SysTick_Config() */
SysTick->CTRL = SysTick_CTRL_CLKSOURCE_Msk |
                SysTick_CTRL_TICKINT_Msk   |  /* SysTick 中断已使能 */
                SysTick_CTRL_ENABLE_Msk;
/* 但 PRIMASK = 1，SysTick 中断被全局屏蔽，永远不会触发 */
```

导致 `SysTick_Handler` 中断服务函数从未执行，`uwTick` 永远为 0：

```c
/* stm32f1xx_hal.c - HAL_GetTick() */
__weak uint32_t HAL_GetTick(void)
{
    return uwTick;  /* ← uwTick 永远为 0，HAL_Delay 死循环 */
}
```

### 修复方案

在 OTA_TEST 的 `HAL_Init()` 之后添加 `__enable_irq()`，清除 bootloader 设置的 PRIMASK：

**文件：** `Core/Src/main.c`

```diff
  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */
+ /* bootloader跳转前调用了__disable_irq()关闭全局中断，此处必须重新开启，
+    否则SysTick中断不触发，HAL_GetTick()永远返回0，HAL_Delay/HAL_TIMEOUT死循环 */
+ __enable_irq();
  /* USER CODE END Init */
```

对应代码位置（`Core/Src/main.c` 第 153-159 行）：

```c
  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */
  /* bootloader跳转前调用了__disable_irq()关闭全局中断，此处必须重新开启，
     否则SysTick中断不触发，HAL_GetTick()永远返回0，HAL_Delay/HAL_TIMEOUT死循环 */
  __enable_irq();
  /* USER CODE END Init */
```

### 影响范围

- **修改文件：** `Core/Src/main.c`（仅 1 处，新增 2 行代码 + 2 行注释）
- **不影响：** 正常上电启动（复位后 PRIMASK 默认为 0，`__enable_irq()` 无副作用）
- **适用场景：** 任何通过 bootloader 跳转到 App 的场景都需要在 App 开头调用 `__enable_irq()`

### 验证

1. 烧录 bootloader 到 `0x08000000`
2. 烧录 OTA_TEST 到 `0x08004000`
3. 上电后 OLED 显示 `Hello World`（App 正常运行）
4. 串口发送数据，OLED 正确显示
