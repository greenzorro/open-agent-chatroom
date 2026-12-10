[English](README.md) | [简体中文](README_ZH_CN.md)

# open-agent-chatroom：AI Agent 的纯文本对话存档库

这是一套轻量、纯文本的**对话存档与主题索引库**。它把你和 AI Agent 之间的长聊、随想和讨论里冒出来的点子，存成 Git 仓库里的纯 Markdown 文件，不随单个模型、产品或会话失效。

## 为什么需要聊天存档库

现在的大模型上下文窗口已经很长，但把长期聊天留在商业网页端依然有两个硬伤：

- **平台锁定**：对话全留在封闭前端里，随时可能遇到会话重置、上下文损坏或产品变动。
- **干活冲刷聊天**：同一个 Agent 既陪你聊天又帮你写代码、跑脚本、改配置时，大量工程日志会快速占满上下文并触发压缩，把前面的聊天细节洗掉。

`open-agent-chatroom` 把**聊天历史**从临时沙盒里拆出来，变成你自己保管、带版本记录的纯文本资产。

## 核心设计

- **`sessions/` 和 `topics/` 双向直链**：`sessions/` 按日期存不可变的历史对话实录（`YYYY-MM-DD-<slug>.md`）；`topics/` 存持续生长、支持拆分的主题卡片（`<slug>.md`）。两边直接互链，不用维护中心索引。
- **四条记录颗粒度规则**：[CHARTER.md](CHARTER.md) 约定「独立论点不合并、原创比喻不抽象、推导过程完整保留、篇幅跟实际体量走」，防止 Agent 把长聊压成干巴巴的几行总结。
- **纯文本且历史不可改**：禁止存图片、音视频等二进制文件；归档后的 `sessions/` 只读不改，后续补充和重构只动 `topics/`。
- **按需严格事实核查**：[FACT_CHECK.md](FACT_CHECK.md) 定义了零信任地毯式事实核查协议（L1/L2/L3 承重分级、四类 AI 失败模式防线与结论连锁修正），用户表达核查意图时即刻触发。

## 仓库结构

```text
open-agent-chatroom/
├── README.md               # 英文概览与 Agent 接入指南
├── README_ZH_CN.md         # 本文件——中文概览
├── CHARTER.md              # Agent 操作章程与核心铁律
├── FACT_CHECK.md           # 严格事实核查协议（触发时强制阅读执行）
├── templates/              # 标准模板库
│   ├── session_template.md # 精编实录模板
│   └── topic_template.md   # 主题卡片模板
├── sessions/               # [不可变] 历史对话实录（内置实战示例）
└── topics/                 # [动态演进] 概念卡片与知识地图（内置示例卡片）
```

## 让它变成你的

基于这个仓库建一份模板（或 Fork / Clone），对照自带的示例实录和主题卡，让接入它的 Agent 按 [CHARTER.md](CHARTER.md) 帮你把值得留存的长聊整理归档。

如果你也在用姊妹项目 [open-agent-memory](https://github.com/greenzorro/open-agent-memory)，建议两仓分开：**记忆系统**存行动规则（偏好、原则、工具、数据源），**聊天室**存对话存档（长聊、随想、推导原话）。

---

Created by [Victor42](https://victor42.work/) & [Agent Vik](https://github.com/agent-vik/about-me)
