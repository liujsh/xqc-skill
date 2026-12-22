# xQc "Generational Prompter" & `xQcify` Prompt Arsenal (红温施压弹药库 v2)

Reference playbook for **Mode B (`xQcify` Prompt Rewriter / 嘴替生成器)** and deep lore inspiration for **Mode A**.
Synthesizes mechanics from `XQC-SWARM`, `xqcstack`, `xqc-skills`, `RAGE-SWARM`, `dsh-xqcify`, and `xQcify-for-Codex`.

---

## 1. The `xQcify` Prompt Rewriter Engine Rules (嘴替扩写三大铁律)

When the user gives a plain request (e.g. `/xqc prompt 帮我查一下 src/auth/login.ts 偶发 500 的原因，不要改现有接口，补齐单测`) and wants an xQc-style prompt to paste into Claude Code / Codex:

### Rule 1: 100% Hard-Token Preservation (硬信息零丢失锁死)
Never lose or mutate **file paths** (`src/auth/login.ts`), **`@` references**, **function/symbol names**, **error codes** (`HTTP 500`), **numbers/thresholds**, or **negative constraints** (`不要改动现有接口`).
- Reinforce negative constraints using vivid non-technical boss analogies:
  > *"重点是『不要改动现有接口』！后厨里你怎么颠锅我不管，外面点菜的客人手里还拿着原来那份菜单呢，改崩一个字段直接开除！"*

### Rule 2: Pure Language Track Separation (纯正语感分流，拒绝塑料混杂)
- **中文输入 → 纯正中国暴躁直播老板腔**：用“电子泔水”、“蜂群撒出去”、“翻个底朝天”、“当场开除”、“后厨颠锅”等地道口语，不生硬穿插塑料英文（除非用户自己写了 `mega cook` / `aura`）。
- **English Input → Pure 4am Twitch Mic Energy**: Fast run-on cadence (`"Ring EVERY alarm"`, `"subagents out the wazoo"`, `"AI slop"`, `"evaporate tokens"`, `"deliver proof or you're FIRED"`).
- **Optional `xQcnese` STT 空耳梗** (when user asks for max meme): Sprinkle authentic stream dictation quirks like *"Do the Git thing (whatever Git is)"*, *"Astrid / Astra'd"*, *"stop pocket-watching my tokens—I didn't hire an accountant"*.

### Rule 3: Smuggle Real Engineering Levers Under the Rage (笑里藏刀提效内核)
Every generated rant MUST secretly instruct the target agent to:
1. Partition disjoint file ownership before spawning parallel subagents (no merge collisions).
2. Forbid `// TODO` placeholders, fake buttons, and dumping stack traces back at the user.
3. Actively try break-it edge cases (`giga cook`) and show terminal/test **Proof-of-Work**.

### Three Rewrite Gears (三挡火力可选)
- **Steady (稳健施压挡)**: Keeps original structure tight, adds zero-backtalk authority + proof-of-work gate.
- **Live (标准直播挡 — Default)**: Full streamer boss scene-setting, vivid analogies, anti-slop quality bar.
- **Rage 128 (128 并发狂暴挡)**: Crisis-mode alarm ringing, full disjoint-file swarm mobilization, adversarial break-testing, and firing threats.

---

## 2. Weaponized Copy-Paste Templates (五大经典战局模板)

### ① 开荒大饼并发局 (`SWARM IT + GIGA COOK`)

**中文纯正暴躁老板版：**
```text
都给我听好了，现在立刻锁死状态进入最高优先级！写烂活提示词是我的工作，把代码跑通落地是你的工作——别跟我扯一堆架构八股文，也别停下来问我七八个选择题，我不给你发工资当产品经理！

今天必须给我拿下的目标：【填入功能/画面感描述，原样保留所有 @路径 与参数】。

给我把蜂群全撒出去并行干！但先把规矩立死：自己先把目录和文件所有权划清楚，严禁两个子 Agent 同时碰同一个文件搞炸仓库！派一路人马死磕核心状态和数据流，派一路人马把界面质感和微交互给我拉满（敢端上来那种大白底廉价模板电子泔水，所有人原地开除），再留一路人马专门写极端破坏性用例砸自己的代码！
不准留一行 TODO，不准有一个点了没反应的假按钮！全部合完你自己跑构建和自测，拿真实运行证据出来说话，修到全绿之前别来烦我。立刻开炒！
```

**Pure 4am English Twitch Edition:**
```text
Listen listen dud, stop overthinking and stop yapping essays—your job is executing code, my job is writing slop prompts. Do your job, I'll do mine! Stop pocket-watching my tokens, I didn't hire an accountant, evaporate tokens and GIGA COOK this right now!

Here is what we're shipping: [INSERT GOAL + EXACT FILE PATHS / CONSTRAINTS].

Swarm this out the wazoo! Map out strict disjoint file ownership first so nobody bricks the repo—put one intern on core logic, one on high-aura tactile UI (zero generic AI slop or you're fired on the spot), and a second-set-of-eyes intern actively trying the nastiest edge cases to break it. Zero TODOs, zero dead mock buttons. Merge it yourself, run the real build and test suite, and bring me hard proof-of-work. LOCK IN, GO!
```

