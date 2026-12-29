<div align="center">

# 陈奎龙 · Kuilong Chen

**Hardware & Circuits · Embedded / FPGA Systems · Real-Time Software · DSP & Edge Algorithms**  
📍 Beijing, China &nbsp;·&nbsp; 📧 `your.email@example.edu`

[![Email](https://img.shields.io/badge/Email-Contact_Me-1d4ed8?style=flat-square&logo=gmail&logoColor=white)](mailto:your.email@example.edu)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Publications-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/)
[![ORCID](https://img.shields.io/badge/ORCID-Academic_ID-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/)

</div>

---

## 👋 个人简介 · About Me

Hi! 我是陈奎龙，一名专注于**软硬件协同与电子系统全栈研发**的技术研究者与工程师。我的工作贯通 **硬件电路 → 嵌入式与 FPGA 架构 → 底层驱动软件 → 实时信号处理与边缘智能算法**，注重从物理层信噪比、电源/信号完整性到片上算力与算法延迟的端到端系统优化。

Hi! I'm Kuilong Chen, an engineer and researcher working across the full **Hardware → Circuits → Embedded/FPGA → Low-Level Software → DSP & Edge AI** stack, bridging circuit-level efficiency with real-time algorithmic performance on resource-constrained systems.

- ⚡ **硬件与电路**：低噪声模拟/混合信号前端（AFE）、多层高速 PCB Layout、SI/PI 仿真与示波器/频谱仪硬件 Bring-Up
- 🧩 **FPGA 与嵌入式**：Verilog / Vitis HLS 硬件加速、Zynq 异构片上系统、STM32 / ARM Cortex-M/A、FreeRTOS 与 Embedded Linux 驱动
- 🧠 **信号处理与算法**：实时数字滤波（FFT / FIR / 卡尔曼滤波）、闭环控制（PID / FOC）与 INT8 量化边缘推理部署（TinyML）

> [!NOTE]
> **申博与求职意向 · Ph.D. & R&D Opportunities**  
> 正在积极申请 **2027 Fall 海内外博士（ECE / EE / CS）**，同时对**硬件电路、FPGA/嵌入式系统及边缘算法研发**岗位或实习保持开放，欢迎通过邮件交流！

---

## 📢 最新动态 · News

- **`2026.10`** · 第一作者论文被电路与系统顶刊 **IEEE TCAS-I** 录用。
- **`2026.06`** · 加入前沿芯片与智能硬件研究院，担任**硬件与边缘算法研发实习生**。
- **`2026.02`** · 边缘 FPGA 软硬件协同加速论文被 **DAC 2026 (CCF-A)** 接收。
- **`2025.11`** · 荣获 2025 年度**研究生国家奖学金**（Top 2%）。

---

## 🎓 教育背景 · Education

### 西安工业大学大学 (Xi'an Technological University) · 电子科学与技术（工学硕士） &nbsp; `2024.09 – 2027.06`
- **学业成绩**：GPA `3. / 4.00`（专业前 3%）
- **指导教师**：李华 教授（智能电路与嵌入式系统实验室）
- **研究方向**：高速混合信号采集前端、FPGA 实时信号处理加速、嵌入式软件与轻量级边缘推理算法

### 西安交通大学城市学院 (Xi'an Jiaotong University City College) · 通信工程（工学学士） &nbsp; `2020.09 – 2024.06`
- **学业成绩**：GPA `3.41 / 4.00`（专业排名 `2 / 50`）
- **核心课程**：电路与模拟电子技术 · 数字电路设计 · 信号与系统 · 数字信号处理· 通信原理· 电子通信技术
---

## 💼 科研与工作经历 · Research & Work Experience

<!--
  【如何绑定开源仓库链接】
  当你为某个项目建好独立仓库（例如 https://github.com/KFSYwulalala/EdgeDSP-FPGA）后：
  1. 用 <a href="你的仓库URL"><img ... /></a> 包裹左侧图片；
  2. 给标题加上 <a href="你的仓库URL">项目名</a>；
  3. 把下方的 `Repo: 待绑定仓库` 换成 <a href="你的仓库URL"><code>[GitHub Repo]</code></a>。
  未开源或保密项目不加链接即可。
-->

<table>
  <!-- 示例 1：计划开源的工程项目（建好仓库后替换链接即可实现点击框图直接跳转） -->
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/exp-fpga.svg" alt="High-Speed Acquisition & FPGA Platform" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>多通道高速混合信号采集与 FPGA 实时边缘处理平台</strong><br/>
      <em>硬件与边缘算法研发实习生 · 前沿芯片与智能硬件研究院 &nbsp;|&nbsp; <code>2026.06 – 2026.12</code></em>
      <ul>
        <li>贯通 6 层高速采集 PCB、Zynq FPGA 实时滤波与量化加速核及 Embedded Linux DMA 驱动联调，实测 <b>ENOB +1.4 bit</b>、延迟 <b>1.8 ms</b>、功耗 <b>-41%</b>。</li>
      </ul>
      <code>PCB: 6-Layer</code> &nbsp; <code>Zynq UltraScale+</code> &nbsp; <code>Verilog / HLS</code> &nbsp; <code>Linux DMA</code> &nbsp; <code>🔗 待绑定开源仓库</code>
      <details>
        <summary><b>🔍 点击展开工程细节（硬件 / FPGA / 驱动 / 验证）</b></summary>
        <ul>
          <li><b>硬件与电路</b>：独立完成 6 层高速混合信号板原理图与 Layout，优化低噪模拟前端（AFE）、差分阻抗匹配与电源完整性（SI/PI）。</li>
          <li><b>FPGA 与算法</b>：基于 Verilog / Vitis HLS 实现多通道数字滤波与 INT8 量化推理流水线，片上双缓冲降低访存瓶颈。</li>
          <li><b>底层软件</b>：使用 C/C++ 编写 Embedded Linux 零拷贝 DMA 驱动及上位机实时波形分析软件，完成整机 Bring-Up 与长期烤机测试。</li>
        </ul>
      </details>
    </td>
  </tr>
  <!-- 示例 2：实验室内部/非公开项目（无仓库链接，纯工程展示） -->
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/exp-wearable.svg" alt="Wearable Mixed-Signal Prototype" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>低功耗混合信号传感前端与片上自适应去噪原型系统</strong><br/>
      <em>研究生科研助理 · 智能电路与嵌入式系统实验室 &nbsp;|&nbsp; <code>2024.09 – 至今</code></em>
      <ul>
        <li>面向可穿戴传感研制微瓦级模拟前端与 STM32H7 + FreeRTOS 多传感器同步采集原型，在 <b>18.5 μW/ch</b> 功耗下实现 <b>14.2-bit ENOB</b> 与 <b>+24 dB</b> 伪影抑制。</li>
      </ul>
      <code>Chopper AFE</code> &nbsp; <code>SAR ADC</code> &nbsp; <code>STM32H7 / FreeRTOS</code> &nbsp; <code>🔒 实验室内部项目</code>
      <details>
        <summary><b>🔍 点击展开工程细节（电路 / 固件 / 指标）</b></summary>
        <ul>
          <li><b>电路与测试</b>：参与斩波稳定低噪声仪表放大器与 SAR ADC 验证板绘制，使用示波器与频谱分析仪完成噪声基底与线性度测试。</li>
          <li><b>嵌入式固件</b>：基于 STM32H7 + FreeRTOS 构建多通道同步采样、低功耗休眠调度与 BLE/CAN 实时回传框架。</li>
          <li><b>科研产出</b>：形成 IEEE TCAS-I 与 DAC 论文各 1 篇。</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## 📚 发表的论文 · Publications

<table>
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/pub-tcas.svg" alt="IEEE TCAS-I 2026" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>A 14.2-ENOB Low-Power Mixed-Signal Sensor Front-End with On-Chip Adaptive Artifact Cancellation</strong><br/>
      <strong>Mingyuan Zhang*</strong>, Wei Chen*, Ming Wang, Hua Li†<br/>
      <em>IEEE Transactions on Circuits and Systems I (TCAS-I), 2026 · JCR Q1</em>
      <ul>
        <li>结合低噪声模拟前端电路与片上自适应伪影消除算法，在 18.5 μW/通道功耗下达到 14.2-bit ENOB 与 +24 dB 伪影抑制。</li>
      </ul>
      <code>[Paper: 待填入 DOI/PDF]</code> &nbsp; <code>[Code: 待绑定仓库]</code>
    </td>
  </tr>
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/pub-dac.svg" alt="DAC 2026" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>FlexDSP-Accel: Hardware-Software Co-Design of Reconfigurable Sparse Signal Accelerators on Edge FPGAs</strong><br/>
      <strong>Mingyuan Zhang</strong>, Lin Zhao, Hua Li†<br/>
      <em>ACM/IEEE Design Automation Conference (DAC), 2026 · CCF-A</em>
      <ul>
        <li>面向边缘 FPGA 提出可重构稀疏信号处理与神经网络融合加速器，在 Zynq UltraScale+ 上实现 2.8× 能效提升与亚 2ms 延迟。</li>
      </ul>
      <code>[Paper: 待填入 arXiv/PDF]</code> &nbsp; <code>[Code: 待绑定仓库]</code>
    </td>
  </tr>
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/pub-icassp.svg" alt="IEEE ICASSP 2025" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>Sub-Millisecond Adaptive Kalman-Neural Filtering for Noisy Industrial Sensor Streams on Microcontrollers</strong><br/>
      Lin Zhao, <strong>Mingyuan Zhang</strong>, Hua Li†<br/>
      <em>IEEE ICASSP, 2025</em>
      <ul>
        <li>融合卡尔曼滤波与 INT8 量化轻量网络，在 ARM Cortex-M7 单片机上仅占用 28 KB SRAM，实现 0.64 ms 实时去噪推理。</li>
      </ul>
      <code>[Paper: 待填入 IEEE Xplore]</code>
    </td>
  </tr>
</table>

---

## 🏆 竞赛与荣誉 · Competitions & Honors

### 竞赛作品 · Competition Projects

<table>
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/award-nuedc.svg" alt="NUEDC 2023" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>全国大学生电子设计竞赛（NUEDC 2023）· 全国一等奖</strong><br/>
      <em>硬件电路与算法负责人 &nbsp;|&nbsp; Hardware &amp; Algorithm Lead</em>
      <ul>
        <li>设计基于模拟前端 + STM32 + FPGA 的高速信号测量与闭环控制系统，4 天 3 夜完成制板焊接与整机满分联调。</li>
      </ul>
      <code>4-Layer PCB</code> &nbsp; <code>STM32 + FPGA</code> &nbsp; <code>FFT / PID</code> &nbsp; <code>🔗 待绑定开源仓库</code>
      <details>
        <summary><b>🔍 点击查看竞赛作品详情（硬件 / 算法 / 实测指标）</b></summary>
        <ul>
          <li><b>硬件电路</b>：4 层高速采集与驱动 PCB，包含低噪放大滤波前端、程控增益与隔离电源模块。</li>
          <li><b>软件与算法</b>：FPGA 实现高速 ADC 采样与 FFT 频谱提取，STM32 完成 PID 闭环控制与交互显示。</li>
          <li><b>实测指标</b>：测量精度误差 &lt; 0.3%，响应时间 &lt; 10 ms，全部基础与发挥指标满分通过。</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="38%" align="center" valign="middle">
      <img src="assets/award-embedded.svg" alt="Embedded Chip Competition 2024" width="100%" />
    </td>
    <td width="62%" valign="top">
      <strong>全国大学生嵌入式芯片与系统设计竞赛（2024）· 全国一等奖</strong><br/>
      <em>队长 · FPGA 赛道 &nbsp;|&nbsp; Team Leader</em>
      <ul>
        <li>基于 Zynq 异构片上系统构建边缘实时工业检测平台，打通 FPGA 硬件加速、Linux DMA 驱动与边缘推理全链路。</li>
      </ul>
      <code>Zynq SoC</code> &nbsp; <code>AXI-DMA</code> &nbsp; <code>INT8 Accel</code>
      <details>
        <summary><b>🔍 点击查看竞赛作品详情（架构 / 加速 / 指标）</b></summary>
        <ul>
          <li><b>系统架构</b>：PS 端（ARM Cortex-A）运行 Embedded Linux 负责调度与通信，PL 端（FPGA）部署定制硬件加速核。</li>
          <li><b>核心亮点</b>：使用 Verilog 实现流水线滤波与 INT8 特征提取核，通过 AXI-DMA 零拷贝传输，吞吐较纯 CPU 提升 <b>6.5×</b>。</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

### 奖学金与荣誉称号 · Scholarships & Honors

- **`2025`** · **研究生国家奖学金**（中华人民共和国教育部，全院前 2%）
- **`2024`** · **北京市普通高等学校优秀毕业生**（全校前 5%）
- **`2023`** · **本科生国家奖学金**（连续两年获得）
- **`2022`** · **本科生国家奖学金** · 校级三好学生标兵

---

## 🛠️ 技能 · Skills

- **硬件与电路设计**  
  `Altium Designer` · `KiCad` · `Cadence Virtuoso` · `LTspice / Multisim` · `多层高速 PCB Layout` · `模拟/混合信号电路` · `信号与电源完整性 (SI/PI)`

- **嵌入式与 FPGA 系统**  
  `Verilog / SystemVerilog` · `Vivado / Quartus` · `Vitis HLS` · `Zynq SoC` · `STM32 / ARM Cortex-M/A` · `FreeRTOS` · `Embedded Linux` · `SPI / I2C / UART / CAN / Ethernet / DMA`

- **软件与算法研发**  
  `C / C++` · `Python` · `MATLAB / Simulink` · `PyTorch` · `数字信号处理 (FFT / FIR / 卡尔曼滤波)` · `闭环控制 (PID / FOC)` · `边缘量化部署 (TinyML / ONNX)`

- **仪器调试与工程工具**  
  `示波器` · `逻辑分析仪` · `频谱分析仪` · `信号发生器` · `Git` · `CMake` · `Linux` · `Docker` · `LaTeX`
