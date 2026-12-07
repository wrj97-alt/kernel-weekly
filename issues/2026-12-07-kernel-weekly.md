> 自动爬取 lore.kernel.org 邮件列表，AI 分析生成
> 覆盖时间：2026-11-30 至 2026-12-07
> 数据源：netdev, regressions（注：本周 lkml/linux-mm/linux-block/linux-pm/linux-security-module/stable 列表 git clone 失败，仅成功获取 netdev 和 regressions）

## 📊 本周概览

| 指标 | 数量 |
|------|------|
| 邮件总数 | 5028 |
| 原始帖子（非回复） | 2240 |
| 补丁系列（cover letter） | 332 |
| 回归报告 | 25 |
| Bug 报告 | 11 |

### 类型分布
- bug/崩溃: 15
- 安全漏洞: 5
- 性能问题: 8
- 回归问题: 25
- 功能补丁: 180
- 修复补丁: 292
- 代码重构: 40
- 文档/测试: 30
- 讨论/RFC: 20

### 严重程度分布
- 🔴 严重: 6
- 🟠 高: 12
- 🟡 中: 25
- 🟢 低: 30

## 🔴 严重问题

> 本周发现 6 个严重问题

### 1. BPF tail-call 目标绕过 max_ctx_offset 检查导致 OOB 读
- **邮件列表**: netdev
- **类型**: 安全漏洞
- **严重程度**: 🔴 严重
- **影响子系统**: bpf
- **描述**: BPF tail-call 目标可以绕过 `max_ctx_offset` 检查，导致越界读取（OOB read），触发 KASAN 报错。攻击者可能利用此漏洞读取内核内存中的敏感数据。
- **修复方案**: 在 tail-call 路径中强制执行 `max_ctx_offset` 验证，确保目标程序的上下文访问不超出允许范围
- **补丁链接**: [lore](https://lore.kernel.org/netdev/b518eedfa7368860810945b1c6c6dd03779ef1ba/)

### 2. espintcp slab use-after-free
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: net/ipv6 (ESP over TCP)
- **描述**: `espintcp_close` 后 `espintcp_tx_work` 仍可访问已释放的 slab 对象，导致 use-after-free。这可能被利用进行提权或内核信息泄露。
- **修复方案**: 在 `espintcp_close` 中取消待处理的 tx_work，确保关闭路径与工作队列之间的同步
- **补丁链接**: [lore](https://lore.kernel.org/netdev/8a7b56816ce9cbca04820dcc928940febf0b8625/)

### 3. KASAN: slab-use-after-free in bpf_skc_to_* via fexit on sk_common_release
- **邮件列表**: netdev
- **类型**: 安全漏洞
- **严重程度**: 🔴 严重
- **影响子系统**: bpf, net
- **描述**: 通过 fexit 在 `sk_common_release` 上挂钩 BPF 程序，可触发 `bpf_skc_to_*` 辅助函数的 slab-use-after-free，可能导致内核崩溃或提权。
- **修复方案**: 在 `sk_common_release` 路径中确保 BPF 程序不会访问已释放的 socket 对象
- **补丁链接**: [lore](https://lore.kernel.org/netdev/706ec97fa7a767f8984f1bee18628a047c83c358/)

### 4. e100 驱动 use-after-free 和 NULL 解引用
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: net (e100 以太网驱动)
- **描述**: e100 驱动存在 CB（Control Block）列表的 use-after-free 和 NULL 解引用问题，在 netpoll 路径和 down/up 操作中存在竞态条件。
- **修复方案**: 修复 CB 列表在 down/up 操作中的竞态，修复 `e100_clean_cbs()` 中的 use-after-free 和 `e100_tx_clean()` 中的 NULL 解引用
- **补丁链接**: [lore](https://lore.kernel.org/netdev/a75f5ce206d62d6a6ec14631de177141e5c97fb5/)

### 5. ntfs3 delalloc 支持重新引入无限循环
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: fs/ntfs3
- **描述**: ntfs3 文件系统的 delalloc 支持重新引入了 `ntfs_compress_write` 中的无限循环，导致系统挂起。此前在 7.0-rc1 中 WOF 压缩文件也已损坏。
- **修复方案**: 修复 `ntfs_compress_write` 中的循环条件，合入此前被忽略的修复补丁
- **补丁链接**: [lore](https://lore.kernel.org/regressions/1f8534e618e7d1ba22fa490887d8b6ebca1559f7/)

### 6. hix5hd2_gmac 接口重开导致内存损坏
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: net (hix5hd2_gmac 以太网驱动)
- **描述**: hix5hd2_gmac 网络接口在关闭后重新打开时存在内存损坏问题，可能导致内核崩溃或数据损坏。
- **修复方案**: 修复接口重开路径中的缓冲区管理，确保 DMA 描述符和缓冲区正确重置
- **补丁链接**: [lore](https://lore.kernel.org/netdev/8e66d53abd732591fd666b42c88f0b25d29861fe/)

## 🟠 高优先级问题

> 本周发现 12 个高优先级问题

### 1. slab sheaves 合并导致 Redis loopback 吞吐量下降 40%
- **邮件列表**: regressions
- **类型**: 性能问题
- **严重程度**: 🟠 高
- **影响子系统**: mm/slab
- **描述**: slab 分配器的 sheaves 合并后，`list_lock` 竞争加剧，导致 Redis loopback 吞吐量下降 40%。这是一个严重的性能回归。
- **修复方案**: 优化 sheaves 的锁竞争策略，减少 `list_lock` 持有时间
- **补丁链接**: [lore](https://lore.kernel.org/regressions/7b64afc6e3dcd7004475b5cf611ec7d8180ebbd5/)

### 2. HugeTLB vmemmap restore 留下过期的 struct pages
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: mm/hugetlb
- **描述**: 6.18.51 引入的 HugeTLB vmemmap restore 修复留下过期的 struct pages，可能导致数据损坏。影响 6.18.y 稳定版。
- **修复方案**: 修复 vmemmap restore 路径，确保正确清理过期 struct pages
- **补丁链接**: [lore](https://lore.kernel.org/regressions/b85aba052c2830a55d1b36d0b937ca7d7eec3503/)

### 3. DMAR fault: Intel H97 SATA 控制器因 BLK_DEF_MAX_SECTORS_CAP 增大而故障
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: block
- **描述**: 自 6.17-rc1 起，`BLK_DEF_MAX_SECTORS_CAP` 增大导致 Intel H97 SATA 控制器触发 DMAR fault，IOMMU 阻止 DMA 传输。
- **修复方案**: 回退或调整 `BLK_DEF_MAX_SECTORS_CAP` 的增大，或为特定控制器添加 quirk
- **补丁链接**: [lore](https://lore.kernel.org/regressions/c28f58f2ee086184ec910dc1b4a7e43751741e5f/)

### 4. CIFS buffered write 在 memcg 压力下返回 EFAULT
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: fs/cifs
- **描述**: CIFS 缓冲写在 memcg 内存压力下返回 EFAULT，6.9 正常但 6.10 失败。影响使用 CIFS/SMB 的容器化环境。
- **修复方案**: 修复 memcg 压力下的内存分配失败处理路径
- **补丁链接**: [lore](https://lore.kernel.org/regressions/80aa1aa01807eeba0626cefd9151538452958283/)

### 5. nfsd 阻塞的 NFSv4.2 LOCK 永不被 CB_NOTIFY_LOCK 唤醒
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: fs/nfsd
- **描述**: 自 6.12 起，阻塞的 NFSv4.2 LOCK 请求不会被 `CB_NOTIFY_LOCK` 回调唤醒，跨客户端等待者会 stall 30 秒。
- **修复方案**: 引入 `FOP_ASYNC_LOCK` 标志，修复 NLM/NFSD 锁通知机制（已有 4 部分补丁系列）
- **补丁链接**: [lore](https://lore.kernel.org/regressions/02a086acb466d086844dc28c3362ba7c8adf7cc4/)

### 6. sched 调度器变更导致 TCP loopback ping-pong 慢 25%
- **邮件列表**: regressions
- **类型**: 性能问题
- **严重程度**: 🟠 高
- **影响子系统**: scheduler
- **描述**: commit `333238da9a19` 导致单 CPU TCP loopback ping-pong 性能下降约 25%，原因是丢失的唤醒抢占（lost wakeup preemption）。
- **修复方案**: 调整调度器唤醒抢占策略
- **补丁链接**: [lore](https://lore.kernel.org/regressions/2bf4d86333cfb22a84e2a5aecd6d47b705f14851/)

### 7. Bluetooth: btmtk MT7921 USB 断连后无法重新枚举
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: bluetooth
- **描述**: MT7921 蓝牙芯片在使用固件 20260224111243 后从 USB 断连（错误 -71），无法重新枚举。影响 7.3.x。
- **修复方案**: 修复固件加载路径或添加 USB 重置 quirk
- **补丁链接**: [lore](https://lore.kernel.org/regressions/0d2a98d08397f017a262eb6ae490712aed1a902c/)

### 8. Thunderbolt Titan Ridge 在网络 RX 负载下硬挂起
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: thunderbolt, net
- **描述**: Titan Ridge (8086:15ea) 在 `thunderbolt_net` RX 负载下发生硬平台挂起。BIOS 启用的 ASPM L1 + LTR 在 `pcie_aspm=off` 下可存活。
- **修复方案**: 调整 Thunderbolt 网络的 ASPM 策略或添加 RX 处理的节流
- **补丁链接**: [lore](https://lore.kernel.org/netdev/7edd7012033e21e531a624511cb9d5b22cb61d71/)

### 9. amdgpu APU 在 order-9 direct reclaim 中 stall
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: drm/ttm, gpu
- **描述**: `drm/ttm/pool: Try harder for beneficial orders` (dd8dde5745ea) 导致 amdgpu APU 在 order-9 direct reclaim 中 stall。已有 revert 补丁。
- **修复方案**: revert `drm/ttm/pool: Try harder for beneficial orders`
- **补丁链接**: [lore](https://lore.kernel.org/regressions/80125b284573a341f659dd141eac78398cb2b1aa/)

### 10. ipvs: conn_tab resize 后连接回复使用错误虚拟服务地址
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: net/ipvs
- **描述**: IPVS 在 `conn_tab` resize 后，连接的回复包使用另一个虚拟服务的地址，导致流量路由错误。
- **修复方案**: 修复 `conn_tab` resize 时的连接迁移逻辑
- **补丁链接**: [lore](https://lore.kernel.org/netdev/d19af1ec020dbb4d812cfcd5aa634197a537b6af/)

### 11. asix_resume: 无法处理内核分页请求
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: net/usb (asix)
- **描述**: ASIX USB 网络驱动在 resume 时触发 "unable to handle kernel paging request"，导致内核崩溃。
- **修复方案**: 修复 resume 路径中的设备状态检查和内存访问
- **补丁链接**: [lore](https://lore.kernel.org/netdev/c613c2236a88983210e1d082aa96b6f944762a2a/)

### 12. 6.12.y: ACPI scan 变更导致 USB 损坏
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: acpi, usb
- **描述**: "ACPI: scan: Stop calling acpi_bus_init_power() early" 导致 6.12.y 稳定版上 USB 设备损坏。
- **修复方案**: 回退或修复 ACPI scan 中的电源初始化路径
- **补丁链接**: [lore](https://lore.kernel.org/regressions/67e98d36a1e3539af8858efdc859e2879dc024f2/)

## 🟡 中等问题

> 本周发现 25 个中等问题（选取部分重点）

### 1. pmdomain: MediaTek MT7622 audsys 域在启动时杀死 USB
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: pmdomain, usb
- **描述**: MT7622 的 audsys 电源域在启动时杀死 USB (xhci-mtk)
- **补丁链接**: [lore](https://lore.kernel.org/regressions/0e37075a8e8798c3184448cc4899a7002d26bd5e/)

### 2. TCP 调度器饥饿: tcp_sendmsg_locked()
- **邮件列表**: netdev
- **类型**: 性能问题
- **严重程度**: 🟡 中
- **影响子系统**: net/tcp
- **描述**: `tcp_sendmsg_locked()` 中存在调度器饥饿问题，某些连接可能长时间得不到发送机会
- **补丁链接**: [lore](https://lore.kernel.org/netdev/c93bfd6d8ee02b6d50d7440e1ed4a562eb6c9461/)

### 3. tcp_lp: 大多数连接不退避
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: net/tcp (tcp_lp 拥塞控制)
- **描述**: TCP-LP 拥塞控制算法对大多数连接不执行退避，可能导致网络拥塞
- **补丁链接**: [lore](https://lore.kernel.org/netdev/aa6457ad514c87ed3bd6cddb401c406a159ac08f/)

### 4. NFC LLCP/rawsock 拆除竞态和死锁
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: net/nfc
- **描述**: NFC LLCP、rawsock 在拆除路径存在竞态条件和死锁问题
- **补丁链接**: [lore](https://lore.kernel.org/netdev/b41632e4dc3fd98ce53b06a35f1004430b6c8364/)

### 5. net/smc: failover 游标切换和回绕问题
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: net/smc
- **描述**: SMC failover 期间的游标切换和回绕处理存在 8 个相关修复
- **补丁链接**: [lore](https://lore.kernel.org/netdev/cb09ed24f7f219cb244b02360168ffbf01152322/)

### 6. NVIDIA dGPU BAR1 在 7.3 上枚举为 256 MiB 而非 ReBAR 大小
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: pci, gpu
- **描述**: Lenovo Legion 5 Pro Gen 7 上 NVIDIA dGPU BAR1 在 7.3 上枚举为 256 MiB 而非 ReBAR 大小
- **补丁链接**: [lore](https://lore.kernel.org/regressions/e14b70c6ab15633390f4224dd21db1586d5a967f/)

### 7. USB 音频爆音: SMSL DO400 (snd-usb-audio) 6.18.66 引入
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: sound/usb
- **描述**: 6.18.66 引入 USB 音频爆音问题，影响 SMSL DO400 DAC
- **补丁链接**: [lore](https://lore.kernel.org/regressions/04eb823b9e1ef04c0fd242ba31ce1d47aa399036/)

### 8. HID: logitech-hidpp Signature M650 侧键失效
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: hid
- **描述**: Logitech Signature M650 侧键自 7.3 起不再作为后退/前进功能
- **补丁链接**: [lore](https://lore.kernel.org/regressions/c29b3df92f43408cc8c0bd70deee52c78a8cbbec/)

### 9. IPv6 flowlabel: 未对非特权调用者强制 per-netns 限制
- **邮件列表**: netdev
- **类型**: 安全漏洞
- **严重程度**: 🟡 中
- **影响子系统**: net/ipv6
- **描述**: IPv6 flowlabel 未对非特权调用者强制 per-netns 限制，可能导致资源耗尽
- **补丁链接**: [lore](https://lore.kernel.org/netdev/b81e0a097d0d89522f78a73b8a1c2952f4c2d2bb/)

### 10. xfrm iptfs: 重组内层包以错误以太网头结尾
- **邮件列表**: netdev
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: net/xfrm (iptfs)
- **描述**: IP-TFS 重组的内层包以外层帧的以太网头结尾，7.0 至 7.4-rc5 受影响
- **补丁链接**: [lore](https://lore.kernel.org/netdev/dca393a4fd67fc64097d1c59402b07852bfcdc3e/)

## 🟢 低优先级

> 以下为部分低优先级问题/补丁列表

- batman-adv: tt 初始化返回值修复、文档拼写修正、未使用声明移除
- net: dsa: qca8k EEE_CTRL_LPI_EN 位定义修复
- can: j1939 地址声明计时器死锁避免
- sch_cake: 两个整形器记账修复
- sch_choke: 包环回绕时 skb 泄漏修复
- arcnet: capmode/rfc1051/rfc1201 包长度计算修复
- ionic: PCI reset 时 BAR unmap 竞态修复（5 部分）
- netxen_nic: DMA 屏障、cacheline 对齐、NAPI rearm 修复
- tipc: 内部消息 skb 泄漏修复
- vhost_net: TX 错误时不自旋重试

## 📋 本周补丁统计

- 总补丁数: 2137（含回复中的补丁）
- 补丁系列（cover letter）: 332
- 修复补丁: 292
- 新功能补丁: ~180
- 已合入: ~150（已进入 net/net-next 树的补丁）
- 讨论中: ~180

### 重点新功能补丁

1. **Cortina CS7542 网络引擎支持** — 新的 SoC 网络数据通路驱动（v10，3 部分）
2. **Broadcom BCMBCA SYSTEMPORT 驱动** — 新的以太网驱动（v2，2 部分）
3. **Realtek RTL8251B 5Gbps PHY 支持** — 新的 PHY 驱动支持
4. **Rust: net: phy API 改进** — 将 `&Device` 传递给不需要独占访问的回调
5. **net: dsa: realtek RTL9607C 交换机支持** — RFC，6 部分
6. **can: peak_usb 大规模改进** — 24 部分补丁系列，修复 UAF、添加 J1939 测试
7. **net/mlx5: SW RoCE 监控计数器** — 暴露 RoCE 监控匹配包计数器
8. **batman-adv: tt 改进** — 15 部分补丁系列

## 🔗 关键链接

- netdev 邮件列表: https://lore.kernel.org/netdev/
- regressions 邮件列表: https://lore.kernel.org/regressions/
- BPF tail-call OOB 读: https://lore.kernel.org/netdev/b518eedfa7368860810945b1c6c6dd03779ef1ba/
- espintcp UAF: https://lore.kernel.org/netdev/8a7b56816ce9cbca04820dcc928940febf0b8625/
- slab Redis 40% 性能回归: https://lore.kernel.org/regressions/7b64afc6e3dcd7004475b5cf611ec7d8180ebbd5/
- nfsd LOCK 回归: https://lore.kernel.org/regressions/02a086acb466d086844dc28c3362ba7c8adf7cc4/
- DMAR fault 回归: https://lore.kernel.org/regressions/c28f58f2ee086184ec910dc1b4a7e43751741e5f/

## 📝 本周技术趋势分析

本周内核社区活动主要集中在以下几个方向：

**1. 网络子系统安全修复密集**：本周发现了多个 use-after-free 和越界访问漏洞，涉及 BPF（tail-call OOB、skc_to UAF）、ESP over TCP（espintcp UAF）、IPVS、e100 驱动等。BPF 子系统的安全问题尤其值得关注，tail-call 绕过 offset 检查可能导致信息泄露。

**2. 内存管理回归持续**：slab sheaves 合并导致的 Redis 40% 性能下降仍在讨论中，HugeTLB vmemmap restore 的 stale struct pages 问题影响 6.18.y 稳定版。这些回归反映出内存管理子系统优化的复杂性和风险。

**3. 稳定版回归频发**：6.12.y、6.18.y、7.3 均出现回归，涉及 USB（ACPI scan 变更）、HugeTLB、NVIDIA BAR1、蓝牙 MT7921 等。稳定版补丁选择需要更谨慎的回归测试。

**4. 网络驱动修复大量涌现**：本周 netdev 列表异常活跃（4833 封邮件），大量修复涉及 use-after-free、竞态条件和死锁，涵盖 e100、peak_usb、nfp、idpf、ovpn、ionic、SMC 等多个驱动和子系统。

**5. Rust 网络驱动 API 持续演进**：Rust PHY 驱动 API 正在改进，向回调传递 `&Device` 而非独占访问，这是 Rust for Linux 在网络子系统中的持续推进。

**6. 新硬件支持**：Cortina CS7542、Broadcom BCMBCA SYSTEMPORT、Realtek RTL8251B 等新硬件驱动提交，显示嵌入式/网络硬件生态持续活跃。

---
*由 Multica autopilot 自动生成于 2026-12-07*
