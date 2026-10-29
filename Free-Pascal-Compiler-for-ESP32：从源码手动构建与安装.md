# Free Pascal Compiler for ESP32：从源码手动构建与安装

> 目标：从源码手动构建 ESP-IDF 6.1 与 FPC 3.3.1 交叉编译器，使 ESP32-S3（Xtensa 硬浮点单精度）与 ESP32-S31（RISC-V rv32imafc ILP32F）可以运行Pascal代码。


## 0. 组件与目录约定

| 组件          | 路径                                          | 说明                                     |
| ----------- | ------------------------------------------- | -------------------------------------- |
| ESP-IDF 6.1 | `/workspace/esp-idf`                         | git v6.1 分支，含 export.sh                |
| FPC 源码      | `/workspace/FPCSource`                       | trunk (3.3.1)叠加分支 `esp-idf-6.1-s3/s31` |
| 安装根目录       | ``/workspace/fpc-cross`                      |                                        |
| SDK 构建工程    | `/workspace/build-s3` 与`/workspace/build-s31` | 含 PSPRAM/栈/看门狗定制                       |
| 测试套件        | `~/esp-units.pas`                           | 独立应用侧仓库                                |

双芯片定位：
- **ESP32-S3** = Xtensa LX7，SUBARCH `lx7hf`（硬浮点单精度；double 全软件模拟）
- **ESP32-S31** = RISC-V rv32imafc，ILP32F ABI（硬浮点单精度；double 走整数对软例程）

## 1. ESP-IDF 6.1

```sh
cd esp-idf
./install.sh esp32s3,esp32s31 # 下载 xtensa/riscv32 工具链
. ./export.sh            # 每个新终端激活：idf.py、esptool、工具链 bin/ 全部上 PATH
```

SDK 构建位于`/workspace/build-s3` 与`/workspace/build-s31`

sdkconfig 关键项：
- `CONFIG_ESP_TASK_WDT_CHECK_IDLE_TASK_CPU0/1=n`（长计算测试不触发 task_wdt）
- `CONFIG_ESP_COREDUMP_ENABLE_TO_UART=y` (Core dump模块受rtl依赖)

CMakelist.txt关键项：

以下esp模块被Free Pascal RTL运行时所依赖，即使功能上没有用到，编译时也必须存在。

**/workspace/build-s3/main/CMakeLists.txt:**
```
df_component_register(SRCS "hello_world_main.c"
                       PRIV_REQUIRES spi_flash
                       esp_driver_uart esp_driver_usb_serial_jtag esp_ringbuf vfs esp_phy esp_psram espcoredump
                 INCLUDE_DIRS "")
```

重新编译构建工程。

## 2. FPC 交叉编译器与运行库

### 2.1 前置

自举编译器：预先安装操作系统自带的fpc。例如Ubuntu:
```
fp-compiler-3.2.2/resolute,now 3.2.2+dfsg-49 amd64 [installed]
  Free Pascal - compiler
