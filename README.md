# WSL Ubuntu 国内源切换指南

> 状态：2026-12 更新  
> 适用环境：Windows WSL 中的 Ubuntu  
> 重点适配：Ubuntu 24.04+ 的 `deb822` 软件源格式

## 简介

本项目用于说明如何在 WSL 的 Ubuntu 环境中安全地切换到国内软件源。

Ubuntu 24.04 起，默认软件源配置已从传统的 `/etc/apt/sources.list` 迁移到 deb822 格式的：

```text
/etc/apt/sources.list.d/ubuntu.sources
```

因此，很多早期只修改 `/etc/apt/sources.list` 的一键换源脚本，在 Ubuntu 24.04 及更高版本上可能**不报错但不生效**。

## 重要变化：先确认你的 Ubuntu 版本

在 WSL 终端中执行：

```bash
lsb_release -a
```

或：

```bash
source /etc/os-release
echo "$VERSION_CODENAME"
```

判断源文件位置：

```bash
# 如果这里有输出，说明可能使用 deb822 格式，常见于 Ubuntu 24.04+
grep -rn '^URIs' /etc/apt/sources.list.d/ 2>/dev/null

# 如果这里有输出，说明使用传统 sources.list 格式，常见于 Ubuntu 22.04 及更早版本
grep -n '^deb' /etc/apt/sources.list 2>/dev/null
```

## 脚本适用性说明

| 脚本 / 项目 | 适用性 | 说明 |
| --- | --- | --- |
| `xj888xj/ubuntu-onekey` | ❌ 不推荐用于 Ubuntu 24.04+ | 主要修改 `/etc/apt/sources.list`，对 deb822 格式可能静默失效 |
| `sneeuw8/Linux_scripts` 中的 `Ubuntu_source.sh` | ❌ 不推荐用于 Ubuntu 24.04+ | 同上，未适配 `ubuntu.sources` |
| `beacon8/aliyun-apt-switch` | ✅ 推荐 | 支持传统格式和 deb822 格式，带预览和回滚 |
| `Titiuu/wsl-mirror` | ✅ 推荐，WSL 专用 | 自动区分 Ubuntu 22.04 与 24.04+，可同步处理 pip/npm 源 |
| `LinuxMirrors` | ✅ 备选 | 维护活跃的通用镜像切换脚本 |
| 手动修改 | ✅ 最稳妥 | 不依赖第三方脚本维护状态，适合任何版本 |

## 推荐方案一：使用 `beacon8/aliyun-apt-switch`

该脚本支持新旧两种 apt 源格式，默认切换为阿里云源，并提供预览和回滚能力。

### 下载脚本

```bash
curl -fsSL https://raw.githubusercontent.com/beacon8/aliyun-apt-switch/main/switch-to-aliyun-apt.sh \
  -o switch-to-aliyun-apt.sh
```

> 如果 GitHub Raw 访问受限，可先通过其他方式获取脚本，或使用可信的镜像代理。执行前请自行检查脚本内容。

### 预览将要修改的内容

```bash
sudo bash switch-to-aliyun-apt.sh --dry-run
```

### 执行切换

```bash
sudo bash switch-to-aliyun-apt.sh
```

### 切换为其他镜像，例如清华源

```bash
sudo bash switch-to-aliyun-apt.sh --mirror tuna
```

### 回滚到切换前状态

```bash
sudo bash switch-to-aliyun-apt.sh restore
```

脚本通常会在修改前备份原文件。若 `apt update` 失败，应优先回滚，避免系统处于源配置损坏状态。

## 推荐方案二：使用 `Titiuu/wsl-mirror`

该项目面向 WSL 场景，会区分 Ubuntu 22.04 和 24.04+ 的源文件路径，并可一并处理 pip、npm 等源。

请从其 GitHub 仓库获取脚本后执行，典型用法如下：

```bash
git clone https://github.com/Titiuu/wsl-mirror.git
cd wsl-mirror
bash wsl-mirror.sh
source ~/.bashrc
```

回滚：

```bash
bash wsl-mirror-restore.sh
source ~/.bashrc
```

> 请以该仓库当前 README 中的实际命令为准。

## 推荐方案三：手动换源

手动换源最透明，也不依赖第三方脚本是否继续维护。

### 情况 A：Ubuntu 24.04+，使用 deb822 格式

确认源文件存在：

```bash
ls -l /etc/apt/sources.list.d/ubuntu.sources
```

备份：

```bash
sudo cp /etc/apt/sources.list.d/ubuntu.sources \
  /etc/apt/sources.list.d/ubuntu.sources.bak
```

