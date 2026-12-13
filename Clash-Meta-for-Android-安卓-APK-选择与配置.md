📱 Clash Meta for Android（CMFA）适合首次安装或从旧版换过来的安卓用户。拿不准手机型号，可以先选 **universal 通用 APK**。已经安装好了，请[直接导入配置](#手动导入订阅)。

🧭 [下载 APK](https://clash.download/clash-meta-for-android#download) · [启动连接](#启动连接) · [切换节点](#切换代理节点) · [客户端汇总](https://github.com/clash-download/Clash)

## 安卓手机该下载哪个 APK

📦 打开 [Clash Meta for Android 下载表](https://clash.download/clash-meta-for-android#download)。如果需要其他处理器版本，请在 [GitHub 正式版](https://github.com/MetaCubeX/ClashMetaForAndroid/releases/latest) 展开 Assets（附件），按文件名中的标记选择。

| 文件名里的一段文字 | 适用情况 |
| --- | --- |
| `universal` | 不清楚设备类型时先选这项，文件通常较大 |
| `arm64-v8a` | 已确认系统支持 64 位 ARM 应用的手机或平板 |
| `armeabi-v7a` | 仅支持 32 位 ARM 应用的旧设备 |
| `x86` 或 `x86_64` | 明确标着这类处理器的设备或模拟器，按位数选择 |

📲 只需下载一份适用的 APK。在手机的「文件管理 → 下载」里核对来源与文件名，再打开安装。网站与项目更新可能不同步，请以实际选择的下载页为准。

🔄 原来用 [Clash for Android 旧版](https://github.com/clash-download/Clash/wiki/Clash-for-Android-旧版下载与迁移#从旧版迁移到-clash-meta-for-android) 的用户，先保存原配置，停止旧版连接，再启动新版。只需重新导入服务商提供的兼容配置。

## 界面预览

🖼️ 左图为安卓首次启动时的网络连接请求，右图为应用运行中的首页。

![左图为安卓首次启动时的网络连接请求，右图为应用运行中的首页](https://image.clash.download/clash-meta-for-android-使用教程.webp)

## 订阅与配置

🔑 **已有订阅**可直接[手动导入](#手动导入订阅)。**没有订阅**可[申请合作服务商的免费试用](https://qiaomimi.de/#/register?code=Github)，资格与额度以其页面为准。订阅地址和二维码含个人凭证，请勿公开。

### 一键导入

📲 在服务商后台选择「一键导入」。手机同时装有旧版时，请确认打开的是 Clash Meta for Android。如果浏览器没有唤起应用，请用下方手动步骤。

![选择服务商提供的客户端导入入口](https://image.clash.download/clash-meta-for-android-教程.webp)

![导入后，在配置列表中确认新配置](https://image.clash.download/clash-meta-for-android-配置节点.webp)

### 手动导入订阅

1. 回到服务商网站点击「复制订阅地址」。
2. 打开 CMFA，进入 **「配置」** 页面 → 点击右上角 **「+」** → 选择 **「从 URL 导入」** 粘贴刚才复制的地址。
3. 点击右上角保存，返回配置列表**点击刚导入的卡片**，使其变为选中激活状态。

![复制订阅地址，手动导入并选中配置](https://image.clash.download/clash-meta-for-android-配置教程-导入节点.webp)

## 启动连接

▶️ 返回软件首页，点击大开关（显示为“已停止”的区域）。首次启动系统会弹出网络连接授权提示，确认是 CMFA 后点「确定」或「允许」。按钮显示「运行中」后，用浏览器打开常用页面测试。

📷 [对照授权与运行界面](#界面预览)。状态栏的小钥匙表示系统连接已建立，还需要打开常用网页确认是否能正常使用。

### 切换代理节点

📱 进入「代理」页面，点击测速按钮，查看各条线路的延迟。在允许手动选择的分组里，点选有响应的线路，再打开刚才的网页测试。

### 代理模式怎么切换？

🧭 在「代理」页查找模式选项，日常使用可保留「规则」。需要临时直连时选「直连」，完成后切回原设置。[查看规则、全局与直连的区别](https://clash.download/#规则模式、全局模式与直连模式有什么区别)

### 更新配置文件

🔄 在「配置」页面长按配置卡片或点击右侧三点，选择「更新」，重新获取服务商提供的配置。

## 常见问题

### 开启后仍然打不开网页怎么办？

🔎 先看首页是否显示「运行中」，再检查节点延迟。确认手机没有同时运行另一款 VPN 或加速器。若全部显示 Timeout，检查系统时间和订阅有效期，再切换 Wi-Fi 与移动数据试一次。

### 后台经常自动断开怎么办？

🔋 长按 CMFA 桌面图标，进入「应用信息 → 电池 / 省电策略」，查看系统是否限制后台运行。按需要允许后台活动，并留意耗电变化。

📚 [网站配置教程](https://clash.download/clash-meta-for-android#配置教程) · [安卓常见问题](https://clash.download/clash-meta-for-android#cmfa-faq) · [返回下载导航](https://github.com/clash-download/Clash)
