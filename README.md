# 搬瓦工如何修改后台：KiwiVM 面板操作全攻略，密码/系统/机房一键搞定

买了搬瓦工，拿到服务器之后，大多数新手第一件事就是懵——那个全英文的后台界面，密密麻麻的功能菜单，到底从哪里下手？

更别提碰到"忘了密码""想换系统""想切机房"这类问题，搜遍全网，找到的教程要么太老，要么说得太散，让人看完更乱。

其实搬瓦工的后台——也就是 **KiwiVM 控制面板**——设计得挺合理的，功能够用，操作也不复杂。真正让人头疼的，不是功能本身，而是不知道"这个按钮点了会发生什么"。

这篇文章就专门来解决这件事：**搬瓦工如何修改后台的各项设置**，从最常见的密码修改，到重装系统、切换机房，每一步怎么操作，说清楚。

---

## 先搞清楚：搬瓦工有几个"后台"？

这是新手最容易搞混的地方。搬瓦工实际上有**两个不同层级的后台**，功能完全不一样：

**第一个：搬瓦工账号后台（官网 Client Area）**

这是你注册账号之后登录的那个页面。主要用来：管理订单、查看套餐信息、续费付款、提交工单等。这里不能直接操作 VPS。

**第二个：KiwiVM 控制面板**

这才是真正管理 VPS 的地方。搬瓦工自主研发的控制系统，每台 VPS 有独立的 KiwiVM 入口。在这里你可以做几乎所有的 VPS 管理操作，包括修改密码、重装系统、迁移机房、查看流量、设置快照和备份等。

明白了这两个后台的区别，后面的操作思路就清晰多了。

---

## 怎么登录 KiwiVM 后台？

最常用的方式：

1. 登录搬瓦工账号（Client Area）
2. 点击顶部菜单 **Services → My Services**
3. 找到你的 VPS 套餐，点击右边的 **KiwiVM Control Panel** 按钮
4. 跳转进入该 VPS 的 KiwiVM 面板

进去之后，左侧是功能菜单，右侧是操作区域。界面是英文的，但功能逻辑非常直观。

