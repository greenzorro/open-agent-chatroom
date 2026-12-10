---
id: "topic-tooling-sovereignty-and-collaboration-architecture"
title: "工具主权、代码剥离计算层与 API 化协作哲学"
tags: [
  "tooling-sovereignty",
  "code-automation",
  "office-suites",
  "cloud-native",
  "api-collaboration",
  "async-review",
  "powerpoint-moat",
  "libreoffice"
]
created: "2026-11-25"
updated: "2026-11-25"
---

# 工具主权、代码剥离计算层与 API 化协作哲学

## 1. 核心理论模型与认知结晶 (The Core Framework)

### 1.1 计算层上收代码，文件退化为纯数据载体
- **核心架构原则**：在可控的自动化管线中，不要试图兼容或驱动重型桌面客户端（Excel / Photoshop 等）的封闭计算与渲染引擎，而应通过声明式规则 + 纯代码（如 `excel-ps-batch-export` 中的 `_raw.csv` + JSON 规则 + `transform.py` 与图层命名 DSL）把计算逻辑全部上收至代码层，让 `.xlsx` 等文件格式退化为纯静态容器。
- **开源渲染引擎的真实生态位**：纯代码库在“源头可控的读写与从零生成”上完胜套件；LibreOffice (`soffice --headless`) 的不可替代性仅限于面对“外部不可控存量 Office 文件”时，充当零授权费、可容器化的视觉排版渲染与公式求值引擎。

### 1.2 办公三件套的终局分化与 PPT 的线下堡垒
- **Word（文档）**：日常写作与异步评审全面迁移至云原生（Google Workspace / 在线文档），极客长文归 Markdown + Git，本地客户端退化为离线查看器与无逻辑轻量编辑器。
- **Excel（表格）**：重计算与批处理归代码 / SQL / AI Agent，轻试算与状态拼盘归云表格，本地客户端同样退化为查看器；卸载重订阅的微软 Office、改用开源无打扰的 LibreOffice 兜底成为个人理性终选。
- **PowerPoint（演示文稿）——微软最后的桌面堡垒**：
  - **内部异步分享**：正被交互灵活、单文件可浏览的 HTML 吃掉；
  - **线下百人/千人会展**：不可撼动（连 Keynote 都难替代），由三重非技术底座锁死：
    1. **硬件基础设施绑定**：Windows 播控机、导播台、大屏与双键翻页笔；
    2. **人类集体单通道认知带宽上限**：天然适配“一次翻一页、一页讲一件事”的线性节拍，多余交互反成噪音；
    3. **“大会前夜凌晨两点”急救级可编辑性**：所见即所得、现场双击即改的终极容错能力，HTML 虽在技术上是超集但不会往该方向演化。

### 1.3 “API 化协作”与 Figma 式异步评审
- **深度整合 vs 空间拼盘**：高质量复杂产出无法靠多人同屏编辑实现，真正协作是 API 化的——前置目标与接口边界对齐、各自独立深度加工、最后由掌握全局上下文者统一收口。多源状态填报表本质仍是“各交零件方便下游阅读”的空间拼盘，不含思想碰撞。
- **Figma 式异步评审（结构化 Feedback API）**：一人主创保证整体整合度，多人在设计稿或文档的具体坐标旁挂批注、提修改意见（类比代码 PR Review）——这是唯一高频刚需的文档级在线协作形态，并彻底吸干了本地 Word 修订批注的生存空间。

---

## 2. 认知演化时间线 (Evolution Timeline)
- **[2026-11-25 会话实录](../sessions/2026-11-25-office-suites-code-automation-and-collaboration.md)**：从 LibreOffice / Microsoft Office / WPS 对比与 `excel-ps-batch-export` 重构实践切入，完成办公三件套终局版图拆解，确立“计算上收代码、协作 API 化、Figma 式异步评审、PPT 线下会展三重底座”的完整工具观。

---

## 3. 关联网络与子分支 (Network & Sub-Branches)
- **横向关联主题**：[个人 Agent 存在主义与多化身系统架构](agent-architecture.md)
