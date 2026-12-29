<div align="center">

# 张明远 · Mingyuan Zhang

**Hardware & Circuits · Embedded / FPGA · Real-Time Software · DSP & Edge Algorithms**

Beijing, China &nbsp;·&nbsp; `your.email@example.edu`

<br/>

[![Email](https://img.shields.io/badge/Email-Contact-1d4ed8?style=flat-square&logo=gmail&logoColor=white)](mailto:your.email@example.edu)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-1e293b?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/)
[![ORCID](https://img.shields.io/badge/ORCID-Profile-1e293b?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-1e293b?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/)

</div>

---

## 个人简介 · About Me

Hi! 我是张明远，专注于**电子系统与软硬件协同研发**，技术路线贯通 **硬件电路 → 嵌入式与 FPGA 架构 → 底层驱动软件 → 实时信号处理与边缘智能算法**。关注从物理层信噪比、电源/信号完整性到片上算力与算法延迟的端到端优化。

Hi! I'm Mingyuan Zhang, an engineer and researcher working across the full **Hardware → Circuits → Embedded/FPGA → Low-Level Software → DSP & Edge AI** stack, bridging circuit-level efficiency with real-time algorithmic performance.

> [!NOTE]
> **申博与求职意向**：正在积极申请 **2027 Fall 海内外博士（ECE / EE / CS）**，同时对**硬件电路、FPGA/嵌入式系统及边缘算法研发**岗位与实习保持开放，欢迎邮件联系。

---

## 最新动态 · News

- `2026.10` &nbsp; 第一作者论文被电路与系统顶刊 **IEEE TCAS-I** 录用。
- `2026.06` &nbsp; 加入前沿芯片与智能硬件研究院，担任**硬件与边缘算法研发实习生**。
- `2026.02` &nbsp; 边缘 FPGA 软硬件协同加速论文被 **DAC 2026 (CCF-A)** 接收。
- `2025.11` &nbsp; 荣获 2025 年度**研究生国家奖学金**（Top 2%）。

---

## 教育背景 · Education

- **某某大学 · 电子科学与技术（工学硕士）** &nbsp; `2024.09 – 2027.06`  
  GPA `3.92 / 4.00`（专业前 3%）· 导师：李华 教授（智能电路与嵌入式系统实验室）  
  方向：高速混合信号采集前端、FPGA 实时信号处理加速、嵌入式软件与边缘推理算法

- **某某大学 · 电子信息工程（工学学士，荣誉学位）** &nbsp; `2020.09 – 2024.06`  
  GPA `3.88 / 4.00`（专业排名 `4 / 120`）  
  核心课程：模拟电子技术 (97)、数字电路与逻辑设计 (98)、信号与系统 (96)、数字信号处理 (95)、嵌入式系统设计 (98)

---

## 科研与工作经历 · Experience

<!-- 建好独立项目仓库后，给对应条目的 <img> 和标题加上 <a href="https://github.com/KFSYwulalala/仓库名"> 即可点击直达 -->

<table>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/exp-fpga.svg" alt="High-Speed Acquisition & FPGA Platform" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>多通道高速混合信号采集与 FPGA 实时边缘处理平台</strong><br/>
      <em>硬件与边缘算法研发实习生 · 前沿芯片与智能硬件研究院 · 2026.06 – 2026.12</em>
      <ul>
        <li>负责 6 层高速采集 PCB、Zynq FPGA 实时滤波与量化加速核及 Linux DMA 驱动联调，实测 ENOB 提升 1.4 bit、延迟降至 1.8 ms、功耗降低 41%。</li>
      </ul>
      <details>
        <summary>查看工程细节 · Hardware / FPGA / Driver</summary>
        <ul>
          <li><b>硬件电路</b>：6 层高速混合信号板原理图与 PCB Layout，优化低噪 AFE、差分阻抗匹配与 SI/PI。</li>
          <li><b>FPGA 与算法</b>：基于 Verilog / Vitis HLS 实现多通道数字滤波与 INT8 量化推理流水线。</li>
          <li><b>底层软件</b>：C/C++ 编写 Embedded Linux 零拷贝 DMA 驱动及上位机波形诊断工具。</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/exp-wearable.svg" alt="Wearable Mixed-Signal Prototype" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>低功耗混合信号传感前端与片上自适应去噪原型系统</strong><br/>
      <em>研究生科研助理 · 智能电路与嵌入式系统实验室 · 2024.09 – 至今</em>
      <ul>
        <li>面向可穿戴传感研制微瓦级模拟前端与 STM32H7 + FreeRTOS 多传感器同步采集原型，在 18.5 μW/ch 下实现 14.2-bit ENOB 与 +24 dB 伪影抑制。</li>
      </ul>
      <details>
        <summary>查看工程细节 · Circuits / Firmware / Results</summary>
        <ul>
          <li><b>电路与测试</b>：参与斩波稳定低噪仪表放大器与 SAR ADC 验证板绘制及示波器/频谱仪指标测试。</li>
          <li><b>嵌入式固件</b>：STM32H7 + FreeRTOS 多通道同步采样、低功耗调度与 BLE/CAN 实时回传。</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## 发表的论文 · Publications

<table>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/pub-tcas.svg" alt="IEEE TCAS-I 2026" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>A 14.2-ENOB Low-Power Mixed-Signal Sensor Front-End with On-Chip Adaptive Artifact Cancellation</strong><br/>
      <strong>Mingyuan Zhang*</strong>, Wei Chen*, Ming Wang, Hua Li†<br/>
      <em>IEEE Transactions on Circuits and Systems I (TCAS-I), 2026 · JCR Q1</em>
      <ul>
        <li>结合低噪声模拟前端电路与片上自适应伪影消除算法，在 18.5 μW/通道功耗下达到 14.2-bit ENOB 与 +24 dB 伪影抑制。</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/pub-dac.svg" alt="DAC 2026" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>FlexDSP-Accel: Hardware-Software Co-Design of Reconfigurable Sparse Signal Accelerators on Edge FPGAs</strong><br/>
      <strong>Mingyuan Zhang</strong>, Lin Zhao, Hua Li†<br/>
      <em>ACM/IEEE Design Automation Conference (DAC), 2026 · CCF-A</em>
      <ul>
        <li>面向边缘 FPGA 提出可重构稀疏信号处理与神经网络融合加速器，在 Zynq UltraScale+ 上实现 2.8× 能效提升与亚 2ms 延迟。</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/pub-icassp.svg" alt="IEEE ICASSP 2025" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>Sub-Millisecond Adaptive Kalman-Neural Filtering for Noisy Industrial Sensor Streams on Microcontrollers</strong><br/>
      Lin Zhao, <strong>Mingyuan Zhang</strong>, Hua Li†<br/>
      <em>IEEE ICASSP, 2025</em>
      <ul>
        <li>融合卡尔曼滤波与 INT8 量化轻量网络，在 ARM Cortex-M7 单片机上仅占用 28 KB SRAM，实现 0.64 ms 实时去噪推理。</li>
      </ul>
    </td>
  </tr>
</table>

---

## 竞赛与荣誉 · Competitions & Honors

<table>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/award-nuedc.svg" alt="NUEDC 2023" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>全国大学生电子设计竞赛（NUEDC 2023）· 全国一等奖</strong><br/>
      <em>硬件电路与算法负责人 · Hardware &amp; Algorithm Lead</em>
      <ul>
        <li>设计基于模拟前端 + STM32 + FPGA 的高速信号测量与闭环控制系统，4 天 3 夜完成制板焊接与整机满分联调。</li>
      </ul>
      <details>
        <summary>查看竞赛作品详情 · Hardware / Algorithm / Metrics</summary>
        <ul>
          <li><b>硬件电路</b>：4 层高速采集与驱动 PCB，包含低噪放大滤波前端、程控增益与隔离电源模块。</li>
          <li><b>软件与算法</b>：FPGA 实现高速 ADC 采样与 FFT 频谱提取，STM32 完成 PID 闭环控制与交互显示。</li>
          <li><b>实测指标</b>：测量精度误差 &lt; 0.3%，响应时间 &lt; 10 ms，全部基础与发挥指标满分通过。</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="36%" align="center" valign="middle">
      <img src="assets/award-embedded.svg" alt="Embedded Chip Competition 2024" width="100%" />
    </td>
    <td width="64%" valign="top">
      <strong>全国大学生嵌入式芯片与系统设计竞赛（2024）· 全国一等奖</strong><br/>
      <em>队长 · FPGA 赛道 · Team Leader</em>
      <ul>
        <li>基于 Zynq 异构片上系统构建边缘实时工业检测平台，打通 FPGA 硬件加速、Linux DMA 驱动与边缘推理全链路。</li>
      </ul>
      <details>
        <summary>查看竞赛作品详情 · Architecture / Acceleration</summary>
        <ul>
          <li><b>系统架构</b>：PS 端（ARM Cortex-A）运行 Embedded Linux 负责调度，PL 端（FPGA）部署定制硬件加速核。</li>
          <li><b>核心亮点</b>：Verilog 流水线滤波与 INT8 特征提取核配合 AXI-DMA 零拷贝传输，吞吐较纯 CPU 提升 6.5×。</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

<br/>

**奖学金与荣誉称号**

- `2025` &nbsp; **研究生国家奖学金**（中华人民共和国教育部，全院前 2%）
- `2024` &nbsp; **北京市普通高等学校优秀毕业生**（全校前 5%）
- `2023` &nbsp; **本科生国家奖学金**（连续两年获得）
- `2022` &nbsp; **本科生国家奖学金** · 校级三好学生标兵

---

## 技能 · Skills

- **硬件与电路**：Altium Designer · KiCad · Cadence Virtuoso · LTspice / Multisim · 多层高速 PCB Layout · 模拟/混合信号电路 · SI/PI 分析
- **嵌入式与 FPGA**：Verilog / SystemVerilog · Vivado / Quartus · Vitis HLS · Zynq SoC · STM32 / ARM Cortex-M/A · FreeRTOS · Embedded Linux · SPI / I2C / CAN / DMA
- **软件与算法**：C / C++ · Python · MATLAB / Simulink · PyTorch · 数字信号处理 (FFT / FIR / 卡尔曼滤波) · 闭环控制 (PID / FOC) · TinyML / ONNX 量化部署
- **仪器与工具**：示波器 · 逻辑分析仪 · 频谱分析仪 · 信号发生器 · Git · CMake · Linux · Docker · LaTeX
