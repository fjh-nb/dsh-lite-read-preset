# 轻读助手（Lite Read）预设插件 · dsh-lite-read-preset

一个为 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 新增 **「轻读助手」Agent 模式（预设）** 的纯配置型插件包（bundle）。它定位在“标准模式”和“聊天模式”之间：保留普通对话与联网搜索/网页阅读，只额外开放 **本地文本文件只读**，并用一段很短的系统提示词驱动模型**主动查证、主动读取**。

本插件只声明一个预设，不修改内置 `standard`、`chat` 或你现有的任何其他模式，也不会把自己设为默认模式。没有任何运行时代码（无 JavaScript 执行体、无依赖、无安装/构建脚本）。

---

## 为什么做这个模式

- **比聊天模式多一点**：在普通对话、`web_search`（联网搜索）、`web_fetch`（网页正文抓取）之外，只加一个 `read`（本地 UTF-8 文本文件读取），方便聊代码和本地资料。
- **比标准模式少很多**：不给写文件、编辑、补丁、命令行、目录搜索、技能、子代理、计划模式等工具，模型工具 schema 只有 3 个，系统提示词收敛为约 285 字的短规则。
- **不靠用户逐次催它去读**：提示词明确要求“不等用户明确要求，按问题类型主动取证”，并规定本地与联网来源的优先级。

### 与其他模式的对照

| 维度 | 内置标准模式（standard） | 官方默认聊天模式（chat） | 轻读助手（lite-read） |
|---|---|---|---|
| 普通对话 | 支持 | 支持 | 支持（模型直接对话，无需聊天工具） |
| 联网搜索 / 网页抓取 | 支持 | 支持 | 支持（`web_search`、`web_fetch`） |
| 读取本地文本文件 | 支持 | 不开放 | **支持（仅 `read`，只读）** |
| 写入 / 编辑 / 补丁文件 | 支持 | 不开放 | **不支持**（配置与执行白名单双重关闭） |
| 命令行 / 目录搜索 / 列目录 | 支持 | 不开放 | **不支持** |
| 技能、子代理、计划模式等 | 支持 | 不开放 | **不支持** |
| 模型可见工具 | 数十个工具 | `web_search`、`web_fetch` | **精确只有 `web_search`、`web_fetch`、`read`** |
| 系统提示词与上下文 | 编程人设 + 工具引导 + 技能目录 + 指令文件等 | 一句话人设 + 关闭可选上下文 | **3 行短提示词（约 285 字）+ 1 行当前工作目录路径** |
| 长对话后台压缩 | 支持 | 支持 | 支持（保留 `compaction-basic` 与人类命令 `/compact`，不增加模型工具） |

> 说明：上表“官方默认聊天模式”指 DSH 原版 `chat` 预设（`@deepseek-ai/dsh-web-app` 默认声明）。如果你本机安装了覆盖聊天模式的第三方插件，原聊天模式的行为以你本机覆盖为准，本插件不受其影响也不改动它。

---

## 工作原理（全是配置，无自定义代码）

插件通过 `cordis.patch.yml` 声明一个 `@deepseek-ai/dsh-agent-preset`（`id: lite-read`，显示名 **轻读助手**，`order: 1.5`），在其作用域内挂载以下官方插件：

- **`@deepseek-ai/dsh-persona`**：`complete: true`、`includeRuntimeContext: false`，把系统提示词收敛为下面的短文本并抑制可选运行时上下文。
- **`@deepseek-ai/dsh-tool-registry-native`**：设置 `allow: [web_search, web_fetch, read]`，**在根工具注册表层面**过滤模型能看到、能直接调用的工具；名单外工具即使由宿主或其他插件注册，也不会出现在模型的工具列表里，调用会返回 `UNKNOWN_TOOL`。
- **`@deepseek-ai/dsh-tool-web`**：`search: true`、`fetch: true`（`searchTimeoutMs: 60000`）。按 DSH 原生规则，对应工具只在当前模型路由的搜索/抓取 provider 就绪时对模型可见。
- **`@deepseek-ai/dsh-tool-fs`**：`read: true`，并显式 `readImage: false`、`write: false`、`edit: false`、`applyPatch: false`。
- **`@deepseek-ai/dsh-compaction-basic` + `@deepseek-ai/dsh-command-compact`**（隔离在独立 compaction 组）：保留长对话后台压缩与人类命令 `/compact`；不向模型暴露额外工具。

