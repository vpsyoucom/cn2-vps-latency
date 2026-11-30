# CN2 VPS 延迟数据大全（2026 年 11 月）

本仓库整理 2026 年 11 月的 CN2 VPS 延迟与丢包快照，方便对照选购和做后续处理。厂商、节点、IP、延迟、丢包和库存按来源原样收录。

- 数据来源：[VPSYOU CN2 VPS 延迟监控首页](https://vpsyou.com/zh)（覆盖 14 家厂商、28 个全球 CN2 测试节点）
- 探测口径：广东单点 IPv4 ICMP 探测，每 30 秒 5 包，按小时汇总（至少延后 1 小时）
- 数据截至：**2026 年 11 月 30 日 07:00（UTC+8，北京时间/香港时间）**
- 快照抓取时间：2026-11-30 08:16（UTC+8）
- 机器可读副本：[data/2026-11-30-cn2-latency.csv](data/2026-11-30-cn2-latency.csv)（UTF-8，无 BOM）

## 自行测试：路由追踪与逐跳地图

想自己测试链路，请访问 **[VPSYOU CN2 路由追踪与逐跳地图](https://vpsyou.com/zh/cn2-traceroute)**。

在页面上可以选择运营商探针（如中国电信等），输入任意公网 IPv4/IPv6，或一键选择站内 CN2 测试 IP，实时执行去程路由追踪（Traceroute / MTR），在地图和逐跳表中查看每跳 IP、估算地理位置、ASN 归属与往返延迟（RTT），并支持分享结果。对照区还提供广州电信 CN2 GIA、上海联通 CUII、台山移动 CMIN2 到洛杉矶 DC6 `162.244.241.102` 的三网对比参考。

## 近 24 小时 CN2 VPS 延迟与丢包总表（首页默认视图）

统计窗口：2026-11-29 07:00 至 2026-11-30 07:00（UTC+8），共 24 个整点小时，每节点发包 14,385 次。

顺序与首页默认视图一致：地区依次为美国、日本、香港、新加坡、德国、英国、俄罗斯、韩国、马来西亚，同一地区内按平均延迟从低到高。

| 序号 | 厂商 | 节点 | 测试 IP | 平均延迟 | 丢包率 | 库存 |
| ---: | --- | --- | --- | ---: | ---: | --- |
| 1 | IMIDC | US 洛杉矶 CN2 GIA | `103.141.1.156` | 148.1 ms | 0.9% | 待确认 |
| 2 | VMISS | US 洛杉矶 CN2 GIA | `38.47.116.189` | 154.6 ms | 0% | 待确认 |
| 3 | HostDare | US 洛杉矶 CN2 GIA | `185.186.146.8` | 161.6 ms | 7% | 有货 |
| 4 | NoSla Cloud | US 圣何塞 Premium | `104.245.12.188` | 161.6 ms | 0% | 待确认 |
| 5 | AkkoCloud | US 圣何塞 CN2 GIA | `104.249.172.5` | 163.8 ms | 0% | 待确认 |
| 6 | DMIT | US 洛杉矶 Pro | `179.255.100.100` | 163.9 ms | 0% | 待确认 |
| 7 | DediOne | US 洛杉矶 CN2 GIA | `77.73.8.1` | 165.3 ms | 0.4% | 有货 |
| 8 | BandwagonHost | US 洛杉矶 DC6 | `162.244.241.102` | 169.2 ms | 0% | 待确认 |
| 9 | Axion | US 洛杉矶 Enterprise CN2 | `107.148.84.133` | 176.7 ms | 1.9% | 暂无匹配 |
| 10 | Axion | US 西雅图 Enterprise CN2 | `104.219.211.5` | 177.1 ms | 2.1% | 暂无匹配 |
| 11 | Axion | US 圣何塞 Enterprise CN2 | `104.233.147.13` | 180.6 ms | 1.9% | 暂无匹配 |
| 12 | DMIT | JP 东京 Pro | `191.222.210.210` | 55.5 ms | 0.8% | 待确认 |
| 13 | V.PS | JP 东京 Premium | `45.94.40.13` | 57.2 ms | 0.7% | 待确认 |
| 14 | GigsGigsCloud | JP 东京 CN Premium | `202.144.194.49` | 60.4 ms | 1.1% | 待确认 |
| 15 | Axion | JP 东京 Enterprise CN2 | `104.233.219.12` | 63.4 ms | 0.5% | 暂无匹配 |
| 16 | NoSla Cloud | HK 香港 Standard | `38.76.214.1` | 8.5 ms | 0.2% | 暂无匹配 |
| 17 | HostKVM | HK 香港 China Premium | `149.104.7.77` | 10 ms | 0.2% | 待确认 |
| 18 | IMIDC | HK 香港 CN2 GIA | `5.180.96.134` | 10.3 ms | 0.5% | 待确认 |
| 19 | DMIT | HK 香港 Pro | `191.222.216.216` | 11 ms | 0% | 待确认 |
| 20 | Server.HK | HK 香港 CN2 GIA | `156.224.19.1` | 15.5 ms | 0.1% | 待确认 |
| 21 | GreenCloudVPS | SG 新加坡 Premium | `45.135.43.11` | 46.3 ms | 0% | 缺货 |
| 22 | Axion | DE 法兰克福 Enterprise CN2 | `107.149.202.4` | 170.5 ms | 0% | 暂无匹配 |
| 23 | AkkoCloud | DE 法兰克福 CN2 GIA | `185.217.109.94` | 175.2 ms | 0% | 待确认 |
| 24 | NoSla Cloud | DE 法兰克福 Premium | `45.80.188.66` | 349.5 ms | 2.5% | 待确认 |
| 25 | AkkoCloud | GB 伦敦 CN2 GIA | `185.217.110.10` | 187.2 ms | 0% | 缺货 |
| 26 | IMIDC | RU 莫斯科 CN2 | `45.150.237.34` | 131.5 ms | 0.1% | 暂无匹配 |
| 27 | Axion | KR 首尔 Enterprise CN2 | `107.148.149.1` | 94.7 ms | 1.1% | 暂无匹配 |
| 28 | Axion | MY 吉隆坡 Enterprise CN2 | `104.233.227.1` | 51.4 ms | 0.1% | 暂无匹配 |

## 近 7 天 CN2 VPS 延迟与丢包汇总参考

统计截至 2026-11-30 07:00（UTC+8）。除新纳入的 VMISS「US 洛杉矶 CN2 GIA」为 72 个有效小时外，其余 27 个节点均为 168 个整点小时。

地区顺序与上一张表相同。同一地区内按近 7 天平均延迟从低到高；延迟相同时沿用来源表的先后。序号是这张表自己的排列，美国区内因此和近 24 小时总表不完全相同。

| 序号 | 厂商 | 节点 | 测试 IP | 平均延迟 | 丢包率 | 有效小时 |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | IMIDC | US 洛杉矶 CN2 GIA | `103.141.1.156` | 148 ms | 0.4% | 168h |
| 2 | VMISS | US 洛杉矶 CN2 GIA | `38.47.116.189` | 154.7 ms | 0.2% | 72h |
| 3 | NoSla Cloud | US 圣何塞 Premium | `104.245.12.188` | 159 ms | 0% | 168h |
| 4 | HostDare | US 洛杉矶 CN2 GIA | `185.186.146.8` | 161.7 ms | 7.2% | 168h |
| 5 | DMIT | US 洛杉矶 Pro | `179.255.100.100` | 163.9 ms | 0% | 168h |
| 6 | DediOne | US 洛杉矶 CN2 GIA | `77.73.8.1` | 165.2 ms | 0.2% | 168h |
| 7 | AkkoCloud | US 圣何塞 CN2 GIA | `104.249.172.5` | 167.9 ms | 0.1% | 168h |
| 8 | BandwagonHost | US 洛杉矶 DC6 | `162.244.241.102` | 169.1 ms | 0% | 168h |
| 9 | Axion | US 洛杉矶 Enterprise CN2 | `107.148.84.133` | 171.7 ms | 0.6% | 168h |
| 10 | Axion | US 西雅图 Enterprise CN2 | `104.219.211.5` | 172.1 ms | 0.7% | 168h |
| 11 | Axion | US 圣何塞 Enterprise CN2 | `104.233.147.13` | 174.7 ms | 0.6% | 168h |
| 12 | DMIT | JP 东京 Pro | `191.222.210.210` | 55.3 ms | 0.9% | 168h |
| 13 | V.PS | JP 东京 Premium | `45.94.40.13` | 58.6 ms | 1.1% | 168h |
| 14 | GigsGigsCloud | JP 东京 CN Premium | `202.144.194.49` | 61.8 ms | 1.5% | 168h |
| 15 | Axion | JP 东京 Enterprise CN2 | `104.233.219.12` | 63.7 ms | 0.5% | 168h |
| 16 | NoSla Cloud | HK 香港 Standard | `38.76.214.1` | 8.3 ms | 0.3% | 168h |
| 17 | HostKVM | HK 香港 China Premium | `149.104.7.77` | 10.5 ms | 0.4% | 168h |
| 18 | IMIDC | HK 香港 CN2 GIA | `5.180.96.134` | 10.8 ms | 1.1% | 168h |
| 19 | DMIT | HK 香港 Pro | `191.222.216.216` | 11.1 ms | 0% | 168h |
| 20 | Server.HK | HK 香港 CN2 GIA | `156.224.19.1` | 16.4 ms | 0.4% | 168h |
| 21 | GreenCloudVPS | SG 新加坡 Premium | `45.135.43.11` | 46.3 ms | 0% | 168h |
| 22 | Axion | DE 法兰克福 Enterprise CN2 | `107.149.202.4` | 174.8 ms | 0.1% | 168h |
| 23 | AkkoCloud | DE 法兰克福 CN2 GIA | `185.217.109.94` | 175.5 ms | 0% | 168h |
| 24 | NoSla Cloud | DE 法兰克福 Premium | `45.80.188.66` | 399.4 ms | 6.6% | 168h |
| 25 | AkkoCloud | GB 伦敦 CN2 GIA | `185.217.110.10` | 190.4 ms | 0% | 168h |
| 26 | IMIDC | RU 莫斯科 CN2 | `45.150.237.34` | 131.8 ms | 0.2% | 168h |
| 27 | Axion | KR 首尔 Enterprise CN2 | `107.148.149.1` | 95.9 ms | 0.5% | 168h |
| 28 | Axion | MY 吉隆坡 Enterprise CN2 | `104.233.227.1` | 48.8 ms | 0.1% | 168h |

## 自行测试：路由追踪与逐跳地图

想自己测试链路，请访问 **[VPSYOU CN2 路由追踪与逐跳地图](https://vpsyou.com/zh/cn2-traceroute)**。

在页面上可以选择运营商探针（如中国电信等），输入任意公网 IPv4/IPv6，或一键选择站内 CN2 测试 IP，实时执行去程路由追踪（Traceroute / MTR），在地图和逐跳表中查看每跳 IP、估算地理位置、ASN 归属与往返延迟（RTT），并支持分享结果。对照区还提供广州电信 CN2 GIA、上海联通 CUII、台山移动 CMIN2 到洛杉矶 DC6 `162.244.241.102` 的三网对比参考。

## 地区简况

这一节只整理上面两张表里的原数。写出的差值，是两个窗口对应原数直接相减。

近 24 小时全表最低延迟是 NoSla Cloud「HK 香港 Standard」（`38.76.214.1`）8.5 ms，丢包 0.2%。最高延迟是 NoSla Cloud「DE 法兰克福 Premium」（`45.80.188.66`）349.5 ms，丢包 2.5%。最高丢包是 HostDare「US 洛杉矶 CN2 GIA」，近 24 小时丢包 7%（161.6 ms），近 7 天丢包 7.2%（161.7 ms，168 小时）。

下表按各地区近 24 小时最低延迟从低到高排列。上面的总表仍按首页顺序排列。

| 地区 | 节点数 | 近 24 小时延迟 | 最低延迟节点 | 该地区最高丢包 |
| --- | ---: | --- | --- | --- |
| 香港 | 5 | 8.5 ms 至 15.5 ms | NoSla Cloud「HK 香港 Standard」，8.5 ms | 0.5%（IMIDC「HK 香港 CN2 GIA」） |
| 新加坡 | 1 | 46.3 ms | GreenCloudVPS「SG 新加坡 Premium」，46.3 ms | 0%（GreenCloudVPS「SG 新加坡 Premium」） |
| 马来西亚 | 1 | 51.4 ms | Axion「MY 吉隆坡 Enterprise CN2」，51.4 ms | 0.1%（Axion「MY 吉隆坡 Enterprise CN2」） |
| 日本 | 4 | 55.5 ms 至 63.4 ms | DMIT「JP 东京 Pro」，55.5 ms | 1.1%（GigsGigsCloud「JP 东京 CN Premium」） |
| 韩国 | 1 | 94.7 ms | Axion「KR 首尔 Enterprise CN2」，94.7 ms | 1.1%（Axion「KR 首尔 Enterprise CN2」） |
| 俄罗斯 | 1 | 131.5 ms | IMIDC「RU 莫斯科 CN2」，131.5 ms | 0.1%（IMIDC「RU 莫斯科 CN2」） |
| 美国 | 11 | 148.1 ms 至 180.6 ms | IMIDC「US 洛杉矶 CN2 GIA」，148.1 ms | 7%（HostDare「US 洛杉矶 CN2 GIA」） |
| 德国 | 3 | 170.5 ms 至 349.5 ms | Axion「DE 法兰克福 Enterprise CN2」，170.5 ms | 2.5%（NoSla Cloud「DE 法兰克福 Premium」） |
| 英国 | 1 | 187.2 ms | AkkoCloud「GB 伦敦 CN2 GIA」，187.2 ms | 0%（AkkoCloud「GB 伦敦 CN2 GIA」） |

德国近 24 小时三台为：Axion「DE 法兰克福 Enterprise CN2」170.5 ms（丢包 0%）、AkkoCloud「DE 法兰克福 CN2 GIA」175.2 ms（丢包 0%）、NoSla Cloud「DE 法兰克福 Premium」349.5 ms（丢包 2.5%）。美国有 3 台高于德国最低的 170.5 ms：Axion「US 洛杉矶 Enterprise CN2」176.7 ms、Axion「US 西雅图 Enterprise CN2」177.1 ms、Axion「US 圣何塞 Enterprise CN2」180.6 ms。英国 AkkoCloud「GB 伦敦 CN2 GIA」187.2 ms，高于德国前两台，低于 NoSla Cloud「DE 法兰克福 Premium」。

同一地区里，两张表的先后只有美国不同。近 24 小时美国区是 HostDare（161.6 ms）在 NoSla Cloud「US 圣何塞 Premium」（161.6 ms）之前，随后是 AkkoCloud「US 圣何塞 CN2 GIA」163.8 ms、DMIT「US 洛杉矶 Pro」163.9 ms、DediOne 165.3 ms；近 7 天则是 NoSla Cloud「US 圣何塞 Premium」159 ms 在 HostDare（161.7 ms）之前，随后是 DMIT「US 洛杉矶 Pro」163.9 ms、DediOne 165.2 ms、AkkoCloud「US 圣何塞 CN2 GIA」167.9 ms。香港五台在两张表中的先后相同。

近 24 小时与近 7 天的延迟、丢包都相同的有 2 个节点：DMIT「US 洛杉矶 Pro」163.9 ms、丢包 0%（168 小时）、GreenCloudVPS「SG 新加坡 Premium」46.3 ms、丢包 0%（168 小时）。

近 24 小时与近 7 天相比，延迟相差达到 1 ms，或丢包相差达到 1 个百分点的节点：

- NoSla Cloud「DE 法兰克福 Premium」：近 24 小时 349.5 ms、丢包 2.5%；近 7 天 399.4 ms、丢包 6.6%（168 小时）。近 24 小时延迟低 49.9 ms，丢包低 4.1 个百分点。
- Axion「US 圣何塞 Enterprise CN2」：近 24 小时 180.6 ms、丢包 1.9%；近 7 天 174.7 ms、丢包 0.6%（168 小时）。近 24 小时延迟高 5.9 ms，丢包高 1.3 个百分点。
- Axion「US 洛杉矶 Enterprise CN2」：近 24 小时 176.7 ms、丢包 1.9%；近 7 天 171.7 ms、丢包 0.6%（168 小时）。近 24 小时延迟高 5 ms，丢包高 1.3 个百分点。
- Axion「US 西雅图 Enterprise CN2」：近 24 小时 177.1 ms、丢包 2.1%；近 7 天 172.1 ms、丢包 0.7%（168 小时）。近 24 小时延迟高 5 ms，丢包高 1.4 个百分点。
- Axion「DE 法兰克福 Enterprise CN2」：近 24 小时 170.5 ms、丢包 0%；近 7 天 174.8 ms、丢包 0.1%（168 小时）。近 24 小时延迟低 4.3 ms，丢包低 0.1 个百分点。
- AkkoCloud「US 圣何塞 CN2 GIA」：近 24 小时 163.8 ms、丢包 0%；近 7 天 167.9 ms、丢包 0.1%（168 小时）。近 24 小时延迟低 4.1 ms，丢包低 0.1 个百分点。
- AkkoCloud「GB 伦敦 CN2 GIA」：近 24 小时 187.2 ms、丢包 0%；近 7 天 190.4 ms、丢包 0%（168 小时）。近 24 小时延迟低 3.2 ms，丢包相同。
- NoSla Cloud「US 圣何塞 Premium」：近 24 小时 161.6 ms、丢包 0%；近 7 天 159 ms、丢包 0%（168 小时）。近 24 小时延迟高 2.6 ms，丢包相同。
- Axion「MY 吉隆坡 Enterprise CN2」：近 24 小时 51.4 ms、丢包 0.1%；近 7 天 48.8 ms、丢包 0.1%（168 小时）。近 24 小时延迟高 2.6 ms，丢包相同。
- V.PS「JP 东京 Premium」：近 24 小时 57.2 ms、丢包 0.7%；近 7 天 58.6 ms、丢包 1.1%（168 小时）。近 24 小时延迟低 1.4 ms，丢包低 0.4 个百分点。
- GigsGigsCloud「JP 东京 CN Premium」：近 24 小时 60.4 ms、丢包 1.1%；近 7 天 61.8 ms、丢包 1.5%（168 小时）。近 24 小时延迟低 1.4 ms，丢包低 0.4 个百分点。
- Axion「KR 首尔 Enterprise CN2」：近 24 小时 94.7 ms、丢包 1.1%；近 7 天 95.9 ms、丢包 0.5%（168 小时）。近 24 小时延迟低 1.2 ms，丢包高 0.6 个百分点。

近 7 天有效小时为 168 的有 27 个节点，为 72 的有 1 个节点（VMISS「US 洛杉矶 CN2 GIA」）。VMISS 是本期新纳入的测试节点，因此近 7 天窗口内只有 72 个有效小时。

近 24 小时库存标记：有货 2 个（HostDare「US 洛杉矶 CN2 GIA」、DediOne「US 洛杉矶 CN2 GIA」），缺货 2 个（GreenCloudVPS「SG 新加坡 Premium」、AkkoCloud「GB 伦敦 CN2 GIA」），暂无匹配 9 个（Axion 全部 7 个节点，以及 NoSla Cloud「HK 香港 Standard」、IMIDC「RU 莫斯科 CN2」），其余 15 个为待确认。

近 24 小时丢包写成 0% 的有 10 个节点：VMISS「US 洛杉矶 CN2 GIA」、NoSla Cloud「US 圣何塞 Premium」、AkkoCloud「US 圣何塞 CN2 GIA」、DMIT「US 洛杉矶 Pro」、BandwagonHost「US 洛杉矶 DC6」、DMIT「HK 香港 Pro」、GreenCloudVPS「SG 新加坡 Premium」、Axion「DE 法兰克福 Enterprise CN2」、AkkoCloud「DE 法兰克福 CN2 GIA」、AkkoCloud「GB 伦敦 CN2 GIA」。这里的 0% 是按 1 位小数保留后的结果，窗口内仍可能有极少量丢包，说明见下一节。

## 测量方法与阅读注意

探测只有广东一个点，协议是 IPv4 ICMP：每 30 秒 5 个包，先按小时汇总，页面展示至少比探测时间晚 1 小时。本页数据截至 2026 年 11 月 30 日 07:00（UTC+8），快照在 2026-11-30 08:16（UTC+8）抓取。

- 这是广东单点看到的去程 ICMP 往返。返程路径需要另行验证。
- 丢包率保留到小数点后 1 位。写成 `0%` 时，表示按这一位保留后是 0，窗口里仍可能有极少量丢包。
- 近 24 小时每个节点的发包次数都是 14,385 次。近 7 天除 VMISS「US 洛杉矶 CN2 GIA」为 72 小时外，其余节点均为 168 小时，对比时要连「有效小时」一起看。
- 库存是这次快照里的页面标记，取值为有货、缺货、待确认、暂无匹配。套餐此刻能否购买，要到厂商页面另行核实。
- 核验时，GigsGigsCloud 东京节点的 Looking Glass 无法打开。该节点主机名可以解析，测试 IP 对 ICMP 有响应；表中延迟和丢包仍按监控结果原样列出。

## 相关链接

- 实时完整延迟监控榜：[https://vpsyou.com/zh](https://vpsyou.com/zh)
- 自助路由追踪与逐跳地图：[https://vpsyou.com/zh/cn2-traceroute](https://vpsyou.com/zh/cn2-traceroute)
- MCP / CLI / Agent Skill 查询工具：[vpsyoucom/vpsyou-mcp](https://github.com/vpsyoucom/vpsyou-mcp)

## CSV 字段

`data/2026-11-30-cn2-latency.csv` 为 UTF-8 编码，无 BOM，首行是表头，其后 28 行与近 24 小时总表一一对应，按 `rank_24h` 排列。同一 IP 的 7 天指标与第二张表是同一条记录。

| 列名 | 含义 |
| --- | --- |
| `rank_24h` | 近 24 小时首页序号，1 到 28 |
| `provider` | 厂商 |
| `location` | 节点名称，与总表相同 |
| `ip` | 测试 IP |
| `avg_ping_24h_ms` | 近 24 小时平均延迟，单位毫秒。单元格只写数字；来源是整数时，这里也是整数，例如 `10` |
| `loss_24h_pct` | 近 24 小时丢包率，单位为百分数。`0.2` 表示 0.2%，`0` 表示 0%，`7` 表示 7% |
| `stock` | 库存标记：有货、缺货、待确认、暂无匹配 |
| `avg_ping_7d_ms` | 近 7 天平均延迟，单位毫秒。单元格只写数字，整数保持整数，例如 `148`、`159` |
| `loss_7d_pct` | 近 7 天丢包率，单位为百分数，写法和 `loss_24h_pct` 相同 |
| `hours_7d` | 近 7 天有效小时数。`168` 表示 168 小时，`72` 表示 72 小时 |
