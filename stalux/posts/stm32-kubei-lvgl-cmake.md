---
title: STM32 酷贝手持终端：从 Keil 到 CMake + LVGL v9.6 的完整改造
abbrlink: stm32-kubei-lvgl-cmake
date: "2026-11-27 20:00:00"
updated: "2026-11-27 20:00:00"
tags:
    - STM32
    - LVGL
    - CMake
    - 嵌入式
categories:
    - 技术
desc: 一台 48K RAM 的 STM32F103 手持终端，先把 Keil 工程迁到 CMake，再塞进 LVGL v9.6 做成功能机界面，最后加了计算器、贪吃蛇和设备设置。记录过程中踩过的内存、键码、返回栈和蜂鸣器坑。
---

## 背景

手里有一台 Counect（酷贝）手持终端，主控是 **STM32F103VCT6**（LQFP100，256K FLASH / 48K RAM，无 FPU），外设比较齐全：

- 2.4 寸 ILI9327 彩屏，FSMC 16 位并口，320×240 横屏
- TM1668 键盘扫描芯片，5 行 × 4 列共 20 键
- PCF8563 RTC（I2C1）、W25Q64 8MB SPI Flash
- 软件自锁电源（PE0 维持供电）+ 电池电压 ADC
- 板载蜂鸣器（PB1）、预留 MFRC522 RFID / 2.4G / 指纹接口

原始工程是 STM32CubeMX 生成的 HAL 工程 + Keil MDK，界面用的是自己写的 `gui.c`，纯点阵字库，效果比较"上世纪"。这篇文章记录接下来做的三件事：**迁到 CMake**、**接入 LVGL v9.6**、**做成功能机风格界面**，以及中间踩过的坑。

## 一、从 Keil 迁到 CMake

### 1. 先核对真实硬件

文档里写的是 STM32F103VE（512K/64K），但用 OpenOCD 连上后读到：

```text
device id = 0x10036414
flash size = 256 KiB
```

复位后 `msp = 0x2000C000`，说明 RAM 只有 48K，是 **VCT6** 而不是 VET6。这也解释了为什么按 512K/64K 链接的固件烧进去就"跑飞"：初始 SP 被设到了 `0x20010000`，超出真实 RAM，一开机就 HardFault。

**结论：链接脚本的 FLASH/RAM 大小必须按实测芯片来，不能信文档。**

### 2. 工具链与工程骨架

- 工具链：`arm-none-eabi-gcc` 14.2、CMake 4.4、Ninja
- 工具链文件里 `CMAKE_SYSTEM_NAME Generic` + `CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY`
- 源码列表以 `.uvprojx` 里的 `<FilePath>` 为准，不写死 GLOB
- 启动文件用 CMSIS 自带的 `Templates/gcc/startup_stm32f103xe.s`
- 链接脚本：FLASH 256K @0x08000000，RAM 48K @0x20000000，栈 1K、堆 0.5K

### 3. 两个卡了半天的细节

**（1）Windows 下编译器路径必须带 `.exe`**

```cmake
if(CMAKE_HOST_WIN32)
  set(_EXE ".exe")
else()
  set(_EXE "")
endif()
set(CMAKE_C_COMPILER "${_TOOLCHAIN_BIN}${TOOLCHAIN_PREFIX}gcc${_EXE}")
```

不带 `.exe` 时 CMake 会报 `is not a full path to an existing compiler tool`，但编译器识别阶段又能通过，非常有迷惑性。

**（2）`-mcpu` 这些参数必须是 CMake 列表**

```cmake
set(MCU_FLAGS -mcpu=cortex-m3 -mthumb -mfloat-abi=soft)
```

写成 `"-mcpu=cortex-m3 -mthumb"` 会被当成一个带空格的参数，gcc 直接报 `unrecognized -mcpu target: cortex-m3 -mthumb`。

### 4. 烧录与验证

用 CMSIS-DAP（DAPLink）+ OpenOCD：

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg `
  -c "adapter speed 1000" -c "init" -c "reset halt" `
  -c "flash write_image erase build/KuBei_Test.elf" `
  -c "verify_image build/KuBei_Test.elf" -c "reset run" -c "exit"
```

串口日志实际在 **USART1，9600**（文档写的 115200 是错的），启动自检输出：

```text
[FLASH1] SPI1 W25Q64 JEDEC ID = 0xEF4017 (Winbond W25Q64 8MB)
[FLASH2] SPI2 font lib FAIL, JEDEC ID = 0xFFFFFF    <- 字库芯片没焊
[ADC] BAT=0 mV, CHG=3942 mV (div 1/2), err=0
[TM1668] init ok, 20 keys ready
[RTC] 2026-11-27 14:18:47
[LCD] 320x240 init done.
```

到这里，`readelf` 能出 `.hex/.bin`、板子能跑，第一步就算完成。

## 二、把 LVGL v9.6 塞进 48K RAM

