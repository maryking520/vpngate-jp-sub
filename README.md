# vpngate-jp-sub

日本 VPN Gate 志愿者节点 → Mihomo 订阅，GitHub Actions 每 6 小时自动重建。

## 订阅地址

**主用（国内可达）**

```
https://fastly.jsdelivr.net/gh/maryking520/vpngate-jp-sub@main/out/vpngate-jp.yaml
```

**备用**

```
https://gh-proxy.com/https://raw.githubusercontent.com/maryking520/vpngate-jp-sub/main/out/vpngate-jp.yaml
```

```
https://raw.githubusercontent.com/maryking520/vpngate-jp-sub/main/out/vpngate-jp.yaml
```

`cdn.jsdelivr.net` 有的网络解析不到，用上面的 `fastly.jsdelivr.net` 替代。工作流每次提交后会主动 purge jsDelivr 缓存，订阅不会卡在旧版本。

## 这是什么

用 [erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub) 的 `build_clash.py`（MIT）从 VPN Gate 公开清单里筛出日本节点，实测存活后生成一份完整的 Mihomo 配置：

- `proxies`：筛出来的日本节点（默认 12 条，全部 `openvpn` 类型）
- `proxy-groups`：`自动切换`（url-test，180s 测速）+ `节点选择`（手动）
- `rules`：`MATCH,节点选择`

出口是志愿者家里的线路，不是机房 IP；但节点寿命短、速度取决于对方，**不是稳定宽带**。

## 使用

1. 客户端内核需 **Mihomo ≥ 1.19.34**（节点是 `openvpn` 类型，旧内核导入即全红）。
2. 订阅导入后，注册/登录类操作**先在 `节点选择` 里手动钉一个节点**，全程不要换，避免中途换 IP。
3. 重要账号、密码、支付不要走这条线；它只适合侦察、比价、看资料。

## 维护

- 自动：`.github/workflows/build.yml`，每 6 小时一次；也可在 Actions 页手动 Run workflow。
- 手动改国家/数量：编辑 workflow 里的 `--country JP --top-n 12`。
- 上游脚本按 commit SHA 固定（见 workflow 里的 `VPNAGATE_AUTO_SUB_SHA`），要跟进上游就改那个 SHA。
- 某轮全灭时脚本会保留上一份 YAML 不动（fail-closed），订阅不会变空。

## 许可

`build_clash.py` 来自 erick-hj010/vpngate-auto-sub，MIT，见 LICENSE。
本仓库只存放脚本调用与生成结果。
