# 快速开始

[English](Quick-Start) · 简体中文

当前版本：2.3.0 · [主仓库](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> 本 Wiki 随 2.3.0 更新；字段级细节以主仓库 README、`docs/` 与使用指南为准。

从零把 ResumeForge 跑起来。全程不需要注册账号，也不需要任何 API Key 就能先用起来。

---

## 方式一：桌面安装版（Windows `.exe` / macOS `.dmg`）

到 [Releases 页面](https://github.com/magicapple123/ResumeForge/releases) 或 [官网](https://magicapple123.github.io/ResumeForge-official/) 下载对应平台的安装包：

| 平台 | 文件 | 装完怎么用 |
| --- | --- | --- |
| Windows 10/11（x64） | `ResumeForge-Setup-<版本>.exe` | 双击安装，从开始菜单启动 |
| macOS 14+（Intel / Apple Silicon） | `ResumeForge-<版本>-x64.dmg` / `-arm64.dmg` | 把应用拖进「应用程序」，从那里启动 |

- **是原生窗口、内置后端**：不需要命令行，也不用记地址；关窗口时会弹卡片让你选「最小化到托盘」或「退出应用」，可勾「记住我的选择」。桌面版的设置里还有「开机时自动启动」开关。
- **数据在用户目录**：Windows 是 `%APPDATA%\ResumeForge\data`，macOS 是 `~/Library/Application Support/ResumeForge/data`。覆盖安装不动数据——历史迁移「1.x → 2.0 整包归档」是例外，见 **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)**。
- **安装包未签名、未公证**：Windows 提示「Windows 保护了你的电脑」时点**更多信息 → 仍要运行**；macOS 提示「无法验证开发者」时，在「应用程序」里**右键 →「打开」**。不要为此关闭安全软件。SignPath 测试签名链路已接通，但生产证书仍在等待签发，Release 上现有的包仍是未签名包。
- **macOS 首次启动会在线装配 Python 运行时**（需联网，数分钟），之后日常使用不再依赖网络；Apple Silicon 选 arm64 包、Intel 选 x64 包。Intel Mac 可运行应用、可用**远程**语义检索，但不能用本地模型。
- **应用内更新**：启动约 1.5 秒后检查一次，只有真有新版本且未被「稍后 / 跳过此版本」跳过时才弹统一更新窗口，显示当前与最新版本、安装包大小、更新内容（3 行折叠可展开）和下载进度；`.sha256` 校验通过后才出现「重启并安装」。「稍后」24 小时内不再提醒、「跳过此版本」永久跳过该版、下载中「隐藏」只关窗而后台继续。没有新版本时启动不弹任何提示；非 Windows 平台主按钮是「下载安装包」，不出现「重启并安装」。

---

## 选哪个包

| 发行包 | 形态 | 适用场景 |
| --- | --- | --- |
| `ResumeForge-Setup-<版本>.exe` | Windows 安装版，自动加快捷方式 | 大多数 Windows 用户 |
| `ResumeForge-<版本>-x64.dmg` / `-arm64.dmg` | macOS 安装版 | 大多数 macOS 用户（Intel 选 x64、Apple Silicon 选 arm64） |
| `ResumeForge-<版本>-windows.zip` | Windows 便携包：解压即用，不写系统目录 | 不想安装、要放 U 盘或换机迁移 |
| `ResumeForge-<版本>-macos.zip` | macOS 便携包：双击 `start.command` | 不想装 dmg，只想试一下 |
| `ResumeForge-<版本>-linux.zip` | Linux 便携包：执行 `bash start.sh` | 不想安装 Linux 版，只想试一下 |
| `ResumeForge-<版本>-x86_64.AppImage` / `-arm64.AppImage` | Linux 单文件应用：标记可执行后运行 | 大多数 Linux 用户（glibc ≥ 2.31；Ubuntu 22.04+、Debian 12+、Fedora 38+ 等） |
| `ResumeForge-<版本>-all.zip` | **三平台**便携包合集 | 手头有 Windows、macOS 与 Linux |
| 源码（`git clone`） | 自行运行，需要 Python 与 Node.js | 要读源码或改代码 |

每个发布文件都附同名 `.sha256`。Windows 用 `Get-FileHash .\ResumeForge-<版本>-windows.zip -Algorithm SHA256`，macOS / Linux 用 `shasum -a 256 <文件>`，与文件里的值比对即可。桌面安装版与便携版都**无需手动安装前端依赖**；只有手动从源码启动才需要。

---

## 环境要求

| 依赖 | 版本 |
| --- | --- |
| Python | **3.11 – 3.13** |
| Node.js | **≥ 20.19.0** |
| pnpm | **12.21.0**，由 corepack 按 `packageManager` 解析（无需单独安装 pnpm） |

> ⚠️ **Python 3.14 暂不支持**：锁定的后端依赖还没有对应的 cp314 轮子，安装时会退化成源码编译并失败。只装了 3.14 的电脑，启动器会自动准备一个受支持的版本。**用安装版或一键启动就不必手动装 Python 与 Node.js**。

---

## 方式二：一键启动（便携包 / 源码包）

解压便携包，或从 Git 克隆：

```powershell
git clone https://github.com/magicapple123/ResumeForge.git; cd ResumeForge
```

### Windows：双击 `start.cmd`

首次运行会自动准备 Python 与 Node.js 运行时 → 创建后端虚拟环境 → 安装缺失的前后端依赖 → 启动后端并打开浏览器。前端依赖用 `pnpm install --frozen-lockfile` 安装（corepack 解析 pnpm 12.21.0，锁文件是 `pnpm-lock.yaml`）。之后再次双击即可打开项目。

### macOS：双击 `start.command`

做的事情与 Windows 一样，几个 macOS 特有的点：

- **不需要预装任何东西，也不需要 `sudo`**：缺少的 Python 与 Node.js 以**便携版**下载并解压到项目内的 `runtime/tools/`，**不写 `/usr/local`、不需要管理员密码、不碰 Homebrew / nvm**；删掉项目目录就等于卸载干净。
- **第一次双击可能被系统拦下**（未签名）：在 Finder 里**右键点 `start.command` → 打开**再确认一次；或在项目目录执行 `xattr -dr com.apple.quarantine .`。只需处置一次。
- **双击没反应**时（某些解压工具会丢掉可执行位），在「终端」里执行 `bash start.command`，效果与双击一致。

### 打开哪个地址

便携包与源码包已带构建好的前端 `frontend/dist`，由后端同源提供，**运行时不需要 Node**：打开 **`http://127.0.0.1:8005`**。`5173` 只在 dev 模式（`-FrontendMode dev` / `--frontend-mode dev`）下使用，见下方「手动启动」。

---

## 关闭与卸载

| 操作 | 方式 |
| --- | --- |
| 关闭（便携 / 源码包） | Windows 双击 `stop.cmd`、macOS 双击 `stop.command`，或点应用页头的 **退出** |
| 退出（桌面安装版） | 关窗口时弹卡片选「最小化到托盘」或「退出应用」，可勾「记住我的选择」 |
| 卸载（Windows 便携 / 源码包） | 双击 `uninstall.cmd`：删除启动器生成的东西（`.venv`、`node_modules`、`dist`、`runtime` 与缓存），**保留** `backend\data` 与 `backend\.env`；`uninstall.cmd -Purge` 连数据一起清 |
| 卸载（macOS 便携 / 源码包） | **删掉项目目录即卸载**——没有 `uninstall.command`，也没往系统里装任何东西 |
| 卸载（安装版） | Windows 系统「应用」列表里卸载；macOS 把应用拖进废纸篓。数据目录在安装目录之外，彻底清理请手动删 `%APPDATA%\ResumeForge\` / `~/Library/Application Support/ResumeForge/` |

Windows 的两种卸载模式都会先列出要删的路径，并要求手动输入 `YES` 确认。`stop.cmd` 与页头「退出」只会结束**由启动器记录并验证过**的 ResumeForge 进程（PID、启动时间与命令行三者都匹配才动手）。

---

## 端口与参数

一键启动器默认把后端监听在 `http://127.0.0.1:8005`。端口被占用时参数会原样转给启动器，**用空格分隔**，等号写法（`-BackendPort=8010`）不会被识别：

```text
Windows：start.cmd -BackendPort 8010 -FrontendPort 5174 -NoBrowser
macOS：  bash start.command --backend-port 8010 --no-browser
macOS：  bash scripts/macos/start.sh --backend-port 8010 --no-browser
```

Windows 的高级写法：`powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-ResumeForge.ps1 -BackendPort 8010`。

> 启动器会先结束**自己记录并校验过**的旧进程再重新启动；只有端口被其他程序占用时才需要你手动处理——**不要在两个相同端口上重复启动**。日志与临时进程记录在 `runtime/`（不提交到 Git）。

---

## 启动器会自动准备什么

**Windows**：先尝试用 `winget` 以当前用户身份静默安装 Python 3.11–3.13 与 Node.js LTS；`winget` 不可用或失败时，改为下载**固定版本**的官方安装器 / 便携 ZIP 并**校验 SHA-256** 后才使用，Node.js 解压到被 Git 忽略的 `runtime/tools/`，**仅供当前项目使用**。

**macOS**：总是准备**便携版**运行时到 `runtime/tools/`，不动系统里已有的解释器；下载源优先镜像，但**摘要钉死在仓库里**、逐个校验，官方源最后兜底。已有且版本满足要求的运行时会被直接复用，不会重复安装或覆盖；自动准备需要网络，首次下载可能较久，但**不会修改** `backend/data/` 或 `.env`。

---

## 方式三：手动启动（开发 / 排错 / Linux）

想自己掌控每一步、做开发调试，或者用没有一键启动器的 Linux，走这条路径。

### 后端

```powershell
cd backend
py -3 -m venv .venv
$env:PYTHONUTF8 = "1"
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

macOS / Linux 用 `.venv/bin/python` 替换 Windows 路径，Git Bash 用 `export PYTHONUTF8=1`。数据库首次启动时自动创建于 `backend/data/resume_forge.db`，可选环境变量见 [`backend/.env.example`](https://github.com/magicapple123/ResumeForge/blob/main/backend/.env.example)（**全部有默认值，不配置也能运行**）。

### 前端

在另一个终端：

```powershell
cd frontend
corepack pnpm install --frozen-lockfile
pnpm run dev
```

`pnpm run dev` 打开 `http://localhost:5173`，`/api` 已代理到 8000 端口；开发模式下按住 **Alt+Shift（Windows）/ Option+Shift（macOS）** 点元素可用 code-inspector 跳到源码行。**生产部署不能只复制 `dist` 后直接打开**：静态服务器需要支持 SPA history fallback，并把同源 `/api` 请求转发到后端。

---

## 第一步：配置大模型（可选）

> **不想配模型也能用**：岗位解析、资料解析、匹配度五类结论、写作增强的版本对比、质量与合规检查、模板渲染与全部导出格式**都是本地规则，离线可用**。只有「生成」类动作（AI 定制简历、岗位解读、模拟面试、求职助手、面试深挖）才需要模型；用 Ollama / LM Studio 这类本地模型时，连生成也不出本机。

打开左侧 **设置 →「AI 模型」** → 选内置预设（自动填充接口地址与模型名）或「自定义模型」→ 填 API Key → 点「**测试连接**」。内置 **22 个预设**（DeepSeek、通义千问、豆包、智谱 GLM、硅基流动、Kimi、腾讯混元、OpenAI、Claude、Gemini、百度千帆、讯飞星火、MiniMax、OpenRouter、阶跃星辰、Ollama、Grok、Mistral、LM Studio、Groq、Together AI、Perplexity）。设置页是**九组左侧导航 + 设置项搜索**：输入「镜头」「快照」「音色」即可按组高亮跳转；旧深链继续可用。

- 接口协议三种：**OpenAI 兼容（Chat Completions，默认）/ Anthropic 原生（Messages）/ OpenAI Responses（实验性）**；已保存配置不受影响，拿不准时展开「各服务商协议支持」矩阵。
- 远程地址必须 **HTTPS**，HTTP 只允许本机回环地址；修改已保存配置的 `Base URL` 时**需要重新填写 API Key**。无需鉴权的本地服务（Ollama、LM Studio）可留空 Key。
- 每个设置分区右上角有「**恢复默认**」，重置前先看「当前值 → 默认值」快照，立即生效、不需重启。

---

## 可选配置

### 配置语音转写

**设置 →「语音与面试」→「语音转写」** 里填一个 OpenAI 兼容的转写服务（接口地址 / 模型 / Key）。之后助手输入框、模拟面试答题框与复盘「追问」都能语音听写：识别结果**只填进输入框**、**由你确认后自己发送**；单段上限助手与答题框 3 分钟、追问 1 分钟。音频发给配置的服务商，本应用不保存；实时语音通话选项见 **[功能指南](Feature-Guide.zh-CN)** →「模拟面试」。

### 配置识别引擎

**设置 →「外部连接」→「识别引擎」** 三档：**自动**（配了 DeepSeek Key 走 OCR）/ **只用 OCR**（没 Key 直接报错，不静默降级）/ **只用视觉模型**（**绝不**发 OCR 请求）。OCR 不受位图预算限制，上限 100 MB / 1000 页 / 180 秒，后台任务显示真实页码进度；**没有取消端点**，界面只提供「停止等待」，断开连接不停止识别、照常计费。纯文字 PDF 仍走本机 `pypdf`；外发边界见 **[功能指南](Feature-Guide.zh-CN)** →「数据与隐私」。

### 配置语义检索

**设置 →「AI 模型」→「语义检索」** 可选本地模型（约 110–126 MB，按需下载、校验 SHA-256、数据不出本机）或**命名远程配置列表**（新建 / 编辑 / 复制 / 删除，上限 20；本地 ↔ 远程一键切换；清除密钥只清当前项）。只发白名单文本，不含姓名、电话、邮箱；**任何失败自动回退关键词检索**并在设置页显示原因。Intel Mac 无本地模型，远程检索照常可用。

---

## 第二步：走一遍完整链路

首次打开网站会自动显示**分步使用引导**；关闭后随时可点左侧导航底部的「使用指南」重新查看。欢迎向导的「载入示例数据」现在载入**随包发布的完整演示数据集**，再次点击复用同一份。

1. **我的资料** → **13 个板块 + 当前方案**。粘贴整段简历信息点「识别并填充」，也可贴截图或选 pdf/docx 文档（文字在本机提取）；方案只决定这次用哪些板块，切换不影响已保存简历与草稿。
2. **岗位** → 手动逐项填写，也可粘贴招聘信息 / 截图 / 文档后识别。**这条链路不访问招聘网站**，保存前请核对职位、公司、职责、要求与投递链接。
3. **匹配度** → 读取资料与岗位要求逐条对照，给出五类结论与 0–100 参考分（仅展示辅助）。
4. **简历中心** → 三条路：**AI 定制**、**自行编写**、**通用简历**。
5. **制作台** → 左栏调排版与篇幅（**普通简历 / 长 CV**，上限末尾有「不限」），中栏改内容，右栏「精确」预览就是导出引擎排出的 PDF，然后导出。

> **网申资料**是给「网申填表」单独准备的一区（证件、学籍、家庭、到岗信息等），与简历资料并列；**生成简历不读它**，它只用于填表，填表时学到的新字段也落在这里。

---

## 运行测试

```powershell
cd backend
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.venv\Scripts\python.exe -m ruff check .
.venv\Scripts\python.exe -m pytest --cov=app --cov-config=../pyproject.toml
```

```bash
cd frontend
corepack pnpm install --frozen-lockfile
pnpm test
pnpm run format:check
pnpm run lint
pnpm run build
```

当前规模：后端与前端合计 **11,000+ 个测试用例**，后端覆盖率门槛 **80%**（低于门槛 CI 会失败），确切数字以每次 CI 的汇总行为准。

---

## 遇到问题

| 症状 | 去看 |
| --- | --- |
| 依赖装不上（最常见，基本都是网络原因） | **[常见问题](FAQ.zh-CN)** →「依赖安装失败」 |
| 启动报错、端口被占用 / macOS 双击没反应或提示无法验证开发者 | **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)** →「启动失败排查」 |
| 模型连接失败、超时 | **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)** →「模型连不上」 |
| 历史迁移：从 1.x 升到 2.0，旧数据去哪了 | **[排错与升级](Troubleshooting-and-Upgrade.zh-CN)** →「从 1.x 到 2.0」（旧库整包归档在 `legacy-archive/<时间戳>/`） |

> 启动失败时窗口**不会**自动关（`start.cmd` 结束前会停住），可以从容读完提示再截图反馈。
