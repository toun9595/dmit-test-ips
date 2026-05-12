# DMIT 测试 IP 完整汇总：各机房怎么 Ping？怎么跑路由？购买前必看的真实延迟数据与套餐对比

买 VPS 这件事，最怕的不是贵，是买回来发现网络烂得像在喝粥。

所以在掏钱之前，先拿测试 IP 自己 ping 一下、traceroute 一下，是每个老手都会做的第一步。DMIT 这家商家口碑不错，CN2 GIA 线路有一定知名度，但产品线比较复杂——洛杉矶、香港、东京、圣何塞，好几个机房，每个机房还分 Pro、Eyeball、Tier 1 几个系列。

这篇文章把 DMIT 测试 IP 全部整理出来，附上 Looking Glass 链接和各机房的线路说明，让你在买之前就能搞清楚网络情况。

---

## DMIT 是什么？一句话定位

**DMIT 的核心竞争力就三点：CN2 GIA / CMIN2 优化线路、AMD EPYC 高性能处理器、不超售。**

2018 年开始运营，美国纽约注册（公司编号 5246271），目前主营美国洛杉矶、中国香港和日本东京三个机房的 KVM VPS，同时还有圣何塞（SJC）节点。全系采用 KVM 虚拟化 + AMD EPYC 处理器 + 企业级 SSD。支付宝、微信、PayPal 都支持，有中文客服。

也是搬瓦工（Bandwagonhost）部分机房的上游供应商，这个背景挺说明问题。

---

## DMIT 各机房测试 IP 汇总表

这是核心内容。DMIT 官方提供了部分测试 IP，社区用户也补充整理了其余线路的数据。

| 机房位置 | 产品系列 | 测试 IPv4 | Looking Glass |
|---|---|---|---|
| 🇺🇸 洛杉矶（LAX） | Premium / Pro（CN2 GIA） | `154.17.30.96` | [lg.dmit.sh/?server=lax-pro](https://lg.dmit.sh/?server=lax-pro) |
| 🇺🇸 洛杉矶（LAX） | Eyeball（CMIN2） | `154.17.226.2` | [lg.dmit.sh/?server=lax-eb](https://lg.dmit.sh/?server=lax-eb) |
| 🇺🇸 洛杉矶（LAX） | Tier 1（国际线路） | `174.136.204.135` | [lg.dmit.sh/?server=3](https://lg.dmit.sh/?server=3) |
| 🇨🇳 香港（HKG） | Premium / Pro（CN2 GIA） | `103.117.100.16` | [lg.dmit.sh/?server=hkg-pro](https://lg.dmit.sh/?server=hkg-pro) |
| 🇨🇳 香港（HKG） | Eyeball（CMI） | `103.135.248.22` | [lg.dmit.sh/?server=hkg-eb](https://lg.dmit.sh/?server=hkg-eb) |
| 🇨🇳 香港（HKG） | Tier 1（国际线路） | `154.12.176.28` | [lg.dmit.sh/?server=7](https://lg.dmit.sh/?server=7) |
| 🇯🇵 东京（TYO） | Premium / Pro（CN2 GIA） | `45.88.193.16` | [lg.dmit.sh/?server=tyo-pro](https://lg.dmit.sh/?server=tyo-pro) |
| 🇯🇵 东京（TYO） | Tier 1（国际线路） | `154.31.112.5` | [lg.dmit.sh/?server=10](https://lg.dmit.sh/?server=10) |

> **怎么用这些测试 IP：** 打开终端，直接 `ping 154.17.30.96`，看平均延迟。想看路由路径，用 `traceroute`（macOS/Linux）或 `tracert`（Windows）。想在线测，直接点击 Looking Glass 链接，填入你的 IP 或目标地址即可。

---

## 各机房线路说明

在测完延迟之后，搞清楚线路走法同样重要。延迟数字一样，但路由质量可以差很多。

### 洛杉矶 Premium（LAX.Pro）—— 三网 CN2 GIA

去程：电信和联通走 CN2 GIA 高速线路，移动走 CMI。三网回程同样走 CN2 GIA。这是 DMIT 洛杉矶的旗舰线路配置，晚高峰延迟基本维持在 135–160ms，丢包率接近 0。适合对中国连通性有强需求的用户。

### 洛杉矶 Eyeball（LAX.EB）—— 三网 CMIN2

去程电信、联通走 CN2，移动走 CMIN2，三网回程统一 CMIN2 优化路径。测试 IPv4：`154.17.226.4`。实测延迟电信 135–144ms，移动 127–143ms，丢包率基本为 0。价格比 Pro 系列低，是性价比方向。

### 香港 Premium（HKG.Pro）—— 三网优质线路

电信走 CN2 GIA，联通走 AS9929 精品线路，移动走 CMI。香港的地理优势让国内延迟明显低于美国机房——实测到国内各大城市的延迟在 50ms 以内，是 DMIT 旗下延迟最低的方向。

价格也最高。

### 圣何塞 Tier 1（SJC.T1）—— 高防国际线路

这是 DMIT 便宜入口，最便宜的 WEE 套餐年付 $36.9。线路是国际 Tier 1，没有中国大陆专项优化，但自带 20Gbps DDoS 防御。适合建站抗攻击、不以中国访问速度为核心诉求的用户。

---

## 如何用 Looking Glass 测路由

Looking Glass 是比 ping 更直观的工具。它能告诉你数据包从 DMIT 机房出发，经过哪些节点、哪些运营商骨干网，最终到达你指定的目标。

**步骤如下：**

1. 点击上表中对应机房的 Looking Glass 链接，打开 DMIT 官方测试工具（`lg.dmit.sh`）
2. 在 "Target" 栏填入你家的 IP 地址（或你想测试的目标 IP）
3. 选择测试类型：Ping（测延迟）、Traceroute（看路由路径）、MTR（综合延迟+丢包）
4. 点击 "Submit"，等待几秒查看结果
5. 重点关注：回程经过哪个 AS 号（AS4809 = 电信 CN2 精品网，AS58807 = CMIN2，AS9929 = 联通精品网）

看到路由里出现 `59.43.xxx.xxx` 这类地址，就是走了电信 CN2。出现 `58807` 就是 CMIN2。这些数字比任何宣传文字都可靠。

---

## DMIT 主要套餐对比表

👉 [查看 DMIT 当前所有套餐与实时价格](https://www.dmit.io/aff.php?aff=18446)

### 洛杉矶 Premium（LAX.Pro）系列 — CN2 GIA 优化

| 套餐 | CPU | 内存 | 硬盘 | 流量/带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|
| WEE | 1核 | 0.75G | 10G | 300G / 1Gbps | $9.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=188) |
| MALIBU | 1核 | 1G | 10G | 500G / 1Gbps | 年付约$49.9 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=189) |
| TINY | 1核 | 1G | 10G | 650G / 1Gbps | $28.8/季 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=100) |
| Pocket | 1核 | 1G | 20G | 1200G / 4Gbps | $14.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=137) |
| STARTER | 2核 | 1G | 30G | 2400G / 4Gbps | $29.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=56) |
| MINI | 2核 | 2G | 60G | 4800G / 4Gbps | $58.8/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=58) |
| MICROv3 | 4核 | 4G | 80G | 6800G / 10Gbps | $74.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=81) |

> 超量后不停机，自动限速（WEE 限速 2Mbps，STARTER 及以上限速 4Mbps），月初流量自动重置。

### 洛杉矶 Eyeball（LAX.EB）系列 — CMIN2 三网优化

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|---|---|---|---|---|---|---|
| WEE | 1核 | 0.75G | 10G | 300G | $9.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446) |
| TINY | 1核 | 1G | 10G | 800G | $9.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 2核 | 2G | 40G | 4500G | $19.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446) |

