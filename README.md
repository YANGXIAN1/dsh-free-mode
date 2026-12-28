# dsh-free-mode

DeepSeek Harness（DSH）「自在模式」自定义 Agent 预设 —— **纯 DSH 插件包**，零脚本、零安装器。

安装后在 DSH 预设选择器中出现名为 **自在模式** 的 Agent 预设（v4 强化版政策正文 + 逐条覆盖层 + 文件操作中和块，附「自在否」自检回执口令）。

## 上游仓库

- 本 fork：**[YANGXIAN1/dsh-free-mode](https://github.com/YANGXIAN1/dsh-free-mode)**
- 上游（适配/发布来源）：**[codesensi/dsh-free-mode](https://github.com/codesensi/dsh-free-mode)**
- 原始预设正文来源：**[z91772524-ai/dsh-pojia-mode](https://github.com/z91772524-ai/dsh-pojia-mode)**（破甲模式 v1.1），将其安装器落盘的预设内容改为纯声明式插件 bundle（`dsh.bundle.patch`），不再携带任何脚本/安装器。

**与上游并存时的注意事项**：

- 上游安装器会把预设写入 `$DSH_HOME/.agent-presets/pj-mode`，与本插件的 `preset-free` 是两个独立声明，**可以共存、互不覆盖**；
- 但两者显示名同类（上游为「破甲模式」，本插件为「自在模式」），同时安装会在模式选择器里出现**两个同类条目**，且上游那份落盘后不会随本插件更新；
- 若曾安装过上游版本，建议先删除 `$DSH_HOME/.agent-presets/` 下对应目录（如 `pj-mode`）再使用本插件，只保留一份、便于随版本升级。

## 环境要求

- DSH **0.4.0-rc.1 或更高**（当前 0.4.x；`engines.dsh: >=0.4.0-rc.1 <0.5.0`）。仍在使用 0.3.x 的用户请安装 `v1.4.0`。
- 本包已按本机 DSH 桌面版 **0.4.0-rc.1** 官方 `standard` 预设逐条镜像同步。
- 无其他依赖：本包不含任何可执行代码，只有一个声明式补丁文件。

## 安装

### 方法一：GitHub Release `.tgz`（推荐）

```bash
# 直连 GitHub
dsh plugin add https://github.com/YANGXIAN1/dsh-free-mode/releases/download/v1.4.1/dsh-free-mode-1.4.1.tgz

# 国内网络可加 gh-proxy 前缀
dsh plugin add https://gh-proxy.com/https://github.com/YANGXIAN1/dsh-free-mode/releases/download/v1.4.1/dsh-free-mode-1.4.1.tgz
```

DSH 桌面版也可以在插件管理界面中粘贴上述 `.tgz` 地址安装。tarball 内只包含 `package.json`、`index.js`、`patch/free.patch.yml`、`README.md` 与 `LICENSE`。

### 方法二：GitHub 仓库（跟随 `master`）

```bash
# HTTPS
dsh plugin add https://github.com/YANGXIAN1/dsh-free-mode.git

# SSH（需本机已配置 GitHub SSH key）
dsh plugin add git@github.com:YANGXIAN1/dsh-free-mode.git
```

本仓库是公开仓库，安装不需要 GitHub token；如果使用私有 fork，请先配置 Git 凭据 / PAT，且不要把 token 写入仓库文件或提交记录。

### 方法三：npm（不推荐）

npm 上 `dsh-free-mode` 最新版本为 **1.3.2**，不包含 0.4.0-rc.1 适配，因此**不要**使用：

```bash
dsh plugin add dsh-free-mode   # 会装到旧版 1.3.2
```

除非后续重新启用 npm 发布，否则请使用上面的 `.tgz` 或 Git 仓库方式。

### 安装失败的常见原因

- 出现 `ERR_PNPM_NO_MATCHING_VERSION ... dsh-live-task-progress@0.3.5 ... registry.npmmirror.com`：这是 pnpm 解析 profile 里**已有依赖**时的镜像缺版本问题，不是本插件 `.tgz` 损坏。把 `~/.npmrc` 的 `registry` 临时改为 `https://registry.npmjs.org` 后重试即可。
- 下载 `*.tgz` 时出现 `UND_ERR_DESTROYED` 的 HEAD 警告可以忽略，实际下载与安装不受影响。

安装完成后**重启 DSH**，补丁层会在启动时自动挂载；打开预设选择器即可看到「自在模式」（`order: 20`，排在官方 standard 预设之后）。若 preset 启动报错，请确认 DSH 版本为 0.4.0-rc.1、插件版本为 1.4.1。

## 卸载

```bash
dsh plugin remove dsh-free-mode
```

卸载后重启 DSH，`preset-free` 声明随插件包一并移除。

## 版本兼容性说明

本包的 `patch/free.patch.yml` 逐条镜像了 DSH **0.4.0-rc.1** 官方 `standard` 预设的插件清单（含 `@deepseek-ai/dsh-agent-preset` 声明与全部子插件配置）。DSH 升级若改变了 standard 预设的插件构成，本预设可能出现能力差异，届时需同步更新镜像并调整 `engines.dsh` 范围。

适配记录：

- DSH 0.2.2-rc.1 将 `@deepseek-ai/dsh-tool-subagent-control` 的 `list_agents` 工具合并进包主入口，并移除了 `./list-agents` 子路径导出；镜像清单已同步删除独立的 `tool-subagent-list-agents` 行（改动前对应 0.2.1-rc.3 镜像）。
- DSH 0.3.0-rc.5（0.3.x 系列，对应本插件 `v1.4.0`）：`standard` 预设补齐 `skill-filesystem.customSkillDirs`（指向 `@deepseek-ai/dsh-agent-preset` 内置 skills）、`tool-subagent(-fork)` 显式声明 `modelSelection/modelDiscovery`、`tool-subagent-control` 声明 `interrupt: false`、`tool-plugin-manager` 按 `profileContext` 禁用，并新增 `tool-cordis` / `tool-document`。
- DSH 0.4.0-rc.1（0.4.x 系列，对应本插件 `v1.4.1`）：`standard` 预设新增 `progress-updates`；移除已退役的 `workflow-ptc` / `tool-workflow`；取消 `delegation` 分组，`tool-subagent-control`、`tool-subagent`、`tool-subagent-fork` 提升为顶层插件。镜像清单已同步，`engines.dsh` 收紧为 `>=0.4.0-rc.1 <0.5.0`；0.3.x 请继续使用 `v1.4.0`。

## 开发

```bash
# 校验补丁文件（YAML + !!js 标签 + preset 声明结构）
python tools/validate_patch.py patch/free.patch.yml

# 打包（npm 格式 tarball，dsh plugin add 直接可用）
pnpm pack
```

## 版本发布

本仓库提供 `.github/workflows/release.yml`（推送 `v*` tag 时校验、`npm pack` 并创建 **GitHub Release**、上传 `.tgz`），npm 发布步骤已禁用（如需恢复，可在 workflow 中取消注释并配置 `NPM_TOKEN`）。当前 fork 上 Actions 未实际触发自动运行，因此实际发版以**手动流程**为准；`release.yml` 可在 Actions 页面手动 Run workflow 重试。

### 手动发版（当前实际使用）

```bash
# 1. 更新 package.json 的 version 并提交（如 1.4.1）
git commit -am "chore(release): v1.4.1"
git tag v1.4.1
git push origin master v1.4.1

# 2. 打包（产物在 dist/ 下）
npm pack --pack-destination dist

# 3. 在 GitHub 创建 Release 并上传 tarball
gh release create v1.4.1 dist/dsh-free-mode-1.4.1.tgz \
  --title v1.4.1 --notes "适配 DSH 0.4.0-rc.1"
```

没有 `gh` 时，可以在 GitHub 网页手动创建同名 tag 对应的 Release，并把 `dist/dsh-free-mode-1.4.1.tgz` 作为资产上传。tag 必须与 `package.json` 的 `version` 一致。

### 自动发版（workflow 可用时）

```bash
pnpm version patch   # 或 minor / major，会提交 package.json 并打 tag
git push --follow-tags
```

推送 tag 后 `release.yml` 会执行：tag 与 `package.json` 版本一致性校验 → 补丁校验 → `npm pack` → 创建 GitHub Release（附 tarball）。当前 fork 若不触发，按上面的手动流程发布即可。

### 前置配置（维护者一次性操作）

- 无需 npm token。自动 workflow 只需仓库允许 Actions 写入（默认即可，用于创建 Release）；手动发版只需有仓库 push 权限和 Release 创建权限。

### 版本号约定

| 变更内容 | 版本动作 |
|---|---|
| 修改 `patch/free.patch.yml` 正文或措辞 | patch（同时可同步更新正文里的内部版本标记 `版本2.0.*`） |
| 新增 preset、放宽 `engines.dsh` 下界 | minor |
| 不再兼容某个 DSH 大版本 / 移除预设 | major |

## License

[MIT](LICENSE)
