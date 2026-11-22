# 简历通 ResumeForge · Wiki

[English](Home) · 简体中文

当前版本：2.3.0 · [主仓库](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> 本 Wiki 随 2.3.0 更新；字段级细节以主仓库 README、`docs/` 与使用指南为准。

---

## 这是什么

求职期间的资料是散的：JD 在收藏夹、简历有七八个版本、投递进度记在备忘录、面试完就忘了被问什么。

更要紧的是第二个问题：**生成模型会润色表述，也会编造事实。** 简历工具最危险的行为不是排版难看，而是把你没做过的事写进去——面试官追问两句就露馅。ResumeForge 因此把「事实」与「表述」拆开单独管理：只有事实台账里状态为「已确认」的条目参与生成，生成结果里的学校、公司、项目名会与资料库逐条比对，不一致时给出**防虚构警告**；正文仍含【待补】标记时，导出会被拦下并标注具体位置。

围绕这条主线：岗位与资料是输入，简历是产物，投递台与求职进度是执行与反馈，模拟面试与面试深挖是检验——检验的结果又能反过来修简历。

<p align="center">
  <img src="https://raw.githubusercontent.com/magicapple123/ResumeForge/main/docs/images/home.png" alt="简历通首页：进度清单、岗位与简历统计、按紧急度分色的近期提醒" width="900">
</p>

---

## 从这里开始

| 我想…… | 去哪 |
| --- | --- |
| 先看看它长什么样，不装也行 | **[在线体验](https://magicapple123.github.io/ResumeForge-official/demo.html)**（只读演示，数据为虚构样本） |
| 把它装到自己电脑上跑起来 | **[快速开始](Quick-Start.zh-CN)** |
| 弄清每个界面怎么用 | **[功能指南](Feature-Guide.zh-CN)** |
| 配置大模型 | **[快速开始](Quick-Start.zh-CN)** →「第一步：配置大模型」 |
| 解决启动失败 / 装不上依赖 | **[常见问题](FAQ.zh-CN)** 或 **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)** |
| 知道我的数据去了哪 | **[功能指南](Feature-Guide.zh-CN)** →「数据与隐私」 |
| 载入随包发布的示例数据集 | **[快速开始](Quick-Start.zh-CN)** →「走一遍完整链路」 |
| 参加这个项目的开发 | 见本页下方「参与开发」一节 |
| 看完整的字段级说明 | [使用指南](https://github.com/magicapple123/ResumeForge/blob/main/docs/user-guide.md)（最权威） |

---

## 2.x 更新要点

### 一处统一的更新窗口

Windows 桌面版从启动提示、设置和「关于」进入的都是同一个**应用内更新窗口**；发布说明随界面语言切换，下载、SHA-256 校验与重启安装都在窗口内给反馈。安装前会等待已退出的后端释放监听端口，端口仍被占用或无法确认停止时会阻止安装，不覆盖正在运行的文件。详见 **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)**。

### 三平台发行

官方发行覆盖 Windows 10/11（x64）、macOS 14+ 与 Linux（x86_64 / aarch64，glibc ≥ 2.31）。首启语言跟随系统语言：中文系统用中文，其它系统默认英文，手动切换过则以用户选择为准。Linux 是单文件 AppImage（或便携包），按架构下载后手动替换；各形态见 **[快速开始](Quick-Start.zh-CN)**。

### 识别与语音等新能力

扫描件 PDF 与证书照片可按设置里的**识别引擎**转成文字；纯文字 PDF 仍走本机 `pypdf`。可以口述一条资料、逐字段校对后再插入；模拟面试支持可配置的面试官语音与默认关闭、只存本机的摄像头录像。每项的短小节都在 **[功能指南](Feature-Guide.zh-CN)**，字段级细节指向主仓库。

---

## 核心概念：为什么值得用

### 事实台账——防虚构的机制

每条要写进简历的说法记成一条，包含四件事：**原始事实**、**简历表述**、**承担程度**（参与 / 负责模块 / 主导 / 项目负责人）与**个人边界**。三道闸门：

1. 只有「**已确认**」的条目会作为事实参与 AI 生成，未确认的说法被**显式避开**；
2. 生成结果里的学校、公司、项目名自动与资料库**逐条比对**，不一致时给出警告；
3. 正文还留着【待补】标记时，导出会被**直接拦下并指出具体位置**。

### 匹配度不输出百分比评分

结论只能是五类：**已匹配 / 表达缺口 / 证据不足 / 真实缺口 / 待确认**。分数会让人误以为它能决定投递结果，而五类结论说明的是「为什么」，可以直接指导改简历。另有 0–100 的**匹配度参考分**，明确标注**仅作展示辅助、不参与投递准入**，并带免责说明。

---

## 主要功能一览

| 模块 | 一句话 |
| --- | --- |
| 📋 岗位管理 | 手动填写、粘贴招聘信息、贴截图或上传文档识别；一次粘贴多份会自动拆分并先逐条确认；备选岗位暂存待核对的信息 |
| 📈 匹配度与选岗 | 需求解读给出结构化需求与原文证据；五类结论不带百分比，外加 0–100 参考分；批量分析与 2–12 个岗位的 AI 对比选岗 |
| 👤 个人资料库 | **13 个板块 + 当前方案**：方案只记参与范围、不复制资料；板块可自建，自定义字段可选纸面位置 |
| 🧾 事实台账 | 事实与表述分离，只有「已确认」的条目参与生成，未确认的说法显式避开 |
| 📝 网申资料 | 证件、学籍、家庭、到岗等统一管理的网申补充区；网申填表会读它，**生成简历不读它** |
| 🤖 AI 定制简历 | 按 JD 筛选事实并流式生成，可选美化强度、篇幅（含**「不限」**）、字号与 6 套内置模板 |
| ✍️ 自行编写简历 | 从个人资料预填后自由修改；STAR 量化、话术、润色、中英互译与版本差异都在本机计算 |
| 🛡 质量与合规 | 查重 / 敏感词 / 夸大风险 / 深挖风险 / 合规 / ATS 本地检测，与事实台账联动 |
| 📄 多格式导出 | PDF / Word / HTML / Markdown / txt 由服务端同一份排版结果渲染；JSON 含完整文档结构；精确预览看到的就是导出的 PDF |
| 📦 交付包与分享包 | 交付包把所选格式打成一个 zip（可归档原件与哈希清单）；离线分享包是脱敏 HTML / PDF + 只读快照 |
| 🚀 投递台 | 按关键词与城市采集岗位，确认后由你自己启动本机浏览器投递；**只接纳来源在招聘网站内的岗位** |
| 🖥 网申填表 | 独立专用浏览器整页读取后逐条核对再填；**只填不交**、只写文本类控件 |
| 🎯 求职进度、提醒与内推 | 一家公司一条记录走完「已投递 → … → Offer」；提醒按紧急度分色，内推记录转化率 |
| 🎤 面试全流程 | 个性化题库、逐轮模拟面试、按台账逐条压力测试的面试深挖、可检索的面经 |
| 🗂 资料箱与表达资产库 | 证书、作品、链接与笔记集中管理并带附件；收藏好用的表达，换简历时一键插入 |
| 📈 求职统计 | 转化与卡点、时间与节奏、渠道与去向、简历与健康度四个主题，每张图各有口径 |
| 💬 求职助手「投投」 | 流式问答，可查库、可引用资料，**只在明确要求时写数据**；单击悬浮球开助手、双击开剪贴板 |
| ♻️ 回收站 | **24 类**内容删除后先进回收站，可批量恢复，二次确认才彻底删除 |
| 🧭 公司调研 | 填公司名后同时给出资料卡片与带编号引用的联网简报；「深度调研」默认关、按查询词条数计费 |
| 📄 外部简历 | 上传在别处生成的 PDF / Word / txt / Markdown，存成只读快照做文本级检查，可「用于面试」；不进制作台、不参与导出 |
| ⚙️ 求职偏好 | 把长期约束（方向、城市、薪资底线等）记下来，只约束助手行为，不写进简历正文或事实台账 |
| 🔓 登录状态 | 投递浏览器、网申浏览器、门户 Cookie 分别检测与重新登录；读不到信号显示「无法判断」 |
| 🔍 扫描件识别 | 无文字层的扫描件按识别引擎设置转成文字；纯文字 PDF 仍走本机 `pypdf` |
| 🎥 面试摄像头 | 默认关、只录画面不录声音、只存本机、默认 7 天过期且不进备份；抽帧用于镜头表现反馈 |
| 🧠 助手记忆 | 七类求职事实可逐条编辑、停用或删除；自动抽取默认关闭，消息下方标明参考了几条记忆 |
| 🔔 跟进巡检 | 任务卡开启后检查超过 7 天没更新的进行中投递，生成跟进清单或确认状态卡；卡面只陈述事实 |
| 🧾 交付单 | 点「我已提交」后冻结投递快照，交付单列出投了哪版简历、填了哪些字段与还差哪些人工步骤 |

完整特性清单（**83 项**，含字段细节）见 [README 的功能特性表](https://github.com/magicapple123/ResumeForge/blob/main/README.zh-CN.md#-功能特性)。

---

## 数据与隐私（三句话版）

- **默认留在本机。** 业务数据存在本机数据目录（主库 `resume_forge.db`；桌面安装版 Windows 在 `%APPDATA%\ResumeForge\data`，macOS 在 `~/Library/Application Support/ResumeForge/data`）；附件与照片也在同一目录，导出、渲染、PDF 生成都在本机完成。
- **只有你主动配置并触发的动作才会发出请求。** **照片不会发送给模型**；扫描件按识别引擎设置发给 DeepSeek OCR 或你配置的模型服务商，界面会写明当前选择。面试摄像头的抽帧只发给你配置的模型做在场判断，录像留在本机且不进备份。
- **默认只监听回环地址。** 这是**单用户**工具，没有账号体系，暴露到局域网或公网等于把数据库交给别人。

**有两条链路会访问招聘网站**：**投递台**（采集 + 投递）与**网申填表**。两者都通过 CDP 连接你自己登录的浏览器，**不保存密码、Cookie、令牌或验证码**；网申**只填不交**。细节见 **[功能指南 § 数据与隐私](Feature-Guide.zh-CN)** 与 [SECURITY.md](https://github.com/magicapple123/ResumeForge/blob/main/SECURITY.md)。

---

## Wiki 页面

| 页面 | 内容 |
| --- | --- |
| **[快速开始](Quick-Start.zh-CN)** | 环境要求、发行包怎么选、安装版 / 一键启动 / 手动启动、首次配置（侧边栏同时给出英文版入口） |
| **[功能指南](Feature-Guide.zh-CN)** | 按求职流程串起各功能的用法与关键概念 |
| **[常见问题](FAQ.zh-CN)** | 高频问题、错误提示对照、怎么反馈问题 |
| **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)** | 启动失败排查、数据备份、升级与回滚（含历史迁移说明：1.x → 2.0 整包归档） |

> **Wiki 与仓库文档的分工**：本 Wiki 是**导航门户**，不是权威正文；字段级细节、架构与提示词调参都在仓库的 [`docs/`](https://github.com/magicapple123/ResumeForge/tree/main/docs) 目录，随代码一起更新。

---

## 参与开发

技术栈：**React + TypeScript + Ant Design 6 + Vite**（前端）/ **FastAPI + SQLAlchemy 2.0 + SQLite**（后端）。前端用 pnpm 12.21.0，由 corepack 按 `packageManager` 解析。

```powershell
cd frontend; corepack pnpm install --frozen-lockfile
cd backend;  .venv\Scripts\python.exe -m ruff check .; .venv\Scripts\python.exe -m pytest
cd frontend; pnpm run format:check; pnpm run lint; pnpm test
```

当前测试规模 **11,000+ 个用例**，后端覆盖率门槛 **80%**（低于门槛 CI 会失败）。开始之前请读 [CONTRIBUTING.md](https://github.com/magicapple123/ResumeForge/blob/main/CONTRIBUTING.md) 与 [AGENTS.md](https://github.com/magicapple123/ResumeForge/blob/main/AGENTS.md)。

- 修 bug 请先补一个能复现的测试，再改实现；
- 用户可见的行为变化请同步更新 README、`docs/user-guide.md`、应用内使用指南与 `CHANGELOG.md`；
- 新增数据表或列必须写 Alembic 迁移与降级脚本；
- 提交信息遵循 Conventional Commits（`feat:` / `fix:` / `docs:` …）。

**开发者文档索引**：[项目导航图](https://github.com/magicapple123/ResumeForge/blob/main/docs/PROJECT_MAP.md) · [架构设计](https://github.com/magicapple123/ResumeForge/blob/main/docs/architecture.md) · [简历文档模型](https://github.com/magicapple123/ResumeForge/blob/main/docs/resume-document-model.md) · [升级与回滚](https://github.com/magicapple123/ResumeForge/blob/main/docs/upgrading.md) · [变更记录](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md)。

---

## 许可证

[Apache-2.0](https://github.com/magicapple123/ResumeForge/blob/main/LICENSE) © 2026 magicapple123

- 可自由商用、修改、闭源分发或再许可，保留版权与许可声明、在修改过的文件中标注变更，并在分发时附带许可证副本。
- **1.0.2 及更早版本以 MIT 授权发布**，该授权对这些版本持续有效且不可撤销。
- **代码授权不包含商标授权**：项目名称「简历通 ResumeForge」、图标与 logo 不随许可证一并授权。

如果这个项目帮你少踩了一个坑，去仓库给个 ⭐ 会让我知道它值得继续维护。
