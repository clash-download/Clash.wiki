💻 旧版 Clash Verge 已停更。新安装请认准 **Clash Verge Rev**。按电脑类型，从[网站下载表](https://clash.download/clash-verge#download)或 [GitHub 发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases/latest)选择文件。

🧭 [Windows](#windows-安装包怎么选) · [Mac](#mac-安装包怎么选) · [Linux](#linux-安装包怎么选) · [导入订阅](#手动导入订阅) · [客户端汇总](https://github.com/clash-download/Clash)

## Clash Verge 下载与安装

### Windows 安装包怎么选

💻 打开「设置 → 系统 → 系统信息」或「关于」，找到设备规格里的「系统类型」。在 GitHub 的 Assets（附件）中按文件名末尾选择。

- **基于 x64 的处理器**　选择 `x64-setup.exe`，常见的 Intel 和 AMD 电脑多为这一类。
- **基于 ARM 的 64 位处理器**　选择 `arm64-setup.exe`。如果网站表格没有这一项，请打开项目发布页。

📦 首次安装优先选择普通版。只有系统缺少 WebView2 组件且无法正常安装组件时，再按项目说明考虑带 `fixed_webview2` 的版本。

### Mac 安装包怎么选

🍎 打开苹果菜单 →「关于本机」。芯片显示 Apple M 系列，选择 `aarch64.dmg`。处理器显示 Intel，选择 `x64.dmg`。打开磁盘映像，将应用拖到「应用程序」再启动。

### Linux 安装包怎么选

🐧 Ubuntu / Debian 用户选 `.deb`，Fedora 用户选 `.rpm`，再核对处理器。

📦 Intel / AMD 64 位电脑选 amd64 或 x86_64，ARM 64 位电脑选 arm64 或 aarch64。

## 界面预览

🖼️ 首页的「系统代理」开关用于让遵循系统代理设置的应用使用当前配置。

![首页的「系统代理」开关用于让遵循系统代理设置的应用使用当前配置](https://image.clash.download/clash-verge-配置教程-系统代理.webp)

## 订阅与配置

🔑 **已有订阅**可直接[手动导入](#手动导入订阅)。**没有订阅**可[申请合作服务商的免费试用](https://qiaomimi.de/#/register?code=Github)，资格与额度以其页面为准。订阅地址和二维码含个人凭证，请勿公开。

### 一键导入

📲 在服务商后台选择「一键导入」。请确认打开的是 Clash Verge Rev，避免把订阅导入停更的旧版。如果浏览器没有唤起应用，请用下方手动步骤。

![选择服务商提供的客户端导入入口](https://image.clash.download/clash-verge-教程-一键导入订阅.webp)

![导入后，在配置列表中确认新配置](https://image.clash.download/clash-verge-配置教程-导入订阅.webp)

### 手动导入订阅

1. 回到服务商网站点击「复制订阅地址」。
2. 打开 Clash Verge，点击左侧 **「订阅」** 菜单 → 将地址粘贴到上方输入栏 → 点击 **「导入」**。
3. 导入成功后，**鼠标点击选中该配置卡片**，使其变为激活状态即可。

![复制订阅地址，手动导入并选中配置](https://image.clash.download/clash-verge-教程-导入订阅.webp)

### 启用系统代理

▶️ 返回软件「首页」，将 **「系统代理 (System Proxy)」** 开关拨至开启状态。查看开关是否亮起，旁边有没有红色报错提示。

📷 [对照系统代理开关](#界面预览)。用遵循系统代理设置的浏览器打开一个常用网页，确认能正常加载。退出软件前先关闭系统代理。

### 订阅地址变了怎么换？

🔄 打开「订阅」，找到您正在使用的配置卡片。如果服务商更换了订阅地址，复制新地址重新导入，选中新卡片后再核对代理列表。

### 设置开机自动启动

⚙️ 如果您希望每次电脑开机就能直接使用，可以在「设置」中打开 **开机自启 (Auto Launch)**。希望软件在任务栏托盘后台运行时，再打开 **静默启动 (Silent Start)**。

## 常见问题

### 退出软件后连不上网怎么办？

🔌 退出软件前没关系统代理，电脑的网络设置可能没有自动复原。重新打开 Clash Verge，先在首页把「系统代理」开关手动关闭，然后再退出软件。

### 界面是英文，怎么设置成中文？

⚙️ 点击软件左侧 **Settings（设置）** → 找到 **Verge Setting** → 在 **Language** 下拉框中选择 **简体中文** 即可。

📚 [查看网站完整图文教程](https://clash.download/clash-verge) · [常见使用问题排查](https://clash.download/#clash-faq) · [返回主仓下载导航](https://github.com/clash-download/Clash)
