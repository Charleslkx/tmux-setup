# tmux setup

这是一套可分发的 tmux 配置和安装脚本，当前固化的配置包括：

- TPM、tmux-sensible、tmux-resurrect、tmux-continuum、tmux-yank
- Dracula 主题及 CPU、内存、时间状态栏组件
- continuum 自动保存，但关闭自动恢复（`@continuum-restore off`）
- SSH 场景下优先使用 `tmux-256color`，缺少 terminfo 时回退到 `screen-256color`
- 鼠标、焦点事件和较大的滚动历史限制

## 自适应状态栏

| 终端宽度 | 布局 |
| --- | --- |
| 100 列及以上 | 单行显示窗口标签、CPU、内存和时间 |
| 50–99 列 | 标签独占一行，另一行显示会话名、CPU、内存和时间 |
| 少于 50 列 | 保留双行，信息行仅显示会话名和时间 |

双行时会缩短长标签，并优先显示当前窗口。多个终端连接到同一会话时，行数以最窄的终端为准，指标按各终端的宽度显示。可以在 `tmux.conf` 中修改 `@status-wide-columns` 和 `@status-metrics-columns`。自适应布局需要 tmux 3.2 或更新版本，旧版沿用单行。

## 快速使用

在仓库目录中运行：

```sh
./tmux-setup.sh
```

新机器上希望全自动执行时：

```sh
./tmux-setup.sh --yes
```

也可以不克隆仓库，直接远程执行：

```sh
curl -fsSL https://.../tmux-setup.sh | bash
```

将示例 URL 换成脚本的 GitHub Raw 地址。管道执行时，确认提示从终端读取；无人值守时使用 `bash -s -- --yes`：

```sh
curl -fsSL https://.../tmux-setup.sh | bash -s -- --yes
```

管道或进程替换远程执行时，脚本找不到同目录的 `tmux.conf`，会下载模板到临时文件并在退出时清理。模板地址按以下优先级确定：

1. `TMUX_TEMPLATE_URL`：直接指定 `tmux.conf` 的地址，优先级最高。
2. `--source-url URL` 或环境变量 `TMUX_SOURCE_URL`：传入**脚本自身**的地址，脚本把最后一段路径替换成 `tmux.conf`，得到同目录模板。例如 `https://raw.githubusercontent.com/<owner>/<repo>/refs/heads/<branch>/tmux-setup.sh` 推导为 `https://raw.githubusercontent.com/<owner>/<repo>/refs/heads/<branch>/tmux.conf`。fork、其他分支、镜像都应使用这一项：

   ```sh
   curl -fsSL https://raw.githubusercontent.com/you/tmux-setup/refs/heads/dev/tmux-setup.sh \
     | bash -s -- --yes --source-url https://raw.githubusercontent.com/you/tmux-setup/refs/heads/dev/tmux-setup.sh
   ```

3. 默认地址 `https://raw.githubusercontent.com/Charleslkx/tmux-setup/refs/heads/main/tmux.conf`。

注意：管道执行时 `BASH_SOURCE` 为空，脚本无法自行获知下载地址，所以 fork 或非默认分支必须显式传入 `--source-url`/`TMUX_SOURCE_URL`，否则会回退到默认地址。

脚本会先检查 `tmux` 和 `git`。缺少时，在 Ubuntu/Debian 使用 APT，在 macOS 优先使用 Homebrew、其次 MacPorts；也支持 DNF、YUM、Pacman、Zypper、APK。找不到包管理器时会明确提示手动安装命令，不会偷偷安装未知软件源。

已有 `~/.tmux.conf` 时，脚本只会在确认后替换，并先生成带时间戳的备份，例如 `~/.tmux.conf.backup.20260824-153000`。脚本可重复运行；配置内容未变化时不会重复备份。

插件通过 HTTPS 从 GitHub 克隆。首次运行使用浅克隆最新默认分支，后续运行对无本地改动的插件执行 `git pull --ff-only`；不固定版本号或提交。检测到插件目录有本地改动时会跳过更新并提醒，避免覆盖个人修改。

## 常用选项

```text
--yes          自动同意依赖安装和配置覆盖
--force        自动同意配置覆盖
--no-install   缺少 tmux/git 时只提示，不安装
--no-reload    不重载正在运行的 tmux server
--dry-run      只检查和显示计划，不改文件、不联网安装
--config PATH  使用其他 tmux 配置路径
--source-url URL  远程执行时传入脚本自身地址，用于推导同目录的 tmux.conf
```

脚本校验配置后，如果当前有 tmux server 会自动执行 `source-file`；没有运行中的 server 时，新会话会自动读取新配置。

## 前置条件和 fallback

- 需要 Bash 和 Git；macOS 自带 Bash 3.2 也可运行。
- Linux 上的 Dracula CPU 和内存组件使用系统的 `top` 和 `free`。Ubuntu/Debian 的精简系统可以通过 APT 安装 `procps`。
- 包管理器安装可能需要 `sudo`；无 `sudo` 或非交互环境无法输入密码时，脚本会失败并给出原因。
- 无网络、GitHub 不可达或插件仓库更新失败时，配置仍会保留；脚本会以非零状态提醒未完成的插件，联网后可重试。
- 复制整个 `tmux-setup` 目录即可分发；脚本通过自身所在目录定位 `tmux.conf`，不依赖当前工作目录。
