💻 Windows 中文版请在 [v0.20.39 备份页](https://github.com/clash-download/Clash-for-Windows/releases/tag/v0.20.39) 选择 **clash-for-windows.exe**。旧版已停更。新电脑首次安装，推荐 [Clash Verge Rev](https://github.com/clash-download/Clash/wiki/Clash-Verge-Rev-下载与电脑安装包选择#windows-安装包怎么选)。

🧭 [中文版文件](#windows-中文版下载哪个文件) · [手动导入](#手动导入订阅) · [迁移到 Verge Rev](#从旧版切换到-clash-verge-rev) · [客户端汇总](https://github.com/clash-download/Clash)

## Windows 中文版下载哪个文件

📦 在 GitHub 备份页展开 **Assets（附件）**，或打开 [Clash for Windows 历史下载表](https://clash.download/clash-for-windows#downloads)。先按系统识别文件，再核对备份来源。

| 文件或后缀 | 用途 |
| --- | --- |
| `clash-for-windows.exe` | 备份页标注的 Windows 中文版入口 |
| `Clash.for.Windows-0.20.39-win.7z` | Windows 压缩包，需要先解压 |
| `arm64-win.7z` / `ia32-win.7z` | 分别面向 ARM64 和 32 位 Windows 的压缩包 |
| `.dmg` 或带 `linux` 的文件 | 分别供 Mac 或 Linux 使用 |

📦 旧环境需要还原时，先保存原配置，确认来源后再打开对应文件。若下载来源不明、签名异常或安全软件发出警告，请暂停安装并核对文件。

## 中文版界面与英文菜单对照

🖼️ 这是 Windows 版的中文界面。左侧的「配置」用来添加订阅，「代理」用来选择线路，「常规」里可以打开系统代理。

![这是 Windows 版的中文界面](https://image.clash.download/clash-for-windows-教程-效果展示.webp)

| 中文界面 | 英文菜单 | 用途 |
| --- | --- | --- |
| 配置 | Profiles | 添加订阅，选中已下载的配置 |
| 代理 | Proxies | 查看策略组与线路 |
| 常规 | General | 查看 System Proxy（系统代理）开关 |

## 旧版订阅与配置

🔑 **已有订阅**请先向服务商确认是否仍支持这款旧客户端。需要换软件时，先确认能重新取得订阅地址。如果用的是本地文件，请保留原件和自定义规则。

🎁 没有订阅可以[申请合作服务商的试用](https://qiaomimi.de/#/register?code=Github)。请先确认服务商支持的客户端和配置格式，旧版不一定兼容。

### 手动导入订阅

1. 复制服务商后台提供的订阅链接。
2. 打开客户端，点击左侧 **Profiles（配置）** 页面。
3. 将链接粘贴到上方 Download 框中，点击 **Download**，下载完成后选中该配置即可。

![在 Profiles 页面粘贴地址，点击 Download](https://image.clash.download/clash-for-windows-教程-下载配置.webp)

### 一键导入可用时

📲 如果服务商仍列出 Clash for Windows，可以在后台点「一键导入」。请核对弹窗里的应用名称。若打开了其他客户端，取消操作，改用上面的手动导入。

![服务商后台示例，实际支持的客户端以您的账户为准](https://image.clash.download/clash-for-windows-教程-导入订阅.webp)

![下载完成后在配置列表里选中新卡片](https://image.clash.download/clash-for-windows-教程-导入配置.webp)

### 启用代理

▶️ 切换到左侧 **General（常规）** 页面，开启 **System Proxy（系统代理）** 开关。确认开关变为绿色后，用浏览器测试连接。

![启用系统代理与启动位置](https://image.clash.download/clash-for-windows-配置教程-系统代理.webp)

### 更新原配置和更换订阅地址有什么区别？

🔄 地址没变时，在 Profiles 找到原配置，使用对应的更新操作。地址已更换时，粘贴新链接，点击 Download，再选中新卡片。确认线路正常后停用旧配置。

## 从旧版切换到 Clash Verge Rev

1. 备份自定义规则，确认还能取得订阅地址。在旧版 General 关闭 System Proxy，退出旧版。
2. 在 [Clash Verge Rev 中导入订阅](https://github.com/clash-download/Clash/wiki/Clash-Verge-Rev-下载与电脑安装包选择#手动导入订阅)，选中新配置后，打开「系统代理」。
3. 在浏览器测试连接，并确认重新开机后只有预期的客户端运行。保留旧配置，直到新软件能独立使用。

## 常见问题

### 英文界面需要另找汉化补丁吗？

🌐 可先按上面的中英文菜单对照操作。如果确实需要中文界面，核对备份页标明的 Windows 中文版入口。请勿安装来源不明的汉化补丁。

### 原来的订阅还能用吗？

🔑 核对订阅有效期和服务商支持的客户端。旧版提示格式错误时，先确认新版兼容的订阅格式。重新导入通常不会恢复本机自定义规则。

📚 [查看网站完整图文教程](https://clash.download/clash-for-windows) · [常见使用问题排查](https://clash.download/#clash-faq) · [返回主仓下载导航](https://github.com/clash-download/Clash)