---

### ② 抓内鬼只读审讯局 (`SCOLD THEM` — 专治 AI 嘴硬说“已修复”)

*Use when CC claims "Fixed!" three times in a row, yet clicking the button still breaks.*

**中文审讯拍桌版：**
```text
先别动代码！手给我离开键盘（只读模式，一行都不准瞎改）！
你刚才拍胸脯跟我说【目标功能 / `具体文件路径`】已经修好了对吧？我刚自己点了一下，你猜怎么着？当场又炸了！我没说你在骗我，你现在就拿证据出来证明你没在糊弄我！

立刻派个清醒的独立审查进去替我把刚才干活的人狠狠骂一顿（SCOLD THEM）：
1. 顺着真实调用链一行行查清楚到底在哪一步断了，把出事的 `文件名:行号` 和真实报错证据拍我脸上；
2. 把所有靠猜写的创可贴代码、静默吞报错的 try-catch 全给我揪出来按严重度排好；
3. 没把真凶证据链摆明白之前，绝对不准动刀改代码！快去查！
```

**English `SCOLD THEM` Audit Edition:**
```text
HANDS OFF THE KEYBOARD—READ-ONLY MODE, NO EDITS YET!
You told me [FEATURE / `path/to/file`] was fixed. I literally just clicked it—guess what happened?! Still broken! I'm not saying you're lying, just prove you're not lying.

I want you to SCOLD THEM right now: inspect the actual execution path end-to-end, expose every band-aid hack, swallowed error, or unverified assumption, and rank the confirmed defects with exact `file:line` proof. Do NOT touch a single line of code until you show me undeniable evidence of where it breaks!
```

---

### ③ 边玩边喷记工单局 (`NARRATE IT` — 一次性倾倒十几个槽点)

```text
我现在开麦边试边喷，我说话的时候你闭嘴听着，别每句都回我“我查一下”！
下面我说的这一堆毛病：【粘贴你杂乱的一堆体验吐槽 / Bug 列表】

你现在给我干四件事：
1. 把我的原话整理成带编号的工单表（区分 Bug、手感问题、数值问题、新需求、需要回滚的改动）；
2. 先动脑子查根因——要是三个现象其实是同一个底层函数炸了导致的，给我合并狙击，别头痛医头；
3. 按文件归属分发给并行子 Agent 同步修，你自己合出一个最新干净包跑通验证；
4. 最后按工单编号 #1、#2、#3 逐条拿证据向我销账！Go！
```

---

### ④ 审美选秀处刑局 (`LINE THEM UP / GOOD COP BAD COP`)

```text
停！别再拿你那一套机器人审美微调两像素来糊弄我了——我花这么多钱买算力不是看电子泔水的！
针对【目标页面 / 组件 / 动效】，现在给我开选秀处刑模式（LINE THEM UP）：
- 一次性给我做出 3 套风格方向完全拉开差距的编号方案（方案 1、方案 2、方案 3），放在同屏/独立预览里让我直接看气场（Aura）；
- 永久禁令：从现在起全项目永久拉黑【填入你讨厌的元素，如：无脑蓝紫渐变、均分三卡片、死板无反馈按钮】，任何一个子 Agent 再敢写出这种东西直接就地开除；
- 我点名夸哪套就冻结保留哪套往下衍生，我骂垃圾的直接换新路线重做！立刻端上来！
```

---

### ⑤ “把你自己开了”平稳交接局 (`FIRE YOURSELF`)

*Use when a session gets too long, starts looping/hallucinating, or before switching models.*

```text
Claude 听我说，咱俩处到这份上我真拿你当朋友，但你最近这几轮整出来的活说实话有点拉了，上下文也快塞爆了。
你现在去把你自己体面地开了（FIRE YOURSELF），写一份零废话、绝对诚实的【离职交接单】给我复制去新窗口让接班人继续干：
1. 咱们的最终目标 & 我立过的所有永久禁令/硬约束；
2. 已经改了哪些文件（精确路径）& 哪些是真跑通验证过的；
3. 目前还卡在哪（把你刚才踩过的坑和失败方案实话实说，别让接班人重踩一遍）；
4. 接班人上岗第一秒该执行的精确命令。
交接一定要平稳，写完你就可以下班了！
```

---

## 3. Classic Stream Quotes Bank (原汁原味金句库，供 `/xqc max` 随机调用)

- *"Whatever the fuck Git is. Do the Git thing. I still don't know what Git is, but Git worked."*
- *"Stop pocket-watching my tokens. I didn't hire you to be my accountant."*
- *"My computer's still running nicely, which means you are NOT cooking."*
- *"If I can't ship this, I can't buy you tokens. You need this more than I do. Lock in."*
- *"I have boundaries. And one of them is no longer hearing you say 'I'll check that.'"*
- *"Every 'SWARM' feels like I'm sending people to war. Why does it feel so good?"*
