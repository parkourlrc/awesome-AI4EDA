# awesome-AI4EDA

一个收录**AI × 电子设计自动化（EDA）**开源资源的精选列表，覆盖芯片物理设计（平面规划/布局/布线/端到端流程）、PCB 设计、生成式路由、制造检测与研究基准。每一条目均链接到官方仓库或论文，并提供简要中文说明与许可证或网站信息。

> 欢迎 PR 补充可信来源。

---

## 目录
- [推广 / Promotion](#推广--promotion)
- [芯片布局/平面规划（Placement/Floorplanning）](#芯片布局平面规划placementfloorplanning)
- [芯片布线与生成式路由（Routing/Generative）](#芯片布线与生成式路由routinggenerative)
- [端到端数字后端流程（RTL-to-GDSII）](#端到端数字后端流程rtl-to-gdsii)
- [PCB 设计（Placement/Autorouting）](#pcb-设计placementautorouting)
- [制造检测（缺陷检测/DFM 相关）](#制造检测缺陷检测dfm-相关)
- [基准、数据集与评测](#基准数据集与评测)
- [相关综述/论文（含引用）](#相关综述论文含引用)
- [产品与官网链接（官方站点/文档）](#产品与官网链接官方站点文档)

---

## 推广 / Promotion

> 本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

**中文**：[bestapi.fugue.pro](https://bestapi.fugue.pro) 是 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

**English**: [bestapi.fugue.pro](https://bestapi.fugue.pro) is an AI API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

> 第三方服务，请自行确认可用性、密钥处理方式和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.

## 芯片布局/平面规划（Placement/Floorplanning）
- Google Research — Circuit Training（AlphaChip）
  - 链接：https://github.com/google-research/circuit_training
  - 说明：分布式深度强化学习生成宏单元平面规划与布局；复现 Nature 2021 工作并持续维护；支持多目标代理成本（线长/拥塞/密度）、网表聚类，常与 DREAMPlace 标准单元放置配合。
  - 许可证：Apache-2.0

- DREAMPlace（GPU 加速布局器）
  - 链接：https://github.com/limbo018/DREAMPlace
  - 说明：将现代 VLSI 布局映射为深度学习训练范式，提供 GPU/CPU 加速的全局与详细布局；含 ISPD/ICCAD 基准脚本与多篇 TCAD/DAC/ICCAD 论文实现。
  - 许可证：BSD-3-Clause

- AutoDMP（DREAMPlace 上的宏/单元联合布局 + 超参贝叶斯优化）
  - 链接：https://github.com/NVlabs/AutoDMP
  - 说明：在 DREAMPlace 与 ABCDPlace 基础上，加入宏/标准单元协同布局与多目标超参优化（MOBO）；提供 NVDLA 等实例与调参脚本。
  - 许可证：Apache-2.0

- DeepTH（Three-Head RL Placer）
  - 链接：https://github.com/CMACH508/DeepTH
  - 说明：三头策略梯度 + GNN 表征，采用重建头提升探索并避免非法解；以 ISPD2005 基准对比 DREAMPlace/其他 RL。
  - 许可证：GPL-3.0

- EfficientPlace（RL within Tree Search）
  - 链接：https://github.com/MIRALab-USTC/AI4EDA-EfficientPlace
  - 说明：将强化学习融入树搜索以加速宏单元布局；ICML 2024 工作代码实现，提供脚本与运行示例。
  - 许可证：MIT

- UCSD — CT-UCSD（Circuit Training 复现实验脚本与测试集）
  - 链接：https://github.com/ABKGroup/CT-UCSD
  - 说明：UCSD 团队用于复现/评测 AlphaChip 的脚本与用例集合，便于在公开测试集上跑通训练与推理流程。

- RePlAce（OpenROAD 全局布局器）
  - 仓库：https://github.com/The-OpenROAD-Project/RePlAce
  - 说明：分析式全局布局器，OpenROAD 生态的核心；DREAMPlace 在其基础上获得 GPU 加速；适合与 RL/分析式方法进行对比评测。
  - 许可证：BSD-3-Clause

- ePlace / ePlace-MS（电势法布局重实现）
  - 重实现参考：https://github.com/geziangfinn/easyPlace
  - 说明：电势法的经典分析式布局算法，社区有干净的 C++ 重实现以便学习与对比。

- Xplace（GPU 加速可扩展全局布局）
  - 仓库：https://github.com/cuhk-eda/Xplace
  - 说明：面向大规模设计的 GPU 加速全局布局框架，CUHK 团队维护，适合与 DREAMPlace、RePlAce 等互证。

- **Thinklab‑SJTU/EDA‑AI**  
  - 仓库：https://github.com/Thinklab-SJTU/EDA-AI
  - 说明：集成深度学习与图算法进行布局优化，包括多项最新论文实现。

- **AutoEDA**  
  - 链接：https://github.com/AI4EDA/AutoEDA
  - 说明：利用 LLM 自动化整个 EDA 流程，从设计到验证全流程自动化脚本生成。

- **EDA_LLM**  
  - 链接：https://github.com/Picrew/EDA_LLM
  - 说明：通过 LLM 驱动约束生成与布局优化，适合大规模 EDA 自动化设计。

---

## 芯片布线与生成式路由（Routing/Generative）
- TritonRoute（详细路由器）
  - 链接：https://github.com/The-OpenROAD-Project/TritonRoute
  - 说明：开源详细路由器（UCSD），包含 Pin-Access 分析、DRC 修复等模块；作为 OpenROAD 生态的重要组件被广泛使用。

- TritonRoute-WXL（统一全局+详细路由变体）
  - 论文（UCSD）：https://vlsicad.ucsd.edu/Publications/Journals/j136.pdf
  - 说明：在 TritonRoute 基础上扩展统一路由能力，研究导向，可与开源实现结合参考。

- Dr-Guide（生成式详细路由指导）
  - 链接：https://github.com/cuhk-eda/Dr-Guide
  - 说明：CUHK 团队提出的生成式 AI 框架，为多网络详细路由生成共规划的路由引导；提供推理脚本与模型，论文为 MLCAD 2025。
  - 许可证：BSD-3-Clause

- FastRoute（全局路由器，OpenROAD-Attic）
  - 链接：https://github.com/The-OpenROAD-Project-Attic/FastRoute
  - 说明：历史全局路由器代码，现归档在 Attic（不活跃）；研究参考价值仍在，生产建议优先采用 OpenROAD 集成路由。

- InstantGR（GPU 加速全局路由）
  - 仓库：https://github.com/cuhk-eda/InstantGR
  - 论文（DAC 2025/2024 相关）：https://dl.acm.org/doi/10.1145/3676536.3676787
  - 说明：针对大规模全局路由的并行化与 GPU 加速技术，CUHK 团队维护；可与 FastGR/GAMER 思路互证。

- FastGR（CPU-GPU 混合任务图全局路由）
  - 论文（DATE 2022/TCAD 2023）：https://www.cse.cuhk.edu.hk/~byu/papers/J86-TCAD2023-FastGR.pdf
  - 说明：在混合平台上通过模式路由与任务图调度实现显著加速；与 InstantGR 同属加速方向。

- GAMER（GPU Maze Routing 思想）
  - 说明：ICCAD 2021 提出 GPU 加速的迷宫路由思想；公开论文可检索，代码未见权威开源仓库。

- CUGR（CUHK 全局路由工具）
  - 仓库：https://github.com/cuhk-eda/cu-gr
  - 说明：CUHK 团队的开源全局路由器，适合算法学习与对比实验。

---

## 端到端数字后端流程（RTL-to-GDSII）
- OpenROAD（统一应用）
  - 仓库：https://github.com/The-OpenROAD-Project/OpenROAD
  - 官网：https://theopenroadproject.org/
  - 说明：开源数字后端核心套件，提供 Tcl/Python API，覆盖平面规划、布局、CTS、路由与时序/签核；社区与论文丰富、活跃度高。
  - 许可证：BSD-3-Clause

- OpenROAD-flow-scripts（ORFS 流程脚本）
  - 链接：https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts
  - 说明：OR 的完整自驱流（RTL→GDSII）脚本与文档，支持多 PDK（SKY130/GF180/Nangate45/ASAP7 等），便于快速原型与评测。

- OpenLane（说明：当前维护模式）
  - 仓库：https://github.com/The-OpenROAD-Project/OpenLane
  - 文档（OpenLane 2）：https://openlane2.readthedocs.io/
  - 说明：基于 OpenROAD/Yosys/Magic 等的自动化流；官方 README 明确“维护模式，仅合入关键修复，新项目建议查看 LibreLane 或 ORFS”。
  - 许可证：Apache-2.0

- TritonCTS（开源时钟树综合）
  - 仓库：https://github.com/The-OpenROAD-Project/TritonCTS
  - 说明：OpenROAD 生态的 CTS 组件，含技术特征提取与运行文档，适合作为端到端流程的一环进行评测。

- OpenPhySyn（物理综合优化工具包）
  - 仓库：https://github.com/scale-lab/OpenPhySyn
  - 说明：Brown SCALE Lab 发布的物理综合优化工具包（OpenROAD 生态）；优化时序与拥塞，面向开放流程研究与工程使用。

- VTR（Verilog-to-Routing，研究与基准）
  - 官网：https://verilogtorouting.org/
  - 说明：学术界广泛使用的架构探索与路由评测框架，虽非 AI 方法，但对算法评测与流程搭建具有参考价值。

---

## PCB 设计（Placement/Autorouting）
- RL_PCB（PCB 元件学习式布局）
  - 链接：https://github.com/LukeVassallo/RL_PCB
  - 说明：强化学习驱动的 PCB 元件迭代布局方法，面向直观布局与后路由线长优化；含 DATE 2024 论文与实验脚本。
  - 许可证：MIT

- Freerouting（高级 PCB 自动布线器）
  - 仓库：https://github.com/freerouting/freerouting
  - 官网：https://freerouting.org/
  - 说明：Specctra/Electra DSN 兼容自动布线器，提供 GUI/CLI/API 与多 EDA 集成；虽非“AI 方法”，但为开源 PCB 自动布线的事实标准之一。
  - 许可证：GPL-3.0

- NVIDIA — Cypress（GPU 加速 PCB 布局研究原型）
  - 仓库：https://github.com/NVlabs/Cypress
  - 说明：受 VLSI 启发的 GPU 加速 PCB placement 原型，包含成本函数、约束处理与优化；研究取向，适合方法对比与参考。

- SA-PCB（退火式 PCB 简易布局器）
  - 仓库：https://github.com/The-OpenROAD-Project/SA-PCB
  - 说明：退火法驱动的 PCB 组件布局（多边形），工程原型性质，适合与 RL/分析式方法进行对比。

- PCB 设计智能体/研究原型（社区探索性）
  - 示例仓库（实验性质）：https://github.com/Corning-AI/PCBai 、https://github.com/assalas/pcb-designer-ai-agent
  - 说明：社区探索类项目，方向涵盖组件布局、路由优化与 SI/热分析；请谨慎评估工程成熟度。

---

## 制造检测（缺陷检测/DFM 相关）
- DeepPCB（PCB 缺陷检测数据集）
  - 链接：https://github.com/tangsanli5201/DeepPCB
  - 说明：包含 1500 对图像样本（模板/测试），标注常见缺陷类别；用于训练与评估 PCB 缺陷检测算法，适合 DFM/QA 相关研究。

- PCBA-Dataset（表贴装配缺陷检测数据集）
  - 仓库：https://github.com/ismh16/PCBA-Dataset
  - 说明：针对 PCBA 场景的目标检测数据集，含标签与示例代码；适合制造环节的 AI 质检研究。

- YOLO-PCB（大规模 PCB 缺陷图像数据）
  - 仓库：https://github.com/JiaLim98/YOLO-PCB
  - 说明：包含 1 万余裸板图像，覆盖常见缺陷类别；适合端到端缺陷检测模型训练与评估。

- Kaggle PCB Defects（合成数据集）
  - 链接：https://www.kaggle.com/datasets/akhatova/pcb-defects/data
  - 说明：公开合成 PCB 缺陷数据集，可用于算法预训练与对比。

---

## 基准、数据集与评测
- TILOS MacroPlacement（宏单元布局基准/转换/评测）
  - 链接：https://github.com/TILOS-AI-Institute/MacroPlacement
  - 说明：公开 Ariane、MemPool、BlackParrot、NVDLA 等在 Nangate45/ASAP7/SKY130HD 的可复现流程，含 Protocol Buffer↔LEF/DEF 转换、SA/CMP/CT 等对比与复现日志。
  - 许可证：BSD-3-Clause

- DREAMPlace Benchmarks（经典公开基准）
  - 链接：https://github.com/limbo018/DREAMPlace/tree/master/benchmarks
  - 说明：ISPD 2005/2015、ICCAD 2015 等经典公开基准的下载与运行脚本。

- ABKGroup — PlacementEssentialReadings（布局必读索引）
  - 链接：https://github.com/ABKGroup/PlacementEssentialReadings
  - 说明：系统性检索布局相关必读论文与资源，便于扩展阅读与方法对比。

- **CircuitNet 2.0**  
  - 链接：https://github.com/AI4EDA/CircuitNet
  - 说明：一个包含上百种芯片设计的广泛数据集，适用于多任务 AI 训练。

- **iDATA (AiEDA)**  
  - 链接：https://github.com/AiEDA/iDATA
  - 说明：包含多个芯片设计任务的数据集，适用于物理设计与布局优化。

- **SILICONPILOT**
  - 链接：https://github.com/nazeeh111/SILICONPILOT
  - 说明：Open-source compiler and routed design-space explorer turning small neural classifiers into verified fixed-point Verilog with recorded Lattice ECP5 synthesis metrics.
  - 许可证：Apache-2.0

---

## 相关综述/论文（含引用）
- Nature 2021：A graph placement methodology for fast chip design（Mirhoseini*, Goldie* 等）
  - 论文：https://www.nature.com/articles/s41586-021-03544-w
  - 代码复现：AlphaChip（Circuit Training）仓库 README 与 FAQ 中说明

- ISPD 2022：Scalability and Generalization of Circuit Training（Google）
  - 论文：https://dl.acm.org/doi/10.1145/3505170.3511478
  - 说明：公开训练/收集配置的可扩展性分析

- MacroPlacement 系列（UCSD/TILOS）
  - 论文/资料索引：https://github.com/TILOS-AI-Institute/MacroPlacement#other-links
  - 说明：对 RL/SA/商业工具的系统性评测与复现实验流程

- ABCDPlace（TCAD 2020）
  - 论文：https://yibolin.com/publications/papers/ABCDPLACE_TCAD2020_Lin.pdf
  - 说明：GPU/多线程提升详细布局性能的经典工作；与 DREAMPlace 生态紧密关联。

- FastGR（DATE 2022 / TCAD 2023）
  - 论文：https://www.cse.cuhk.edu.hk/~byu/papers/J86-TCAD2023-FastGR.pdf
  - 说明：CPU-GPU 异构加速的全局路由框架；与 InstantGR/GAMER 方向互证。

- AutoEDA: EDA Flow Automation w/ LLM Agents
  - 链接：https://arxiv.org/abs/2508.01012
  - 说明：系统化将 LLM 用于 EDA 自动化，优化设计任务。

- Deep Representation Learning for EDA
  - 链接：https://arxiv.org/abs/2505.02105
  - 说明：图像与图表示学习方法的结合提升了 EDA 系统的性能。

- The Dawn of AI‑Native EDA
  - 链接：https://arxiv.org/abs/2403.07257
  - 说明：提出 AI‑Native EDA 的新架构和方法论，未来 EDA 与 AI 深度融合方向。

- Machine Learning for EDA Survey
  - 链接：https://nicsefc.ee.tsinghua.edu.cn/nics_file/pdf/publications/2021/TODAES21_331_mzGV3SA.pdf
  - 说明：回顾了 ML 在 EDA 各个阶段的应用，适合作为入门文献。

---

## 产品与官网链接（官方站点/文档）
- OpenROAD 项目官网：https://theopenroadproject.org/
- OpenLane 2 文档：https://openlane2.readthedocs.io/
- DREAMPlace 仓库（含论文与文档）：https://github.com/limbo018/DREAMPlace
- Circuit Training（AlphaChip）仓库与文档：https://github.com/google-research/circuit_training
- UCSD CT-UCSD 复现实验集合：https://github.com/ABKGroup/CT-UCSD
- TritonRoute 仓库（详细路由器）：https://github.com/The-OpenROAD-Project/TritonRoute
- FastRoute（历史全局路由器，Attic）：https://github.com/The-OpenROAD-Project-Attic/FastRoute
- TILOS MacroPlacement 基准与文档：https://github.com/TILOS-AI-Institute/MacroPlacement
- Verilog-to-Routing（VTR）官网：https://verilogtorouting.org/
- RePlAce 仓库：https://github.com/The-OpenROAD-Project/RePlAce
- Xplace 仓库：https://github.com/cuhk-eda/Xplace
- TritonCTS 仓库：https://github.com/The-OpenROAD-Project/TritonCTS
- OpenPhySyn 仓库：https://github.com/scale-lab/OpenPhySyn
- Freerouting 官方网站：https://freerouting.org/
- Flux（AI 赋能的云端协作式 PCB 平台）：https://www.flux.ai/
- Quilter（物理驱动 AI 的 PCB 自动布局产品）：https://www.quilter.ai/

---

## 使用与贡献
- 使用建议：
  - 芯片物理设计：优先尝试 OpenROAD/ORFS 端到端流程；布局阶段可选择 DREAMPlace/AlphaChip、AutoDMP、RePlAce、Xplace 等对比；需要生成式路由引导时，可试 Dr-Guide；详细路由可参考 TritonRoute。
  - PCB：布局可参考 RL_PCB 或 Cypress 的方法论；布线可结合 Freerouting 进行工程落地；制造/质检可使用 DeepPCB、PCBA-Dataset、YOLO-PCB 等进行算法训练与评估。
- 贡献规范：
  - 请在 PR 中附“官方链接 + 一句话中文简介 + 许可证或官网”；若为论文，应附代码或第三方可复现实验的证据。

---

## 致谢
- 本列表中的说明与分类均来源于各官方仓库的 README/文档页面与论文。为避免歧义，性能/对比结论以官方与可复现评测为准。
