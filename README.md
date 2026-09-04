# LoadCell Project — Hệ thống cân điện tử STM32F407

Hệ thống đo trọng lượng sử dụng **Load Cell + HX711** trên vi điều khiển **STM32F407VGT6**, tích hợp lưu dữ liệu vào **thẻ SD** và truyền dữ liệu qua **UART**. Hệ thống sử dụng **FreeRTOS** để quản lý đa nhiệm.

---

## 📋 Mục lục

- [Tổng quan hệ thống](#tổng-quan-hệ-thống)
- [Phần cứng](#phần-cứng)
- [Sơ đồ kết nối](#sơ-đồ-kết-nối)
- [Kiến trúc phần mềm](#kiến-trúc-phần-mềm)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Chi tiết các task FreeRTOS](#chi-tiết-các-task-freertos)
- [Luồng dữ liệu](#luồng-dữ-liệu)
- [Thư viện HX711](#thư-viện-hx711)
- [SD Card & FatFs](#sd-card--fatfs)
- [Cấu hình hệ thống](#cấu-hình-hệ-thống)
- [Calibration (Hiệu chuẩn)](#calibration-hiệu-chuẩn)
- [Build & Flash](#build--flash)
- [Giao tiếp UART](#giao-tiếp-uart)

---

## Tổng quan hệ thống

```
┌──────────────┐     GPIO (bit-bang)     ┌──────────────┐
│   Load Cell  │ ───────────────────────▶│   HX711 ADC  │
│  (Cảm biến)  │                         │   24-bit     │
└──────────────┘                         └──────┬───────┘
                                                │ DOUT (PA0)
                                                │ SCK  (PA1)
                                         ┌──────▼───────┐
                                         │  STM32F407VG │
                                         │   168 MHz    │
                                         │  FreeRTOS    │
                                         └──┬───────┬───┘
                                            │       │
                                    SPI2+DMA │       │ USART2
                                            │       │
                                     ┌──────▼──┐  ┌─▼──────────┐
                                     │ SD Card │  │ UART → PC  │
                                     │ (FatFs) │  │ (115200)   │
                                     └─────────┘  └────────────┘
```

Hệ thống hoạt động theo mô hình **producer-consumer** với FreeRTOS:
1. **Task_LoadCell** đọc cảm biến liên tục, gửi dữ liệu vào 2 message queue
2. **Task_SDCard** nhận dữ liệu từ Queue 1, ghi vào file `data.txt` trên thẻ SD
3. **Task_UART** nhận dữ liệu từ Queue 2, in giá trị cân nặng qua UART

---

## Phần cứng

| Thành phần | Chi tiết |
|------------|----------|
| **MCU** | STM32F407VGT6 (ARM Cortex-M4, 168 MHz, 1 MB Flash, 192 KB SRAM) |
| **Board** | STM32F4DISCOVERY |
| **Load Cell** | Cảm biến lực (strain gauge) |
| **ADC** | HX711 — 24-bit ADC chuyên dụng cho load cell |
| **Lưu trữ** | Micro SD Card (giao tiếp SPI) |
| **Nguồn xung nhịp** | HSE 8 MHz → PLL → 168 MHz |

---

## Sơ đồ kết nối

### HX711 Load Cell ADC

| HX711 Pin | STM32 Pin | Chức năng |
|-----------|-----------|-----------|
| DOUT | **PA0** | Data output (GPIO Input, Pull-up) |
| SCK | **PA1** | Serial clock (GPIO Output) |
| VCC | 3.3V / 5V | Nguồn |
| GND | GND | Mass |

### SD Card Module (SPI2)

| SD Card Pin | STM32 Pin | Chức năng |
|-------------|-----------|-----------|
| CS | **PB12** | Chip Select (GPIO Output) |
| SCK | **PB13** | SPI2 Clock |
| MISO | **PB14** | SPI2 MISO |
| MOSI | **PB15** | SPI2 MOSI |
| VCC | 3.3V | Nguồn |
| GND | GND | Mass |

### UART (USART2)

| UART Pin | STM32 Pin | Chức năng |
|----------|-----------|-----------|
| TX | **PA2** | USART2 TX |
| RX | **PA3** | USART2 RX |

---

## Kiến trúc phần mềm

```
┌─────────────────────────────────────────────────────────┐
│                    Application Layer                     │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Task_LoadCell│  │ Task_SDCard  │  │  Task_UART    │  │
│  │ (Priority:   │  │ (Priority:   │  │ (Priority:    │  │
│  │  BelowNormal)│  │  Low)        │  │  Low)         │  │
│  └──────┬───────┘  └──────▲───────┘  └──────▲────────┘  │
│         │                 │                 │            │
│         │  ┌──────────────┴──┐  ┌───────────┴────────┐  │
│         ├─▶│  Queue_Data1    │  │   Queue_Data2      │  │
│         │  │  (16 x float)   │  │   (16 x float)     │  │
│         └─▶│                 │  │                     │  │
│            └─────────────────┘  └────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│                    Middleware Layer                       │
│  ┌──────────────┐  ┌──────────────────────────────────┐  │
│  │   FreeRTOS   │  │          FatFs (R0.12c)          │  │
│  │   V10.3.1    │  │  Long filename, Korean codepage  │  │
│  │  CMSIS-V2    │  │  Max sector size: 4096           │  │
│  └──────────────┘  └──────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│                      Driver Layer                        │
│  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌───────────┐  │
│  │  HX711   │  │ fatfs_sd │  │  HAL   │  │   DMA     │  │
│  │ (custom) │  │ (SPI+DMA)│  │ SPI2   │  │ DMA1_S3/4 │  │
│  └──────────┘  └──────────┘  └────────┘  └───────────┘  │
├─────────────────────────────────────────────────────────┤
│                  STM32 HAL / CMSIS                        │
└─────────────────────────────────────────────────────────┘
```

---

## Cấu trúc thư mục

```
LoadCell_Project/
├── Inc/                          # Header files
│   ├── main.h                    # Main header, GPIO defines
│   ├── HX711.h                   # HX711 driver header
│   ├── FreeRTOSConfig.h          # FreeRTOS configuration
│   ├── fatfs.h                   # FatFs application header
│   ├── fatfs_sd.h                # SD card SPI driver header
│   ├── ffconf.h                  # FatFs configuration
│   ├── stm32f4xx_hal_conf.h      # HAL configuration
│   ├── stm32f4xx_it.h            # Interrupt handler header
│   └── user_diskio.h             # FatFs disk I/O header
│
├── Src/                          # Source files
│   ├── main.c                    # Entry point, task definitions, init
│   ├── HX711.c                   # HX711 24-bit ADC driver
│   ├── freertos.c                # FreeRTOS hooks
│   ├── fatfs.c                   # FatFs init
│   ├── fatfs_sd.c                # SD card low-level SPI+DMA driver
│   ├── user_diskio.c             # FatFs ↔ SD card bridge
│   ├── stm32f4xx_it.c            # Interrupt handlers
│   ├── stm32f4xx_hal_msp.c       # HAL MSP (peripheral init)
│   └── system_stm32f4xx.c        # System clock & startup
│
├── Drivers/                      # STM32 HAL & CMSIS
│   ├── CMSIS/                    # ARM CMSIS headers
│   └── STM32F4xx_HAL_Driver/     # STM32F4 HAL library
│
├── Middlewares/
│   └── Third_Party/
│       ├── FatFs/                # FatFs file system library
│       └── FreeRTOS/             # FreeRTOS kernel
│
├── MDK-ARM/                      # Keil MDK-ARM project
│   ├── STM32F4_HAL_SPI_SDCARD.uvprojx   # Keil project file
│   ├── STM32F4_HAL_SPI_SDCARD.uvoptx    # Keil options
│   ├── startup_stm32f407xx.s             # Startup file (ARM asm)
│   ├── RTE/                              # Run-Time Environment
│   ├── DebugConfig/                      # Debug configuration
│   └── EventRecorderStub.scvd           # Event recorder
│
├── STM32F4_HAL_SPI_SDCARD.ioc    # STM32CubeMX project
└── .gitignore
```

---

## Chi tiết các task FreeRTOS

### 1. Task_LoadCell (Producer)

| Thuộc tính | Giá trị |
|------------|---------|
| Priority | `osPriorityBelowNormal` (16) |
| Stack size | 256 × 4 = **1024 bytes** |
| Chu kỳ | **100 ms** (`osDelay(100)`) |
| Tần suất đo | ~10 Hz |

**Hoạt động:**
```c
// Đọc giá trị cân từ HX711 (1 sample, Channel A)
current_weight = get_weight(&hx711_sensor, 1, CHANNEL_A);

// Gửi dữ liệu đến cả 2 queue
osMessageQueuePut(Queue_Data1Handle, &current_weight, 0, 100);  // → SD Card
osMessageQueuePut(Queue_Data2Handle, &current_weight, 0, 100);  // → UART
```

### 2. Task_SDCard (Consumer 1)

| Thuộc tính | Giá trị |
|------------|---------|
| Priority | `osPriorityLow` (8) |
| Stack size | 1024 × 4 = **4096 bytes** |
| Trigger | Khi có data trong Queue_Data1 |

**Hoạt động:**
- Mount filesystem FatFs khi khởi động
- Chờ nhận dữ liệu từ `Queue_Data1` (blocking)
- Mở file `data.txt` ở chế độ **append**
- Ghi dòng `Weight:<value>` vào file
- Đóng file sau mỗi lần ghi (đảm bảo data integrity)

### 3. Task_UART (Consumer 2)

| Thuộc tính | Giá trị |
|------------|---------|
| Priority | `osPriorityLow` (8) |
| Stack size | 128 × 4 = **512 bytes** |
| Trigger | Khi có data trong Queue_Data2 |

**Hoạt động:**
- Chờ nhận dữ liệu từ `Queue_Data2` (blocking)
- In giá trị cân qua UART: `printf("%.2f\n", weight)`

### 4. DefaultTask

| Thuộc tính | Giá trị |
|------------|---------|
| Priority | `osPriorityNormal` (24) |
| Stack size | 128 × 4 = **512 bytes** |

Task mặc định của FreeRTOS, hiện tại chỉ chạy idle loop.

---

## Luồng dữ liệu

```
                    ┌─────────────────────────┐
                    │      Load Cell          │
                    │   (Strain Gauge)        │
                    └───────────┬─────────────┘
                                │ Analog signal
                    ┌───────────▼─────────────┐
                    │      HX711 ADC          │
                    │  24-bit, Gain 128       │
                    │  Channel A              │
                    └───────────┬─────────────┘
                                │ Digital (GPIO bit-bang)
                    ┌───────────▼─────────────┐
                    │    Task_LoadCell         │
                    │  get_weight() → float   │
                    │  Calibrated weight (g)  │
                    └─────┬───────────┬───────┘
                          │           │
              ┌───────────▼──┐   ┌────▼──────────┐
              │ Queue_Data1  │   │ Queue_Data2   │
              │ (16 x float) │   │ (16 x float)  │
              └───────┬──────┘   └────┬───────────┘
                      │               │
            ┌─────────▼─────┐  ┌──────▼──────────┐
            │ Task_SDCard   │  │   Task_UART     │
            │ → data.txt    │  │ → printf UART   │
            │ (SD Card)     │  │ (115200 baud)   │
            └───────────────┘  └─────────────────┘
```

---

## Thư viện HX711

Driver HX711 tự viết dựa trên thư viện của **PCov3r**, giao tiếp GPIO bit-bang.

### Cấu trúc dữ liệu

```c
typedef struct {
    GPIO_TypeDef  *clk_gpio;    // Clock GPIO port
    GPIO_TypeDef  *dat_gpio;    // Data GPIO port
    uint16_t      clk_pin;      // Clock pin
    uint16_t      dat_pin;      // Data pin
    long          Aoffset;      // Channel A offset (tare)
    float         Ascale;       // Channel A scale factor
    uint8_t       Again;        // Channel A gain (1=128, 3=64)
    long          Boffset;      // Channel B offset
    float         Bscale;       // Channel B scale factor
    uint8_t       Bgain;        // Channel B gain (fixed=2 → 32)
} hx711_t;
```

### API chính

| Hàm | Mô tả |
|-----|-------|
| `hx711_init()` | Khởi tạo GPIO cho HX711 |
| `set_gain()` | Đặt hệ số khuếch đại (128 hoặc 64 cho Ch.A) |
| `set_scale()` | Đặt hệ số scale cho calibration |
| `tare()` | Tự động zero (tare) — đo offset trung bình |
| `get_weight()` | Đọc trọng lượng đã calibrate (trả về float, đơn vị gram) |
| `read()` | Đọc giá trị raw 24-bit từ HX711 |
| `read_average()` | Đọc trung bình nhiều lần |
| `is_ready()` | Kiểm tra HX711 sẵn sàng (DOUT = LOW) |

### Giao thức đọc HX711

```
        ┌──┐  ┌──┐  ┌──┐       ┌──┐  ┌──┐  ┌──┐  ┌──┐
  SCK ──┘  └──┘  └──┘  └─ ... ─┘  └──┘  └──┘  └──┘  └──
        1     2     3       24    25(gain pulse)
  
  DOUT ─┐  MSB                     LSB
        └──X──X──X──X──X─ ... ──X──X──┘
        
  24 clock pulses → 24-bit data
  + 1~3 extra pulses → set gain for next read
    1 pulse  → Channel A, Gain 128
    2 pulses → Channel B, Gain 32  
    3 pulses → Channel A, Gain 64
```

> **Lưu ý:** Interrupt được **disable** trong quá trình đọc HX711 (`noInterrupts()` / `interrupts()`) để đảm bảo timing chính xác cho giao thức bit-bang.

---

## SD Card & FatFs

### Giao tiếp SPI

| Thông số | Giá trị |
|----------|---------|
| SPI Instance | SPI2 |
| Mode | Master, Full-Duplex |
| Prescaler | 256 (init) → 4 (runtime = 10.5 Mbit/s) |
| Data Size | 8-bit |
| CLK Polarity | Low (CPOL=0) |
| CLK Phase | 1st Edge (CPHA=0) |
| Bit Order | MSB First |
| DMA | DMA1 Stream3 (RX) + Stream4 (TX) |

### FatFs Configuration

| Thông số | Giá trị |
|----------|---------|
| Code Page | 949 (Korean) |
| Long Filename | Enabled (LFN=1) |
| Max Sector Size | 4096 bytes |

### Định dạng file ghi

File `data.txt` trên thẻ SD, mỗi dòng có format:
```
Weight:123.456000
Weight:124.789000
Weight:125.012000
...
```

---

## Cấu hình hệ thống

### Clock Tree

```
HSE (8 MHz) → PLL (PLLM=8, PLLN=336, PLLP=2, PLLQ=7)
            → SYSCLK = 168 MHz
            → AHB    = 168 MHz (÷1)
            → APB1   = 42 MHz  (÷4)  ← SPI2, USART2
            → APB2   = 84 MHz  (÷2)
            → USB/48MHz = 48 MHz
```

### NVIC Priority

| Interrupt | Priority |
|-----------|----------|
| DMA1_Stream3 (SPI2 RX) | 5 |
| DMA1_Stream4 (SPI2 TX) | 5 |
| SPI2 | 5 |
| USART2 | 5 |
| PendSV | 15 |
| SysTick | 15 |

### Memory

| Vùng nhớ | Giá trị |
|----------|---------|
| Stack Size | 0x400 (1 KB) |
| Heap Size | 0x200 (512 bytes) |

---

## Calibration (Hiệu chuẩn)

Hệ thống sử dụng 2 hằng số calibration:

```c
#define CALIB_SCALE   168.615f    // Hệ số scale
#define CALIB_OFFSET  8229710.0f  // Offset (hiện dùng tare tự động)
```

### Quy trình calibration

1. **Đặt scale = 1.0**, chạy chương trình
2. Gọi `tare()` để zero hóa (không tải)
3. Đặt vật có trọng lượng đã biết lên load cell
4. Đọc giá trị `get_weight()` → gọi là `raw_value`
5. Tính: `CALIB_SCALE = raw_value / trọng_lượng_thực`
6. Cập nhật `CALIB_SCALE` trong code

### Công thức tính trọng lượng

```
weight = (raw_24bit - offset) / scale

Trong đó:
  raw_24bit = giá trị đọc từ HX711 (24-bit signed)
  offset    = giá trị tare (trung bình 10 lần đọc khi không tải)
  scale     = 168.615 (hệ số calibration)
```

---

## Build & Flash

### Yêu cầu

- **IDE:** Keil MDK-ARM V5.32+
- **Toolchain:** ARM Compiler (ARMCC)
- **STM32CubeMX:** V6.15.0 (để chỉnh sửa cấu hình `.ioc`)

### Các bước build

1. Mở file `MDK-ARM/STM32F4_HAL_SPI_SDCARD.uvprojx` bằng Keil µVision
2. Build: **Project → Build Target** (hoặc `F7`)
3. Flash: **Flash → Download** (hoặc `F8`)

### Chỉnh sửa cấu hình phần cứng

1. Mở file `STM32F4_HAL_SPI_SDCARD.ioc` bằng STM32CubeMX
2. Thay đổi cấu hình pin, peripheral, middleware...
3. Generate code (chọn toolchain MDK-ARM V5)
4. Code trong vùng `/* USER CODE BEGIN */` ... `/* USER CODE END */` sẽ được bảo toàn

---

## Giao tiếp UART

| Thông số | Giá trị |
|----------|---------|
| Baud rate | **115200** |
| Data bits | 8 |
| Stop bits | 1 |
| Parity | None |
| Flow control | None |

### Kết nối Terminal

Sử dụng bất kỳ phần mềm serial terminal nào (PuTTY, Tera Term, CoolTerm, Arduino Serial Monitor...):
- Chọn đúng COM port
- Baudrate: **115200**
- Output mẫu:
```
123.45
124.12
125.00
...
```

Mỗi dòng là giá trị cân nặng (float, 2 chữ số thập phân), được gửi mỗi ~100ms.

---

## Tác giả

- **HX711 Driver:** Dựa trên thư viện của [PCov3r](https://github.com/PCov3r) (16 Nov 2021), đã chỉnh sửa timing cho STM32F4
- **SD Card Driver:** FatFs + SPI DMA custom driver
- **Project:** STM32CubeMX generated + custom application code