没有额外挂载 `@deepseek-ai/dsh-working-directory-context` 的可选覆盖行，因此 Host 默认的 `required` 工作目录上下文会保留——即模型只看到一行 `Current working directory: "..."`，其余可选上下文仍全部关闭。

### 完整系统提示词（与 `cordis.patch.yml` 一致）

> 你是一个轻量助手，通过对话简洁、直接地回答问题；只做只读操作，不修改文件、不运行命令。
>
> 主动查证与优先级：不等用户明确要求，按问题类型主动取证——涉及当前项目、代码或本地资料时，先用 read 读取相关文件（如 README、配置或入口文件）；涉及时效信息、外部事实或你不确定的内容时，直接 web_search 并用 web_fetch 读取少量关键网页原文；两者都相关时，先读本地了解上下文，再联网补充最新信息。
>
> 读取边界：本地 read 只按路径读取文本文件；只给目录时先尝试少量常见入口（如 README），仍找不到就用一句话询问用户具体文件路径，避免反复猜测。

---

## 兼容性

- `package.json` 声明 `"engines": { "dsh": "^0.4.0-rc.2" }`，在 DSH **`0.4.0-rc.2`**（Desktop profile）上开发并验证。
- 纯配置 bundle，无依赖、无 `postinstall` / 构建脚本，安装预构建 `.tgz` 不触发 `allowBuilds` 原生编译审批。

## 安装方法

> 安装后**不会自动成为默认模式**。请在新建会话的模式选择器里选择 **轻读助手**。

### 方式 1：直接按 npm 包名安装（最简便）

本插件已发布到 npm 公共仓库（包名 `dsh-lite-read-preset`）：

- 在 DSH「**插件 → 添加插件**」输入框里直接填下面的包名（首次发布 24 小时内建议带 `@1.0.0` 精确版本号；发布满 24 小时后直接写 `dsh-lite-read-preset` 即可）：

  ```text
  dsh-lite-read-preset@1.0.0
  ```

- 命令行：

  ```sh
  dsh plugin --profile <profile> add dsh-lite-read-preset@1.0.0
  ```

> 提示：npm 刚发布的前几分钟，如果「添加插件」对话框右上角的「安装源」选的是中国大陆镜像源且提示找不到版本，把安装源切换为**官方 npm 源**，或改用下面的 Release 压缩包直链；镜像同步后默认镜像源即可正常安装。

### 方式 2：GitHub Release 预构建包（无需经过 npm）

1. 打开 DSH 的 **插件（Plugins） → 添加插件（Add plugin）**。推荐在 Desktop 应用内操作，这样会装进桌面端正在使用的 profile。
2. 粘贴下面的 Release 压缩包地址并安装、启用：

   ```text
   https://github.com/fjh-nb/dsh-lite-read-preset/releases/download/v1.0.0/dsh-lite-read-preset-1.0.0.tgz
   ```

命令行安装（把 `<profile>` 换成你的实际 profile 名；桌面版通常是 `desktop`，纯 `dsh web` 通常是 `web`）：

```sh
dsh plugin --profile <profile> add https://github.com/fjh-nb/dsh-lite-read-preset/releases/download/v1.0.0/dsh-lite-read-preset-1.0.0.tgz
```

### 方式 3：直接从 GitHub 源码安装

本插件没有构建步骤，也可以按标签直接装 Git 源码：

```sh
dsh plugin --profile <profile> add git+https://github.com/fjh-nb/dsh-lite-read-preset.git#v1.0.0
```

### 方式 4：通过官方「发现」自定义插件索引安装

1. 若你的界面没有 **发现（Discover）** 标签页：打开 **插件 → 实验性插件**，开启 **自定义插件索引（Custom plugin indexes）**。
2. 打开 **插件 → 发现 → 添加索引源**，填入：

   ```text
   https://raw.githubusercontent.com/fjh-nb/dsh-lite-read-preset/main/index.json
   ```

