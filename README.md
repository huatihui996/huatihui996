# 将军苹果签名（Signikun）· iOS 签名与内测分发工具集

专注面向开发者、企业及港澳台/海外华人团队的 **iOS 免上架分发技术文档、免费本地解析工具与稳定性选型指南**。

- 🌐 **官网**：[https://signikun.com/](https://signikun.com/)（[繁體中文專區 / 台灣香港](https://signikun.com/zh-hant/)）
- 📦 **免费在线工具（纯前端零上传）**：[IPA 在线解析工具（查 Bundle ID / 证书到期日 / UDID 数量）](https://signikun.com/tools/ipa-parser/) · [苹果证书掉签排查诊断器](https://signikun.com/tools/cert-check/)
- 📘 **开源仓库**：[huatihui996/ios-signing-guide](https://github.com/huatihui996/ios-signing-guide)（Python 标准库离线 IPA 对比工具 + 中文指南）
- 📝 **繁體選型筆記**：[https://huatihui996.github.io/](https://huatihui996.github.io/)

## 核心技术专题

| 方向 | 适用场景 | 详细文档 |
| --- | --- | --- |
| **苹果企业签名（iOS 企业签）** | 免收集 UDID、不限安装台数、共享/独享与多证书容灾对比 | [苹果企业签名指南](https://signikun.com/enterprise/) · [繁體版](https://signikun.com/zh-hant/enterprise/) |
| **iOS 超级签名（V2 / V3）** | 按设备 UDID 独立隔离账号池、大幅降低群体掉签风险 | [iOS 超级签名指南](https://signikun.com/super-sign/) · [繁體版](https://signikun.com/zh-hant/super-sign/) |
| **TestFlight（TF 签）** | 苹果官方 90 天外测通道，单链最高 10,000 人 | [TestFlight 外测指南](https://signikun.com/tf/) · [繁體版](https://signikun.com/zh-hant/tf/) |
| **2026 价格参考与计费** | 超级签/企业签/MDM/TF 市场参考区间与避坑清单 | [2026 苹果签名价格表](https://signikun.com/pricing/) · [繁體版](https://signikun.com/zh-hant/pricing/) |
| **审核被拒与掉签排查** | App Store 4.3/2.1 过渡分发、iOS 18/26 开发者模式、掉签无损保数据 | [4.3 被拒替代方案](https://signikun.com/app-store-rejected/) · [掉签保数据指南](https://signikun.com/guide/keep-data-after-revoke/) |

> 官方 Telegram 技术对接：`@fkme800` · 官方频道：`@benbenqianming`（所有开源脚本与浏览器工具均纯本地运行，绝不上传您的 IPA 或证书私钥。）
