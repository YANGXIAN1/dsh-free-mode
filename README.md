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

- DSH **0.2.2-rc.1 或更高**（声明式 Agent 预设 + 插件 bundle 机制；`engines.dsh: >=0.2.2-rc.1 <0.5.0`）。
- 当前已按 DSH **0.3.0-rc.5**（你本机安装的 0.3.x）官方 `standard` 预设镜像同步；0.4.x 结构有差异时需再做一次镜像同步。
- 无其他依赖：本包不含任何可执行代码，只有一个声明式补丁文件。

## 安装

```bash
# 从本 fork 的 GitHub 仓库安装（推荐，跟随本仓库发版）
dsh plugin add YANGXIAN1/dsh-free-mode

# 或从上游仓库安装
dsh plugin add codesensi/dsh-free-mode

# 从 npm 安装（包名 dsh-free-mode，如已发布到 npm）
dsh plugin add dsh-free-mode
```

安装完成后**重启 DSH**，补丁层会在启动时自动挂载；打开预设选择器即可看到「自在模式」（`order: 20`，排在官方 standard 预设之后）。

## 卸载

```bash
dsh plugin remove dsh-free-mode
```

卸载后重启 DSH，`preset-free` 声明随插件包一并移除。

## 版本兼容性说明

本包的 `patch/free.patch.yml` 逐条镜像了 DSH **0.3.0-rc.5** 官方 `standard` 预设的插件清单（含 `@deepseek-ai/dsh-agent-preset` 声明与 `cordis:group` 分组）。DSH 升级若改变了 standard 预设的插件构成，本预设可能出现能力差异，届时需同步更新镜像并调整 `engines.dsh` 范围。

适配记录：

- DSH 0.2.2-rc.1 将 `@deepseek-ai/dsh-tool-subagent-control` 的 `list_agents` 工具合并进包主入口，并移除了 `./list-agents` 子路径导出；镜像清单已同步删除独立的 `tool-subagent-list-agents` 行（改动前对应 0.2.1-rc.3 镜像）。
- DSH 0.3.0-rc.5（0.3.x 系列）：`standard` 预设补齐 `skill-filesystem.customSkillDirs`（指向 `@deepseek-ai/dsh-agent-preset` 内置 skills）、`tool-subagent(-fork)` 显式声明 `modelSelection/modelDiscovery`、`tool-subagent-control` 声明 `interrupt: false`、`tool-plugin-manager` 按 `profileContext` 禁用，并新增 `tool-cordis` / `tool-document`；镜像清单已同步，`engines.dsh` 放宽到 `<0.5.0` 以覆盖 0.3.x / 0.4.x（0.4.x 另有 progress-updates / delegation 结构变更，见后续版本）。

## 开发

```bash
# 校验补丁文件（YAML + !!js 标签 + preset 声明结构）
python tools/validate_patch.py patch/free.patch.yml

# 打包（npm 格式 tarball，dsh plugin add 直接可用）
pnpm pack
```

## 版本发布

本仓库通过 GitHub Actions 自动发布：推送 `v` 开头的 tag，即自动完成 **GitHub Release**（附 tarball）。npm 发布步骤已禁用（如需恢复，在 workflow 中取消注释并配置 `NPM_TOKEN`）。

### 日常发版

```bash
# 1. 升版本号（自动修改 package.json 并打 tag）
pnpm version patch   # 1.0.0 → 1.0.1：补丁内容修订
# pnpm version minor # → 1.1.0：新增预设/功能
# pnpm version major # → 2.0.0：破坏性变更

# 2. 推送（--follow-tags 连同 tag 一起推）
git push --follow-tags
```

推送 tag 后 `release.yml` 自动执行：tag 与 `package.json` 版本一致性校验 → 补丁校验 → `npm pack` → 创建 GitHub Release（附 tarball）。

### 手动发版（等价）

```bash
git tag v1.2.0 && git push origin v1.2.0
```

tag 必须与 `package.json` 的 `version` 一致，否则工作流直接失败。

### 前置配置（维护者一次性操作）

- 无需 npm token。仓库只需允许 Actions 写入（默认即可，用于创建 Release）。

### 手动重试

发布中途失败时，修复后到仓库 Actions 页面选择 `release` 工作流 → Run workflow 手动重跑；或重新推送 tag。

### 版本号约定

| 变更内容 | 版本动作 |
|---|---|
| 修改 `patch/free.patch.yml` 正文或措辞 | patch（同时可同步更新正文里的内部版本标记 `版本2.0.*`） |
| 新增 preset、放宽 `engines.dsh` 下界 | minor |
| 不再兼容某个 DSH 大版本 / 移除预设 | major |

## License

[MIT](LICENSE)