将 `archive.ubuntu.com` 替换为清华镜像：

```bash
sudo sed -i \
  's|http://archive.ubuntu.com/ubuntu/|https://mirrors.tuna.tsinghua.edu.cn/ubuntu/|g' \
  /etc/apt/sources.list.d/ubuntu.sources
```

如果你也希望替换安全更新源：

```bash
sudo sed -i \
  's|http://security.ubuntu.com/ubuntu/|https://mirrors.tuna.tsinghua.edu.cn/ubuntu/|g' \
  /etc/apt/sources.list.d/ubuntu.sources
```

> 说明：部分镜像站建议保留官方 `security.ubuntu.com`，以确保安全更新及时获取。是否替换请根据你的网络环境和镜像站说明决定。

验证：

```bash
grep -n '^URIs' /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
```

回滚：

```bash
sudo cp /etc/apt/sources.list.d/ubuntu.sources.bak \
  /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
```

### 情况 B：Ubuntu 22.04 及更早版本，使用传统格式

备份：

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
```

替换为阿里云源：

```bash
sudo sed -i \
  's|http://archive.ubuntu.com/ubuntu/|http://mirrors.aliyun.com/ubuntu/|g; \
   s|http://security.ubuntu.com/ubuntu/|http://mirrors.aliyun.com/ubuntu/|g' \
  /etc/apt/sources.list
```

验证：

```bash
grep -n '^deb' /etc/apt/sources.list
sudo apt update
```

回滚：

```bash
sudo cp /etc/apt/sources.list.bak /etc/apt/sources.list
sudo apt update
```

## 验证换源是否生效

执行：

```bash
sudo apt update
```

观察输出中的源地址是否已经变为国内镜像地址。

也可以直接检查：

```bash
# deb822 格式
grep -n '^URIs' /etc/apt/sources.list.d/ubuntu.sources 2>/dev/null

# 传统格式
grep -n '^deb' /etc/apt/sources.list 2>/dev/null
```

## 关于 WSL 路径的说明

旧版 WSL 的 rootfs 路径可能类似：

```text
C:\Users\<用户名>\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu*onWindows_79rhkp1fndgsc\LocalState\rootfs
```

该路径属于旧版 WSL 的访问方式。现代 WSL 建议：

1. 直接在 WSL 终端内操作；
2. 或通过 `\\wsl$` 访问 WSL 文件系统；
3. 不要直接在 Windows 资源管理器中随意修改 rootfs 内的系统文件。

## 常见问题

### 1. 运行旧脚本后没有报错，但 `apt update` 还是访问官方源？

大概率是 Ubuntu 24.04+ 使用了 `ubuntu.sources`，而脚本仍在修改 `/etc/apt/sources.list`。

检查：

```bash
grep -rn '^URIs' /etc/apt/sources.list.d/ 2>/dev/null
```

### 2. `apt update` 报 DNS 或连接失败

先确认网络和 DNS：

```bash
ping -c 3 mirrors.aliyun.com
```

如果域名无法解析，优先检查 WSL 网络、DNS 配置或公司代理设置。

### 3. 换源后想恢复官方源

使用脚本回滚，或恢复备份文件：

```bash
# deb822 格式
sudo cp /etc/apt/sources.list.d/ubuntu.sources.bak \
  /etc/apt/sources.list.d/ubuntu.sources

# 传统格式
sudo cp /etc/apt/sources.list.bak /etc/apt/sources.list

sudo apt update
```

### 4. 是否应该替换 `security.ubuntu.com`？

不是必须。部分镜像站建议保留官方安全源。若你更看重安全更新的及时性，可以只替换 `archive.ubuntu.com`，保留 `security.ubuntu.com`。

## 建议

- Ubuntu 22.04 及更早版本：旧脚本通常仍可用，但建议先备份。
- Ubuntu 24.04 及更高版本：优先使用支持 deb822 的脚本，或直接手动修改 `ubuntu.sources`。
- 生产或重要环境：执行前先备份，执行后立即运行 `sudo apt update` 验证。
- 不要盲目执行来源不明的 `curl | bash` 脚本，至少先下载并检查脚本内容。

## 参考

- Ubuntu 官方软件源说明
- `beacon8/aliyun-apt-switch`
- `Titiuu/wsl-mirror`
- `LinuxMirrors`

## 免责声明

本指南提供的命令会修改系统软件源配置。执行前请确认你了解其影响，并做好备份。因误操作、镜像站不可用或网络环境差异导致的问题，请自行评估并回滚。
