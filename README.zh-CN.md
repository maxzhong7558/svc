# svc

[English](README.md) | [简体中文](README.zh-CN.md)

`svc` 是 **`launchctl` 的友好封装**——也就是 macOS 系统服务（launchd 作业）的管理命令行工具。它是一个 507 行的 bash 脚本，让你用简短的命令就能创建、启动、停止和编辑 launchd 服务，而不用死记 launchctl 那一套冗长语法。

## 核心用途

它管理 launchd 的 **plist 文件**——也就是 macOS 上定义后台服务/守护进程的 XML 配置文件。你不用再敲 `launchctl bootstrap`、`bootout`、`enable` 这类带完整域名路径的长命令，只需运行 `svc on myapp` 这样的短命令即可。

## 各子命令功能

| 命令 | 作用 |
|---|---|
| `svc list` | 列出当前用户域已加载的服务（已排序） |
| `svc status <名称>` | 查看服务状态 / PID / 退出码 |
| `svc on <名称>` | 启用并启动（设为开机自启） |
| `svc stop <名称>` | 停止并卸载，但**保留**自启设置 |
| `svc off <名称>` | 停止、卸载，**并禁用**自启 |
| `svc restart <名称>` | 重启（未加载时自动引导） |
| `svc log <名称> [行数]` | 查看服务日志尾部（默认 30 行） |
| `svc create <label> ...` | 从命令行参数生成新 plist |
| `svc edit <名称> ...` | 编辑现有 plist（带校验和备份） |

## 关键行为和设计细节

1. **模糊匹配查找服务**——`<名称>` 可以是完整 label（`com.example.foo`）、完整 plist 路径，或一段子串；子串唯一匹配时自动解析（匹配多个则报错并列出候选）。

2. **自动识别域**——`/Library/LaunchDaemons` 下的 plist 运行在**系统**域（自动加 `sudo`），其余运行在**用户 GUI 域**（`gui/$(id -u)`）。脚本通过 `run_lc` / `run_tail` 在需要时自动加 `sudo`。

3. **`create` 程序化构建 plist**——不是手写 XML，而是用 `plutil -insert` 逐键组装（能安全转义字符串）。支持的选项包括：
   - `--exec`（必填）、`--arg`（可重复）、`--env KEY=VALUE`
   - `--run-at-load` / `--keep-alive`（崩溃自动重启）
   - `--working-dir`、`--stdout`、`--stderr`（只给 stdout 时 stderr 自动合并到同一文件）
   - `--start-interval <秒>` 或 `--calendar "Hour=4 Minute=30"`（定时调度）
   - `--system`（写到 `/Library/LaunchDaemons`，需 sudo）、`--force`、`--auto-on`

4. **`edit` 很安全**——先备份 plist，再应用 `--set KEY=VALUE`（自动识别 bool/整数/字符串）和 `--unset KEY`，然后打开 `$EDITOR`（或 `vi`）编辑，最后用 `plutil -lint` 校验，**校验失败会自动恢复备份**。系统 plist 用 `sudoedit` 编辑。

5. **幂等的 bootout**——`bootout_service()` 能优雅处理"未加载"的情况，不会因此报错。

6. **原子写入**——`create` 先写临时文件、校验通过后再 `mv` 到目标位置（系统守护进程还会设对属主和权限：`root:wheel`、`644`）。

## 一句话总结

本质上它是一个 **"launchd 服务管理器" CLI**——一个面向用户的 `launchctl` 前端，用来定义、安装、控制和编辑 macOS 上的后台服务/守护进程。`stop` 与 `off` 的区分（stop 保留自启、off 禁用自启）以及带自动校验/备份的 `create`/`edit` 是它的亮点。