```
系统编译器不用于交叉编译。它用于编译交叉fpc。

准备FPC源码：
```sh
cd /workspace/
git clone https://github.com/fpc/FPCSource.git
cd FPCSource/
git fetch https://github.com/lone0/FPCSource-esp-idf.git     # pull support of s3/s31
git merge --ff FETCH_HEAD
```

### 2.2 Xtensa（ESP32-S3）

```sh
. /workspace/esp-idf/export.sh          # binutils 上 PATH
cd /workspace/FPCSource
# 使用操作系统自带的fpc进行自举
make -j crossall   OS_TARGET=freertos CPU_TARGET=xtensa SUBARCH=lx7hf   BINUTILSPREFIX=xtensa-esp32s3-elf-   CROSSOPT='-XPxtensa-esp32s3-elf- -Cfhard' FPC=/usr/bin/fpc
make -j crossinstall OS_TARGET=freertos CPU_TARGET=xtensa   SUBARCH=lx7hf CROSSOPT='-XPxtensa-esp32s3-elf- -Cfhard'   BINUTILSPREFIX=xtensa-esp32s3-elf- PREFIX=/workspace/fpc-cross
```

要点：
- 在FPC官方源码上叠加IDF 6.1与S3/S31支持
- **SUBARCH=lx7hf 必须传**（`hf` 后缀即硬浮点）
- 安装进约定的`安装根目录`

### 2.3 RISC-V（ESP32-S31）

```sh
. /workspace/esp-idf/export.sh          # binutils 上 PATH
cd /workspace/FPCSource
# 使用操作系统自带的fpc进行自举
make -j crossall   OS_TARGET=freertos CPU_TARGET=riscv32 SUBARCH=rv32imafc   CROSSOPT='-Cprv32imafc'   BINUTILSPREFIX=riscv32-esp-elf- FPC=/usr/bin/fpc      
make -j crossinstall   OS_TARGET=freertos CPU_TARGET=riscv32 SUBARCH=rv32imafc   CROSSOPT='-Cprv32imafc' BINUTILSPREFIX=riscv32-esp-elf-   PREFIX=/workspace/fpc-cross
```

## 3. 配置文件（esp-fl.cfg）

RTL所依赖的库文件，例如libesp_driver_uart.a或libesp_psram.a，分散在sdk构建工程的各个角落。用一个shell命令将它们的路径收集并保存为搜索路径，供后续pascal编译使用。

**S3:**
```sh
find /workspace/build-s3/ \( -name "lib*.a" -o -name "*.ld" \) -type f   | xargs -n1 dirname | sort -u   | sed 's/^/-Fl/' > esp-fl.cfg
echo "-Fl/home/xinzhen/.espressif/tools/xtensa-esp-elf/esp-15.2.0_20251204/xtensa-esp-elf/picolibc/xtensa-esp-elf/lib/esp32s3 
-Fl/home/xinzhen/.espressif/tools/xtensa-esp-elf/esp-15.2.0_20251204/xtensa-esp-elf/picolibc/lib/gcc/xtensa-esp-elf/15.2.0/esp32s3
-Fl/mnt/storage/fpc-esp/esp-idf/components/xtensa/esp32s3
-Fl/mnt/storage/fpc-esp/esp-idf/components/esp_phy/lib/esp32s3
-Fl/mnt/storage/fpc-esp/esp-idf/components/esp_wifi/lib/esp32s3" >> esp-fl.cfg

```

**S31:**
```sh
find /workspace/build-s31/ \( -name "lib*.a" -o -name "*.ld" \) -type f   | xargs -n1 dirname | sort -u | sed 's/^/-Fl/' > esp-fl-s31.cfg
# IDF 移植层 .a 都在组件根目录，追加到末尾：FPC 反序后它们获得最高搜索优先级
find /workspace/build-s31/build/esp-idf -mindepth 1 -maxdepth 1 -type d   | sort | sed 's/^/-Fl/' >> esp-fl-s31.cfg
echo "-Fl/home/xinzhen/.espressif/tools/riscv32-esp-elf/esp-15.2.0_20251204/riscv32-esp-elf/picolibc/riscv32-esp-elf/lib/rv32imafc_zicsr_zifencei_zaamo_zalrsc/ilp32f
-Fl/home/xinzhen/.espressif/tools/riscv32-esp-elf/esp-15.2.0_20251204/riscv32-esp-elf/picolibc/lib/gcc/riscv32-esp-elf/15.2.0/rv32imafc_zicsr_zifencei_zaamo_zalrsc/ilp32f
-Fl/mnt/storage/fpc-esp/esp-idf/components/esp_phy/lib/esp32s31
-Fl/mnt/storage/fpc-esp/esp-idf/components/esp_wifi/lib/esp32s31" >> esp-fl-s31.cfg
```
## 4. 验证

**S3:**
```sh
cd /workspace/
./fpc-cross/lib/fpc/3.3.1/ppcrossxtensa -Tfreertos -WpESP32S3 -WP6.1 FPCSource/tests/bench/bfloatfunc.pp -XPxtensa-esp32s3-elf- @esp-fl.cfg -Fu./fpc-cross/lib/fpc/3.3.1/units/xtensa-freertos/rtl/ -Ch1024       # 引用了前文生成的esp-fl.cfg

esptool --chip esp32s3 --port /dev/ttyACM0 --before default-reset --after hard-reset write-flash 0x10000 FPCSource/tests/bench/bfloatfunc.bin

idf.py monitor -C build-s3/
```


