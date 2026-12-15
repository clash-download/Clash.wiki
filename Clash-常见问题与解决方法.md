- **五年老机场** ✅80+高速节点 ✅ChatGPT/Gemini ✅不限时流量包 [免费试用👆](https://qiaomimi.de/#/register?code=Github)

## Clash 常见问题快速查询

| 遇到的问题 | 优先检查 |
|---|---|
| [下载慢、下载失败](#user-content-clash-下载慢下载失败怎么办) | 切换下载线路 |
| [订阅导入失败](#user-content-clash-导入订阅失败怎么办) | 订阅地址、配置格式 |
| [导入成功但没有节点](#user-content-clash-导入订阅后没有节点怎么办) | 是否选中配置 |
| [所有节点超时 Timeout](#user-content-clash-所有节点超时-timeout-怎么办) | 机场套餐、线路状态 |
| [节点正常但无法上网](#user-content-clash-节点有延迟但无法打开网页怎么办) | 系统代理、代理模式 |
| [安卓锁屏后自动断开](#user-content-clash-安卓版锁屏后自动断开怎么办) | 后台运行权限 |
| [退出 Clash 后无法上网](#user-content-clash-关闭后电脑无法上网怎么办) | 系统代理残留 |
| [ChatGPT / Gemini 无法使用](#user-content-clash-可以使用-chatgpt-和-gemini-吗) | 节点及服务支持情况 |
| [更换机场订阅](#user-content-clash-如何更换机场订阅) | 添加并切换新配置 |

## Clash 下载慢、下载失败怎么办？

GitHub 仓库可以正常打开，安装包仍可能出现下载缓慢、连接超时或下载中断。

打开对应客户端的下载页面，切换「GitHub 加速」或「GitHub 直连」重新下载。

| 客户端 | 下载地址 |
|---|---|
| Clash Verge | [Windows / Mac / Linux 下载](https://clash.download/clash-verge#download) |
| Clash Meta for Android | [安卓 APK 下载](https://clash.download/clash-meta-for-android#download) |
| FlClash | [电脑及安卓下载](https://clash.download/flclash#download) |
| Clash for Windows 中文版 | [历史版本下载](https://clash.download/clash-for-windows#downloads) |
| Clash for Android | [历史版本下载](https://clash.download/clash-for-android#download) |

如果两条线路均无法下载，尝试切换 Wi-Fi、手机热点或移动网络。

## Clash 导入订阅失败怎么办？

### 一键导入没有反应

登录机场用户中心，复制 Clash 订阅地址，手动导入。

| 客户端 | 手动导入位置 |
|---|---|
| [Clash Verge](https://www.github.com/clash-download/Clash/wiki/Clash-Verge-下载与使用教程#user-content-clash-verge-导入订阅教程:~:text=Clash%20Verge%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B) | 订阅 → 粘贴地址 → 导入 |
| [Clash Meta](https://www.github.com/clash-download/Clash/wiki/Clash-Meta-for-Android-下载与使用教程#user-content-clash-meta-导入订阅教程:~:text=Clash%20Meta%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B) | 配置 → ＋ → 从 URL 导入 |
| [FlClash](https://www.github.com/clash-download/Clash/wiki/FlClash-下载与使用教程#user-content-flclash-导入订阅教程:~:text=FlClash%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B) | 配置 → ＋ → URL |
| [Clash for Windows](https://www.github.com/clash-download/Clash/wiki/Clash-for-Windows-中文版下载与使用教程#user-content-clash-for-windows-导入订阅教程:~:text=Clash%20for%20Windows%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B) | Profiles → Download |
| [Clash for Android](https://www.github.com/clash-download/Clash/wiki/Clash-for-Android-下载与使用教程#user-content-clash-for-android-导入订阅教程:~:text=Clash%20for%20Android%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B) | 配置 → ＋ → 从 URL 导入 |

### 提示订阅下载失败

- 重新复制订阅地址，检查是否误填机场登录网址。
- 检查机场套餐有效期和剩余流量。
- 重置过订阅地址的用户，需要重新导入最新地址。
- 切换网络后重试。

### 提示配置格式错误

确认机场提供的订阅格式与当前客户端兼容。

如果使用的是已停更的 Clash for Windows 或 Clash for Android，可以通过新版客户端导入原订阅测试。

- Windows / Mac：[Clash Verge 下载](https://clash.download/clash-verge#download)
- Android：[Clash Meta 安卓版下载](https://clash.download/clash-meta-for-android#download)

## Clash 导入订阅后没有节点怎么办？

**检查刚刚导入的订阅配置是否已选中。**

以 Clash Verge 为例，打开「订阅」，点击刚添加的配置卡片，再进入「代理」查看节点。

[查看 Clash Verge 订阅配置截图](https://image.clash.download/clash-verge-配置教程-导入订阅.webp)

| 其他客户端 | 切换配置 |
|---|---|
| Clash Meta / Clash for Android | 配置 → 点击订阅名称 |
| FlClash | 配置 → 点击配置卡片 |
| Clash for Windows | Profiles → 点击配置卡片 |

如果仍然没有节点，手动更新订阅，检查机场套餐是否有效。

## Clash 所有节点超时 Timeout 怎么办？

### 1. 检查机场套餐

登录机场用户中心，查看套餐有效期、剩余流量及线路维护公告。

如果机场已停止服务，可以[更换机场订阅](#user-content-clash-如何更换机场订阅)。

### 2. 更新订阅

| 客户端 | 更新方法 |
|---|---|
| Clash Verge | 订阅 → 点击卡片右上角刷新按钮 |
| Clash Meta | 配置 → 右侧「⋮」→ 更新 |
| FlClash | 配置 → 右侧菜单 → 更新 |
| Clash for Windows | Profiles → 点击刷新按钮 |

### 3. 切换网络测试

关闭代理，确认本地网络可以正常上网，再分别使用 Wi-Fi 和手机热点测试相同节点。

| 测试结果 | 解决方法 |
|---|---|
| 只有部分节点超时 | 切换其他可用节点 |
| 换网络后恢复正常 | 检查原网络连接 |
| 手机正常、电脑全部超时 | 检查电脑系统时间及客户端配置 |
| 不同设备、不同网络均超时 | 联系机场确认订阅和线路状态 |

## Clash 节点有延迟，但无法打开网页怎么办？

### Clash Verge

1. 打开「首页」，开启<strong>系统代理</strong>。
2. 点击「代理」，选择「规则」模式。
3. 展开代理策略组，选择可用节点。
4. 打开网页，在「连接」中查看实际使用的节点。

[查看 Clash Verge 系统代理设置截图](https://image.clash.download/clash-verge-配置教程-系统代理.webp)

### FlClash 电脑版

打开「仪表盘」，开启<strong>系统代理</strong>，并点击右下角的<strong>启动按钮</strong>。

[查看 FlClash 系统代理及启动按钮截图](https://image.clash.download/flclash-使用教程.webp)

### Clash for Windows

打开「General / 主页」，开启「System Proxy / 系统代理」，再进入「Proxies / 代理」选择节点。

### Android 安卓版

1. 确认客户端首页显示「运行中」。
2. 首次启动时，允许对应客户端发起网络连接请求。
3. 检查是否有其他 VPN 应用正在运行。

[查看 Clash Meta 安卓版连接授权截图](https://image.clash.download/clash-meta-for-android-使用教程.webp)

## Clash 安卓版锁屏后自动断开怎么办？

打开手机「设置」→「应用管理」→ 找到正在使用的 Clash 客户端。

- 允许后台运行。
- 将电池使用设置为「无限制」或「不限制」。
- 关闭针对该应用的锁屏自动清理。
- 支持后台锁定的手机，可在最近任务中锁定应用。

## Clash 关闭后电脑无法上网怎么办？

### Windows

1. 重新打开 Clash，关闭「系统代理」后正常退出。
2. 打开「设置」→「网络和 Internet」→「代理」。
3. 检查「手动设置代理」，关闭由 Clash 遗留的本机代理。

### Mac

打开「系统设置」→「网络」→ 当前网络 →「详细信息」→「代理」。

取消由 Clash 遗留的 HTTP、HTTPS 或 SOCKS 代理设置，点击「好」保存。

⚠️ 公司或学校配置的代理请保留，避免影响原有网络。

## Clash 规则模式、全局模式和直连模式有什么区别？

| 模式 | 使用场景 |
|---|---|
| Rule / 规则 | 根据配置规则自动分流，日常使用推荐 |
| Global / 全局 | 统一使用全局策略组，适合临时测试 |
| Direct / 直连 | 使用本地网络直接连接 |

## Clash 如何选择速度快的节点？

打开「代理」，展开节点分组，点击测速按钮。

优先选择延迟较低且连接稳定的节点，再打开实际需要使用的网站或视频测试。

**延迟低不代表下载速度快。** 视频卡顿或下载缓慢时，可以切换其他线路对比。

## Clash 可以使用 ChatGPT 和 Gemini 吗？

如果其他网站可以正常访问，只有 ChatGPT 或 Gemini 无法使用，可以检查以下三项。

1. 机场是否提供支持对应服务的节点。
2. 「代理」中是否有独立的 AI、OpenAI 或 Gemini 策略组，是否选中了可用节点。
3. 对应服务是否存在地区、账号或服务状态限制。

## Clash 如何更换机场订阅？

- **五年老机场** ✅80+高速节点 ✅ChatGPT/Gemini ✅不限时流量包 [免费试用👆](https://qiaomimi.de/#/register?code=Github)

更换机场无需重新安装 Clash。

1. 登录新机场，复制 Clash 订阅地址。
2. 在客户端中添加新的订阅配置。
3. 点击新添加的配置卡片，使订阅生效。
4. 重新选择节点，打开网页测试。

确认新订阅正常使用后，再删除旧配置。

### 各客户端导入订阅图文教程

- [Clash Verge 导入订阅](https://www.github.com/clash-download/Clash/wiki/Clash-Verge-下载与使用教程#user-content-clash-verge-导入订阅教程:~:text=Clash%20Verge%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B)
- [Clash Meta 安卓版导入订阅](https://www.github.com/clash-download/Clash/wiki/Clash-Meta-for-Android-下载与使用教程#user-content-clash-meta-导入订阅教程:~:text=Clash%20Meta%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B)
- [FlClash 导入订阅](https://www.github.com/clash-download/Clash/wiki/FlClash-下载与使用教程#user-content-flclash-导入订阅教程:~:text=FlClash%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B)
- [Clash for Windows 导入订阅](https://www.github.com/clash-download/Clash/wiki/Clash-for-Windows-中文版下载与使用教程#user-content-clash-for-windows-导入订阅教程:~:text=Clash%20for%20Windows%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B)
- [Clash for Android 导入订阅](https://www.github.com/clash-download/Clash/wiki/Clash-for-Android-下载与使用教程#user-content-clash-for-android-导入订阅教程:~:text=Clash%20for%20Android%20%E5%AF%BC%E5%85%A5%E8%AE%A2%E9%98%85%E6%95%99%E7%A8%8B)

---

📥 [Clash 全平台客户端最新版下载与对比](https://github.com/clash-download/Clash/wiki)