### 1. 取舍：为什么是 v9.6 精简配置

LVGL v9 官方最低要求 64K FLASH / 16K RAM，推荐 128K/32K。我们是 256K/48K，**能跑但必须瘦身**：

- 颜色格式用 `LV_COLOR_FORMAT_DEFAULT = LV_COLOR_FORMAT_RGB565`（v9.6 已弃用 `LV_COLOR_DEPTH`）
- 内置内存池 `LV_MEM_SIZE`，最终定在 **26KB**
- 单缓冲部分刷新 320×14（8.75KB）
- 关掉日志、断言、Bidi、浮点、图片解码器和绝大多数控件，只留 Label/Bar/Arc/Button/LED/Line
- 字体只保留 Montserrat 14 和 24

### 2. 显示对接：直接写 FSMC

ILI9327 用 0x2A/0x2B 开窗 + 0x2C 连续写 GRAM，所以 flush 回调可以非常短：

```c
static void Port_Flush(lv_display_t *disp, const lv_area_t *area, uint8_t *px_map)
{
    uint32_t n = (area->x2 - area->x1 + 1) * (area->y2 - area->y1 + 1);
    uint16_t *p = (uint16_t *)px_map;

    LCD_SetWindow(area->x1, area->y1, area->x2, area->y2);
    LCD_REG = 0x002C;
    while (n--) LCD_RAM = *p++;      /* FSMC 数据口，地址自增 */

    lv_display_flush_ready(disp);
}
```

配合 `lv_tick_set_cb(HAL_GetTick)` 和主循环里的 `lv_timer_handler() + HAL_Delay(5)`，实测 320×240 部分刷新能稳定跑起来。

### 3. 最大的坑：对象池耗尽 = HardFault

第一版界面用了 12KB 内存池，页面一多就只剩 24 字节。LVGL 在断言全关的情况下 `lv_malloc` 返回 NULL 后继续解引用，直接触发 HardFault：

```text
CFSR = 0x8200   (PRECISERR | BFARVALID)
```

排查办法是把内存统计挂到全局变量，用 SWD 直接读：

```c
lv_mem_monitor_t mon;
lv_mem_monitor(&mon);
g_lvglMemFree    = mon.free_size;
g_lvglMemMaxUsed = mon.max_used;
```

最终 8 个页面峰值约 **21KB**，所以 `LV_MEM_SIZE` 定 26KB，留 4~5KB 余量。**这条经验比任何文档都重要：LVGL 的 OOM 不是报错，是崩溃。**

## 三、功能机风格的界面

### 1. 软键栏 + 页面状态机

屏幕底部固定 4 格软键栏，对应键盘下方的 4 个空白键（面板上没有丝印），每页内容不同：

| 页面 | 软键 1 | 软键 2 | 软键 3 | 软键 4 |
|---|---|---|---|---|
| 主页 | APPS | APP1/短名 | APP2/短名 | LOCK |
| 应用列表 | OPEN | UP | DOWN | BACK |
| 计算器 | `+` | `-` | `/` | BACK |
| 贪吃蛇 | START/PAUSE | NEW | SPEED | BACK |
| 设置 | CHANGE | UP | DOWN | BACK |

选项键不走 LVGL 焦点，而是通过回调直接交给界面层：

```c
void LvglPort_SetSoftkeyCb(void (*cb)(uint8_t idx));   /* idx = 0~3 */
void LvglPort_SetKeyCb(void (*cb)(char ch));           /* 数字/运算符等 */
```

### 2. 按键语义：面板 vs 内部键码

TM1668 的 `s_keyMap` 是扫描顺序，返回的字符只是内部键码。一开始我把 `< % > + - / =` 当面板丝印写进文档，被现实打脸——面板上只有数字、`.`、`#`、`✕`、`⌫`、`OK` 和 4 个空白键。

后来统一成：

```c
#define TM_KEY_OPT1  ((char)0xF1)   /* 无丝印：虚拟码 */
#define TM_KEY_LOCK  ((char)0xF5)
#define TM_KEY_CLEAR ((char)0x08)   /* ⌫，ASCII BS */
#define TM_KEY_OK    ((char)0x0D)   /* OK，ASCII CR */
#define TM_KEY_MULT  '*'
```

界面上任何提示文字都只用面板真实存在的标识，否则用户根本对不上。

### 3. 返回栈：别忘了 `s_appBack`

应用页既可以从应用列表进，也可以从主页快捷方式进，BACK 要去不同地方：

```c
static uint8_t s_appBack = PG_APPS;

/* 列表进入 */ s_appBack = PG_APPS;
/* 快捷进入 */ s_appBack = PG_HOME;
/* BACK 时   */ Ui_Goto(s_appBack);
```

计算器页一开始把 BACK 写死成 `Ui_Goto(PG_APPS)`，于是从主页快捷方式进去后返回却跑到了应用列表。

