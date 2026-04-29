# claude-goweb-bin

claude-goweb 二进制发布仓库

## 展示图

![功能展示1](pic/001.png)
![功能展示2](pic/002.png)
![功能展示3](pic/003.png)

## 参考仓库

本项目参考了 [claude-web](https://github.com/heng1234/claude-web.git)，感谢作者的贡献。

## 前置依赖

### Claude CLI（必须安装）

claude-goweb 依赖 Claude CLI 进行 AI 对话，请确保已安装。

#### Windows

```powershell
# PowerShell（推荐）
irm https://claude.ai/install.ps1 | iex
```

#### macOS / Linux

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

#### 其他安装方式

```bash
# Homebrew
brew install --cask claude-code

# WinGet
winget install Anthropic.ClaudeCode
```

验证安装：
```bash
claude --version
```

详细安装说明请参考 [Claude Code 官方安装文档](https://code.claude.com/docs/zh-CN/quickstart)。

## 下载二进制

根据你的操作系统选择对应的二进制文件：

| 文件名 | 适用平台 | 大小 | 下载 |
|---|---|---|---|
| `claude-goweb-windows-amd64.exe` | Windows x86_64 | 23MB | [下载](https://github.com/kehuai007/claude-goweb-bin/blob/main/claude-goweb-windows-amd64.exe) |
| `claude-goweb-linux-amd64` | Linux x86_64 | 22MB | [下载](https://github.com/kehuai007/claude-goweb-bin/blob/main/claude-goweb-linux-amd64) |
| `claude-goweb-linux-arm64` | Linux ARM64 | 20MB | [下载](https://github.com/kehuai007/claude-goweb-bin/blob/main/claude-goweb-linux-arm64) |

## 快速运行（不安装服务）

```bash
# Windows
.\claude-goweb-windows-amd64.exe -pwd 您的密码 -port 13333

# Linux
chmod +x claude-goweb-linux-amd64
./claude-goweb-linux-amd64 -pwd 您的密码 -port 13333
```

访问 `http://localhost:13333` 打开 Web 界面。

## 安装为服务

### Windows（注册为 Windows Service）

以管理员身份运行 PowerShell：

```powershell
.\claude-goweb-windows-amd64.exe install -pwd 您的密码 -port 13333 -dir C:\data
```

### Linux（注册为 systemd 服务）

```bash
sudo ./claude-goweb-linux-amd64 install -user 您的用户名 -pwd 您的密码 -port 13333 -dir /data
```

参数说明：

| 参数 | 说明 | 默认值 |
|---|---|---|
| `-pwd` | Web 访问密码 | 无（不启用认证） |
| `-port` | 服务端口 | `13333` |
| `-dir` | 默认工作目录 | 当前目录 |
| `-user` | 运行用户（Linux 必填，必须是非 root） | - |

## 卸载服务

### Windows

```powershell
.\claude-goweb-windows-amd64.exe uninstall
```

### Linux

```bash
sudo ./claude-goweb-linux-amd64 uninstall
```

## 数据存储

- **Windows**：`C:\ProgramData\<binary-name>.<binary-name>_data\`
- **Linux**：`/usr/local/bin/.<binary-name>_data/`

其中 `<binary-name>` 为二进制文件名转为驼峰命名（如 `claude-goweb.exe` → `claudeGoweb`）。

**卸载时数据不会被删除。**

## 版本说明

当前版本：`0.0.1`
