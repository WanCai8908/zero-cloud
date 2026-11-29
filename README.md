# zero-cloud · $0 Personal Cloud / $0 个人云 skill

Build a usable personal cloud for $0 — no card, no phone number — by claiming one free tier each for **hosting, code, compute, email, and domains**, and connecting them into one system.

不花一分钱、不绑卡、不用手机号，把**托管、代码、算力、邮箱、域名**各领一个免费档，连成一套能用的个人云。

---

## English

### What it is

A skill for your AI assistant: pick components by use case, claim the accounts in order, connect them, deploy, and re-check them regularly. Every component's free quota, limits, and what happens when it expires are stated plainly — no invented numbers.

It comes from one week of hands-on practice (2026-11-21 → 2026-11-27): claiming the free tiers of Render, Altare, Cloudflare, GitHub, Kaggle, Colab, Hugging Face, Muse Mail, eu.org, is-a.dev, thedev.id, AWS Quick, URnetwork, and ModelScope × AMD, one by one, then building a personal portfolio site and running free GPU jobs on them. The pitfalls hit along the way — including the places where the terms blocked a plan — are written into the rules.

### What it does

- **Pick components by use case**: static site hosting, code repos & dev environments, free GPU compute, email, free domains, residential proxy exits, AI chat trials — one first choice and one backup for each use.
- **Five-step workflow**: pick components → claim accounts → connect them → deploy → maintain, with acceptance criteria for each step.
- **Hard rules**: no card, no phone number, $0 only; the official live page is the authority on terms; never keep important data in only one free tier; never invent numbers.
- **Pitfalls list**: 14 real pitfalls, each with its source (terms text, official page, or hands-on test).
- **Free-domain guide**: the real application flows for eu.org, is-a.dev, and thedev.id — including how to fill in the PR template, how long to wait, and which traps to avoid.
- **Sample setup**: a $0 personal-cloud plan built from real components, costing $0/month.

### Install

```bash
npx skills add WanCai8908/zero-cloud
```

Then just say to your assistant:

- "I want my own personal cloud, but I don't want to spend money" — get a complete plan following the workflow.
- "Any free GPU?" — only the compute part of the selection table.
- "How do I apply for a free domain?" — follow the three routes in `references/domains.md`.
- "Does my free setup have any holes?" — re-check it against the pitfalls list.

Before first use, create a checklist file (e.g. `my-cloud.md`) in the format in `SKILL.md` ("Claim accounts" section): each account's free-tier name, quota, and expiry date. Future re-checks run off that file.

### Hard rules (summary)

1. No card, no phone number — if either is required, stop and switch to the backup.
2. $0 only; trials and one-off credits can go into the plan, but always say what happens when they end.
3. Free terms follow the official live page; blogs, posts, and other people's tutorials don't count.
4. Never keep important data in a single free tier; if the backup breaks, one outage loses everything.
5. Don't register for the user without asking; get a yes before claiming anything.
6. Never invent numbers: quotas, validity, and limits only as verified — mark anything unverified as "unverified".

Full rules: see `SKILL.md`.

---

## 中文

### 这是什么

一个给 AI 助手用的 skill：按用途选组件、按顺序领账号、连起来、部署、定期复核。每个组件的免费额度、限制、到期后会怎样，全部说清，不编造数字。

它来自 2026 年 11 月连续一周的实战沉淀：从零开始，一个一个把 Render、Altare、Cloudflare、GitHub、Kaggle、Colab、Hugging Face、Muse 邮箱、eu.org、is-a.dev、thedev.id、AWS Quick、URnetwork、ModelScope AMD 的免费档领下来，搭成个人作品集网站并跑通免费 GPU。踩过的坑、被条款拦住的地方，都写进了规则里。

### 能干什么

- **按用途选组件**：静态网站托管、代码仓库与开发环境、免费 GPU 算力、邮箱、免费域名、家宽代理出口、AI 聊天试用，每种用途一个首选、一个备选。
- **五步工作流**：选组件 → 领账号 → 连起来 → 部署 → 维护，每步都有验收标准。
- **硬规则**：不绑卡、不填手机号、只用 $0、条款以官网实时页面为准、重要数据不只放一份免费档、不编造数字。
- **避坑清单**：14 条实战踩过的坑，每条都标了出处（条款原文、官网页面或实测）。
- **免费域名指南**：eu.org、is-a.dev、thedev.id 三条线的真实申请流程，包括 PR 模板怎么填、等多久、哪些坑。
- **示例方案**：一份用真实组件拼出来的 $0 个人云搭建方案，每月花费 $0。

### 安装使用

```bash
npx skills add WanCai8908/zero-cloud
```

装好后直接对助手说：

- “我想搭个自己的个人云，但不想花钱”——按工作流给一套完整方案。
- “有没有免费的 GPU？”——只看算力部分的选型。
- “免费域名怎么申请？”——按 `references/domains.md` 走三条线。
- “我这套免费组合有没有坑？”——对照避坑清单复核一遍。

