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

## 📜 Projects

<p align="center">
  <a href="#embedded">Embedded</a> ·
  <a href="#libraries">Libraries</a> ·
  <a href="#robotics">Robotics</a> ·
  <a href="#game-dev">Game Dev</a> ·
  <a href="#ai--ml">AI/ML</a> ·
  <a href="#rust">Rust</a> ·
  <a href="#learning">Learning</a>
</p>

## Embedded

<table width="100%">
<tr><th width="14%">Vendor</th><th width="12%">Series</th><th width="32%">Project</th><th>Description</th></tr>
<tr><td rowspan="4"><b>Raspberry Pi</b></td><td rowspan="3">RP2040</td><td><a href="https://github.com/Mrunmoy/pico-3d-mouse"><b>pico-3d-mouse</b></a></td><td>3D CAD mouse: SpaceMouse-compatible USB HID, printable enclosure, Qt6 calibration tool.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/owlet"><b>owlet</b></a></td><td>USB pan-tilt head on two NEMA 17 steppers. ↗ Robotics</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/oximeter"><b>oximeter</b></a></td><td>MAX30102 heart rate and SpO₂, one C++17 driver for RP2040 and ESP32-S3. ↗ ESP32-S3</td></tr>
<tr><td rowspan="1">RP2350</td><td><a href="https://github.com/Mrunmoy/proteus"><b>proteus</b></a></td><td>Game Boy handheld firmware and factory test station on a Waveshare RP2350-PiZero. ↗ Game Dev</td></tr>
<tr><td rowspan="5"><b>Espressif</b></td><td rowspan="3">ESP32</td><td><a href="https://github.com/Mrunmoy/esp-base"><b>esp-base</b></a></td><td>ESP32 base project (C++, ESP-IDF).</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/esp32_telnet_logger_demo"><b>esp32_telnet_logger_demo</b></a></td><td>Task error and message log over Telnet.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/esp32_ble_gatt_server_ios_led_control"><b>esp32_ble_gatt_server_ios_led_control</b></a></td><td>BLE GATT server controlling an LED from an iOS app.</td></tr>
<tr><td rowspan="2">ESP32-S3</td><td><a href="https://github.com/Mrunmoy/esp-clock"><b>esp-clock</b></a></td><td>MAX7219 LED matrix clock: NTP, weather, quotes, web config.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/oximeter"><b>oximeter</b></a></td><td>See RP2040 above.</td></tr>
<tr><td rowspan="2"><b>STMicro</b></td><td rowspan="1">STM32F4</td><td><a href="https://github.com/Mrunmoy/STM32F407VGT6"><b>STM32F407VGT6</b></a></td><td>One application on FreeRTOS, ThreadX, Zephyr and POSIX host.</td></tr>
<tr><td rowspan="1">STM32F2</td><td><a href="https://github.com/Mrunmoy/stm32f207"><b>stm32f207</b></a></td><td>Scheduler and SVC exception experiments.</td></tr>
<tr><td rowspan="2"><b>FPGA (AMD/Xilinx)</b></td><td rowspan="1">Artix-7</td><td><a href="https://github.com/Mrunmoy/fpga/tree/basys-3"><b>fpga</b></a> (Basys 3)</td><td>Digilent Basys 3 board.</td></tr>
<tr><td rowspan="1">Zynq-7000</td><td><a href="https://github.com/Mrunmoy/fpga/tree/pynq-z2"><b>fpga</b></a> (PYNQ-Z2)</td><td>TUL PYNQ-Z2 board.</td></tr>
<tr><td colspan="2" rowspan="2"><b>Embedded Linux</b></td><td><a href="https://github.com/Mrunmoy/yocto-qemuarm-lab"><b>yocto-qemuarm-lab</b></a></td><td>Yocto ARM bring-up in QEMU: configs and screenshots.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/socket-can"><b>socket-can</b></a></td><td>Header-only C++17 wrapper for Linux SocketCAN.</td></tr>
<tr><td colspan="2" rowspan="1"><b>Utilities</b></td><td><a href="https://github.com/Mrunmoy/janus"><b>janus</b></a></td><td>Heap-free future/promise (<code>libcfuture</code>) for C firmware.</td></tr>
</table>

## Libraries

Generic C/C++ libraries and utilities.

<table width="100%">
<tr><th width="32%">Project</th><th>Description</th></tr>
<tr><td><a href="https://github.com/Mrunmoy/Ouroboros"><b>Ouroboros</b></a></td><td>Lock-free ring buffers for C++17 (SPSC, MPSC, SPMC). Formerly <i>ms-ringbuffer</i>.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/Vortex"><b>Vortex</b></a></td><td>Cross-platform C++17 event loop: fd events, timers, thread-safe posting. Formerly <i>ms-runloop</i>.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/aether"><b>aether</b></a></td><td>Shared-memory IPC with IDL code generation for C++, Python, C and C99 firmware.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/regbus"><b>regbus</b></a></td><td>Zero-allocation header-only register bus for real-time systems.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/CMake_CPP"><b>CMake_CPP</b></a></td><td>C++ project template: CMake, Docker, code coverage.</td></tr>
</table>

## Robotics

<table width="100%">
<tr><th width="32%">Project</th><th>Description</th></tr>
<tr><td><a href="https://github.com/Mrunmoy/owlet"><b>owlet</b></a></td><td>USB pan-tilt head for camera tracking. ↗ Embedded</td></tr>
</table>

## Game Dev

<table width="100%">
<tr><th width="32%">Project</th><th>Description</th></tr>
<tr><td><a href="https://github.com/Mrunmoy/proteus"><b>proteus</b></a></td><td>Game Boy handheld on RP2350. ↗ Embedded</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/SFMLBase"><b>SFMLBase</b></a></td><td>SFML base app.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/SDL2Base"><b>SDL2Base</b></a></td><td>Sample project using SDL2.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/horse-river-cross-game"><b>horse-river-cross-game</b></a></td><td>Horse crossing a river over stones, in C.</td></tr>
</table>

## AI / ML

<table width="100%">
<tr><th width="32%">Project</th><th>Description</th></tr>
<tr><td><a href="https://github.com/Mrunmoy/chat-with-my-camera"><b>Chat With My Camera</b></a></td><td>Real-time webcam detection with YOLOv8 and OpenCV, ZeroMQ streaming and chat.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/chat-with-my-pdf"><b>Chat With My PDF</b></a></td><td>Local LLM that reads PDFs and answers your questions.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/VoiceCloneLab"><b>VoiceCloneLab</b></a></td><td>Voice cloning experiments.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/agent-orchastrator-web"><b>agent-orchastrator-web</b></a></td><td>Agent orchestration web UI.</td></tr>
<tr><td><a href="https://github.com/Mrunmoy/pyzmq-playground"><b>PyZMQ Playground</b></a></td><td>ZeroMQ pub/sub patterns for edge systems.</td></tr>
</table>

## Rust

<table width="100%">
<tr><th width="32%">Project</th><th>Description</th></tr>
<tr><td><a href="https://github.com/Mrunmoy/4ad"><b>4ad</b></a></td><td>Rust experiments.</td></tr>
</table>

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

