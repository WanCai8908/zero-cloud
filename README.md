# zero-cloud · $0 个人云 skill

不花一分钱、不绑卡、不用手机号，把**托管、代码、算力、邮箱、域名**各领一个免费档，连成一套能用的个人云。

## 这是什么

一个给 AI 助手用的 skill：按用途选组件、按顺序领账号、连起来、部署、定期复核。每个组件的免费额度、限制、到期后会怎样，全部说清，不编造数字。

它来自 2026 年 11 月连续一周的实战沉淀：从零开始，一个一个把 Render、Altare、Cloudflare、GitHub、Kaggle、Colab、Hugging Face、Muse 邮箱、eu.org、is-a.dev、thedev.id、AWS Quick、URnetwork、ModelScope AMD 的免费档领下来，搭成个人作品集网站并跑通免费 GPU。踩过的坑、被条款拦住的地方，都写进了规则里。

## 能干什么

- **按用途选组件**：静态网站托管、代码仓库与开发环境、免费 GPU 算力、邮箱、免费域名、家宽代理出口、AI 聊天试用，每种用途一个首选、一个备选。
- **五步工作流**：选组件 → 领账号 → 连起来 → 部署 → 维护，每步都有验收标准。
- **硬规则**：不绑卡、不填手机号、只用 $0、条款以官网实时页面为准、重要数据不只放一份免费档、不编造数字。
- **避坑清单**：14 条实战踩过的坑，每条都标了出处（条款原文、官网页面或实测）。
- **免费域名指南**：eu.org、is-a.dev、thedev.id 三条线的真实申请流程，包括 PR 模板怎么填、等多久、哪些坑。
- **示例方案**：一份用真实组件拼出来的 $0 个人云搭建方案，每月花费 $0。

## 目录结构

```
zero-cloud/
├── README.md                  仓库首页（本文件）
├── SKILL.md                   skill 主文件：铁律、选型表、工作流、避坑清单、红线
├── references/
│   ├── components.md          组件清单与额度表（每个数字都标了核实日期）
│   ├── domains.md             免费域名申请指南（eu.org / is-a.dev / thedev.id）
│   └── pitfalls.md            避坑与条款红线（每条都标了出处）
└── examples/
    └── sample-setup.md        示例 $0 个人云搭建方案（真实组件拼出来的组合）
```

## 安装使用

```bash
npx skills add WanCai8908/zero-cloud
```

装好后直接对助手说：

- “我想搭个自己的个人云，但不想花钱”——按工作流给一套完整方案。
- “有没有免费的 GPU？”——只看算力部分的选型。
- “免费域名怎么申请？”——按 `references/domains.md` 走三条线。
- “我这套免费组合有没有坑？”——对照避坑清单复核一遍。

第一次使用前，先建一个清单文件（例如 `my-cloud.md`），按 `SKILL.md` 里“领账号”一节的格式记下每个账号的免费档名字、额度、到期时间；以后复核就靠它。

## 跨平台安装

本 skill 用的是开放标准 SKILL.md 格式（2026-10-22 已捐给 Linux 基金会），内容不用改，各家只是安装位置不同：

| 工具 | 安装方法 |
| --- | --- |
| Claude Code | `npx skills add WanCai8908/zero-cloud` |
| Codex | 把 skill 文件夹拷到项目 `.agents/skills/zero-cloud/`，或用户级 `~/.agents/skills/zero-cloud/` |
| 反重力 Antigravity | `npx skills add WanCai8908/zero-cloud -a antigravity`，或拷到 `.agents/skills/`；全局 `~/.gemini/config/skills/` |
| Gemini CLI | 拷到 `~/.gemini/skills/` 或 `~/.agents/skills/` |
| WorkBuddy（腾讯） | 把 skill 文件夹拷到 `~/.workbuddy/skills/` 后重启，或打 ZIP 从侧边栏“Expert-Skill Connector”上传 |
| 豆包 MarsCode | 不原生支持 SKILL.md：在 `.marscode/rules/zero-cloud.md` 里加一行指针规则，让它在相关话题时读 `skills/zero-cloud/SKILL.md` |
| DeepSeek | 没有自己的 skill 系统；把 DeepSeek 模型接进 Claude Code / Codex 等支持 skill 的宿主里用 |

## 硬规则（摘要）

1. 不绑卡、不填手机号——违反任何一条就停下，换备选。
2. 只用 $0；试用期、一次性额度可以进方案，但到期后会怎样必须说清。
3. 免费条款以官网实时页面为准；博客、帖子、别人的教程怎么说都不算数。
4. 重要数据不只放一份免费档；备份断了，免费档一出问题就全丢。
5. 不替用户擅自注册；动手领之前先让用户点头。
6. 不编造数字：额度、有效期、限制只写核实过的，拿不准的写“未核实”。

完整规则见 `SKILL.md`。

## 致谢与来源说明

- 方法沉淀自 2026-11-21 至 2026-11-27 的实战：Render、Altare、Cloudflare Pages、GitHub、Kaggle、Google Colab、Hugging Face、Muse 邮箱、eu.org、is-a.dev、thedev.id、AWS Quick、URnetwork、ModelScope × AMD 的免费档领取与部署。
- 每个组件的额度与限制均以当时官网定价页、账单页、控制台实测为准，核实日期写在 `references/components.md` 里；免费条款随时会变，用之前请对照官网复核。
- 本 skill 只给方案和步骤，不替用户注册任何服务；领取免费资源前请自行阅读官方条款。
