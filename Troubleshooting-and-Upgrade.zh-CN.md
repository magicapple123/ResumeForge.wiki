# 排错与升级

[English](Troubleshooting-and-Upgrade) · 简体中文

当前版本：2.3.0 · [主仓库](https://github.com/magicapple123/ResumeForge) · [CHANGELOG](https://github.com/magicapple123/ResumeForge/blob/main/CHANGELOG.md) · [Releases](https://github.com/magicapple123/ResumeForge/releases)

> 本 Wiki 随 2.3.0 更新；字段级细节以主仓库 README、`docs/` 与使用指南为准。

启动失败怎么查、数据怎么备份、怎么升级而不丢东西。用页面右侧的 **Pages** 目录树快速跳转。

---

## 目录

- 启动失败排查
- 模型连不上
- 升级到新版本
- 从 1.x 到 2.0：整包归档 + 全新库
- 数据备份与恢复
- 迁移与回滚
- 彻底卸载
- 保留哪些文件
- 相关文档

---

## 启动失败排查

### 第一步：拿到完整输出

启动失败时窗口**不会**自动关（`start.cmd` 结束前会停住），可以从容读完提示。若确实一闪而过，手动运行启动器：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\Start-ResumeForge.ps1
```

### 第二步：看日志的最后几行

| 文件 | 对应 |
| --- | --- |
| `runtime/backend.stderr.log` | 后端启动失败 |
| `runtime/frontend.stderr.log` | 前端启动失败 |

控制台会**直接打印**日志末尾，不用自己翻文件。日志与临时进程记录都在 `runtime/`（**不提交到 Git**）。

### 第三步：按提示处置

| 提示 | 原因 | 怎么做 |
| --- | --- | --- |
| 依赖安装失败 | 网络（官方 PyPI / pnpm 镜像慢或超时）；pip 错误现在按原因分类 | 按显示的那一条动作处理，见 [常见问题](FAQ.zh-CN) →「依赖安装失败」 |
| 「安装包不完整，后端无法启动」 | 解压出来的文件不齐 | 重新下载完整压缩包，用同名 `.sha256` 校验 |
| 找不到 `pnpm-lock.yaml` | 不是在项目根目录双击 `start.cmd`，或用了旧的 npm 时代压缩包 | 从项目根目录双击；手动安装用 `corepack pnpm install --frozen-lockfile`（pnpm 12.21.0） |
| 端口被占用 | 其他程序或上次残留进程 | 启动器会清理自己记录过的进程；否则指定别的端口 |
| Python 3.14 相关报错 | 3.14 无可用轮子 | 用 3.11–3.13；启动器会自动准备 |
| macOS「无法验证开发者」 | 安装包与脚本未签名 | 右键 →「打开」，或 `xattr -dr com.apple.quarantine <路径>` |
| macOS 双击没反应 | 解压工具丢了可执行位 | 在终端执行 `bash start.command` |

> Linux AppImage：托盘图标缺失导致卡在「Startup failed」的问题已在 2.2.1 修复——现在会回退图标或跳过托盘，窗口与后端照常启动。

### 端口

一键启动器默认后端 **8005**（同源提供已构建好的前端，运行时不需要 Node）；手动开发流程默认后端 `8000`、前端 `5173`，**`5173` 只在 dev 模式下使用**。

```text
Windows：start.cmd -BackendPort 8010 -FrontendPort 5174 -NoBrowser
macOS：  bash start.command --backend-port 8010 --no-browser
```

参数用**空格分隔**（`-BackendPort=8010` 不会被识别）。启动器会固定前端代理到本次启动的后端，并只结束**自己记录并校验过**的进程（PID、启动时间与命令行三者都匹配）。**不要在两个相同端口上重复启动。**

---

## 模型连不上

完整排查路径见 [AI 故障排查](https://github.com/magicapple123/ResumeForge/blob/main/docs/ai-troubleshooting.md)。以下是最高频的几条：

### 「测试连接」失败

1. **地址**：远程地址必须 **HTTPS**，HTTP 只允许本机回环地址（如 `http://localhost:11434`）；
2. **协议**：选对「接口协议」——OpenAI 兼容（Chat Completions）/ Anthropic 原生（Messages）/ OpenAI Responses（实验性）；
3. **Key**：如果**改过 `Base URL`**，必须重新填写 API Key（旧值可能是脱敏占位符）；
4. **无需鉴权的本地服务**（Ollama / LM Studio）可留空 API Key；
5. **返回 3xx**：文案会告诉你是被重定向到了哪个地址，请把 `Base URL` 改成最终地址，或提示少了 / 多了 `/v1`。

### 超时

调大设置页的超时时间；检查公司网络是否需要代理。设置 →「出网与代理」现在有三档、双线路测试与证书开关，设置 / 系统 / 注册表代理走同一条口径。本地模型首次加载较慢属正常。

### 输出被挤空 / 正文缺失

推理型模型把思考过程计入输出预算，预算偏紧时正文可能被挤空。处置：勾选最大输出 Token 的「**不限制**」，或手动调大数值。⚠️「不限制」**不是真的无限**——请求体不再发送 `max_tokens`，部分服务商的默认上限可能比手动设置的值更小。

### 图片识别不工作

图片附件用 OpenAI Chat Completions 的 `image_url` 格式。是否真正支持取决于所选模型及服务商，请先用服务商文档确认多模态能力。对于没有文字层的扫描件，请改配**识别引擎**（自动 / 只用 OCR / 只用视觉）。

### 输出 JSON 解析失败 / 生成内容太「空」

这些属于提示词层面的调优，见 [提示词调优](https://github.com/magicapple123/ResumeForge/blob/main/docs/prompt-tuning.md)。

---

## 升级到新版本

### 怎样算一次安全的升级

一条原则：**程序文件和数据是分开的。**

| | 位置 | 升级时 |
| --- | --- | --- |
| **程序文件** | 安装目录 / 仓库目录 | 会被替换 |
| **数据** | 数据目录（主库 `resume_forge.db`） | **不动** |
| **配置** | `backend/.env` | **不动** |

代码换成新的、依赖跟着装、`data/` 与 `.env` 原地不动。数据目录在 Git 忽略范围内，正常 `git pull --ff-only` 不会覆盖。静默安装前会先确认应用真的退出（最多等 60 秒）；端口仍被占用或无法确认停止时会阻止安装，不覆盖正在运行的文件。

### 方式一：一键更新（推荐）

在项目根目录双击 `update.cmd`（Windows）/ `update.command`（macOS），或执行 `bash update.sh`（Linux）。这一条适用于便携包与源码包——安装版没有项目目录，用下面的应用内更新窗口。

| 安装方式 | 脚本行为 |
| --- | --- |
| 从 Git 克隆的目录 | `git pull --ff-only`，然后同步后端与前端依赖（pnpm 12.21.0） |
| 从压缩包 / 便携包安装的目录 | 下载最新源码包并覆盖程序文件 |

两种情况都**不动**：`data/`、`.env`、`runtime/`、`backend/.venv/`、`frontend/node_modules/`。

**先看要做什么而不改文件**：

```powershell
powershell -File scripts\Update-ResumeForge.ps1 -DryRun        # Windows
bash scripts/macos/update.sh --dry-run                          # macOS
```

Windows 专用：`powershell -File scripts\Update-ResumeForge.ps1 -SkipDependencies` 只拉代码、不装依赖。

### 方式二：应用内更新（Windows 桌面版）

启动提示、**设置 →「更新与帮助」→ 软件更新** 与「关于」进入的都是同一个**应用内更新窗口**：

- 启动约 1.5 秒后检查一次，**只有真有新版本且未被「稍后 / 跳过此版本」跳过才弹**；窗口并排显示当前与最新版本、安装包大小、更新内容（3 行折叠可展开）与下载进度。发布说明随界面语言切换，支持粗体中的行内代码、链接与带格式的链接文字，代码里的 Markdown 符号按原文显示。
- 三个出口：**「稍后」** 24 小时内不再提醒；**「跳过此版本」** 永久跳过这一版；下载中**「隐藏」** 只关窗、后台继续（可从设置里的「查看更新进度」重新打开）。
- 下载、SHA-256 校验与重启安装的全过程都在窗口内给反馈；校验通过后才出现「重启并安装」。
- **桌面安装版不再走页面内 zip 覆盖安装**：桌面形态交给原生壳检查 / 下载 / 安装，资产取 `ResumeForge-Setup-<版本>.exe`；便携形态取 `-windows.zip`。页面内保留「发现新版本」提示，主按钮改成「去更新」。非 Windows 平台主按钮是「下载安装包」，任何地方都不出现「重启并安装」。
- 装完会自动重开，但有一条历史例外：**从旧版本升到 2.2.0 的那一次没有自动重开**，若你是从那以前的版本起步，请手动打开一次。安装失败会在下次启动弹「更新没有装成」并给手动下载 / 日志入口。
- 静默升级前会先确认应用真的退出（最多 60 秒）；确认框会说明数据保存在用户目录、更新不会覆盖。
- macOS 保留手动指引。**Linux** 是挂在只读 squashfs 上的单文件 AppImage，程序无法就地改写自己：按架构（`x86_64` / `arm64`）下载后**手动替换正在运行的那个文件**。

### 更新下载卡住 / 代理环境

代理环境下桌面更新器改走 Electron 网络栈（系统代理 / PAC / 认证代理），慢链路总时限 60 分钟；拿响应头或正文连续 45 秒无字节会中止并明确提示「下载没有进展」，而不是笼统的「检查更新失败」。浏览器版 / 便携版的更新下载遵循设置 →「出网与代理」。后台检查在飞时手动点「立即更新」会等它结束后自己再走一遍；同一时刻只允许一次更新流程，连点不会并发下载。仍卡住时可从更新窗口手动下载并核对 `.sha256`。

### 更新成没成，看「实际运行的版本」

不要只看有没有打印「完成」。2.3.0 修复了 Windows PowerShell 脱离桌面进程时「成功」退出而安装器实际没运行的问题：Windows 更新器把过程写进 `runtime/update.log`，把结果（进行中 / 成功 / 失败 + 原因）写进 `runtime/update-status.json`，下次打开界面会如实告诉你结果，失败还会指出日志位置。macOS 的 `update.sh` 只把过程打到终端，没有这两个文件。

依赖同步被文件占用拦住（应用没关干净，或杀毒软件占着 `node_modules`）时，**双击 `stop.cmd` / `stop.command` 关掉应用，再跑一次更新**。安装失败现在会在下次启动显示，不再表现为「应用关了没再起来」。

### 覆盖程序前的用户数据快照

两个平台的更新器都会在覆盖程序文件之前，把用户数据快照放到 `backend/data/pre-update/<时间戳>/`：

- **Windows**：除旧的 `*.db` 兜底拷贝外，还有一份经过归档校验的完整 zip（数据库 + 附件 + 字体 + 全局模型配置，与「导出全部数据集」同格式）。**快照失败会直接中止更新**。跨 major 的目录名是 `pre-major-<时间戳>`，**不参与轮转清理**。
- **macOS**：只拷 `*.db`（含 `-wal` / `-shm` / `-journal`）、`*.json` 指针与 `datasets/*.db`，**不生成整包 zip、不做归档校验，快照失败只告警、不中止更新**。

普通快照保留最近 **3** 份。

### 升级后会自动做什么

后端启动时会**自动运行迁移**，并在有待应用 revision 且有用户数据时先在数据目录的 `backups/` 建一致性备份。**行内格式已升级为结构化富文本**：磁盘上不再有 `{@…}` 标记；升级后用旧版本客户端打开，会丢加粗、字号、颜色与链接等行内样式。这次迁移是**单向的**——保存一次旧标记形式就没了，回滚只能用整库 zip 备份，不要反向拼回标记串。`backups/` 目录**不会自动清理**：每个文件都是一份完整数据库副本，确认不再需要回滚后请手动删除较早的文件。

### 从旧版本升级的已知例外

反馈「升级失败」前先对照这张清单：

- **1.x → 2.0**：整包归档 + 建空库，见下一节；
- **旧版本 → 2.2.0**：装完没有自动重开，需手动打开一次；
- **行内富文本**：旧客户端打开升级后的数据会丢行内样式，回滚用 zip 备份；
- **精确预览**：位图 token 宽度变了，升级后首次打开会重渲一次；
- **Linux AppImage**：不支持就地自更新，需手动替换文件；
- **便携包 / 源码包**：`package-lock.json` / `npm ci` 已失效，用 `corepack pnpm install --frozen-lockfile` 与 `pnpm-lock.yaml`。

---

## 从 1.x 到 2.0：整包归档 + 全新库

**历史迁移。** 2.0 不从 1.x 数据库原地升级，也不做数据回填：

1. **判定**：库里有业务表但没有 `app_schema_epoch` 表，判为 pre-2.0 库；
2. **整包归档**：按「导出全部数据集」的同一套逻辑把数据库快照、附件、字体与全局模型配置打成 zip，写到 `legacy-archive/<时间戳>/package/`；
3. **校验归档**：zip 能完整读出，且包内活动库通过 `PRAGMA quick_check`；
4. **移走旧库**：`resume_forge.db`（含 `-wal` / `-shm`）、`active.json` 与 `datasets/` 移到同一归档目录下的 `files/`；`user_files/`、`referral_images/`、`fonts/` 留在原地；
5. **建空库并迁移**：1.x 系列只提示、不搬数据；2.0 从空白资料库开始。

**任一步失败都会中止启动，原库一个字节不动。** 归档目录长这样（`<数据目录>` 在控制台流程是 `backend/data/`，桌面安装版 Windows 是 `%APPDATA%\ResumeForge\data`、macOS 是 `~/Library/Application Support/ResumeForge/data`）：

```text
<数据目录>/legacy-archive/<时间戳>/
├─ ARCHIVE-README.txt
├─ package/
└─ files/
   ├─ resume_forge.db
   ├─ datasets/
   └─ active.json（存在时）
```

### 怎么回滚（回到 1.0.2）

1. **退出程序**；
2. 把 2.x 新建的 `resume_forge.db` **改名留档**；
3. 把归档目录 `files/` 下的内容**搬回原位**；
4. 用 **1.0.2** 的代码与依赖启动。

`package/` 里的 zip 是兜底副本，**不要删**。

### 1.x 的备份包不导入

在 2.0 及之后导入 1.x 时期导出的备份包会被**直接拒绝**，并提示用 ResumeForge 1.0.2 打开。这是有意为之：新库与 1.x 数据不互通。2.3.0 自己导出的包照常可导入。

### 想同时保留两代数据

用**两份代码副本（双 clone）**，各自用 `RF_DATA_DIR` 指到不同数据目录；**不要**反复在同一份 `backend/data/` 上切换版本。归档目录也跟随 `RF_DATA_DIR`（`$RF_DATA_DIR/legacy-archive/`）。

> 完整步骤见 [升级与数据安全](https://github.com/magicapple123/ResumeForge/blob/main/docs/upgrading.md)。

---

## 数据备份与恢复

### 推荐方式：应用内数据集

**设置 →「数据与导出」→ 数据集 → 导出当前数据集**（或「导出全部数据集」）。包里是该数据集的**整库快照 + 附件 + 字体 + 全局模型配置**：

- **格式 6**（当前）在格式 5 的基础上带字体；格式 5 起带全局模型配置；「不包含 API Key」现在会剥离**全部**凭据（模型、语音转写与搜索 Key）；
- 「导入备份为新数据集」只会**新增**一份数据集、**不动当前数据**，确认无误后再切换；
- 导入时逐份校验 SHA-256：坏一份只跳过那一份并在界面点名原因，其余照常恢复；
- 旧版本（≤1.0.2）会拒收 format 4 及更高格式；2.x 不导入 1.x 的备份包；
- **不含登录态**。

### 命令行方式

```powershell
cd backend
$env:PYTHONUTF8 = "1"
.venv\Scripts\python.exe scripts\backup_database.py
```

### 多份数据集

同一台电脑上可以保留**多份数据集**，随时切换：例如把不同求职方向的数据分开，或把「个人用」与「给别人演示」的数据分开。

### 恢复

应用内的恢复操作也会**先往数据目录的 `backups/` 写一份**当前数据库，再执行恢复。

### 整目录拷贝

想直接拷整个数据目录（不是数据集包）时，要**连这些一起拷**：

`resume_forge.db`（及 `-wal` / `-shm`）· `user_files/` · `referral_images/` · `datasets/` · `backups/` · `fonts/` · `active.json`

**只拷主库会丢附件与其它数据集**——附件与照片存在数据目录下的兄弟目录里，不是全在库内。

---

## 迁移与回滚

### 迁移是怎么跑的

2.0 的迁移链只有一条基线 **`0001_baseline_v2`**，库的世代由单行表 **`app_schema_epoch`** 判定（`epoch = 2`）：

1. **先读 epoch**：缺表且库里有业务表 → 判为 pre-2.0 库，走「整包归档 → 校验 → 移走旧库 → 建空库 → 迁移」；
2. **`epoch > 2`** → **拒绝启动**（库来自更高版本的程序）；
3. **`epoch == 2`** → 才用 revision 判断要不要迁移；有用户数据且有待应用 revision 时，先在 `backups/` 建一致性备份。

> **不要手工改库结构。** 单基线一旦随版本发布就不再改写，任何结构变化都写新迁移接在它后面。

### 回滚

数据目录的 `backups/` 里每个文件都是一份完整数据库副本。需要回滚时：

1. 完全关闭服务（`stop.cmd` / `stop.command`）；
2. 把目标备份文件复制回数据目录的 `resume_forge.db`（先另存当前文件作为保险）；
3. 重新启动。

> ⚠️ 从 2.x 回到 1.x **不能**用这个方法（库结构不兼容）——请用上面归档里的旧库 + 1.0.2 的代码。

### ⚠️ 不要做的事

| 别做 | 为什么 |
| --- | --- |
| `git clean -fdx` | 会删掉被 Git 忽略的数据目录 |
| 删除整个项目目录后直接覆盖 | 便携包的数据就在项目目录里 |
| 把后端暴露到局域网 / 公网 | 没有账号体系与权限模型，暴露即等于把数据库交给别人 |

---

## 彻底卸载

### 便携包 / 源码包

| 平台 | 卸载 | 说明 |
| --- | --- | --- |
| Windows | 双击 `uninstall.cmd` | **删除**：`.venv`、`node_modules`、`dist`、`runtime` 与各类缓存；**保留** `backend\data`、`backend\.env`；源码和文档不删 |
| Windows（连数据一起清） | `uninstall.cmd -Purge` | 数据目录也一并删除 |
| macOS | **删掉项目目录即卸载** | 没有 `uninstall.command`，也没往系统里装任何东西 |

Windows 的两种模式都会**先列出要删的路径**，并要求**手动输入 `YES`** 确认。

### 安装版

按系统方式卸载：Windows 用系统「应用」列表里的卸载入口，macOS 把应用拖进废纸篓。数据目录在安装目录之外（`%APPDATA%\ResumeForge\` / `~/Library/Application Support/ResumeForge/`），**要彻底清理请手动删该目录**；数据在其中的 `data/` 子目录。

### 只想停止服务

- Windows 便携包：双击 `stop.cmd`；macOS 便携包：双击 `stop.command`；
- 也可以点应用页头的 **退出**；
- 安装版关窗口只是最小化到托盘 / 菜单栏，从图标菜单选「退出应用」才彻底结束。

以上都只会结束由启动器**记录并验证过**的 ResumeForge 进程，**不会影响其他项目**。

---

## 保留哪些文件

升级或迁移时，这几样是**你的东西**，要留住：

| 路径 | 内容 |
| --- | --- |
| 数据目录**整目录**（`backend/data/`，桌面版 `%APPDATA%\ResumeForge\data` / `~/Library/Application Support/ResumeForge/data`） | 主库 `resume_forge.db`、`user_files/`、`referral_images/`、`datasets/`、`fonts/`、`backups/`、`legacy-archive/` |
| `backend/.env` | 可选的服务端环境变量（**不含** API Key，Key 在数据库里） |
| 你自己导出的文件 | 数据集包、交付包、离线分享包、简历导出件 |

**可以安全删除 / 会重建的**：`backend/.venv` · `frontend/node_modules` · `frontend/dist` · `runtime/`。

> 只保留 `resume_forge.db` 是不够的——附件、照片、字体与其它数据集都在同目录下的子目录里。

---

## 相关文档

| 文档 | 用途 |
| --- | --- |
| [升级与数据安全](https://github.com/magicapple123/ResumeForge/blob/main/docs/upgrading.md) | 完整升级、压缩包更新、1.x → 2.0 归档与回滚步骤 |
| [数据与备份格式](https://github.com/magicapple123/ResumeForge/blob/main/docs/operations.md) | 数据集包的结构、格式号与导入校验 |
| [AI 故障排查](https://github.com/magicapple123/ResumeForge/blob/main/docs/ai-troubleshooting.md) | 模型连接、超时、输出异常的完整路径 |
| [常见问题](FAQ.zh-CN) | 高频疑问速查 |
| [快速开始](Quick-Start.zh-CN) | 安装、启动、端口与卸载 |
| [功能指南](Feature-Guide.zh-CN) | 每个功能在哪个界面 |

还没解决？用 [Issue 模板](https://github.com/magicapple123/ResumeForge/tree/main/.github/ISSUE_TEMPLATE) 提问，附上**版本号、系统与复现步骤**。
