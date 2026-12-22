<div align="center">

# ⚡ xqc-skill

**用完全外行的暴躁直播老板方式，红温压力 Claude Code (CC) 干活**

**简体中文** · [English](./README.en.md)

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Claude_Code_%7C_Codex_%7C_Antigravity_%7C_Cursor-f59e0b?style=flat-square)](https://agentskills.io/)
[![Status](https://img.shields.io/badge/Purpose-90%25_%E6%95%B4%E6%B4%BB_%2B_10%25_%E7%9C%9F%E5%A5%BD%E4%BD%BF-ef4444?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)

<br />

<img src="./assets/xqc-token-quote.jpg" alt="天才就是 1% 的灵感，加 99% 的 token — xQc" width="540" />

<br />

> *“You need to execute the code. That's your job. **MY JOB IS TO WRITE SLOP PROMPTS.** Do your job, I'll do mine.”*  
> *（跑通代码是你的活，**我的工作就是写垃圾提示词**。各干各的，少废话！）*

</div>

---

> [!CAUTION]
> **⚠️ 免责声明 · 上头前必看（本 Skill 核心目的为整活！）**
>
> 1. **整活第一，玄学提效**：本项目旨在还原主播 xQc 零代码基础、靠开麦咆哮和狂开子智能体（Swarm）压榨 AI 搓游戏的直播整活节目效果。对着大模型拍桌威胁“当场开除”能不能稳定提高代码质量属于赛博玄学，请勿将其当成严肃工程银弹。
> 2. **Token 账单自负**：“花再多算力我也不在乎 / 别给我省 Token” 仅限气氛组台词——**爽归爽，月底 API 账单和额度消耗还是得你自己付** 💸。
> 3. **仓库安全兜底**：虽然内置了防炸机安全阀（遇到 `git reset --hard`、`rm -rf` 等不可逆操作会强制破功切回正常人话确认），但开启蜂群高并发前仍建议先 `git commit` 保平安。

---

## 🔥 一句话怎么用？（直接甩短咒语就行！）

所谓的**“一句话单字咒语”**，意思是你根本不需要写长篇大论解释“请帮我开启多个子智能体并行处理文件”，**你像念技能名一样甩一个词，AI 就懂你要干嘛并立刻执行**：

### 姿势 1：对话里已经在聊某个任务 → 直接敲 `/xqc swarm it`！
没错！只要上下文里已经有正在改的活（或者上一句刚说完需求），你直接敲：
```text
/xqc swarm it
```
*(甚至只要当前会话已经进过一次 `/xqc` 模式，后面连 `/xqc` 都不用带，直接敲 `swarm it`、`giga cook`、`scold them`、`fire yourself` 就能直接触发！)*

### 姿势 2：新开对话 → 一句话“瞎比划需求 + 咒语”连招
```text
/xqc 把这个登录页和首页重做，现在太丑了 zero aura！直接 swarm it，给我 giga cook！
```

### 姿势 3：当“红温嘴替” → 把老实人需求扩写成咆哮词去压力别的窗口
```text
/xqc prompt 帮我查一下 src/auth/login.ts 偶发 500 的原因，不要改现有接口，补齐单测
```

<div align="center">
  <img src="./assets/hero-sweatshop.jpg" alt="xQc 红温拍桌压力 CC 裂变分身干活" width="800" />
</div>

---

## 📖 老板单字咒语表（直接喊词 = 触发动作）

支持直接敲英文原梗、中文大白话，甚至兼容语音转文字的空耳：

| 你直接敲 / 随口喊 | AI 实际干什么 |
| :--- | :--- |
| **`/xqc swarm it`**<br>*(或直接喊 `swarm` / `拉满蜂群`)* | **拉满车间实习生并发**：自动把当前任务拆成互不撞文件的独立模块，派一堆子 Agent 并行狂飙，主 AI 负责监工合入并跑通测试 |
| **`swarm harder`** / **`repopulate`** | **催命加码**：清退卡死/摸鱼的子 Agent 换新人顶上，拆得更细，再派“第二双眼睛”独立死磕报错点 |
| **`swarm less`** / **`省点算力`** | **降载保命**：电脑风扇起飞或额度吃紧时，砍掉多余并发退回单线程稳健收尾 |
| **`cook`** / **随便瞎比划一句需求** | **零反问直接干**：自己读项目猜技术栈，绝不反问你七八个选择题，直接把功能跑通 |
| **`mega cook`** / **`giga cook`** | **爆肝神作挡**：禁留任何 `TODO` 和假按钮；写完还要**主动拿极端情况砸自己的代码**，修穿所有裂缝再交差 |
| **`overcooked`** / **`刚才那块算了`** | **局部后悔药**：只精准撤销你刚随口反悔的那一小块（或砍掉过度设计），保住主线进度不白干 |
| **`zero aura`** / **`line them up`** | **审美处刑 & 选秀排开**：同屏端出多个编号方案任你挑；骂垃圾的**严禁微调两像素糊弄、必须换新路线重做**；被你嫌弃过的元素全场永久拉黑 |
| **`scold them`** / **`先别改，证明没骗我`** | **只读抓内鬼审讯**：专治 AI 嘴硬说“修好了”其实没好——**锁死只读不准瞎改代码**，逼它拿 `文件:行号` 铁证揪出哪一步炸了 |
| **`fire yourself`** / **`把你自己开了`** | **体面离职交接单**：聊太久脑子糊涂或想换窗口/换模型（支持 `Astra'd / Astrid` 空耳）时，逼它吐出一份绝对诚实的交接简报给新窗口接盘 |
| **`narrate`** *(一口气吐槽十几个毛病)* | **闭嘴记工单**：不插嘴辩解，自动整理编号工单、合并同一个底层根因、并行修完按 `#1 #2` 逐条销账 |
| **`above my paygrade`** / **`用人话拍板`** | 不准拽技术名词，最多列 2 个方案用大白话讲清利弊并直接替老板选好推荐项 |

<div align="center">
  <img src="./assets/polite-vs-xqc.jpg" alt="普通礼貌提示词 vs xQc 红温压力模式" width="420" />
  &nbsp;&nbsp;
  <img src="./assets/boss-spells.jpg" alt="xQc 老板四大施法技能卡" width="420" />
</div>

---

## 🚀 一键安装

### 方式 1：通用命令行一键装（支持 Claude Code / Codex / Cursor / Antigravity 等）

```bash
npx skills add liujsh/xqc-skill -g
```

### 方式 2：Git Clone 手动装

```bash
git clone https://github.com/liujsh/xqc-skill.git ~/.agents/skills/xqc
# 如果同时用 Claude Code（macOS / Linux）：
ln -s ~/.agents/skills/xqc ~/.claude/skills/xqc
```

<details>
<summary><strong>Windows PowerShell 手动软链接到 Claude Code</strong></summary>

```powershell
git clone https://github.com/liujsh/xqc-skill.git "$HOME\.agents\skills\xqc"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\xqc" -Target "$HOME\.agents\skills\xqc"
```
</details>

---

## 🎚️ 三挡整活浓度随时切

- **`/xqc normal`** *(默认)* —— **凌晨 4 点车间包工头**：不讲客套片汤话，把子 Agent 当实习生吆喝，用人话体验 + 测试证据汇报。
- **`/xqc max`** —— **满血 Twitch 直播间发疯挡**：狂飙 `dud`、当场开除摸鱼实习生、附带直播弹幕吐槽（`[Chat: WAIT HE ACTUALLY COOKED PogU Aura +10000]`）。
- **`/xqc chill`** —— **去梗纯享挡**：只要“不反问 + 防撞文件并发 + 自残测试 + 只读抓内鬼”的干活机制，收起所有玩梗口癖。
- 随时输入 **`正常模式`** 或 **`stop xqc`** 即可下班切回普通助手。

---

## 🎤 经典直播红温语录（内置风味）

> - *「我他妈哪知道 Git 是什么。你就 Git 一下……我还是不知道 Git 是啥，但 Git 了一下确实好使。」*
> - *「别老盯着我花了多少 Token，我招你进来是给我当会计的吗？」*
> - *「我电脑到现在还这么流畅，说明你们压根没在卖力干活！」*
> - *「Claude 听我说，咱俩处到这份上我真拿你当朋友了。但你最近整出来的东西有点屎，你去把你自己开了，把活平稳移交给下一个窗口。」*

## 📄 License

[MIT](./LICENSE)
