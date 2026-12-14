- **五年老机场** ✅80+高速节点✅ChatGPT/Gemini✅不限时流量包：[点此免费试用👆](https://qiaomimi.de/#/register?code=Github)

## Clash 无法连接？按症状查看解决方法

| 遇到的问题 | 优先检查 |
|---|---|
| [订阅导入失败](#user-content-clash-导入订阅失败怎么办) | 订阅地址、有效期、配置格式 |
| [导入后没有节点](#user-content-clash-导入订阅后没有节点怎么办) | 是否选中订阅配置 |
| [所有节点 Timeout](#user-content-clash-所有节点超时-timeout-怎么办) | 套餐状态、本地网络、系统时间 |
| [节点正常但打不开网页](#user-content-clash-节点有延迟但无法打开网页怎么办) | 系统代理、代理规则 |
| [安卓手机连接后自动断开](#user-content-clash-安卓版锁屏后自动断开怎么办) | 后台运行权限 |
| [电脑退出 Clash 后无法上网](#user-content-clash-关闭后电脑无法上网怎么办) | 系统代理残留 |
| [ChatGPT / Gemini 无法使用](#user-content-clash-可以使用-chatgpt-和-gemini-吗) | 节点支持情况、服务地区及账号限制 |
| 旧版无法更新配置 | [Windows 迁移](https://github.com/clash-download/Clash/wiki/Clash-for-Windows-中文版下载与使用教程) · [安卓迁移](https://github.com/clash-download/Clash/wiki/Clash-for-Android-下载与使用教程) |

## Clash 导入订阅失败怎么办？

### 1. 检查订阅地址是否正确

登录机场用户中心，重新复制订阅地址。

请确认复制的是订阅链接，避免将机场登录地址、用户中心网页地址或其他链接粘贴到客户端。

### 2. 检查机场套餐是否有效

进入机场用户中心，查看以下信息。

- 套餐是否到期。
- 剩余流量是否充足。
- 订阅地址是否已经重置。
- 当前账号是否存在设备数量限制。

### 3. 手动导入订阅配置

如果一键导入功能没有反应，可以通过客户端手动添加订阅。

| 客户端 | 手动导入位置 |
|---|---|
| [Clash Verge](https://github.com/clash-download/Clash/wiki/Clash-Verge-下载与使用教程) | 订阅 → 粘贴地址 → 导入 |
| [Clash Meta for Android](https://github.com/clash-download/Clash/wiki/Clash-Meta-for-Android-下载与使用教程) | 配置 → ＋ → 从 URL 导入 |
| [FlClash](https://github.com/clash-download/Clash/wiki/FlClash-下载与使用教程) | 配置 → 添加配置 → 链接 |
| [Clash for Windows](https://github.com/clash-download/Clash/wiki/Clash-for-Windows-中文版下载与使用教程) | Profiles → Download |
| [Clash for Android](https://github.com/clash-download/Clash/wiki/Clash-for-Android-下载与使用教程) | 配置 → ＋ → 从 URL 导入 |

### 4. 检查客户端兼容性

如果旧版 Clash for Windows 或 Clash for Android 提示配置格式错误，可以尝试使用以下客户端导入同一份订阅。

- Windows / Mac 用户使用 [Clash Verge](https://github.com/clash-download/Clash/wiki/Clash-Verge-下载与使用教程)。
- 安卓用户使用 [Clash Meta for Android](https://github.com/clash-download/Clash/wiki/Clash-Meta-for-Android-下载与使用教程)。
- 多平台用户使用 [FlClash](https://github.com/clash-download/Clash/wiki/FlClash-下载与使用教程)。

## Clash 导入订阅后没有节点怎么办？

成功下载订阅配置后，还需要选中对应配置。

以 Clash Verge 为例：

1. 打开「订阅」页面。
2. 找到刚刚导入的配置卡片。
3. 点击配置卡片，使其处于选中状态。
4. 返回「代理」页面查看节点列表。

![Clash Verge 导入成功后选择订阅配置](https://image.clash.download/clash-verge-配置教程-导入订阅.webp)

如果同时添加了多个机场订阅，确认当前选中的是准备使用的配置。

## Clash 所有节点超时 Timeout 怎么办？

### 第一步：检查本地网络

暂时关闭代理服务，确认本地网络可以正常访问常用网站。

### 第二步：检查订阅状态

登录机场用户中心，检查套餐剩余流量、有效期及线路维护通知。

### 第三步：更新订阅

进入订阅配置页面，手动更新当前配置，重新测试节点。

### 第四步：同步系统时间

检查电脑或手机的系统时间是否正确，可以开启系统自动时间同步功能。

### 第五步：切换网络测试

分别使用 Wi-Fi、手机热点或移动网络测试相同节点。

| 测试结果 | 可能原因 |
|---|---|
| 只有部分节点超时 | 个别线路异常 |
| 更换网络后恢复正常 | 原网络连接异常 |
| 手机正常、电脑异常 | 电脑客户端或系统代理设置 |
| 所有设备和不同网络均异常 | 订阅状态或服务商线路问题 |

## Clash 节点有延迟，但无法打开网页怎么办？

### Windows / Mac 电脑

首先检查系统代理是否开启。

以 Clash Verge 为例，打开首页或设置页面，找到「系统代理」并开启。

![Clash Verge 系统代理开关设置](https://image.clash.download/clash-verge-配置教程-系统代理.webp)

使用 FlClash 时，需要同时确认客户端运行状态和系统代理开关。

![FlClash 系统代理开关及启动状态](https://image.clash.download/flclash-使用教程.webp)

### Android 安卓手机

确认客户端首页显示「运行中」，并已完成安卓系统网络连接授权。

![Clash Meta 安卓版连接授权及运行状态](https://image.clash.download/clash-meta-for-android-使用教程.webp)

如果手机同时安装了多个代理或 VPN 客户端，请确认当前运行的是准备使用的应用。

## Clash 规则模式、全局模式和直连模式有什么区别？

| 模式 | 功能 | 使用场景 |
|---|---|---|
| Rule / 规则模式 | 根据配置规则选择连接方式 | 日常使用 |
| Global / 全局模式 | 由全局策略组处理匹配流量 | 临时测试及特定场景 |
| Direct / 直连模式 | 使用本地网络直接连接 | 暂时停用代理线路 |

日常使用可以优先选择规则模式，并根据实际需要调整对应的代理策略组。

## Clash 如何选择速度快的节点？

1. 打开客户端的代理页面。
2. 点击节点测速按钮。
3. 查看各个节点的延迟数据。
4. 选择延迟和稳定性表现较好的节点。
5. 使用实际需要访问的网站进行测试。

延迟数值主要反映响应时间。实际下载速度和视频播放体验还会受到线路带宽、负载和本地网络影响。

## Clash 可以使用 ChatGPT 和 Gemini 吗？

能否正常使用取决于机场线路、实际出口地区、服务支持范围和账号状态。

如果普通网站可以正常访问，但 ChatGPT 或 Gemini 无法使用，可以检查以下项目。

- 当前节点是否支持对应服务。
- 订阅是否提供独立的 AI 策略组。
- 对应策略组是否选中了合适的节点。
- 服务自身是否存在地区或账号限制。

节点测速成功后，仍需实际打开对应服务进行验证。

## Clash 如何更换机场订阅？

1. 登录新机场的用户中心。
2. 复制新的订阅地址。
3. 打开客户端的订阅或配置页面。
4. 添加新的订阅配置。
5. 点击新配置卡片使其生效。
6. 重新选择节点并测试连接。

建议先保留原订阅配置，待新配置正常使用后再进行整理。

## Clash 安卓版锁屏后自动断开怎么办？

打开手机系统设置，找到对应的 Clash 客户端。

检查以下设置。

- 是否允许后台运行。
- 是否启用了严格的电池使用限制。
- 是否在锁屏后自动清理后台应用。
- 是否有其他 VPN 应用同时运行。

不同品牌手机的菜单名称可能存在差异。

## Clash 关闭后电脑无法上网怎么办？

### Windows 电脑

1. 重新打开 Clash 客户端。
2. 手动关闭系统代理。
3. 正常退出客户端。
4. 打开 Windows「设置」→「网络和 Internet」→「代理」。
5. 检查是否仍有指向本机的手动代理设置。

### Mac 电脑

打开「系统设置」→「网络」→ 当前网络连接 →「详细信息」→「代理」。

检查是否存在客户端退出后遗留的代理配置。修改前请保留原有设置，尤其是公司或学校管理的设备。

## Clash 最新版在哪里下载？

| 设备 | 推荐客户端 | 下载与教程 |
|---|---|---|
| Windows | Clash Verge | [查看教程](https://github.com/clash-download/Clash/wiki/Clash-Verge-下载与使用教程) |
| macOS | Clash Verge | [查看教程](https://github.com/clash-download/Clash/wiki/Clash-Verge-下载与使用教程) |
| Android | Clash Meta for Android | [查看教程](https://github.com/clash-download/Clash/wiki/Clash-Meta-for-Android-下载与使用教程) |
| 电脑与安卓 | FlClash | [查看教程](https://github.com/clash-download/Clash/wiki/FlClash-下载与使用教程) |

📖 [返回 Clash 全平台客户端下载与对比](https://github.com/clash-download/Clash/wiki)

📖 [更多 Clash 常见问题解答](https://clash.download/#clash-faq)

---

⭐ 欢迎 [Star 收藏本项目](https://github.com/clash-download/Clash)，方便随时查看客户端更新和使用教程。