第一次使用前，先建一个清单文件（例如 `my-cloud.md`），按 `SKILL.md` 里“领账号”一节的格式记下每个账号的免费档名字、额度、到期时间；以后复核就靠它。

### 硬规则（摘要）

1. 不绑卡、不填手机号——违反任何一条就停下，换备选。
2. 只用 $0；试用期、一次性额度可以进方案，但到期后会怎样必须说清。
3. 免费条款以官网实时页面为准；博客、帖子、别人的教程怎么说都不算数。
4. 重要数据不只放一份免费档；备份断了，免费档一出问题就全丢。
5. 不替用户擅自注册；动手领之前先让用户点头。
6. 不编造数字：额度、有效期、限制只写核实过的，拿不准的写“未核实”。

完整规则见 `SKILL.md`。

---

## What's inside / 目录结构

```
zero-cloud/
├── README.md                  This file / 仓库首页（本文件）
├── SKILL.md                   Main file: iron rules, selection table, workflow, pitfalls list, red lines / 主文件：铁律、选型表、工作流、避坑清单、红线
├── references/
│   ├── components.md          Component list & quota table (every number tagged with its verification date) / 组件清单与额度表（每个数字都标了核实日期）
│   ├── domains.md             Free-domain application guide (eu.org / is-a.dev / thedev.id) / 免费域名申请指南（eu.org / is-a.dev / thedev.id）
│   └── pitfalls.md            Pitfalls & terms red lines (each tagged with its source) / 避坑与条款红线（每条都标了出处）
└── examples/
    └── sample-setup.md        Sample $0 personal-cloud setup (a combination built from real components) / 示例 $0 个人云搭建方案（真实组件拼出来的组合）
```

## Install on other tools / 跨平台安装

This skill uses the open SKILL.md standard (donated to the Linux Foundation on 2026-10-22). The content stays the same everywhere — only the install location differs.

本 skill 用的是开放标准 SKILL.md 格式（2026-10-22 已捐给 Linux 基金会），内容不用改，各家只是安装位置不同：

| Tool / 工具 | Install / 安装方法 |
| --- | --- |
| Claude Code | `npx skills add WanCai8908/zero-cloud` |
| Codex | Copy the skill folder to `.agents/skills/zero-cloud/` in the project, or `~/.agents/skills/zero-cloud/` for your user account / 把 skill 文件夹拷到项目 `.agents/skills/zero-cloud/`，或用户级 `~/.agents/skills/zero-cloud/` |
| Antigravity / 反重力 | `npx skills add WanCai8908/zero-cloud -a antigravity`, or copy to `.agents/skills/`; global: `~/.gemini/config/skills/` / 或拷到 `.agents/skills/`；全局 `~/.gemini/config/skills/` |
| Gemini CLI | Copy to `~/.gemini/skills/` or `~/.agents/skills/` / 拷到 `~/.gemini/skills/` 或 `~/.agents/skills/` |
| WorkBuddy （腾讯） | Copy the skill folder to `~/.workbuddy/skills/` and restart, or upload a ZIP from the sidebar "Expert-Skill Connector" / 把 skill 文件夹拷到 `~/.workbuddy/skills/` 后重启，或打 ZIP 从侧边栏“Expert-Skill Connector”上传 |
| MarsCode / 豆包 | SKILL.md is not natively supported: add a pointer rule in `.marscode/rules/zero-cloud.md` so it reads `skills/zero-cloud/SKILL.md` on related topics / 不原生支持 SKILL.md：在 `.marscode/rules/zero-cloud.md` 里加一行指针规则，让它在相关话题时读 `skills/zero-cloud/SKILL.md` |
| DeepSeek | No skill system of its own; plug the DeepSeek model into a host that supports skills (Claude Code / Codex, etc.) / 没有自己的 skill 系统；把 DeepSeek 模型接进 Claude Code / Codex 等支持 skill 的宿主里用 |

## Acknowledgements / 致谢与来源说明

- Method distilled from hands-on practice, 2026-11-21 → 2026-11-27: claiming and deploying the free tiers of Render, Altare, Cloudflare Pages, GitHub, Kaggle, Google Colab, Hugging Face, Muse Mail, eu.org, is-a.dev, thedev.id, AWS Quick, URnetwork, and ModelScope × AMD. / 方法沉淀自 2026-11-21 至 2026-11-27 的实战：Render、Altare、Cloudflare Pages、GitHub、Kaggle、Google Colab、Hugging Face、Muse 邮箱、eu.org、is-a.dev、thedev.id、AWS Quick、URnetwork、ModelScope × AMD 的免费档领取与部署。
- Every component's quota and limits were verified against the official pricing page, billing page, or console at the time; verification dates are in `references/components.md`. Free terms change — re-check the official site before using them. / 每个组件的额度与限制均以当时官网定价页、账单页、控制台实测为准，核实日期写在 `references/components.md` 里；免费条款随时会变，用之前请对照官网复核。
- This skill only gives plans and steps — it never registers for any service on your behalf. Read the official terms before claiming a free tier. / 本 skill 只给方案和步骤，不替用户注册任何服务；领取免费资源前请自行阅读官方条款。
