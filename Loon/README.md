# Loon 配置

`Loon.lcf` 是基于 iKeLee 自动选择版整理的一份完整 Loon 配置，已在 `[Plugin]` 中加入淘宝去广告插件。

## 上游地址

- Loon 配置上游仓库：<https://github.com/luestr/ProxyResource>
- Loon 配置上游文件：`Tool/Loon/Lcf/zh-CN/Loon_Auto_Select_Config_By_iKeLee.lcf`
- 本次整理所依据的上游快照：<https://raw.githubusercontent.com/luestr/ProxyResource/b7f70ce6ed207a2225851f0a2827675a3a538fe3/Tool/Loon/Lcf/zh-CN/Loon_Auto_Select_Config_By_iKeLee.lcf>
- 淘宝去广告上游仓库：<https://github.com/xingjiu29/Taobao>
- 淘宝去广告 Loon 插件：<https://raw.githubusercontent.com/xingjiu29/Taobao/main/Taobao.plugin>

淘宝插件没有在本仓库镜像脚本，而是由 `Loon.lcf` 直接引用上游 `Taobao.plugin`，这样上游更新后 Loon 可以直接获取新版。

## 导入

在 Loon 中从链接导入本仓库的 `Loon/Loon.lcf` 原始文件地址。配置不包含个人节点、订阅链接、MITM 证书或密钥；导入后自行添加订阅，并按 Loon 提示生成、安装和信任 MITM 证书。

淘宝去广告需要 MITM。启用后清理淘宝缓存并重启淘宝。已知完整版可能使商详、购物车、订单等交易页面冷启动变慢；如明显卡顿，可在 Loon 插件列表中单独关闭“淘宝去广告”。

## 许可与署名

Loon 配置基于 iKeLee / luestr ProxyResource 的模板整理，保留原作者署名，并按上游的 CC BY-NC-SA 4.0 许可使用与分享。淘宝去广告插件版权归其上游作者所有，本仓库仅引用其公开插件地址。
