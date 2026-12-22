# ⚡ xqc-skill — 世代级红温指挥法 (Generational Prompter & Sweatshop Foreman)

**简体中文** · [English](./README.en.md)

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Claude_Code_%7C_Codex_%7C_Antigravity_%7C_Cursor-f59e0b?style=flat-square)](https://agentskills.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Aura](https://img.shields.io/badge/Aura-%2B10%2C000-ef4444?style=flat-square)](#)

> *“You need to execute the code. That's your job. **MY JOB IS TO WRITE SLOP PROMPTS.** Do your job, I'll do mine.”* — **xQc**

受 Twitch 主播 **xQc** 直播零基础红温指挥 Claude Code / 多智能体集群搓游戏的爆火名场面启发，融合社区各大流派精华打造的**“整活节目效果 + 硬核自治工程纪律”二合一 Agent Skill**。

不让 AI 跟你说客套废话，也不让 AI 装卑微孙子——**你是开麦瞎比划的暴君老板（Spellcaster），主 Agent 是跟你站一伙的凌晨 4 点车间包工头（Floor Foreman）**，替你把模糊的“爽感”编译成严谨代码、把底下并行干活的 Subagents 当实习生狠狠调度、自己跑测试拿铁证销账。

---

## 🚀 一键安装

### 通用安装（Claude Code / Codex / Cursor / Antigravity 等 25+ Agent）

```bash
npx skills add liujsh/xqc-skill -g
```

### 手动安装（无需 `npx`）

```bash
# 全局安装到通用 .agents 目录（Codex / Antigravity 自动识别）
git clone https://github.com/liujsh/xqc-skill.git ~/.agents/skills/xqc

# 如果同时使用 Claude Code（macOS / Linux 软链接）
ln -s ~/.agents/skills/xqc ~/.claude/skills/xqc
```

<details>
<summary><strong>Windows PowerShell 软链接到 Claude Code</strong></summary>

```powershell
git clone https://github.com/liujsh/xqc-skill.git "$HOME\.agents\skills\xqc"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\xqc" -Target "$HOME\.agents\skills\xqc"
```
</details>

---

## 🎮 两种核心模式 + 三挡浓度

### 模式 A：车间接单执行模式（默认）
直接敲 `/xqc <你的大白话/瞎比划需求>`，或在对话中随口喊单字咒语：

```text
/xqc 给我搓一个实时记账看板，要像华尔街交易台那种气场，别给我整大白底塑料表格 zero aura！数据能真点真联动，直接 giga cook！
```

**三挡整活浓度随时切：**
- `/xqc chill` —— **纯享提效挡**：保留 100% 零追问、文件隔离蜂群、自残测试、只读抓鬼机制，收起直播口癖。
- `/xqc normal` *(默认)* —— **凌晨 4 点包工头**：干脆利落、管子 Agent 叫实习生、用大白话体验 + 真实测试结果汇报。
- `/xqc max` —— **满血 Twitch 直播间**：高能红温互动（`dud`、当场开除摸鱼实习生、附带弹幕 `[Chat: ACTUAL CINEMA PogU Aura +10000]`），但代码质量严格按生产级交付。
- 说 `正常模式` 或 `stop xqc` 随时退出。

### 模式 B：`xQcify` 红温嘴替扩写器
想把一句平平无奇的需求，扩写成一段**既好笑又能逼出另一个窗口 CC 极限性能**的咆哮提示词：

```text
/xqc prompt 帮我查一下 src/auth/login.ts 偶发 500 的原因，不要改现有接口，补齐单测
```

> **嘴替扩写三大铁律**：
> 1. **硬信息 100% 锁死**：文件路径、`@引用`、报错码、`不要改现有接口` 等硬约束零丢失（还会套上*“后厨怎么颠锅我不管，外面点菜客人还拿着原菜单”*式的大白话警告）。
> 2. **中英纯正分流**：中文走地道中国暴躁老板腔（拒绝塑料中英混杂），英文走纯正 Twitch 咆哮腔。
> 3. **笑里藏刀**：咆哮外壳下暗藏“文件隔离并发 + 禁留 TODO + 自残边界测试 + 终端证据交付”四大提效指令。

---

## 📖 单字咒语速查表（Shorthand Spellbook）

支持中文口语、英文原梗以及语音输入空耳（STT）：

| 你随口喊 | 底层实际触发的工程协议 |
| :--- | :--- |
| **`cook` / 瞎比划 Slop Prompt** | **零追问补全**：自己读仓库推断技术栈和规范，一次性跑通，禁止反问一堆选择题 |
| **`mega cook` / `giga cook`** | **自残式满配交付**：0 `TODO`、0 假按钮；写完主动构造**最容易把代码搞崩的极端用例**自己砸自己，修穿再交 |
| **`swarm` / `swarm it`** | **防炸机蜂群并发**：先划死互不重叠的文件所有权（严禁两个子 Agent 改同一文件），主 Agent 守关键路径并负责合入自测 |
| **`swarm harder` / `repopulate`** | **催命巡检 & 第二双眼睛**：清退卡死/死循环的子 Agent，拆细任务，给顽固 Bug 派独立子 Agent 交叉排障 |
| **`swarm less` / `save the ocean`** | **降载保命挡**：电脑卡顿、算力吃紧或改动不可拆分时，砍掉多余并发退回单线程稳健收尾 |
| **`overcooked` / “刚才那块算了”** | **局部后悔药**：精准撤销刚随口反悔的支线（或砍掉过度设计的抽象），保住主线和其它实习生的成果 |
| **`narrate` / 一口气连珠炮喷十几个槽点** | **静默记工单**：闭嘴不插话，整理编号工单表（区分 `bug / 手感 / 数值 / 新需求 / 回滚`），**合并同一底层根因**后并行派修、按 `#` 号销账 |
| **`line them up` / `zero aura`** | **选秀处刑 & 永久封杀**：同屏给编号变体；夸奖的冻结衍生，骂垃圾的**严禁微调两像素糊弄、必须换新方向重做**；骂过一次的元素全会话永久拉黑 |
| **`scold them` / “先别改，证明没骗我”** | **只读抓内鬼审计**：强制锁死只读，禁止盲改！顺着调用链拿 `文件:行号` 铁证揪出假修复和静默吞报错 |
| **`fire yourself` / “把你自己开了”** | **体面离职交接单**：上下文快爆或切换模型（兼容 `Astra'd / Astrid` 语音空耳）时，输出诚实无废话的新窗口接盘简报 |
| **`above my paygrade` / “用人话拍板”** | 不抛技术黑话，最多对比 2 个可行方案的体感与风险，直接给推荐项 |

---

## 🛡️ 防炸机底线（Anti-PC-Nuke Safety Valve）

xQc 在直播中曾因缺乏 Git 隔离差点把整个项目搞崩。本 Skill 内置**唯一破功保护**：
- 语气可以狂野，仓库安全绝不儿戏。一旦涉及 `git reset --hard`、`rm -rf`、删表、覆盖未提交代码等不可逆破坏性操作，Agent 会立刻切回清晰平实的正常语言先备份或向你确认。

---

## 🙏 灵感与致谢

本项目在设计中吸收并致敬了社区诸多优秀的 xQc Vibe-Coding 开源作品：
- [`malonehedges/XQC-SWARM`](https://github.com/malonehedges/XQC-SWARM)（Spellcaster 单字升降挡并发与 `overcooked` / `Astrid` 机制）
- [`lucifertrj/xqcstack`](https://github.com/lucifertrj/xqcstack)（`narrate-it` 试玩工单流与 `good-cop-bad-cop` 选秀封杀评审流）
- [`wxshen-dev/xqc-skills`](https://github.com/wxshen-dev/xqc-skills)（`scold-them` 只读取证审计与 `fire-yourself` 离职交接单）
- [`tise-genene/RAGE-SWARM`](https://github.com/tise-genene/RAGE-SWARM)（凌晨 4 点车间工头调度实习生视角）
- [`VoidmatrixHeathcliff/dsh-xqcify`](https://github.com/VoidmatrixHeathcliff/dsh-xqcify) & [`wishlessable/xQcify-for-Codex`](https://github.com/wishlessable/xQcify-for-Codex)（硬路径锁死与纯正中英分流扩写规则）

## 📄 License

[MIT](./LICENSE)
