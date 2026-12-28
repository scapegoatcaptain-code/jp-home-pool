# JP Home Pool — 日本家宽池（机场前置）

把 [VPN Gate](https://www.vpngate.net/) 公开志愿者节点中的日本家庭宽带出口，
经自己的机场节点前置拨号，变成可长期用的日本家宽出口。

生成器来自 [erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)
（MIT，固定在已审查的 commit 上，不自动跟随上游更新）。

## 结构

- `jp-pool.yaml` — 日本 TCP 家宽池，由 GitHub Actions 每 6 小时自动重生成。
  只含公开志愿者节点，不含任何个人凭据。
- `pool-state.json` — 生成器的 72 小时快照账本，帮助池子越养越厚。
- `config/v2rayn-jp-home.yaml` — v2rayN / Mihomo 主配置模板。
  机场订阅链接由使用者在本地填入，**填好的版本不要提交到本仓库**。

## 使用（v2rayN 电脑端）

1. 更新 v2rayN 到最新版，内置 mihomo 内核须 ≥ 1.19.34（低了不认 OpenVPN 节点）。
2. 打开 `config/v2rayn-jp-home.yaml`，把 `__AIRPORT_CLASH_SUB_URL__`
   换成机场的 Clash/Mihomo 订阅链接。日本池链接已填好：
   `https://cdn.jsdelivr.net/gh/scapegoatcaptain-code/jp-home-pool@main/jp-pool.yaml`
3. 整份配置复制后在 v2rayN 里 Ctrl+V 导入为自定义配置，核心选 mihomo，
   Socks 端口留空，先用系统代理模式。
4. 「节点选择」默认走「日本家宽-自动」；注册登录前切到
   「日本家宽-手动」钉死一个节点，全程不换。

## 纪律

- 节点是陌生志愿者家的电脑，运营者能看到目标 IP。
  **重要账号、密码、支付永远不要走这条线**，只配侦察、比价、地区内容等短活。
- 家宽全灭时断网不漏直连，这是设计如此。
- 出口 IP 在公开清单上，可能被部分站点风控标记，不承诺解锁任何服务。
