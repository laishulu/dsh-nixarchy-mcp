# Nixarchy MCP

为 DSH 接入两个本机 stdio MCP 服务器：

- `nixarchy`（`mcp-nixarchy`）：暴露 `nix`、`nix_versions`。
- `nixarchy-vm`（`nixarchy-vm mcp`）：暴露一次性 MicroVM 沙箱的 `templates`、`list`、`create`、`run`、`wait_ready`、`exec`、`stop`、`rm`。

模型侧工具名为 `mcp__<serverName>__<tool>`，例如 `mcp__nixarchy__nix` 和 `mcp__nixarchy-vm__list`。

`nixarchy-vm` 需要客户端 owner。nixarchy 自带的 `--init-mcp-owner` 只接受 `claude`、`codex`、`opencode`、`pi`，因此本包启动时在 `$XDG_STATE_HOME/nixarchy/vm-mcp/owners/dsh`（默认 `~/.local/state/...`）生成独立的 `dsh` owner 文件，不借用 OpenCode 的 owner。

`mcp-nixarchy` 当前没有稳定的 profile 链接。本包不写死某一次构建的 store 路径，而是在启动时扫描 `/nix/store/*-mcp-nixarchy-*/bin/mcp-nixarchy` 并选择版本号最高的可执行文件。NixOS 重建后只要 nixarchy 的 MCP 配置仍启用（其生成配置的闭包会保留对应 store 路径），就能自动使用新版本；如果 store 中完全找不到，会明确报错。

## 安装与卸载

本包是一个配置型 DSH bundle，没有额外依赖；运行时使用 DSH 自带的 `@deepseek-ai/dsh-mcp-client`。打成 tarball 后可以像其他插件一样用命令行安装：

```sh
pnpm pack --pack-destination ../dist
dsh plugin --profile web add /path/to/dsh-nixarchy-mcp-<version>.tgz
```

卸载：

```sh
dsh plugin --profile web remove dsh-nixarchy-mcp
```

开发时也可以直接安装源码目录（pnpm 会记成 `link:`）：

```sh
dsh plugin --profile web add /path/to/dsh-nixarchy-mcp
```