> 优惠码：`LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF`，季付及以上可享八折循环折扣。

### 圣何塞 Tier 1（SJC.T1）系列 — 高防 + 国际线路

| 套餐 | CPU | 内存 | 硬盘 | 流量/带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|
| WEE | 1核 | 0.5G | 10G | 1T / 1Gbps | $36.9/年 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=152) |
| TINY | 1核 | 0.75G | 10G | 2T / 10Gbps | $6.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=145) |
| STARTER | 1核 | 1.5G | 20G | 4T / 10Gbps | $12.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=146) |
| MINI | 2核 | 2G | 40G | 8T / 10Gbps | $21.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=147) |
| MICRO | 2核 | 4G | 80G | 16T / 10Gbps | $32.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=148) |
| LARGE | 4核 | 8G | 200G | 64T / 10Gbps | $99.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446&pid=150) |

### 香港 Premium（HKG.Pro）系列 — CN2 GIA + AS9929 + CMI

| 套餐 | 价格 | 购买 |
|---|---|---|
| TINY | $14.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | $29.9/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446) |
| MINI | $58.8/月 | [ 选择此方案](https://www.dmit.io/aff.php?aff=18446) |

> 香港 Pro 系列对中国国内延迟最友好，实测 50ms 以内，但价格也是最高的一档。

---

## 测试之后怎么选机房？

延迟测完了，接下来就是做选择。几个典型场景：

**主要面向中国大陆用户建站：** 优先考虑香港 HKG.Pro，延迟 50ms 以内，用户体验最好。预算有限就退而求其次选洛杉矶 LAX.Pro（CN2 GIA，约 150ms）。

**搭梯子 / 科学上网：** 洛杉矶 LAX.Pro 或 LAX.EB 都是主流选择。Pro 走 CN2 GIA 延迟更低更稳，EB 走 CMIN2 价格更便宜，两者都不超售、稳定性明显好于杂牌 VPS。

**要高防、抗 DDoS：** 圣何塞 SJC.T1 自带 20Gbps DDoS 防御，入门年付 $36.9，是成本最低的高防入口。或者洛杉矶 LAX.sPro（Premium Secure），走 CFMT 防护 + CN2 GIA 回程，适合游戏服务器和业务网关。

**日本 IP 需求：** 东京 TYO.Pro，CN2 GIA + AS9929 + CMI 三网覆盖，有日本本地资源访问优势，香港满了或需要分散节点时的好选择。

👉 [领取 DMIT 最新优惠并查看所有套餐](https://www.dmit.io/aff.php?aff=18446)

---

## DMIT 常用优惠码（当前有效）

根据社区整理的信息，以下优惠码可供参考（建议购买前在结算页实测验证）：

- **`LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF`**：洛杉矶 Eyeball 系列，季付及以上，八折循环折扣
- **`Lite-Annually-Recur-30OFF`**：Standard 系列 STARTER 及以上年付，七折循环
- **`Lite-Semi-Annually-Recur-20OFF`**：Standard 系列 STARTER 及以上半年付，八折循环
- **`202510_HKG_TYO_PRO_20OFF_RECURRING`**：香港 + 东京 Pro 系列，季付及以上，八折循环
- **`202510_HKG_TYO_T1_30OFF_RECURRING`**：香港 + 东京 T1 系列（不含 WEE），季付及以上，七折循环

使用方法：购买时在结算页的 "Promo Code" 框填入优惠码，点击 "Validate Code" 验证，折扣会自动计算。

---

## 一些买之前值得知道的小事

**IP 被墙怎么办？** DMIT 的换 IP 政策在同类商家中算友好的：每 15 天可以免费换一次（Pro 系列在满足条件时甚至可以更宽松），其他情况换一次收 $5。

**流量用完会断吗？** 不会。DMIT 超量后不停机，改为限速。T1 系列 WEE 套餐超量后限速 50Mbps，TINY 限速 100Mbps，流量月初自动重置。这一点比强制停机的商家体验好很多。

**退款政策？** 根据 DMIT 官网说明，3 天内且流量使用不超过 30GB 可申请全额退款；30 天内可按剩余价值退款（退至账户余额免手续费）。

**硬件平台有变化吗？** 有。2025 年底 DMIT 把洛杉矶 Pro 和 Eyeball 系列升级到了 AMD EPYC 9005（AN5 平台），性能比 AN4（EPYC 9004）提升明显，Geekbench 6 单核跑分从 1845 升到 2770 左右。T1 系列部分也在逐步跟进。

---

## FAQ：买 DMIT 前的高频问题

**Q：DMIT 的测试 IP 和实际购买后的 IP 是同一段吗？**

A：测试 IP 和实际分配 IP 是同网段，但不完全相同。测试 IP 的主要价值是验证线路走法和大致延迟，实际使用体验和测试结果应该比较接近，但不排除有小幅偏差。

**Q：香港 Pro 和洛杉矶 Pro，哪个更值？**

A：看用途。香港 Pro 延迟更低（50ms 以内），适合国内用户高频访问的业务，但价格贵一截。洛杉矶 Pro 延迟约 150ms，价格低一些，适合美区 IP 需求和搭梯子场景。如果你的用户主要在中国，香港方向体验差异是实实在在的。

**Q：DMIT 和搬瓦工有什么关系？**

A：DMIT 是搬瓦工部分机房（特别是 CN2 GIA 线路）的上游供应商。两家是合作关系，DMIT 自营的线路资源支撑了搬瓦工部分产品的网络质量。

**Q：圣何塞 SJC.T1 的 20Gbps 防御够用吗？**

A：对于普通建站和中小型业务来说绰绰有余。20Gbps DDoS 防护对抗常规流量攻击没问题，而且这个防护是包含在套餐基础价格里的，不需要单独付费——这点比很多商家把高防单独卖贵了很多的策略划算。

**Q：DMIT 支持哪些支付方式？**

A：支付宝、微信支付、PayPal、信用卡，以及多种加密货币。国内用户直接支付宝就能搞定，方便。

**Q：Eyeball 系列和 Pro 系列最大的区别是什么？**

A：线路等级。Pro 系列走的是 CN2 GIA（电信最顶级线路），Eyeball 走的是 CMIN2（移动国际线路，质量也不错但低一档）。具体体现在峰值时段的稳定性：晚高峰时 Pro 系列延迟和速度基本不波动，Eyeball 偶有抖动但差距并不夸张。如果不是对 CN2 GIA 有刚性需求，Eyeball 的性价比更合适。

---

**最后总结一下：** DMIT 的测试 IP 公开透明，自己 ping 一下比看任何测评都直接。洛杉矶 Pro 的测试 IP 是 `154.17.30.96`，香港 Pro 是 `103.117.100.16`，东京 Pro 是 `45.88.193.16`，圣何塞 T1 是 `174.136.204.135`。

数据摆在那里，自己测完再下单，不踩坑。

👉 [前往 DMIT 获取最新套餐与优惠](https://www.dmit.io/aff.php?aff=18446)
