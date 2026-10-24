---
title: Clash Verge Rev：Proton OpenVPN 配置与规则分流手册
date: 2026-10-15
tags: [Clash, OpenVPN, Proton, 网络代理, 配置手册]
---

# Clash Verge Rev：Proton OpenVPN 配置与规则分流手册

整理日期：2026-10-15

## 今日完成情况

- 根据 Proton `.ovpn` 中的服务器、协议、加密方式、CA 证书和 `tls-crypt` 内容，建立了 Mihomo OpenVPN 节点。
- YAML 校验通过；节点显示约 306 ms 延迟。
- 添加 OpenVPN 节点的远程 DNS 解析设置后，用户确认 GPT 可以正常打开。
- 当前可用方式：选择 `Proton VPN`，切换到“全局”模式，开启 Clash Verge“系统代理”。“虚拟网卡模式”保持关闭，避免由 Clash 接管系统路由。
- 规则分流尚未配置。当前 `rules: []` 是空规则，需按本手册模板另行设置并切换到“规则”模式。

## 安全事项

- 保留原始 `.ovpn` 文件，不要覆盖。
- Proton 的 OpenVPN 用户名和密码应在本机填写；不要把它们发到聊天或截图中。
- `<tls-crypt>` 内容是密钥，只在本机复制到 YAML；不要分享。
- `<ca>` 与 `</ca>`、`<tls-crypt>` 与 `</tls-crypt>` 标签本身不放入 YAML，只复制标签之间的内容。
- 下方的 `在本机替换`、`替换为完整证书/密钥` 都是占位提示，必须用原文件的实际内容替换，不能原样保留。
- 只转换原 `.ovpn` 中实际存在的参数；不要凭空补 `tls-auth`、`data-ciphers`、证书或密钥。

## YAML 模板

此模板使用今日确认的连接参数。账号、密码、证书和密钥必须在本机补入。示例规则表示“ChatGPT/OpenAI 域名走 Proton，其余流量直连”。

```yaml
proxies:
  - name: Proton VPN
    type: openvpn
    server: 212.102.51.82
    port: 80
    proto: udp
    username: "在本机替换为 Proton OpenVPN 用户名"
    password: "在本机替换为 Proton OpenVPN 密码"
    cipher: AES-256-GCM
    ca: |
      替换为 <ca> 与 </ca> 之间的完整内容
    tls-crypt: |
      替换为 <tls-crypt> 与 </tls-crypt> 之间的完整内容
    udp: true
    remote-dns-resolve: true
    dns: [1.1.1.1, 8.8.8.8]

proxy-groups:
  - name: VPN
    type: select
    proxies:
      - Proton VPN
      - DIRECT

rules:
  - DOMAIN-SUFFIX,chatgpt.com,VPN
  - DOMAIN-SUFFIX,openai.com,VPN
  - MATCH,DIRECT
```

模板里的证书、密钥占位文字不是有效配置。务必在本机替换。若 Proton OpenVPN 凭据包含 YAML 特殊字符，请按 YAML 字符串规则正确引用/转义。

规则按从上到下的顺序匹配；`MATCH,DIRECT` 是兜底规则，必须放在最后。需要让更多网站走 Proton 时，在兜底规则之前增加相应域名规则，例如：

```yaml
  - DOMAIN-SUFFIX,example.com,VPN
```

将 `example.com` 换成需要代理的网站域名。若某网站部分页面、登录或静态资源仍无法加载，查看 Clash 日志中的实际目标域名，并在 `MATCH,DIRECT` 前补充对应规则。

## 从 `.ovpn` 转换

1. 在文件管理器中复制原 `.ovpn`，保留原件不动；用文本编辑器打开副本。
2. 将 `remote <地址> <端口>` 转成 YAML 的 `server` 和 `port`。本次文件对应 `212.102.51.82` 和 `80`。
3. 将 `proto udp` 转成 `proto: udp`；本次 `cipher AES-256-GCM` 转成 `cipher: AES-256-GCM`。
4. `.ovpn` 使用 `auth-user-pass` 时，在本机 YAML 中填写 Proton OpenVPN 凭据。使用 Proton 的 OpenVPN 专用凭据，不要把密码发给他人。
5. 复制 `<ca>` 标签内完整证书到 `ca: |` 下；复制 `<tls-crypt>` 标签内完整密钥到 `tls-crypt: |` 下。保留 `BEGIN`/`END` 行，不复制 XML 风格标签。
6. 对 `ca: |` 和 `tls-crypt: |` 下的每一行内容统一缩进：在本模板中至少比字段多两个空格，即内容行前有 6 个空格。`udp`、`remote-dns-resolve`、`dns` 等字段与 `cipher` 同级；顶层 `proxy-groups`、`rules` 顶格。
7. 仅在需要该 DNS 行为时，于 OpenVPN 节点中保留 `remote-dns-resolve: true` 和 `dns: [1.1.1.1, 8.8.8.8]`。它们是节点字段，不是顶层字段。
8. 保存为 `.yaml` 文件，不覆盖 `.ovpn`。在 Clash Verge Rev 中导入/编辑该本地配置，等待配置校验通过。

## Clash Verge 操作

### 全局使用（今日已验证）

1. 在“订阅”页选中本地配置。
2. 在“代理”页的 `GLOBAL` 组中选择 `Proton VPN`。
3. 主页选择“全局”模式并开启“系统代理”。
4. 保持“虚拟网卡模式”关闭。用浏览器验证目标网站。

系统代理只影响遵循 Windows 代理设置的应用；虚拟网卡模式会接管更广泛的流量。本次为了避免 Clash 改动路由，使用系统代理。

### 规则分流

1. 用上面的 `proxy-groups` 和 `rules` 替换配置里的空列表；节点名称必须与 `proxies` 中的 `name` 完全一致。
2. 保存并等待配置校验通过。
3. 在 Clash Verge 主页将模式从“全局”切换为“规则”。
4. 在 `VPN` 代理组中选择 `Proton VPN`。
5. 保持系统代理开启、虚拟网卡关闭。测试目标网站；在日志中确认请求命中了期望的代理组或 `DIRECT`。

如果希望所有未列出的流量也走 Proton，把最后一条改为 `- MATCH,VPN`。这样会让其余流量也走 VPN，不再是“其余直连”。

## 常见问题

- **YAML 提示找不到 `:` 或校验失败：** 检查缩进。OpenVPN 节点字段应在节点项之下；证书/密钥正文每行缩进一致；顶层 `proxy-groups`、`rules` 不缩进。
- **节点有延迟数字但网页打不开：** 延迟测试只说明测试请求有响应，不保证目标网页完整可用。检查日志中实际目标域名、DNS 错误和连接错误。
- **日志出现 `dns resolve failed`：** 确认 `remote-dns-resolve` 与 `dns` 位于 OpenVPN 节点内部，并重新校验配置。
- **关闭系统代理后网站打不开：** 若当前网络本身需要代理，这是预期现象。需要恢复使用时重新开启 Clash 系统代理；不要因此开启虚拟网卡模式。
- **要停止 Clash 代理：** 关闭主页的“系统代理”。

## 参考

- [Mihomo OpenVPN 配置](https://wiki.metacubex.one/en/config/proxies/openvpn/)
- [Mihomo 代理组配置](https://wiki.metacubex.one/en/config/proxy-groups/)
- [Mihomo 路由规则](https://wiki.metacubex.one/en/config/rules/)
