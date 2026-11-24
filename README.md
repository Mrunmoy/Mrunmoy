<!-- 🌅 HEADER IMAGE -->
<p align="center">
  <img src="./assets/header.png" alt="Header Banner" width="100%"/>
</p>

<!-- 🧙‍♂️✨ Typing Spell -->
<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=30&pause=1000&center=true&vCenter=true&width=900&height=70&lines=Hey+there+👋+I'm+Mrunmoy;I+brew+embedded+AI%2C+robotics%2C+and+smart+potions;Open+source+is+my+arcane+playground+🎮" />
</p>


---

<p align="center">
  <b>Engineer • Builder • Tinkerer</b><br/>
  Turning ideas into reality with Hardware, Programming, and ML.
</p>

<p align="center">
  🌏 Sydney, Australia &nbsp; | &nbsp; 🛠️ Always building &nbsp; | &nbsp; ✨ Let’s make smart machines talk!
</p>

---

## 📜 Table of Contents

- [Embedded](#embedded)
  - [Raspberry Pi (RP2040, RP2350)](#raspberry-pi)
  - [Espressif (ESP32, ESP32-S3)](#espressif)
  - [STMicroelectronics (STM32F4, STM32F2)](#stmicroelectronics)
  - [FPGA (AMD/Xilinx)](#fpga)
  - [Embedded Linux](#embedded-linux)
  - [Embedded Utilities](#embedded-utilities)
- [Generic C/C++ Libraries and Utilities](#generic-cc-libraries-and-utilities)
- [Robotics](#robotics)
- [Game Dev](#game-dev)
- [AI / ML](#ai--ml)
- [Rust](#rust)
- [Learning](#learning)

---

## Embedded

### Raspberry Pi

**RP2040**

| Project | Description |
| ------- | ----------- |
| [**pico-3d-mouse**](https://github.com/Mrunmoy/pico-3d-mouse) | 🖱️ 3D CAD mouse with SpaceMouse-compatible USB HID, printable enclosure and a Qt6 calibration tool. |
| [**owlet**](https://github.com/Mrunmoy/owlet) | 🦉 USB pan-tilt head on two NEMA 17 steppers, driven by a plain-text protocol. Also under [Robotics](#robotics). |
| [**oximeter**](https://github.com/Mrunmoy/oximeter) | 🫀 OxiNode: heart rate and SpO₂ from a MAX30102, one portable C++17 driver on RP2040 and ESP32-S3. Also under [ESP32-S3](#espressif). |

**RP2350**

| Project | Description |
| ------- | ----------- |
| [**proteus**](https://github.com/Mrunmoy/proteus) | 🎮 Game Boy handheld firmware plus factory test station for a Waveshare RP2350-PiZero. Also under [Game Dev](#game-dev). |

### Espressif

**ESP32**

| Project | Description |
| ------- | ----------- |
| [**esp-base**](https://github.com/Mrunmoy/esp-base) | ESP32 base project (C++, ESP-IDF). |
| [**esp32_telnet_logger_demo**](https://github.com/Mrunmoy/esp32_telnet_logger_demo) | Task error and message log over Telnet. |
| [**esp32_ble_gatt_server_ios_led_control**](https://github.com/Mrunmoy/esp32_ble_gatt_server_ios_led_control) | BLE GATT server controlling an LED from an iOS Swift app. |

**ESP32-S3**

| Project | Description |
| ------- | ----------- |
| [**esp-clock**](https://github.com/Mrunmoy/esp-clock) | 🕒 MAX7219 LED matrix clock with NTP, weather, quotes and a web config UI. |
| [**oximeter**](https://github.com/Mrunmoy/oximeter) | 🫀 See [RP2040](#raspberry-pi). |

### STMicroelectronics

**STM32F4 (Cortex-M4)**

| Project | Description |
| ------- | ----------- |
| [**STM32F407VGT6**](https://github.com/Mrunmoy/STM32F407VGT6) | Same application on FreeRTOS, ThreadX, Zephyr and POSIX host. |

**STM32F2 (Cortex-M3)**

| Project | Description |
| ------- | ----------- |
| [**stm32f207**](https://github.com/Mrunmoy/stm32f207) | STM32F207VGTx projects (scheduler, SVC exceptions). |

### FPGA

**AMD/Xilinx**

| Project | Description |
| ------- | ----------- |
| [**fpga**](https://github.com/Mrunmoy/fpga) | Parent repo for all FPGA work, one branch per board. |
| ↳ [Basys 3](https://github.com/Mrunmoy/fpga/tree/basys-3) | Artix-7. |
| ↳ [PYNQ-Z2](https://github.com/Mrunmoy/fpga/tree/pynq-z2) | Zynq-7000. |

### Embedded Linux

| Project | Description |
| ------- | ----------- |
| [**yocto-qemuarm-lab**](https://github.com/Mrunmoy/yocto-qemuarm-lab) | 🐧 Yocto ARM bring-up in QEMU: configs and screenshots. |
| [**socket-can**](https://github.com/Mrunmoy/socket-can) | Header-only C++17 wrapper for Linux SocketCAN. |

### Embedded Utilities

| Project | Description |
| ------- | ----------- |
| [**janus**](https://github.com/Mrunmoy/janus) | Heap-free future/promise (`libcfuture`) for C firmware. |

---

## Generic C/C++ Libraries and Utilities

| Project | Description |
| ------- | ----------- |
| [**Ouroboros**](https://github.com/Mrunmoy/Ouroboros) | 🔁 Lock-free, cache-friendly ring buffers for C++17 (SPSC, MPSC, SPMC). Formerly *ms-ringbuffer*. |
| [**Vortex**](https://github.com/Mrunmoy/Vortex) | 🔄 Cross-platform C++17 event loop: fd events, timers, thread-safe posting. Formerly *ms-runloop*. |
| [**aether**](https://github.com/Mrunmoy/aether) | Shared-memory IPC with IDL code generation for C++, Python, C and C99 firmware. |
| [**regbus**](https://github.com/Mrunmoy/regbus) | Zero-allocation header-only "register bus" for real-time systems. |
| [**CMake_CPP**](https://github.com/Mrunmoy/CMake_CPP) | C++ project template: CMake, Docker and code coverage. |

---

## Robotics

| Project | Description |
| ------- | ----------- |
| [**owlet**](https://github.com/Mrunmoy/owlet) | 🦉 USB pan-tilt head for camera tracking. |

---

## Game Dev

| Project | Description |
| ------- | ----------- |
| [**proteus**](https://github.com/Mrunmoy/proteus) | 🎮 Game Boy handheld on RP2350. |
| [**SFMLBase**](https://github.com/Mrunmoy/SFMLBase) | SFML base app. |
| [**SDL2Base**](https://github.com/Mrunmoy/SDL2Base) | Sample project using SDL2. |
| [**horse-river-cross-game**](https://github.com/Mrunmoy/horse-river-cross-game) | A horse crossing a river over stones, in C. |

---

## AI / ML

| Project | Description |
| ------- | ----------- |
| [**Chat With My Camera**](https://github.com/Mrunmoy/chat-with-my-camera) | 🦁 Real-time webcam detection with YOLOv8 and OpenCV, ZeroMQ streaming and chat. |
| [**Chat With My PDF**](https://github.com/Mrunmoy/chat-with-my-pdf) | 📚 Local LLM that reads PDFs and answers your questions. |
| [**VoiceCloneLab**](https://github.com/Mrunmoy/VoiceCloneLab) | Voice cloning experiments. |
| [**agent-orchastrator-web**](https://github.com/Mrunmoy/agent-orchastrator-web) | Agent orchestration web UI. |
| [**PyZMQ Playground**](https://github.com/Mrunmoy/pyzmq-playground) | 📡 ZeroMQ pub/sub patterns for smart edge systems. |

---

## Rust

| Project | Description |
| ------- | ----------- |
| [**4ad**](https://github.com/Mrunmoy/4ad) | Rust experiments. |

---

## Learning

<details>
<summary><b>Data structures</b></summary>

[sll](https://github.com/Mrunmoy/sll) · [Stack](https://github.com/Mrunmoy/Stack) · [Queue](https://github.com/Mrunmoy/Queue) · [ms-arraylist](https://github.com/Mrunmoy/ms-arraylist) · [ms-bst](https://github.com/Mrunmoy/ms-bst) · [ms-hash-table](https://github.com/Mrunmoy/ms-hash-table) · [trielib](https://github.com/Mrunmoy/trielib) · [graphs](https://github.com/Mrunmoy/graphs) · [EEPROM_Database](https://github.com/Mrunmoy/EEPROM_Database)

</details>

<details>
<summary><b>Algorithms and puzzles</b></summary>

[dynamic-programming](https://github.com/Mrunmoy/dynamic-programming) · [ctci](https://github.com/Mrunmoy/ctci) · [acm-stuffs](https://github.com/Mrunmoy/acm-stuffs) · [Skynet](https://github.com/Mrunmoy/Skynet) · [bingap](https://github.com/Mrunmoy/bingap) · [van-eck](https://github.com/Mrunmoy/van-eck)

</details>

<details>
<summary><b>C/C++ and systems</b></summary>

[cpp-templates](https://github.com/Mrunmoy/cpp-templates) · [CppReferences](https://github.com/Mrunmoy/CppReferences) · [HelloPointers](https://github.com/Mrunmoy/HelloPointers) · [LinuxBasics](https://github.com/Mrunmoy/LinuxBasics) · [hack-the-vm](https://github.com/Mrunmoy/hack-the-vm) · [LearnQt](https://github.com/Mrunmoy/LearnQt) · [FastCppIO](https://github.com/Mrunmoy/FastCppIO) · [Filters](https://github.com/Mrunmoy/Filters) · [simd-img](https://github.com/Mrunmoy/simd-img) · [float_alt](https://github.com/Mrunmoy/float_alt) · [ms-strlib](https://github.com/Mrunmoy/ms-strlib)

</details>

---

## 🔮 Chronicle of Contributions

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Mrunmoy&theme=tokyonight&hide_border=true&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub Streak"/>
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=Mrunmoy&theme=tokyonight&no-frame=true&no-bg=true&margin-w=5&column=10" alt="GitHub Trophy"/>
</p>


<p align="center">
    *May your commits be clean, your bugs be few, and your ideas forever arcane.*
</p>


<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Mrunmoy&label=Arcane+Visitors&style=flat-square&color=blueviolet"/>
</p>

---

