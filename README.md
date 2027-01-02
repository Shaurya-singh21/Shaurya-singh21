<div align="center">

# Hi, I'm Shaurya Singh 👋

### Embedded Firmware & Edge AI Engineer

Bare-metal ARM Cortex-M4 firmware and on-device inference — bridging raw silicon and edge intelligence.

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/shauryasingh-ece)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shauryasingh.uno@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shaurya-singh21)

</div>


## 🔭 Current Focus

- Jetson Nano GPIO IRQ latency driver — Linux kernel 4.9, platform driver, measured hard-IRQ → threaded-handler latency
- Deepening FreeRTOS internals — synchronization primitives, ISR/DMA integration
- Working through CUDA fundamentals (naive → tiled shared-memory → cuBLAS)
- GSoC 2027 prep — Linux Foundation device-tree bindings → IIO integration
- Open to embedded firmware / edge AI internships

---

## 🛠️ Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### Jetson Nano GPIO IRQ Latency Driver

Custom Linux kernel platform driver on the Jetson Nano (kernel 4.9) measuring GPIO interrupt latency. STM32F446RE generates controlled pulses; the driver timestamps in the hard IRQ handler and in the threaded handler, reporting latency over 10,000 edges per run.

**Stack:** Jetson Nano, Linux Kernel 4.9, Embedded C, Device Tree, STM32F446RE

**Measured:** median 88–356 µs, p95 362–391 µs, worst edge 6.38 ms once in 10,000

🔗 [Code](https://github.com/Shaurya-singh21/Jetson-Nano-GPIO-IRQ-Latency-Driver)

</td>
<td width="50%" valign="top">

### Custom UART Bootloader + IAP Firmware Update

Dual-partition bare-metal bootloader on STM32F446RE with CRC32 boot validation via the hardware CRC peripheral, selective sector erase, and a Python/pyserial host tool that streams firmware in checksummed 256-byte chunks over UART.

**Stack:** STM32F446RE (zero-HAL, register-level), C, Python

**Status:** Complete — full erase/transfer/flash/jump cycle verified end-to-end

<br>

🔗 [Code](https://github.com/Shaurya-singh21/Custom_IAP_Bootloader)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### FreeRTOS Motor Bearing Fault Detection

Real-time fault classification on a spinning motor. MPU6050 accelerometer sampled via I2C+DMA double-buffering, on-device FFT feature extraction, Random Forest inference (15 features) running inside a multi-task FreeRTOS pipeline, results out over UART and OLED.

**Stack:** STM32F446RE, FreeRTOS, C, scikit-learn (offline training)

**Status:** Complete — 93.7% accuracy, inference pipeline running on-device with OLED integration complete

🔗 [Code](https://github.com/Shaurya-singh21/TinyML-Motor-Fault-Detection-Predictive-Maintenance)

</td>
<td width="50%" valign="top">

### 🚀 More on GitHub

All my work — bare-metal firmware, edge AI, Embedded Linux, and CUDA — lives on my GitHub profile.

**Also on GitHub:**
- [DMA-Driven Environmental Monitoring Platform](https://github.com/Shaurya-singh21/DMA-Driven-Environmental-Monitoring-Control-Platform)
- [URSC SNN Accelerator — ISRO Internship](https://github.com/Shaurya-singh21/URSC_Internship_2026)

🔗 [github.com/Shaurya-singh21](https://github.com/Shaurya-singh21)

</td>
</tr>
</table>

---

## 💻 Tech Stack

<table>
  <tr>
    <td align="left" valign="middle"><b>Embedded / Systems</b></td>
    <td valign="middle">
      <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
      <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" />
      <img src="https://img.shields.io/badge/ARM%20Cortex--M-0091BD?style=for-the-badge&logo=arm&logoColor=white" />
      <img src="https://img.shields.io/badge/Verilog-245464?style=for-the-badge&logo=verilog&logoColor=white" />
      <img src="https://img.shields.io/badge/FreeRTOS-000000?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux&logoColor=white" />
      <img src="https://img.shields.io/badge/Embedded%20Linux-000000?style=for-the-badge&logo=linux&logoColor=white" />
      <img src="https://img.shields.io/badge/Device%20Tree-000000?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Kernel%20Driver-000000?style=for-the-badge" />
    </td>
  </tr>
  <tr>
    <td align="left" valign="middle"><b>Protocols / Peripherals</b></td>
    <td valign="middle">
      <img src="https://img.shields.io/badge/GPIO-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/SPI-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/I2C-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/UART-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/DMA-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Interrupts-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/ADC-0091BD?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Timers-0091BD?style=for-the-badge" />
    </td>
  </tr>
  <tr>
    <td align="left" valign="middle"><b>Edge AI / ML</b></td>
    <td valign="middle">
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=PyTorch&logoColor=white" />
      <img src="https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
      <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" />
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
      <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
      <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
      <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
      <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/FFT-FF6F00?style=for-the-badge" />
    </td>
  </tr>
  <tr>
    <td align="left" valign="middle"><b>Tools</b></td>
    <td valign="middle">
      <img src="https://img.shields.io/badge/STM32CubeIDE-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" />
      <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" />
      <img src="https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white" />
      <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
      <img src="https://img.shields.io/badge/OpenOCD-000000?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Xilinx_Vivado-232F3E?style=for-the-badge&logo=amd&logoColor=white" />
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white" />
    </td>
  </tr>
</table>

<p align="center">Also comfortable with DSA in C++.</p>

---

## 🐍 Contribution Snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Shaurya-singh21/Shaurya-singh21/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Shaurya-singh21/Shaurya-singh21/output/github-snake.svg">
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/Shaurya-singh21/Shaurya-singh21/output/github-snake.svg">
</picture>

## 🗓️ 3D Contribution Calendar

![3D contribution calendar](https://raw.githubusercontent.com/Shaurya-singh21/Shaurya-singh21/main/profile-3d-contrib/profile-night-green.svg)

---

<div align="center">

## 🤝 Let's Connect

Building or hiring for embedded firmware / edge AI work — reach out.

</div>