> 还没有搬瓦工账号？或者想换个性价比更高的套餐？👉 [点击前往搬瓦工官网选购 VPS](https://bwh81.net/aff.php?aff=77528)

---

## KiwiVM 面板功能一览

KiwiVM 的菜单主要分三个板块：

**Admin functions（管理功能）** ← 最常用的都在这里：

- Private network — 私有内网
- Detailed Statistics — 详细流量统计
- Root shell - basic / interactive — 在线 SSH 命令行
- Install new OS — 重装操作系统
- Two-factor authentication — 两步验证
- Root password modification — 修改 VPS root 密码
- KiwiVM password modification — 修改 KiwiVM 面板密码
- Audit log — 操作日志审计
- Hostname / PTR Records — 主机名和反向 DNS

**Migration（迁移功能）**：

- Migrate to another DC — 一键迁移机房

**KiwiVM Extras（扩展功能）**：

- Snapshots — 快照（手动备份）
- Backups — 自动备份

下面重点讲几个最常用的"修改后台"操作。

---

## 一、修改 VPS root 密码

这是被问得最多的操作。新买的 VPS，root 密码会发到注册邮箱，但很多人根本没收到，或者收到了又忘了记下来。

**操作步骤：**

1. 进入 KiwiVM 控制面板
2. 左侧菜单点击 **Root password modification**
3. 右侧会出现说明：系统会自动生成一个随机密码并替换旧密码
4. 点击 **Generate and set new root password**
5. 等待几秒，新密码会显示在页面上
6. ⚠️ 务必立刻记录下来，刷新页面就看不到了

注意：KiwiVM 这里只能生成**随机密码**，不能自定义。如果你想设置自己想要的密码，需要用 SSH 登录后用命令行修改：

bash
passwd root


---

## 二、修改 KiwiVM 面板密码

KiwiVM 面板有一个独立的登录密码，和搬瓦工账号密码、VPS root 密码都不一样。如果你想用密码直接登录 KiwiVM（不通过账号后台跳转），就需要设置或修改这个密码。

**操作步骤：**

1. 进入 KiwiVM 控制面板
2. 左侧菜单点击 **KiwiVM password modification**
3. 按照提示设置新的 KiwiVM 面板密码
4. 保存即可

忘了 KiwiVM 面板密码怎么办？通过搬瓦工账号后台点击 KiwiVM Control Panel 按钮可以直接进入，不需要输入 KiwiVM 密码。

---

## 三、设置两步验证（提升安全性）

如果你的 VPS 上跑着重要的服务，建议开启两步验证。每次登录 KiwiVM 都需要输入动态验证码，安全性大幅提升。

**操作步骤：**

1. 进入 KiwiVM 控制面板
2. 左侧菜单点击 **Two-factor authentication**
3. 使用 Google Authenticator 或 Authy 扫描二维码
4. 输入验证码确认开启

开启之后，每次登录 KiwiVM 面板都需要额外输入动态验证码。

---

## 四、重装操作系统

想换 Linux 发行版？或者系统搞坏了想重置？KiwiVM 的重装系统功能一步到位。

**操作步骤：**

1. 进入 KiwiVM 控制面板
2. 确保 VPS 处于**关机状态**（Stop 按钮关机）
3. 左侧菜单点击 **Install new OS**
4. 在下拉菜单里选择你想要的操作系统（Ubuntu、Debian、CentOS 等）
5. 勾选确认框，点击 **Reload** 开始重装
6. 等待几分钟，新的 root 密码会发送到邮箱

新手推荐选 **Ubuntu 22.04 或 Ubuntu 24.04 LTS**，系统稳定，软件生态好，各种一键脚本支持最完善。

重装完成后记得去邮箱查收新的 root 密码。

---

## 五、一键迁移机房

这是搬瓦工的招牌功能之一，免费且不限次数（但每次迁移消耗一定流量）。如果发现当前机房速度不理想，或者 IP 被封了，可以直接在 KiwiVM 里切换。

**操作步骤：**

1. 进入 KiwiVM 控制面板
2. 左侧菜单点击 **Migrate to another DC**
3. 从可用机房列表里选择目标机房
4. 点击确认，等待迁移完成（通常几分钟到十几分钟）

迁移完成后，VPS 的 IP 地址会变，SSH 端口可能也会变，需要重新查看。

> 机房数量越多，玩法越灵活。搬瓦工 CN2 GIA-E 套餐支持多达 12 个以上机房自由切换，👉 [点击查看详情并选购](https://bwh81.net/aff.php?aff=77528)

---

## 六、快照和自动备份

**快照（Snapshots）**：手动创建的 VPS 完整备份，可以随时回滚，也可以迁移到其他 VPS。建议在做重大操作前先创建快照。

**自动备份（Backups）**：系统每隔一定时间自动备份一次，不需要手动干预。备份文件可以导入快照后恢复到 VPS 中。

两个功能都在 KiwiVM 面板的 **KiwiVM Extras** 板块里，操作都很直观。

---

## 搬瓦工常规套餐一览

目前搬瓦工（BandwagonHost）主要有以下几类常规在售套餐：

| 套餐类型 | 内存 | CPU | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| KVM 入门版 | 1 GB | 2 核 | 20 GB SSD | 1 TB | 1 Gbps | $49.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=44) |
| KVM 标准版 | 2 GB | 3 核 | 40 GB SSD | 2 TB | 1 Gbps | $99.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=45) |
| KVM 进阶版 | 4 GB | 4 核 | 80 GB SSD | 3 TB | 1 Gbps | $199.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=46) |
| KVM 高配版 | 8 GB | 5 核 | 160 GB SSD | 4 TB | 1 Gbps | $399.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=47) |
| KVM 旗舰版 | 16 GB | 6 核 | 320 GB SSD | 5 TB | 1 Gbps | $799.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=48) |
| KVM 至尊版 | 24 GB | 7 核 | 480 GB SSD | 6 TB | 1 Gbps | $1199.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=49) |
| CN2 GT 套餐 | 1 GB | 2 核 | 20 GB SSD | 1 TB | 1 Gbps | $49.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=57) |
| CN2 GIA-E 推荐款 | 1 GB | 2 核 | 20 GB SSD | 1 TB | 2.5 Gbps | $49.99/季 / $169.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=87) |
| CN2 GIA-E 大流量款 | 2 GB | 3 核 | 40 GB SSD | 2 TB | 2.5 Gbps | $89.99/季 / $299.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=88) |
| 香港 CN2 GIA 款 | 2 GB | 2 核 | 40 GB SSD | 500 GB | 1 Gbps | $89.99/月 / $899.99/年 |  [立即购买](https://bwh81.net/aff.php?aff=77528&pid=95) |

**套餐选购建议：**

- **预算有限、刚入门**：KVM 入门版 $49.99/年，机房多，够用。
- **追求速度、对延迟敏感**：CN2 GIA-E 推荐款，三网优化线路，多机房随意切。
- **土豪首选**：香港 CN2 GIA，延迟低到飞起，稳定性拉满。
- **需要大内存跑应用**：KVM 高配及以上款。

目前搬瓦工所有优惠码已于 2025 年 11 月双十一后统一失效，建议直接按原价购买常规套餐，或者盯着限量版套餐补货（限量版性价比远超常规，但经常秒空）。

---

## 几个容易踩的坑

**坑一：修改了 root 密码忘了保存**

KiwiVM 生成新密码后，只显示一次，页面刷新就消失了。操作完必须立刻记录。

**坑二：重装系统之前没备份**

重装系统会清空所有数据，操作前先去 Snapshots 创建一个快照，多此一举但能救命。

**坑三：迁移机房后忘记更新 SSH 客户端里的连接信息**

迁移完成后 IP 会变，原来保存的连接配置需要更新，否则会一直连接失败。

**坑四：把 KiwiVM 密码和 root 密码混淆**

这是两个完全独立的密码：KiwiVM 面板密码用于登录控制面板，root 密码用于 SSH 登录服务器本身。修改了一个，另一个不受影响。

---

## 总结

搬瓦工如何修改后台，其实并不复杂，核心就是搞清楚 KiwiVM 控制面板里每个功能对应什么操作：

- **修改 root 密码** → Root password modification
- **修改 KiwiVM 面板密码** → KiwiVM password modification
- **开启两步验证** → Two-factor authentication
- **重装系统** → Install new OS
- **切换机房** → Migrate to another DC
- **创建快照** → Snapshots
- **查看自动备份** → Backups

每个操作的入口都在 KiwiVM 左侧菜单里，按需点进去操作就行。

还没有搬瓦工 VPS 的话，现在入手是个好时机——全系套餐稳定在售，硬件也在持续升级（AMD EPYC CPU + NVMe SSD 已经全面铺开）。

👉 [点击前往搬瓦工官网，选择适合你的套餐](https://bwh81.net/aff.php?aff=77528)
