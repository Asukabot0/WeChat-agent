# 全候选路线深度核查与对照矩阵

> **核查基准日期**：2026-11-28（UTC）/ 2026-11-29（CST）  
> **格式说明**：本文严格用以下四类标签区分信息置信度，所有公开事实均附可点击来源链接；查不到公开证据的事项一律明确写明“未找到公开证据”或归入“未知与待验证项”。
> - **【本次核查的公开事实】**
> - **【原方案页继承但未核实】**
> - **【工程推断与假设】**
> - **【未知与待验证项】**

---

## 一、核心硬约束前提：微信 2026 多端登录互斥规则

在逐项对比前，先核清决定整张决策树的底层硬约束：

- **【本次核查的公开事实】**
  - 微信官方多端在线规则为 **“1 台手机 + 1 台平板 + 1 台电脑”** 三端同时在线（见 [微信帮助中心：账户已在另外一台装置登入](https://cs.help.wechat.com/hc/zh-cn/articles/11917231641103-WeChat-%E4%B8%BA%E4%BB%80%E4%B9%88%E6%8F%90%E7%A4%BA%E6%88%91%E7%9A%84%E8%B4%A6%E6%88%B7%E5%B7%B2%E5%9C%A8%E5%8F%A6%E5%A4%96%E4%B8%80%E5%8F%B0%E8%A3%85%E7%BD%AE%E7%99%BB%E5%85%A5)、[微信常见问题：已登录设备说明](https://support.weixin.qq.com/cgi-bin/mmsupportacctnodeweb-bin/pages/KLMU9P1OVuNbtJ6R)、[vivo 官方平板模式登录说明](https://www.vivo.com.cn/service/questions/all?categoryId=155&questionId=1625)）。
  - macOS、Windows、Linux 桌面端**同属“电脑端”名额**，同一微信号不能同时在两台电脑端在线（后登录者顶掉前者）；2026 年初 Windows 微信 4.1.7+ 灰测的是**单台电脑多开多个不同账号**，而非同一账号登录两台电脑（见 [腾讯新闻 2026-02 报道](https://news.qq.com/rain/a/20260210A0795E00)、[华为官方支持说明](https://consumer.huawei.com/cn/support/content/zh-cn16095163/)）。
  - 2025-11 曾曝出微信小范围调研/内测“多台手机同时登录同一微信号”，但微信客服回应当时尚未正式开放，截至 2026 年公开资料仍未证实已面向大众全量上线（见 [腾讯新闻 2025-11 报道](https://news.qq.com/rain/a/20251112A0295Q00)）。
- **【工程推断与假设】**
  - 只要必须保留 **iPhone（手机槽）+ 日常 Mac 原生微信（电脑槽）**，能够 24/7 独立在线且不顶掉日常 Mac 的**唯一合法官方多端槽位就是“平板槽”**（实体 iPad、实体安卓平板或官方支持平板模式的折叠屏）。任何把同一账号登录到 Linux 服务器、Windows VM、Docker Selkies 或常驻 Mac mini 桌面微信的路线，都会与日常 Mac 发生登录互斥。

---

## 二、全候选方案综合对照表

| 编号 | 候选路线 | 是否在原方案页 | 保留 iPhone + 日常 Mac 原生 | Linux / Mac mini 独立 24/7 接收与查询 | 数据库/快照级访问 | 实时性 | 运维成本 | 账号风控 | 供应链与隐私风险 | 结论定位 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mac/Linux + `wx-cli`（部署于日常 Mac） | 是 | 是 | 否（仅日常 Mac 在线时） | 是（4.x SQLCipher 4） | Mac 在线时秒级；离线暂停 | 中（跟进微信 4.2+ 升级/提 key） | 中低（非零） | 中（DMCA 频发；部分工具存 sudo 密码） | **推荐备选**（若可接受非 24/7） |
| 2 | Linux 官方微信 / Windows VM（单账号） | 是 | 否（顶掉日常 Mac） | 是 | 受限（4.1+/4.2+ 内存 key 混淆） | 秒级 | 中高（GUI/桌面保活 + 升级适配） | 中（VM/容器环境略高） | 中（依赖高波动第三方解密器） | 淘汰（违反硬约束） |
| 3 | WeChat Selkies | 是 | 否（顶掉日常 Mac） | 是 | 否（默认 Pelorus UI 树） | 轮询级（且易受 UI 遮挡） | 中（容器 + 定时重登） | 中（UI 自动化特征） | 中（Web Basic Auth 暴露面） | 淘汰（违反两项硬约束） |
| 4 | Waydroid 平板模式 | 是 | 受限（模拟平板） | 受限（稳定性差） | 受限（需额外解加密库） | 理论秒级 | 高（内核/转译层/Wi-Fi 模拟） | 高（模拟器特征重点打击） | 中高 | 淘汰（高危且不稳定） |
| 5 | 实体 iPad + 非越狱本地备份解析 | 是（原页首选） | 是 | 否（密码弹窗 + 锁屏不落库） | 否/严重退化（iOS 8.0.55+ ZSTD 字典缺失） | 分钟~小时级（难无人值守） | 高（人工输密码 + 解析退化） | 相对最低（仍非零） | 低（纯本地官方工具链） | **推翻原优先级，仅做 15 分钟排雷** |
| 6 | 实体 iPad + 越狱只读采集 | 是 | 是 | 受限（受重启/重签/保活限制） | 受限（仅旧芯片/旧系统可越狱） | 理论准实时 | 极高（越狱维护 + 锁屏保护） | 高（三层越狱检测） | 中高（削弱 iOS 沙盒防护） | 不推荐 |
| 7 | Root 安卓手机 + 伪装平板登录 | 是 | 受限（靠 Hook 占平板槽） | 是 | 是（8.0.66–8.0.76 `EnMicroMsg.db` + WAL） | 秒~十秒级 | 中高（LSPosed 适配微信更新） | 中高（2025–2026 明确封号/踢下线案例） | 中高（进程注入模块） | **仅用现有手机+测试号验证数据层，主号禁用 Hook** |
| 8 | ANCS / 通知自动化 | 是 | 是 | 受限（只收已弹通知） | 否（非数据库） | 秒级 | 中（BLE 断连/快捷指令） | 极低 | 低 | 仅作轻量实时提醒辅助 |
| 9 | Appium / WDA | 是 | 是 | 受限（锁屏失效 + 7 天重签） | 否（纯 UI） | 轮询/易卡死 | 极高（Xcode 重签/锁屏/UI 变更） | 中（高频 UI 操控） | 低 | 淘汰（不满足数据可靠性） |
| 10 | 第三方协议客户端 | 是 | 受限（伪造 iPad 协议） | 是 | 视实现（协议流） | 秒级 | 极高（频繁停更/跑路） | 极高（扫码即封案例频发） | 极高（闭源黑盒/数据过第三方） | **严禁用于主号** |
| **N1** | **实体可 Root 安卓平板（官方平板会话、免 Hook）+ 外部只读快照** | **否（新增细分）** | **是** | **是** | **是（`EnMicroMsg.db` + WAL 离线解密）** | **准实时（秒~分钟级可配）** | **中（ADB/Root 守护 + 版本冻结）** | **可控中低（无进程注入，非零）** | **低（纯自控脚本 + 标准 SQLCipher）** | **推荐主方案（首选）** |
| **N2** | 日常 Mac + `wx-cli` + 同步至常驻宿主机 | **否（1 的架构化细化）** | 是 | 否（离线暂停，上线补采） | 是 | Mac 在线准实时 | 低~中 | 中低（非零） | 中 | **推荐备选** |
| **N3** | 常驻 Mac mini 登录官方桌面微信（放弃日常 Mac 原生） | **否（对照）** | 否 | 是 | 是 | 秒级 | 低~中 | 中低 | 中 | 仅在愿放宽“保留日常 Mac”时考虑 |
| **N4** | 微信官方「自动备份到电脑/外接盘」 | **否（新增）** | 是 | 否（>24h 且需连接设备） | 否（专有加密绑定本机，Agent 不可读） | 天级 | 极低 | 零（官方功能） | 极低 | 合规灾备保底，不能当 Agent 数据源 |
| **N5** | 独立工作副号入群 + 常驻桌面微信 | **否（新增）** | 是（主号完全不动） | 是（仅覆盖副号所在群） | 是 | 秒级 | 低~中 | 主号零风险（风险隔离至副号） | 中 | 仅适用“只要群聊、不要主号私聊”的场景 |

---

## 三、逐条路线深度核查

### 1. Mac / Linux + `wx-cli`（及 2026 桌面只读解密工具谱系核查）

原方案页仅笼统提及 [`r266-tech/wx-cli`](https://github.com/r266-tech/wx-cli)。本次核查发现，**截至 2026-11-28，“`wx-cli` / `wechat-cli`” 名称下实际存在至少 4 个互不隶属或演变分叉的项目**，且整个桌面解密生态在 2025–2026 年经历了大规模 DMCA 下架与 WeChat 4.1+/4.2+ 内存混淆冲击：

| 项目 / 仓库 | 状态（2026-11-28） | 语言 & 许可 | 平台与微信版本支持 | 取 key 方式与系统侵入性 | 与其他项目的关系 |
| --- | --- | --- | --- | --- | --- |
| [`r266-tech/wx-cli`](https://github.com/r266-tech/wx-cli) + [`r266-tech/wxkey`](https://github.com/r266-tech/wxkey) + [`r266-tech/wechat-cli-releases`](https://github.com/r266-tech/wechat-cli-releases) | **活跃维护**；最新 `v2.0.9`（2026-11-25），29 Stars | Go / MIT（CLI 名 `wechat-cli`） | README 声明 **macOS arm64 + WeChat 4.x**、**Windows amd64 + 4.x**；**不支持 Linux、不支持 Intel Mac**（另实查 `v2.0.9` release 产物仅含 `darwin-arm64.zip` 与安装脚本，未附 Windows zip） | macOS **无需关 SIP**；但 `wxkey bootstrap` 会制作 ad-hoc 签名的**影子微信**跑在 APFS clone 副本上，并**将用户 Mac 开机 sudo 密码存入 macOS Keychain** 用于后续无人值守 `sudo -S` 刷新（见其 [SECURITY.md](https://github.com/r266-tech/wx-cli/blob/main/SECURITY.md)） | **独立 Go 项目**，属于作者的 `babata` 生态，与 `jackwener/wx-cli` **无代码继承关系** |
| `jackwener/wx-cli` → [`jackwener/wx-cli-again`](https://github.com/jackwener/wx-cli-again) / `botiverse/wx-cli` / [`hum0r23/wx-cli`](https://github.com/hum0r23/wx-cli) | 原 `jackwener/wx-cli`（曾达 3.2k Stars，止步 `v0.3.0`）**已无法公开访问**；现主仓 `botiverse/wx-cli` **已转私有**；公开快照 `wx-cli-again` 停在 `0.6.3`（2026-09-14），PR #5–#14 均未合入 | Rust / Apache-2.0（CLI 名 `wx`，daemon 架构） | macOS / Linux / Windows；但公开快照 `0.6.3` 在 **Linux 4.1.13.26、macOS 4.2.0、Windows 4.2.0.13 / 4.2.1.11 上未打补丁均取钥 0 命中**（见 [#7](https://github.com/jackwener/wx-cli-again/issues/7)、[#11](https://github.com/jackwener/wx-cli-again/issues/11)、[#13](https://github.com/jackwener/wx-cli-again/pull/13)、[#14](https://github.com/jackwener/wx-cli-again/issues/14)）；且 Linux 端 **V2 `.dat` 图片解码“上游空白，报 unsupported”**；另存在 WAL 增长导致分片路由漏消息的未合入 Bug（[#10](https://github.com/jackwener/wx-cli-again/pull/10)） | `sudo wx init` 扫描进程内存（macOS 结合 LLDB hook `CCCryptorCreate`，无需关 SIP）；早期镜像 `hum0r23/wx-cli` 曾要求 ad-hoc 重签官方 `WeChat.app`（会破坏 TCC 权限并频繁弹窗） | 受已消失的 `ylytdeng/wechat-decrypt` 启发重写，与 `r266-tech/wx-cli` **无关** |
| [`pandorafuture/wx-cli`](https://github.com/pandorafuture/wx-cli) | 公开，1,123 Stars；最后提交 2026-08-26 | Rust / MIT | 仅 **macOS arm64** + WeChat 4.1.7+ | **强制要求关闭 macOS SIP（`csrutil disable`）** 才可执行 `key extract`；自带 REST API + SSE + 联系人隐藏 | 又一**独立 Rust 项目**，与上述两者均无关 |
| [`wechat-cli.com`](https://wechat-cli.com/)（`wechat-cli-rs`） | 公开商业/授权发布，v0.1.4（2026-08-28） | Rust（闭源/授权分发） | macOS / Windows / Linux；称已实测 4.1.8 / 4.1.13 | 需 `sudo` 扫内存；4.1.13 走复制 App 瞬时 hook；`license activate` 联网请求 `license.bika.ltd` | 独立商业化工具，供应链透明度低于开源源码构建 |
| [`sjzar/chatlog`](https://github.com/sjzar/chatlog) | **已清空全部代码与历史**（9,165 Stars） | — | — | — | 2025-10-20 收到微信官方函件后主动删库停更 |
| [`hicccc77/WeFlow`](https://github.com/hicccc77/WeFlow) → [`334456777/WeFlow`](https://github.com/334456777/WeFlow) | 原仓（16.2k Stars）README 已改为“敬请期待”、代码清空；Rust CLI Fork `334456777/WeFlow` 截至 2026-11-28 活跃（`v7.0.0`，61 Stars） | Rust / Unlicense（平台 helper 为 MIT / CC BY-NC-SA 4.0） | 提供 **Linux x64/arm64、macOS arm64/x64、Windows x64/arm64** 预编译包，支持 WeChat 4.x DB 与 Linux/macOS 图片密钥及 `weflow serve` HTTP API | 需重启微信并在打开数据库瞬间挂钩/读取内存取 `decrypt_key` | 需注意 `334456777/WeFlow` README 自称“0% human input / 纯 AI 自动生成”，供应链代码审查成本较高 |

- **【本次核查的公开事实】**
  - **WeChat 4.1+ / 4.2+ 关键变化**：在 Linux 4.1.13.26、macOS 4.2.0、Windows 4.2.0.13/4.2.1.11 中，微信不再于内存明文保存 `x'<64hex_key><32hex_salt>'`，而是对 `WCDB.Config.Cipher` 实施了 32 字节循环 XOR 混淆（见 [jackwener/wx-cli-again #7](https://github.com/jackwener/wx-cli-again/issues/7)、[#13](https://github.com/jackwener/wx-cli-again/pull/13)）。这意味着旧版纯内存扫描工具在 2026 年新版客户端上已大面积失效，工具必须紧跟客户端版本更新。
  - **严格只读与功能完整度**：`r266-tech/wx-cli` v2.0.9 支持 `--strict-read-only`、`tail/watch --jsonl`、稳定分页游标、群名片、引用、转账状态、收藏、朋友圈及 macOS Apple GPU `whisper.cpp` 语音转写。
- **【原方案页继承但未核实】**
  - 原方案页未区分同名 `wx-cli` 家族，也未核实 `r266-tech/wx-cli` 不支持 Linux，以及 `wxkey` 在 Keychain 存储 sudo 密码的安全取舍。
- **【工程推断与假设】**
  - 若部署在**日常 Mac**上：满足“保留 iPhone + 日常 Mac 原生微信”和“数据库级访问”，但**日常 Mac 关机/合盖外出期间无法接收新消息**；且为了免关 SIP，`r266-tech/wxkey` 依赖影子副本和 Keychain sudo 凭据，在主力 Mac 上需要接受该权限边界（或拒绝自动刷新、仅手动执行）。
  - 若部署在**常驻 Mac mini 或 Linux 服务器**上：会因登录第二个桌面微信而**直接顶掉日常 Mac 原生微信**，违反硬约束 1。
- **【未知与待验证项】**
  - 日常 Mac 休眠超过 24–72 小时重新上线时，Mac 微信 4.2.x 自动补齐“最近消息”的精确时间窗与条数上限（是否存在漏采）；
  - 腾讯未来是否在 macOS/Windows WeChat 4.2+ 进一步收紧 PBKDF2 断点/内存取钥或对影子副本启动触发客户端风控。

---

### 2. Linux 官方微信 / Windows VM

- **【本次核查的公开事实】**
  - **Linux 官方微信现状**：官方已提供原生通用版微信 Linux 4.x（截至 2026-11-20，[`nickrunning/wechat-selkies` 上游监测](https://github.com/nickrunning/wechat-selkies/blob/master/versions/upstream.env)与[微信 Linux 官网](https://linux.weixin.qq.com/zh-hk)显示最新版本为 **4.1.13 / 4.1.13.29**，提供 `x86_64`、`arm64`、`LoongArch` 的 `.deb`/`.rpm`/`AppImage`，Debian 13 可直接安装 `.deb` 并用 `apt -f install` 补依赖）。本地数据位于 `~/xwechat_files/<wxid>_<4位>/db_storage/`（与 Win/Mac 4.x 同构，见 [WeFlow Wiki 微信数据目录](https://github-wiki-see.page/m/334456777/WeFlow/wiki/%E5%BE%AE%E4%BF%A1%E6%95%B0%E6%8D%AE%E7%9B%AE%E5%BD%95)）。
  - **互斥限制**：Linux 官方微信与 Windows VM 中的 Windows 微信 4.2.x 均占用唯一的“电脑端”登录名额，登录即踢掉日常 Mac 原生微信。
  - **Linux 端解密工具生态明显弱于 macOS/Windows**：`r266-tech/wx-cli` 不支持 Linux；`jackwener/wx-cli-again` 公开版在 Linux 4.1.13.26 上未合入 XOR 解混淆补丁且 Linux V2 图片解密为空白；`334456777/WeFlow` v7.0.0 宣称支持 Linux 密钥与图片密钥，但社区验证规模较小。
- **【原方案页继承但未核实】**
  - 原页提到 Windows VM 可提供完整数据库访问，但未评估 Windows VM 在 24/7 服务器上运行桌面微信的内存/图形开销、自动登录续期及虚拟机环境风控特征。
- **【工程推断与假设】**
  - 该路线**直接违反“保留日常 Mac 原生微信同时在线”硬约束**；即便用于单机部署，Windows VM 资源开销大且虚拟机特征较易触发异常登录校验，而 Linux 官方微信的只读解析工具生态仍处于高频变动期。
- **【未知与待验证项】**
  - 若未来微信开放“同一账号同时登录多台电脑端”，该路线（特别是 Linux 4.x + 开源只读解析）才值得重新评估；截至 2026-11-28 无公开证据表明微信有此计划。

---

### 3. WeChat Selkies

- **【本次核查的公开事实】**
  - [`nickrunning/wechat-selkies`](https://github.com/nickrunning/wechat-selkies) 非常活跃（4,582 Stars，MIT，截至 2026-11-28 当日仍有提交），将官方 Linux 微信（当前跟踪 `4.1.13.29`，支持 amd64/arm64）封装在 Ubuntu 26.04 + Selkies WebRTC Docker 容器中，并支持在浏览器远程使用。
  - 其 AI Agent 集成（见 [`skills/wechat-selkies/SKILL.md`](https://github.com/nickrunning/wechat-selkies/blob/master/skills/wechat-selkies/SKILL.md)）通过 `/api/pelorus/` HTTP Basic Auth 接口访问 X11 窗口与**辅助功能树（accessibility tree）**，执行 `look`/`click`/`type`/`key` 读取“当前窗口可见子项”，**本质仍是 UI 自动化，而非数据库级只读接口**。
  - 底层登录的是官方 Linux 微信，因此**依然抢占电脑端登录名额，会导致日常 Mac 原生微信下线**（或迫使日常改用浏览器里的远程界面）。
- **【原方案页继承但未核实】**
  - 原页已准确指出其需要改用远程界面且默认主要是 UI 接口；本次核查证实该判断在 2026-11-28 依然成立。
- **【工程推断与假设】**
  - 虽然理论上可在宿主机侧直接挂载 `./config:/config` 访问容器内 Linux 微信的 `xwechat_files/db_storage`，但依然绕不开**与日常 Mac 电脑端互斥**这一死结；仅作为网页远程办公工具非常优秀，不满足本项目约束。
- **【未知与待验证项】**
  - 容器内 Linux 微信长期 24/7 在线（配合其内置 `ENABLE_WECHAT_AUTO_LOGIN` 定时重启点击登录）是否会因固定容器指纹或自动点击触发风控，尚无大规模量化统计。

---

### 4. Waydroid 平板模式

- **【本次核查的公开事实】**
  - [`waydroid/waydroid`](https://github.com/waydroid/waydroid)（12.6k Stars，GPL-3.0，活跃维护至 2026-11-15）是在 Linux 上基于 LXC/binder 运行完整 Android 系统的容器方案，不支持原生 macOS。
  - 2026 年 8–11 月 Arch Linux CN 社区实测报告（[forum.archlinuxcn.org/t/topic/17077](https://forum.archlinuxcn.org/t/topic/17077)）显示：
    1. 在 x86_64 宿主机运行 ARM 微信时，使用 `libndk_translation` 会因 `Unknown fcntl command: 37`（`F_OFD_SETLK`）导致 `com.tencent.mm:support` 被杀，滑块验证无法弹出、登录一直转圈，必须切换至特定版本 `houdini` 转译层；
    2. Waydroid 默认网络对 Android 表现为有线以太网而非 Wi-Fi/蜂窝网，容易触发部分国内 App 连通性异常；
    3. 社区用户明确警告腾讯对虚拟机与模拟器登录微信的打击极严，即便能登录也面临高封号风险。
- **【原方案页继承但未核实】**
  - 原页标记为“平板登录和长期稳定性未验证，不优先用于主账号”。
- **【工程推断与假设】**
  - 在 Waydroid 中为了触发微信平板模式，往往还需要额外修改设备属性/分辨率或注入 Xposed 模块，叠加了“模拟器容器 + 伪装平板”双重高危风控特征，且运维极脆弱（内核 binder 依赖、转译层兼容、无硬件级隔离）。应明确淘汰。
- **【未知与待验证项】**
  - ARM64 Linux 宿主机（无需 ARM 转译层）下 Waydroid 微信登录稳定性未找到 2026 年可靠长期实测，但模拟器/容器检测风险依然存在。

---

### 5. 实体 iPad + 非越狱本地备份解析（原方案页首选，本次建议推翻）

- **【本次核查的公开事实】**
  - **三端同时在线**：官方明确支持 iPhone + Mac + 实体 iPad 同时登录同一微信号（[微信帮助中心](https://cs.help.wechat.com/hc/zh-cn/articles/11917231641103-WeChat-%E4%B8%BA%E4%BB%80%E4%B9%88%E6%8F%90%E7%A4%BA%E6%88%91%E7%9A%84%E8%B4%A6%E6%88%B7%E5%B7%B2%E5%9C%A8%E5%8F%A6%E5%A4%96%E4%B8%80%E5%8F%B0%E8%A3%85%E7%BD%AE%E7%99%BB%E5%85%A5)）。
  - **本地通信与备份工具现状**：[`doronz88/pymobiledevice3`](https://github.com/doronz88/pymobiledevice3)（3.1k Stars，2026-11-27 更新）与 [`libimobiledevice/libimobiledevice`](https://github.com/libimobiledevice/libimobiledevice)（8.4k Stars，2026-11-25 更新）持续活跃；`pymobiledevice3 backup2 backup` 支持增量备份、加密备份密码（`-p`）与 `--only-regex` 过滤（见 [pymobiledevice3 backup2 文档](https://doronz88.github.io/pymobiledevice3/latest/cli/backup2/)）。[`libimobiledevice/ifuse`](https://github.com/libimobiledevice/ifuse) 仅能挂载公开 AFC/开启 File Sharing 的 App 文档目录，**无法访问微信私有数据库目录**。
  - **阻断一：iOS/iPadOS 16.1+ 备份强制输密码（无法无人值守）**：自 iOS/iPadOS 16.1（修补 CVE-2022-32929）起，每次发起本地 `MobileBackup2` 备份（无论 USB 还是 Wi-Fi，无论 Finder、`idevicebackup2`、`pymobiledevice3` 还是 iMazing），iPad 都会在屏幕弹出设备锁屏密码输入框，3 分钟不输入即返回 `MBErrorDomain/208 Device locked` 失败（见 [libimobiledevice #1692](https://github.com/libimobiledevice/libimobiledevice/issues/1692)、[#1380](https://github.com/libimobiledevice/libimobiledevice/issues/1380)、[pymobiledevice3 #1076](https://github.com/doronz88/pymobiledevice3/issues/1076)、[iMazing 2026 指南](https://imazing.com/guides/how-to-backup-iphone-automatically)）。
  - **阻断二：iOS 微信 8.0.55+ ZSTD 自定义字典压缩导致备份大面积乱码**：
    - [`BlueMatthew/WechatExporter`](https://github.com/BlueMatthew/WechatExporter)（8.6k Stars，2026-11-22 仍有社区 PR 合并，但核心解析长期未适配新格式）在 [Issue #202](https://github.com/BlueMatthew/WechatExporter/issues/202) 与 [#218](https://github.com/BlueMatthew/WechatExporter/issues/218) 中被证实导出消息存在乱码，根因为 iOS 微信将部分消息以 WCDB Zstandard 压缩存储（`WCDB_CT_Message=2`，BLOB 以 `0x28b52ffd` 开头，需 `dictionary id 5`）。
    - MIT 开源 iOS 备份阅读器 [`chclt/oh-my-wechat`](https://github.com/chclt/oh-my-wechat) 在 README 明确标注已知问题：**“对于较新版本的微信客户端（大约 8.0.55 及以上），大部分数据无法解析”**（见 [TechMoon 2026-09 评测](https://techmoon.xyz/ohmywechat/)，当时 App Store 微信已至 8.0.78）。
    - 2026-05 取证研究（[VariableGHz: WeChat ZSTD Decompression Dictionary](https://variableghz.com/wechat-zstd-decompression-dictionary/)）确认，在 iOS 微信 8.0.73 中，解压字典 `MsgDict.zstd` 位于 `WeChat.app` 安装包根目录（且疑似加密/混淆），**标准逻辑 iTunes/Finder 备份根本不包含 `.app` 本体文件**，非越狱备份无法提取该字典。
  - **阻断三：iPadOS 后台冻结导致锁屏不落库**：iOS/iPadOS 微信切入后台并锁屏后，长连接会断开，锁屏收到的 APNs 推送通知并不会将完整消息写入本地 SQLite，必须前台打开微信后才拉取落库；且社区长期反馈 iPad 微信在多端并存时存在延迟高、长期不打开即漏消息的现象（见 [V2EX #1129035](https://www.v2ex.com/t/1129035)、[#854622](https://www.v2ex.com/t/854622)）。
- **【原方案页继承但未核实】**
  - 原页提到历史上 iOS 备份中 `MM.sqlite`、`message_*.sqlite`、`WCDB_Contact.sqlite` 为普通 SQLite，且担心“密码提示与新版数据库兼容”；本次核查证实这两项担心**已经变成现实阻断**。
- **【工程推断与假设】**
  - 即便采用极端折中（如：彻底移除闲置 iPad 的锁屏密码以尝试跳过备份密码弹窗 + 开启常亮/引导式访问把微信钉死在前台防止断连 + 定时 `pymobiledevice3` 备份），仍然**撞死在“iOS 微信 8.0.55+ ZSTD 自定义字典缺失导致新消息乱码”这堵墙上**，而且无锁屏密码的 iPad 物理安全风险高、高频整机/增量备份极伤闪存且延迟仍在分钟级。因此不再适合作为首选方案。
- **【未知与待验证项】**
  - 你手头那台闲置 iPad 的具体型号、iPadOS 版本及当前微信版本仍未知；
  - 若设备关闭锁屏密码（无 passcode）时，最新 iPadOS 18/26 是否完全不弹出备份授权框（仍需实机验证，但即便免弹窗也解不开 ZSTD 字典问题）；
  - 最新 iOS 微信 8.0.78+ 中被 ZSTD 自定义字典压缩的消息占比究竟是多少（纯短文本、长文本、群聊、XML 卡片分别受影响比例需单次实测确认）。

---

### 6. 实体 iPad + 越狱只读采集

- **【本次核查的公开事实】**
  - **2026-11 iPadOS 越狱硬件/版本窗口极窄**（见 [`opa334/Dopamine`](https://github.com/opa334/Dopamine/)、[palera1n 文档](https://docs.palera.in/installing-dopamine/)、[Next Jailbreak 2026-11 对比](https://nextjailbreak.com/dopamine-vs-palera1n-jailbreak-comparison/)）：
    - **Dopamine 3.0.13**（2026-11-03 发布，rootless 半完美越狱）：支持 arm64e（A14+/M 系列）仅限 **iOS/iPadOS 15.0–17.3.1**；支持 **A12/A13** 覆盖 15.0–18.7.1 与 26.0–26.0.1；支持 arm64（A8–A11）覆盖 15.0–18.7.1。**A14 及以上（含 M1–M4 iPad）若已升级至 iPadOS 17.4+，无公开越狱可用**。
    - **palera1n**（checkm8 硬件漏洞，半不完美越狱，重启需连电脑进 DFU）：仅限 **A8–A11 老设备**，且 A11 在 iOS 16+ 越狱态要求禁用锁屏密码。
    - Dopamine 在 iPadOS 16.7+（除 17.0 外）无 TrollStore 永久签名，需每 7 天续签越狱 App。
  - **越狱检测与账号风控**：现代国内大厂 iOS App（及微信）普遍具备多层越狱检测，涵盖 rootless 路径 `/var/jb`、`syscall`/`svc #0x80` 内联系统调用检测、URL Scheme 与文件系统属性探测（见 [2026-05 iOS 三层越狱检测分析](https://liam.page/2026/05/10/three-layer-defense-dissected/)；另见 [V2EX #1161389](https://www.v2ex.com/t/1161389) 2025-09 巨魔/侧载微信检测案例）。
  - **字典与数据保护**：越狱虽可拿到 `WeChat.app/MsgDict.zstd`，但 VariableGHz（2026-05）指出该字典文件本身呈现 16 字节对齐的加密/混淆特征，直接拿来解压并非开箱即用；此外 iOS Data Protection 在锁屏后仍会锁定高保护等级文件。
- **【原方案页继承但未核实】**
  - 闲置 iPad 型号与系统版本未知，故是否命中越狱窗口未知。
- **【工程推断与假设】**
  - 即使闲置 iPad 恰好落在可越狱窗口内，为了“只读聊天记录”而把主微信号放在一台存在越狱检测风控、需半完美/7 天重签维护、仍受 iPadOS 后台冻结约束且要解加密 `MsgDict.zstd` 的旧设备上，**投入产出比极低且风控不划算**。
- **【未知与待验证项】**
  - 闲置 iPad 的真实芯片型号与 iPadOS 版本；以及“仅越狱拉文件、不向微信注入任何 dylib”在最新版微信中的实际风控触发率（公开数据不足以量化）。

---

### 7. Root 安卓手机 + 平板登录（关键拆分：平板登录方式 vs 数据库只读访问）

原方案页已敏锐指出 Android 路线必须拆解为**两个独立问题**：“平板模式共存”与“数据库可靠读取”。本次核查揭示，这两个问题在 2026 年的证据态势**截然相反**：

#### （A）平板模式共存的公开事实（手机伪装 vs 真平板差异巨大）

- **【本次核查的公开事实】**
  - **安卓手机靠 Xposed/LSPosed Hook 微信伪装平板（高风险！）**：
    - [`rarnu/WeChatPad`](https://github.com/rarnu/WeChatPad)（436 Stars）：[Issues #14/#15/#17](https://github.com/rarnu/WeChatPad/issues)（2025-04 至 2025-09）及 [linux.do 2025-04 案例](https://linux.do/t/topic/557374) 均有用户报告**“只开了这一个模块被封号”**或提示“使用外挂/非官方客户端”。
    - [`Houvven/I-Am-Pad`](https://github.com/Houvven/I-Am-Pad)（424 Stars，最后更新 2026-10-24）：[Issues #17/#20/#40/#45](https://github.com/Houvven/I-Am-Pad/issues) 记录了内置模块被检外挂、8.0.56 平均每天被踢下线并要求人脸验证、模拟器半天报外挂等现象；社区反馈（[V2EX #1185130](https://www.v2ex.com/t/1185130)，2026-01）亦呈现分化——有人称稳定，也有人因模块/改机型配置失误导致两个账号被封。
    - `Slacker-LLC/wx-pad`（曾列于 [LSPosed 模块库 `cc.liujiale.wxpad`](https://modules.lsposed.org/module/cc.liujiale.wxpad/)，将手机伪装为 Lenovo TB-9707F 并 Hook 平板校验）：其 GitHub 仓库目前**已不可访问**。
    - 2026-10 新兴项目 [`yaping-pro/wx-tablet-mode`](https://github.com/yaping-pro/wx-tablet-mode) 与 [`yaping-pro/wx-pad-exporter`](https://github.com/yaping-pro/wx-pad-exporter)（仅 4–7 Stars）同样采用 Xposed/LSPosed 注入 `com.tencent.mm`（分别 Hook `inTabletEnv`/`checkloginaspad` 与 WCDB 插入事件），暴露在腾讯明确打击的 Xposed 进程注入红线下（见[微信安全中心外挂打击公告](https://mp.weixin.qq.com/s/0sha13ki-iTWi-SJu1EVIw)）。
  - **仅改系统 DPI（`wm density` 使 `smallestScreenWidthDp >= 600dp`）**：2025–2026 公开技术资料（[CSDN 2026-05](https://blog.csdn.net/weixin_30675247/article/details/96197878)）指出，改 DPI 会全局改变系统布局，且微信近年来结合 `inTabletEnv` 与服务端 `checkloginaspad` 校验设备特征，**单靠改 DPI 在很多普通手机/新 ROM 上已无法稳定触发平板登录**，仍常被迫叠加改机型或 Hook。
  - **对比：原生实体安卓平板 / 大折叠屏**：官方支持“平板和手机同时登录”，运行原版未修改微信 APK，**无需任何 Xposed/LSPosed 注入微信进程**（见 [vivo 官方说明](https://www.vivo.com.cn/service/questions/all?categoryId=155&questionId=1625)、[华为官方说明](https://consumer.huawei.com/cn/support/content/zh-cn16006339/)、[V2EX #1185130](https://www.v2ex.com/t/1185130) 三星 Fold 实测）。注意官方平板端不能反过来扫码授权登录电脑端，必须由主手机（iPhone）扫码授权登录 Mac 和平板，这完全符合你的使用习惯。

#### （B）Android 微信数据库只读访问的公开事实（2026 实证表现显著优于 iOS 备份）

- **【本次核查的公开事实】**
  - [`aaronyls/android-wechat-recovery`](https://github.com/aaronyls/android-wechat-recovery)（2026-08 创建，MIT，3 Stars，定位为数据库损坏恢复 Skill）：在其 [README](https://github.com/aaronyls/android-wechat-recovery/blob/main/README.md) 与 [`references/03-key-and-repair.md`](https://github.com/aaronyls/android-wechat-recovery/blob/main/references/03-key-and-repair.md) 中记录了在 **Xiaomi 17 Pro / 微信 8.0.76** 上对 3.1 GB `EnMicroMsg.db` 恢复约 151 万条聊天记录的实测；加密仍为 SQLCipher v1 兼容模式（`page_size=1024`、`kdf_iter=4000`、无 HMAC），密钥候选以 `MD5(IMEI_or_"1234567890ABCDEF" + uin)[:7]` 为主，UIN 取自 `shared_prefs/auth_info_key_prefs.xml`（`_auth_uin`，注意保留正负号）或 `system_config_prefs.xml`。
  - 独立取证文章（[CN-SEC 2026-09-14 实测](https://cn-sec.com/archives/5430084.html) 覆盖 **微信 8.0.69 / Android SDK 36**；[chaomixian 2025-12-21](https://blog.chaomixian.top/2025/12/21/%E5%AE%89%E5%8D%93%E5%BE%AE%E4%BF%A1%E5%8F%96%E8%AF%81%E5%AD%A6%E4%B9%A0/) 覆盖 **微信 8.0.66**）独立复现了完全一致的结论：Android 高版本不申请电话权限，微信普遍回落至固定占位串 `1234567890ABCDEF`，且**最新消息位于 `EnMicroMsg.db-wal`**，离线解密并回放 WAL 帧（需保持 header reserved=16 并在明文页上重算 WAL checksum）后即可得到完整标准 SQLite。
  - **公开证据中的分歧点（必须实测确认）**：一篇设计稿（[ChainlessChain 2026-05 设计文档](https://docs.chainlesschain.com/design/Adapter_WeChat_SQLCipher.html)）假设 Android 8.0+ 可能使用 Keystore 包装密钥并需 Frida hook，但该文档本身标注为“v0.1 设计稿，未执行”，而前述 8.0.66 / 8.0.69 / 8.0.76 三份实测均未遇到该情况。另外，暂未找到公开证据表明 Android `EnMicroMsg.db` 使用了像 iOS 8.0.55+ 那样的不可提取 `MsgDict.zstd` 字典（VariableGHz 明确称 “The Android APK does not include the library”），但仍需在你实际设备与微信版本上抽样验证所有消息类型。
- **【工程推断与假设】**
  - **不要在主号上用“Root 安卓手机 + Xposed 平板伪装”**；但**应该把你手头已有的可 Root 安卓手机作为 Phase 2 测试号验证平台**，只验证“外部 Root 一致性快照 + 离线解密 + WAL 回放”，验证通过后若决定上线主号，则升级为**新增路线 N1（实体可 Root 安卓平板 + 原生官方平板登录 + 零 Xposed 注入）**。
- **【未知与待验证项】**
  - 你手头闲置安卓手机的具体品牌、型号、Android 版本与微信最新版本（是否本身就是支持平板模式的折叠屏？）；
  - 目标设备上微信 8.0.78+ 在“平板副设备登录”模式下，`EnMicroMsg.db` 的密钥派生、WAL 一致性、群成员/撤回/图片/语音路径以及“仅 Root + DenyList 隐藏、不装 Xposed”的长期稳定性。

---

### 8. ANCS / 通知自动化

- **【本次核查的公开事实】**
  - [`pzmarzly/ancs4linux`](https://github.com/pzmarzly/ancs4linux)（296 Stars，Python）截至 2026-11-27 仍在维护，通过 BLE 接收 iOS/iPadOS ANCS 通知；[`robertklep/ancs2mqtt`](https://github.com/robertklep/ancs2mqtt)（4 Stars，ESP32）自 2022-04 起已停更。
  - 通知机制的固有缺陷未变：免打扰群/静音会话不弹通知、已在 iPhone/Mac 上读过的消息可能不推送、长文本被系统截断、不含图片/文件/语音/引用原文、无法回溯历史与撤回。
- **【原方案页继承但未核实】**
  - iPadOS 通知触发快捷指令在最新 iPadOS + 微信下的可靠性仍未验证。
- **【工程推断与假设】**
  - 仅适合作为“低延迟新消息提醒/触发器”的辅助层，**绝对不能替代数据库级数据源**。
- **【未知与待验证项】**
  - 若主方案本身能达到十秒级至分钟级快照增量，是否还有必要维护一套独立的 BLE/ANCS 链路（通常不需要，徒增运维面）。

---

### 9. Appium / WebDriverAgent（WDA）

- **【本次核查的公开事实】**
  - [`appium/WebDriverAgent`](https://github.com/appium/WebDriverAgent)（1,997 Stars，活跃至 2026-11-20）在 Linux 上现已可通过 `appium-ios-remotexpc` + 预装 WDA（`appium:usePreinstalledWDA: true`）支持 iOS 18+ 真机（见 [Appium XCUITest Non-macOS Hosts 官方指南](https://appium.github.io/appium-xcuitest-driver/latest/guides/non-macos-hosts/)、[DeviceFarmer STF 2026 Linux iOS 文档](https://cdn.jsdelivr.net/gh/devicefarmer/stf@master/docker/ios/README.md)）。
  - 但核心痛点依然无解：（1）必须用 Mac + Xcode 构建并签名 WDA；免费 Apple ID（Personal Team）描述文件**每 7 天过期**，需人工重签重装（或购买 $99/年开发者账号）；（2）**设备锁屏时无法操作实时界面**，必须常亮不锁屏；（3）本质仍是 UI 树/滚动截图抓历史，易因微信 UI 改版、虚拟列表回收、卡顿而漏读/错位。
- **【原方案页继承但未核实】**
  - 微信最新 iPadOS 界面的 Accessibility Tree 元素可读性与抗自动化特征未实测。
- **【工程推断与假设】**
  - 直接违背用户“UI 自动化读历史聊天可靠性不足”的明确约束，运维成本极高，应予淘汰。
- **【未知与待验证项】**
  - 无进一步投入验证的价值。

---

### 10. 第三方协议客户端（Wechaty / PadLocal / Gewechat / WeChatFerry / 闭源 iPad 协议等）

- **【本次核查的公开事实】**
  - **2025–2026 集中停更与封号潮**：
    - `Gewechat` 已于 2025 年 4 月底终止维护且无法登录（见 [AstrBot #1443](https://github.com/AstrBotDevs/AstrBot/issues/1443)）；
    - `WeChatFerry`（`lich0821/WeChatFerry`）已于 2025 年 6 月停止维护（见 [V2EX #1137352](https://www.v2ex.com/t/1137352)）；
    - `Wechaty` 默认 puppet 在 2025–2026 年存在大量“刚扫码即封号/限制登录 15 天”的实测反馈（见 [wechaty/wechaty #2804](https://github.com/wechaty/wechaty/issues/2804)）；付费 `PadLocal` 的官网与联系人在 2026-06 至 2026-10 均被用户反馈不可用/无回应（见 [wechaty/puppet-supports #764](https://github.com/wechaty/puppet-supports/issues/764)）；
    - 残存的闭源商业/灰产 iPad 协议服务（如各类 `wechatpadpro` / 需加 QQ 拿接口地址的 `wechat2ipad` 等）不仅直接对抗腾讯服务端协议校验、封号风险极高，而且**闭源二进制或第三方服务器会接触你的微信登录态与全部聊天明文**，构成不可接受的供应链与隐私风险。
- **【工程推断与假设】**
  - **一票否决，严禁用于主微信号**。
- **【未知与待验证项】**
  - 无任何必要验证。

---

### 11. 【不在原方案页中】2025–2026 新增与细分对比路线

为避免遗漏 2025–2026 年的新变化，以下 5 条路线**均明确不在原 Notion 方案页的对比列表中**，在此补充纳入评估：

#### N1. 实体可 Root 安卓平板（官方原生平板会话、免 Hook 微信）+ 外部只读快照（本次推荐主方案）
- **为什么原方案页没提**：原方案页把 Android 路线写成了手头已有的“Root 安卓手机 + 平板登录”，导致必须面对“手机伪装平板的 Xposed Hook 封号风险”。
- **核心改进**：将“平板登录合法性”与“Root 文件只读访问”彻底解耦——用**原生支持微信平板登录的实体安卓平板**（或大折叠屏）跑官方原版 APK，**完全不装 Xposed/LSPosed、不 Hook 微信进程、不修改 APK**，只用独立 Root 权限做外部文件系统只读快照与宿主机离线解密。
- **风险与未知项**：需确认目标二手平板可解锁 Bootloader（2025–2026 年部分国产厂商收紧解锁门槛，选型需提前核实，如可解锁的 Pixel Tablet / 旧款已解锁或易解锁的联想/小米/一加平板等），且仍需先用现有安卓手机+测试号验证新版 Android 微信数据库解密无阻断后再采购。

#### N2. 日常 Mac 原生微信 4.x + 本地只读 CLI + 定时增量同步至常驻 Mac mini/Linux（本次推荐备选方案）
- **与原页 `Mac + wx-cli` 的区别**：原页将其视为孤立单机工具；本方案将其升级为“日常 Mac 只做轻采集源，数据持续增量推送至常驻 Mac mini/Linux 的统一只读库”，从而在日常 Mac 休眠/外出时，WorkBuddy、Codex 等多 Agent 依然可以 24/7 查询**历史已同步数据**（只是在日常 Mac 离线期间看不到刚发出的最新消息，待日常 Mac 上线补齐）。
- **适用边界**：零新硬件、不碰移动端 Root，但牺牲离线期间的实时性，且承担桌面端提 key 与工具 DMCA 停更风险。

#### N3. 家中常驻 Mac mini 登录官方 Mac 微信 4.x + 本地只读 CLI（放弃日常 Mac 原生微信）
- **定位**：**违反硬约束 1（不保留日常 Mac 原生微信）**，仅当未来你愿意把日常 Mac 的微信使用改为“iPhone 为主 + 必要时远程桌面连 Mac mini”时才成立，不作主推荐。

#### N4. 微信 2025–2026 官方「聊天记录自动备份到电脑 / U 盘 / 移动硬盘」
- **【本次核查的公开事实】**：2025 年 7 月起微信官方灰度并逐步普及了新版聊天记录备份（见 [IT之家 2025-07 报道](https://www.ithome.com/0/865/769.htm)、[微信派官方说明](https://news.qq.com/rain/a/20250704A03GDH00)、[什么值得买 2026-10 实测汇总](https://post.smzdm.com/p/a26x7r0p/)），支持超 24 小时连接电脑/U 盘/移动硬盘时自动增量备份，并支持按会话、标签、时间段筛选。
- **局限**：官方明确强调备份采用**专有加密且绑定原备份设备**，不支持直连 NAS，也**不提供任何开放的明文或 SQLite 查询接口给 Agent**。
- **定位**：**零风控的合规灾备保底手段**，建议无论选哪条采集路线都顺手开启，但**不能替代 Agent 聊天数据源**。

#### N5. 独立副号入群 + 常驻 Mac mini / Linux 官方微信
- **定位**：如果某些工作群/信息群不涉及私聊，可用合规副号加群并在常驻宿主机登录桌面微信，将风险与主号彻底隔离；但它**完全无法覆盖主账号的私聊与未加副号的群聊**，不符合“同一个微信账号全量接入”的主目标，仅可作为局部高敏场景的补充。
