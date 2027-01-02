# PT1570-H10-CT ImmortalWrt SIP 云编译

本仓库使用 GitHub Actions 从 [`crysister/rtl9617c-immortalwrt`](https://github.com/crysister/rtl9617c-immortalwrt) `master` 固定提交 `0f077fdcefbafcc55643fa082b344d0f58f32a64` 编译 Youhua PT1570-H10-CT 固件，并内置：

- `rtl9617c-fxs-sip`：RTL9617C FXS 单线 SIP/UDP 电话守护进程；
- `luci-app-rtl9617c-fxs`：FXS 硬件诊断与 SIP 管理页面；
- PassWall 2（`luci-app-passwall2`，构建时拉取 `openwrt-passwall2` 与依赖源）；
- MaoFan 猫饭主题和仪表盘：`luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun`，固定在 `c9e3261bfbc8ed05192b81d4aec982d86a3dfea9`，首次启动自动切换到 MaoFan。

不会同时编译 `rtl9617c-fxs-h248` 或 56k 拨号组件，因为 SIP、H.248 和 56k 服务共用 `/dev/fxs0`，运行时必须互斥。

软件源固定为与 CT 源码分支同期的 `rtl9617c-packages@cdfdb9f`，并单独将 `rtl9617c-fxs` 更新到包含 SIP 守护进程的 `1f99555`，避免最新 WFO 内核模块与该分支内核 ABI 不匹配。

## 手动触发

1. 打开仓库的 **Actions** 页面；
2. 选择 **build-pt1570-h10-ct-sip**；
3. 点击 **Run workflow**；
4. 默认机型为 `youhua_pt1570_h10_ct_2p5g`，源码提交由 workflow 中的 `ref` 固定；需要验证其他版本时修改该固定提交。

构建成功后，固件会出现在：

- 本次 Actions Run 的 Artifacts 中；
- GitHub Releases 的预发布版本中（默认开启）。

## 刷入后配置

SIP 服务默认关闭。先建立电信语音 WAN/VLAN（参考原 TEWA 配置：Internet 语音 VLAN 45、802.1p 6、DHCP；实际接口名不能照搬 `veip0.2`），再在 LuCI 的 FXS/SIP 页面填写：

- Registrar/Domain；
- SIP 用户名；
- 完整鉴权用户名（如 `+86...@domain`）；
- SIP 密码；
- Outbound Proxy（如运营商要求）。

也可以编辑 `/etc/config/rtl9617c_sip`，然后执行：

```sh
/etc/init.d/rtl9617c-fxs-h248 stop 2>/dev/null || true
/etc/init.d/rtl9617c-fxs-sip restart
logread -e fxs-sipd | tail -n 80
```

该 SIP 组件当前支持 IPv4 UDP、Digest MD5、G.711 PCMA/PCMU 和 RTP；不支持 TLS、SRTP 或 IMS AKA。

---

## Muse 邀请

本仓库由个人 AI 智能体 [Muse](https://muse.ai/join) 协助维护。加入后 48 小时内在「设置」中兑现邀请码 **DH38GD**，双方各得 10 亿 Muse 词元。
