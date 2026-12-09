<p align="center">
  <img src="./assets/banner.png" alt="Banner" width="100%"/><br/>
  <img src="./assets/motto.png" alt="Build, Tinker, Inspire, Repeat" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=28&pause=1000&center=true&vCenter=true&width=900&height=48&lines=Hey+there+👋+I'm+Mrunmoy;I+brew+embedded+AI%2C+robotics%2C+and+smart+potions;Open+source+is+my+arcane+playground+🎮" alt="Animated greeting"/><br/>
  <b>Engineer · Builder · Tinkerer</b><br/>
  Hardware, embedded systems, C++, and ML.<br/>
  🌏 Sydney, Australia &nbsp;|&nbsp; 🛠️ Always building &nbsp;|&nbsp; ✨ Let’s make smart machines talk!
</p>

<p align="center">
  <a href="#embedded-systems">Embedded Systems</a> ·
  <a href="#hardware--firmware">Hardware &amp; Firmware</a> ·
  <a href="#libraries--tools">Libraries &amp; Tools</a> ·
  <a href="#ai--ml">AI / ML</a> ·
  <a href="#games">Games</a> ·
  <a href="#archive--learning">Archive &amp; Learning</a>
</p>

---

## Embedded Systems

<table width="100%">
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/charon"><b>charon</b></a> <code>C++20</code><br/>
  Embedded TCP/IP stack with IPv4, IPv6, TCP, UDP, DHCP, DNS, HTTP/1.1, MQTT and optional TLS.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/iris"><b>iris</b></a> <code>C++20</code><br/>
  USB 2.0 host, device and OTG stack: HID, MSC, CDC, UAC, UVC, DFU and DWC2/ChipIdea drivers.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/atlas"><b>atlas</b></a> <code>C++20</code><br/>
  Embedded storage stack: VFS, FAT, LittleFS, HFS+, LRU block cache, MBR/GPT and SD native/SPI.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/mnemosyne"><b>mnemosyne</b></a> <code>C++20</code><br/>
  Caller-owned memory allocators: fixed pools, arenas, bounded TLSF/first-fit heaps, bitmap/buddy allocators and DMA ownership.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/clio"><b>clio</b></a> <code>C++20</code><br/>
  Embedded observability: binary logging, tracing, metrics, flight recorder, crash capture and Perfetto/CTF/OTLP export.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/chronos"><b>chronos</b></a> <code>C++20</code><br/>
  Timekeeping and clock synchronization: clocksources, clockevents, timekeeping and sync interfaces (NTP/PTP/GNSS in progress).
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/hephaestus"><b>hephaestus</b></a> <code>C++20</code><br/>
  Register-level HAL and peripheral drivers for STM32F2/F4/H7 and Zynq-7000.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/aether"><b>aether</b></a> <code>C++ / C / Python</code><br/>
  Shared-memory IPC with IDL code generation for C++, Python, C and C99 firmware.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/Ouroboros"><b>Ouroboros</b></a> <code>C++17</code><br/>
  Lock-free ring buffers (SPSC, MPSC, SPMC). Formerly <i>ms-ringbuffer</i>.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/Vortex"><b>Vortex</b></a> <code>C++17</code><br/>
  Cross-platform event loop: fd monitoring, timers and thread-safe posting. Formerly <i>ms-runloop</i>.
</td>
</tr>
</table>

## Hardware & Firmware