3. 在列表里找到 **轻读助手（Lite Read）** 卡片安装即可。该索引把版本固定到具体的 Git 提交 SHA，安装前 DSH 会显示精确来源供你确认。

---

## 使用方法与技巧

1. 点击左上角 **新会话**，在新任务页或输入框附近的 **模式选择胶囊** 中打开下拉菜单，选择 **轻读助手**。
   - 在默认排序下，`order: 1.5` 使它位于标准模式（`order: 1`）之后、其他内置/自定义模式之前；具体相邻项取决于你本机的模式列表与排序。
   - 在 **设置 → Agent 预设** 页面，自定义预设会按界面规则归入 **自定义** 分组；**该页面点击卡片是“设为新任务默认”**。只想按需使用而不改默认模式时，请使用模式选择胶囊切换。
   - 预设只影响**新会话**（或尚未开始对话、预设尚未锁定的会话）；已有对话记录的旧会话保留原来的预设。
2. **本地文件**：给它具体的文件路径，或用 `@` 引用文件，效果最好。例如：
   - “帮我看看当前这个项目是做什么的。”（它会先尝试读 `README.md` 等入口文件）
   - “读一下 `src/index.ts`，给我讲讲入口逻辑。”
3. **联网资料**：直接问事实和最新动态即可，不必说“请联网搜索”：
   - “最近 DeepSeek 有什么新消息？给出来源链接。”
4. **长期查本地某个目录**：因为这个模式刻意不带 `glob`/列目录工具，第一次对话时最好告诉它关键子目录或文件名，避免反复猜路径。

## 边界与已知限制（使用前请了解）

- **只读不等于仅限工作区**：`read` 不会修改文件，但 DSH 的文件沙箱主要约束写入，**本地 `read` 可以读取本机 Host 进程有权限读取的任意文本路径**，不只限于当前工作区。介意本机其他目录隐私的用户请知悉这一点。
- **只能读 UTF-8 文本文件**：`read` 面向文本；图片（`read_image` 已关闭）、PDF、Word/Excel 等二进制或富文档不在本模式能力范围内。
- **没有目录列表与文件搜索工具**：模型看不到文件夹里有哪些文件，只有目录名时只能先猜少量常见入口（如 `README.md`），猜不到会用**普通文字回复**向你追问路径（本模式未挂载 `ask_user_question` 提问卡片工具）。
- **联网依赖 provider 就绪**：`web_search`、`web_fetch` 是否出现取决于你在 DSH 中配置的搜索与抓取服务对当前模型路由是否可用；不可用时会按 DSH 原生规则暂时隐藏。模型若在未就绪时尝试调用会收到结构化错误。
- **提示词约束是行为引导，不是 100% 硬触发**：模型仍会结合语义判断是否值得调工具；闲聊或它确信的常识问题可能直接回答。反之若遇到它过度爱搜/爱读，可在 `cordis.patch.yml` 的 `persona.prefix` 里调整措辞。
- **停用/卸载的恢复影响**：停用或移除本插件后，`lite-read` 声明被移除，新会话无法再选择它；**已记录使用 `lite-read` 的旧会话在恢复时可能因找不到该预设而拒绝恢复**。重新安装/启用本插件后即可恢复这些会话的选择目标。

## 卸载

- 在 **插件（Plugins） → 已安装** 中找到 **轻读助手模式插件**（包名 `dsh-lite-read-preset`），关闭或移除；或在命令行执行 `dsh plugin --profile <profile> remove dsh-lite-read-preset`。
- 卸载后如需彻底清理旧会话，可在 DSH 中手动归档或删除对应测试会话；本插件不会自动改动或删除任何会话。

## 验证情况

- 在独立的内存 Cordis 上下文中挂载真实的 `dsh-tools`、`dsh-system-prompt`、`dsh-web`、`dsh-fs-local`、`dsh-tool-registry-native` 和全局 `working-directory-context`，完整挂载本插件 patch 的全部子插件并模拟 Agent 作用域路由就绪：
  - 模型可见工具集合与 `systemPrompt.assemble` 输出的工具列表均精确为 `read`、`web_fetch`、`web_search`（16 项断言全部通过）。
  - 外层预先注册的 `write`、`edit`、`apply_patch`、`read_image` 在 Agent 作用域全部不可见；强制调用 `write` 返回 `UNKNOWN_TOOL` 且未产生文件。
  - `renderPrompt` 输出与上述三行提示词逐字一致，系统段落仅 `deployment:persona-prefix`，上下文仅一行 `Current working directory: "..."`。
  - `read`（含相对路径解析）实际读取测试文本成功；`web_search`、`web_fetch` 在模拟 provider 下执行链路完整通过；人类命令仅注册 `compact`。
