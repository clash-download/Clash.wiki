🖥️ FlClash 的电脑和安卓版本都要先导入配置。电脑上需要检查「启动」和「系统代理」，安卓手机只需启动并确认系统授权。两台设备请分别导入订阅。

🧭 [下载 FlClash](https://clash.download/flclash#download) · [手动导入](#手动导入订阅) · [电脑启动](#电脑系统代理已开还要启动吗) · [安卓授权](#安卓手机如何授权) · [客户端汇总](https://github.com/clash-download/Clash)

## 各系统安装包怎么选

📦 打开 [FlClash 下载表](https://clash.download/flclash#download) 或 [GitHub 发布页](https://github.com/concord-net/FlClash/releases/latest)。先看文件名里的系统，再看处理器和后缀。常规使用选文件名不含 `dev` 的正式版。

| 设备 | 文件名里要找的内容 |
| --- | --- |
| Windows，常见 Intel / AMD 64 位电脑 | `windows-amd64-setup.exe` |
| Windows，ARM 处理器 | `windows-arm64-setup.exe` |
| Mac，苹果 M 系列芯片 | `macos-arm64.dmg` |
| Mac，Intel 芯片 | `macos-amd64.dmg` |
| 安卓，支持 64 位 ARM 的手机 | `android-arm64.apk` |
| 安卓，32 位 ARM 设备 | `android-armv7.apk` |
| Linux | 按处理器选 amd64 或 arm64，再选系统支持的 deb、rpm 或 AppImage |

💡 Windows 文件名里的 amd64 也适用于常见的 Intel 64 位电脑。Mac 请在「关于本机」查看芯片型号。若不确定电脑类型，请[查看系统类型与芯片的查找方法](https://github.com/clash-download/Clash/wiki/Clash-Verge-Rev-下载与电脑安装包选择#clash-verge-下载与安装)。

## 界面预览

🖼️ 网站沿用旧版 FlClash 截图，按钮位置和图标可能变化。请按文字中的功能名称操作。对比两款桌面软件可看 [FlClash 和 Clash Verge 怎么选](https://clash.download/flclash#flclash-和-clash-verge-应该怎么选)。

![旧版 FlClash 界面与连接效果](https://image.clash.download/flclash-教程效果.webp)

![旧版 FlClash 的菜单、外观和功能设置](https://image.clash.download/flclash-功能介绍.webp)

## 订阅与配置

🔑 **已有订阅**可直接[手动导入](#手动导入订阅)。**没有订阅**可[申请合作服务商的免费试用](https://qiaomimi.de/#/register?code=Github)，资格与额度以其页面为准。订阅地址和二维码含个人凭证，请勿公开。

### 一键导入

📲 在服务商后台选「一键导入」，确认弹窗显示 FlClash。下图使用 Verge 演示后台入口。如果没有 FlClash 选项，或浏览器没有打开应用，请手动导入。

![通用后台示意图，图中为 Verge 入口。请在自己的后台选择 FlClash](https://image.clash.download/clash-verge-教程-一键导入订阅.webp)

![旧版 FlClash 导入示例，确认后查看配置列表](https://image.clash.download/flclash-配置教程.webp)

### 手动导入订阅

1. 回到服务商后台，点击「复制订阅链接」。
2. 在 FlClash 的「配置」页面选择「添加配置」，再选「链接」或「从链接导入」。
3. 粘贴订阅地址，按提示确认。返回配置列表，选中刚添加的配置，查看线路是否出现。

![旧版图示，当前版本请找「添加配置」和「从链接导入」](https://image.clash.download/flclash-添加配置.webp)

## 电脑与安卓分别怎样启动

### 电脑系统代理已开还要启动吗？

💻 **需要。** Windows 和 Mac 上，先启动 FlClash，再检查「网络接管」中的「系统代理」是否开启。只打开其中一项，浏览器可能仍无法使用当前配置。

![旧版示意图，① 系统代理，② 启动。新版请按控件名称查找](https://image.clash.download/flclash-使用教程.webp)

🐧 Linux 桌面用户还要确认浏览器是否跟随桌面环境的代理设置。退出客户端前，先关闭由本次操作开启的系统代理。

### 安卓手机如何授权？

📱 安卓端无需寻找电脑版的系统代理开关。点「启动」，首次连接时核对系统弹窗显示的应用名称，确认后允许连接。用浏览器打开常用网页验证。若立即停止，请查看是否还有其他 VPN 在运行。

### 开机自启与退出时最小化

⚙️ 如果希望电脑开机后自动运行，可在「设置」里查找「自启动」。希望关闭窗口后仍留在后台，可查看「退出时最小化」。不同系统提供的选项可能不同。

## 常见问题

### 为什么电脑端开启了系统代理依然连不上网？

🔎 [对照电脑启动图中的②](#电脑系统代理已开还要启动吗)，确认服务已经启动，再检查是否选中了刚导入的配置。手机能用而电脑的线路列表为空时，先在电脑端重新导入。

### 打开软件后界面是英文的，怎么改成中文？

🌐 进入 Settings（设置），找到 Language（语言），选择简体中文。旧版截图中的齿轮图标位置可能与当前版本不同。

### 电脑和手机怎样同步配置？

🔄 在「设置 → WebDAV」中连接自己信任的存储服务，在一台设备上传备份，在另一台设备拉取。同步前先保留本地配置，并确认备份不会对外公开。

📚 [网站配置教程](https://clash.download/flclash#第三步导入节点配置) · [FlClash 常见问题](https://clash.download/flclash#常见问题) · [返回下载导航](https://github.com/clash-download/Clash)