<table width="100%">
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/pico-3d-mouse"><b>pico-3d-mouse</b></a> <code>RP2040</code><br/>
  SpaceMouse-compatible USB HID 3D CAD mouse with printable enclosure and Qt6 calibration tool.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/proteus"><b>proteus</b></a> <code>RP2350</code><br/>
  Game Boy handheld firmware and factory test station on a Waveshare RP2350-PiZero.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/owlet"><b>owlet</b></a> <code>RP2040</code><br/>
  USB pan-tilt camera head driven by two NEMA 17 steppers.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/oximeter"><b>oximeter</b></a> <code>RP2040 · ESP32-S3</code><br/>
  MAX30102 heart rate and SpO₂ monitor with a shared C++17 driver.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/esp-clock"><b>esp-clock</b></a> <code>ESP32-S3</code><br/>
  MAX7219 LED matrix clock with NTP, weather, quotes and web configuration.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/STM32F407VGT6"><b>STM32F407VGT6</b></a> <code>STM32F4</code><br/>
  Single application running on FreeRTOS, ThreadX, Zephyr and POSIX host.
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/fpga"><b>fpga</b></a> <code>Artix-7 · Zynq-7000</code><br/>
  Projects for <a href="https://github.com/Mrunmoy/fpga/tree/basys-3">Basys 3</a> and <a href="https://github.com/Mrunmoy/fpga/tree/pynq-z2">PYNQ-Z2</a>.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Mrunmoy/yocto-qemuarm-lab"><b>yocto-qemuarm-lab</b></a> <code>Embedded Linux</code><br/>
  Yocto ARM bring-up in QEMU: configs and screenshots.
</td>
</tr>
</table>

## Libraries & Tools

- [**diagnostics**](https://github.com/Mrunmoy/diagnostics) (`C99 / C++17`): Transport-agnostic UDS-style diagnostics with DTCs, reset counters, device identity and persistent capsules.
- [**regbus**](https://github.com/Mrunmoy/regbus) (`C++`): Header-only, zero-allocation register bus modelled on MODBUS registers.
- [**janus**](https://github.com/Mrunmoy/janus) (`C`): Heap-free future/promise (`libcfuture`) for C firmware.
- [**socket-can**](https://github.com/Mrunmoy/socket-can) (`C++17`): Header-only wrapper for Linux SocketCAN.
- [**CMake_CPP**](https://github.com/Mrunmoy/CMake_CPP) (`CMake`): Multiplatform C++ project template with CMake, Docker and code coverage.

## AI / ML

- [**machine-learning**](https://github.com/Mrunmoy/machine-learning) (`C++20`): Machine learning from first principles with worked math lessons and separate training/inference code.
- [**chat-with-my-camera**](https://github.com/Mrunmoy/chat-with-my-camera) (`Go / Python`): Real-time webcam object detection with YOLOv8 and OpenCV, ZeroMQ streaming and chat.
- [**chat-with-my-pdf**](https://github.com/Mrunmoy/chat-with-my-pdf) (`Python`): Local LLM Q&A over PDF documents.
- [**VoiceCloneLab**](https://github.com/Mrunmoy/VoiceCloneLab): Local voice cloning setup using Coqui TTS.
- [**pyzmq-playground**](https://github.com/Mrunmoy/pyzmq-playground) (`Python`): ZeroMQ pub/sub patterns for edge systems.

## Games

- [**4ad**](https://github.com/Mrunmoy/4ad) (`Rust`): Terminal dungeon crawler adapted from *Four Against Darkness*.
- [**SFMLBase**](https://github.com/Mrunmoy/SFMLBase) (`C++`): SFML base application template.
- [**SDL2Base**](https://github.com/Mrunmoy/SDL2Base) (`C`): SDL2 starter project.

## Archive & Learning

<details>
<summary><b>Earlier embedded and experiments</b></summary>

[esp-base](https://github.com/Mrunmoy/esp-base) · [esp32_telnet_logger_demo](https://github.com/Mrunmoy/esp32_telnet_logger_demo) · [esp32_ble_gatt_server_ios_led_control](https://github.com/Mrunmoy/esp32_ble_gatt_server_ios_led_control) · [stm32f207](https://github.com/Mrunmoy/stm32f207) · [agent-orchastrator-web](https://github.com/Mrunmoy/agent-orchastrator-web) · [horse-river-cross-game](https://github.com/Mrunmoy/horse-river-cross-game)

</details>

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
  <i>May your commits be clean, your bugs be few, and your ideas forever arcane.</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Mrunmoy&label=Arcane+Visitors&style=flat-square&color=blueviolet"/>
</p>