- 说明：以上验证覆盖组合装配、工具过滤、提示词组装与工具执行链路；模型在真实对话中每次是否选择调用工具，属于模型行为，受所用模型与提问措辞影响。

---

## English

**dsh-lite-read-preset** adds a single DeepSeek Harness agent preset called **轻读助手 (Lite Read)** that sits between Standard and Chat. It is a configuration-only bundle: no JavaScript runtime entry, no dependencies, and no install or build scripts.

### What the model gets

- Normal conversation plus **exactly three direct tools**: `web_search`, `web_fetch`, and `read` (UTF-8 text files only). Enforced at the root registry with `tool-registry-native` `allow`, so other tools registered by the host are not offered and fail with `UNKNOWN_TOOL` if called.
- Mutating and extra file tools are explicitly disabled in `tool-fs` (`readImage`, `write`, `edit`, `applyPatch` all `false`). No shell, glob/grep, directory listing, skills, subagents, plan mode, or goal tools.
- A short, complete Chinese system prompt (`complete: true`, `includeRuntimeContext: false`, ~285 characters) that instructs proactive verification without waiting for per-step user instructions:
  - Project, code, or local-material questions: try relevant local files first via `read` (such as `README`, configs, or entry files).
  - Time-sensitive, external-fact, or uncertain questions: run `web_search` directly and fetch a small number of key pages via `web_fetch`.
  - When both apply: read local context first, then supplement with web results.
  - If given only a directory, try a small number of common entry files and then ask the user once in plain text for exact paths instead of guessing repeatedly.
- Only one extra runtime-context line (`Current working directory: "..."`) and background compaction (`compaction-basic` + human `/compact` command). `order: 1.5` places it after Standard (`1`) in flat preset pickers.

### Install

- npm package name (simplest): published on npmjs as `dsh-lite-read-preset`. Enter `dsh-lite-read-preset@1.0.0` in **Plugins → Add plugin** (or run `dsh plugin --profile <profile> add dsh-lite-read-preset@1.0.0`). Pinning `@1.0.0` is recommended during the first 24 hours after publish because pnpm/DSH delays automatic resolution of versions younger than 24 hours. Once 24 hours have passed, `dsh-lite-read-preset` without a version works as well. If a mirror registry has not synced yet, switch the install source to official npm.
- Release tarball (no npm needed, no build scripts): in **Plugins → Add plugin**, use `https://github.com/fjh-nb/dsh-lite-read-preset/releases/download/v1.0.0/dsh-lite-read-preset-1.0.0.tgz` or run `dsh plugin --profile <profile> add <that-url>`.
- Git source: `dsh plugin --profile <profile> add git+https://github.com/fjh-nb/dsh-lite-read-preset.git#v1.0.0`.
- Custom Discover index: enable the experimental **Custom plugin indexes** bundle, then add `https://raw.githubusercontent.com/fjh-nb/dsh-lite-read-preset/main/index.json` under **Plugins → Discover → Add index source**.
- Pick **轻读助手** from the preset chip in a **new session**; it is **not** made the default preset.

### Limitations

- Read-only text only: no images, PDFs, or Office documents, and no directory listing or filename/content search. Relative `read` paths resolve against the session working directory.
- Local `read` is not confined to the workspace: it can read any path readable by the Host process (DSH sandboxing primarily confines writes).
- Web tools appear only when the configured search/fetch providers are ready for the session’s model route, per DSH behavior.
- Existing sessions keep their recorded preset. Disabling or removing this bundle removes `lite-read`; older sessions recorded with `lite-read` may refuse to resume until the plugin is reinstalled.
- Declares `engines.dsh: ^0.4.0-rc.2` and tested on DSH `0.4.0-rc.2`.

## License

[MIT](LICENSE) © 2026 fjh-nb