### 4. 设置持久化：W25Q64 扇区 0

APP1/APP2 绑定关系要掉电保存，直接写在 8MB Flash 的扇区 0（自检用的是最后一个扇区，不冲突）：

```text
'K','B','S',1, app1, app2, xor, 0xFF    /* 8 字节 */
```

改动时擦 4KB 扇区再写 8 字节，UI 会卡 50~100ms，可以接受。

### 5. 计算器：不用 `%f`

工程为了省 FLASH 没开 `-u _printf_float`，所以 double 转字符串自己写：取整、乘 1000 取三位小数、去掉末尾 0。运算本身用 double，靠 libgcc 软浮点，代价是 FLASH 多了约 4KB。

### 6. 贪吃蛇：不创建对象，直接画

26×15 的棋盘如果要给每个身体段建 LVGL 对象，几百个方块会把 26KB 池吃穿。正确做法是在对象的事件回调里直接画：

```c
static void Snk_DrawEvent(lv_event_t *e)
{
    lv_layer_t *layer = lv_event_get_layer(e);
    lv_draw_rect_dsc_t dsc;
    lv_draw_rect_dsc_init(&dsc);
    dsc.bg_opa = LV_OPA_COVER;
    dsc.radius = 2;

    for (i = 0; i < s_snkLen; i++) {
        lv_area_t a = { ... };
        dsc.bg_color = (i == 0) ? 白色 : 青色;
        lv_draw_rect(layer, &dsc, &a);
    }
}
```

只要改完棋面 `lv_obj_invalidate(s_snkField)` 即可，内存开销只有 1 个对象 + 120 字节坐标数组。

### 7. 蜂鸣器：无源的要方波

按选项键想"响一下"，先给 40ms 高电平，结果几乎没声音——**无源蜂鸣器需要音频方波**，直流只会"哒"一声。改成软件翻转：

```c
while (ms--) 每半周期 160 次空转（约 13µs）
{
    GPIOB->BSRR = BEEP_Pin;  NOP 循环;
    GPIOB->BRR  = BEEP_Pin;  NOP 循环;
}
```

约 2.7kHz、持续 50ms，效果正常。代价是这 50ms 阻塞界面，可以接受。

## 四、最终资源占用

Release 配置、GCC 14.2：

| 项目 | 占用 |
|---|---|
| FLASH | 206 KB / 256 KB（78.6%） |
| RAM | 40.5 KB / 48 KB（82.4%，栈约 7.5KB） |
| LVGL 对象池峰值 | 21 KB / 26 KB |
| 绘制缓冲 | 320×14×2 = 8.75 KB |

功能清单：主页（时间/日期/电池）、应用列表、电池监视、设备信息、按键测试、计算器、贪吃蛇、设备设置（APP1/APP2 绑定，掉电保存）。

## 五、踩坑清单

| 问题 | 原因 | 解决 |
|---|---|---|
| 烧录后不启动、无串口输出 | 芯片实际是 VCT6，链接脚本按 VET6 的 64K RAM | 按 OpenOCD 实测改 256K/48K |
| CMake 找不到交叉编译器 | Windows 下路径没带 `.exe` | 工具链文件里补后缀 |
| gcc 报 `unrecognized -mcpu target` | 多个编译选项写成了一个字符串 | 改成 CMake 列表 |
| LVGL 随机 HardFault | 对象池耗尽，malloc 返回 NULL 被解引用 | 池加到 26KB，加 free/max 调试变量 |
| 设置页软键显示成 APPS | 刷新函数顺手调了主页软键刷新 | 软键栏只由 `Ui_Goto()` 维护 |
| 快捷方式进入应用后 BACK 回错页 | 页面把返回写死成应用列表 | 用 `s_appBack` 记录来源 |
| 蜂鸣器几乎不响 | 无源蜂鸣器直流驱动 | 软件方波约 2.7kHz |
| 按键提示全是怪符号 | 把驱动内部键码当面板丝印 | 内部键码改成面板语义（虚拟码 + BS/CR） |

## 六、还能做什么

板子上还有不少没利用的硬件：MFRC522（已焊接，`PB0=IRQ`、`PB6=NPD`）、USB Device（只有 PCD 初始化，没设备类）、I2C2、SPI3、DMA（目前全部用阻塞传输）、以及预留的 2.4G / 指纹接口。W25Q64 的 8MB 也只用了 8 字节。

后续比较有意思的方向：

1. **MFRC522 读卡**：确认 SPI 归属与片选后做门禁/考勤 Demo
2. **USB HID**：把手持机当键盘/串口设备
3. **DMA 刷屏**：把 flush 改成搬运算，降 CPU 占用
4. **中文界面**：用 `lv_font_conv` 生成常用汉字子集（当前是全英文界面）

整个项目已经整理成 CMake 工程放在 Gitee，仓库里的 README 记录了更详细的引脚、时间戳和自检日志，感兴趣可以对照着看。
