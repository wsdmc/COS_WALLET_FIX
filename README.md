# COS WALLET FIX 0.11.0

钱包修复。用于 OnePlus 13 的 ColorOS 钱包套件在 HyperOS / Android 17 移植系统中的兼容。

本版固定 OPPO 钱包模式，取代旧伴生的 NFC action / 开机切换脚本。固定默认支付钱包不等于把所有 NFC 标签交给钱包：支付宝、微信、银行、运营商的 NDEF/AAR 深链、前台调度和 HCE 继续走小米原有分发。

## 代码入口

- `HookEntry.kt`：LSP 入口；eSE 路由、选卡广播、动态 AID、RF profile/SAK/DH85、eID、锁屏会话、系统设置页和小米快捷入口兼容。
- `FixedWalletPolicy.kt`：替代伴生 OPPO 模式；默认支付、真实 WALLET 角色、eSE 和标签偏好；仅维护机主用户 0，不跨用户复制卡状态。
- `WalletRuntimePermissions.kt`：钱包套件后台唤起 AppOp、ColorOS 选卡广播权限的持久配置。系统框架开机运行；Settings 进程提供一次性的热更新补充入口。
- `WalletCapabilityCompat.kt`：较完整的 NFC/MIFARE/OMAPI/UICC 能力声明、OPlus FeatureConfig 方法适配和钱包客户端 eSE 权限名称兼容。
- `app/src/main/assets/oplus-fwk.jar`：必要的 OPlus framework 随包提供；优先复用 ROM 上可用的版本。

显示名为 `COS WALLET FIX`，简介为“钱包修复”。类、配置项及线程采用用途命名，无第三方设置页面或品牌前缀。

## 0.10.0 为什么仍需要伴生

1. `compat_enabled=0` 会使旧 LSP 提前退出；它仍遵循伴生的双模式开关。
2. 旧支付配置只在 NFC 启动/开启等少量时点补齐，未覆盖设置变化、相关 APK 更新、角色变化和标签偏好变化。
3. 本机 A17 的 `setDefaultServiceForCategoryChecked()` 直接行为只是写 Secure 支付组件；WALLET 角色还受独立观察者管理。写入成功并不证明角色已经最终一致。
4. 旧版没有搬入伴生的 extended 标签名单和后台唤起、选卡广播权限配置。
5. 旧版默认支付刷新标志只记录“尝试过”，服务缓存未就绪时也可能不再重试。

新版在 NFC 服务内使用具名 API，不再依赖 `service call nfc 37` 这种会随系统变动的 Binder 序号。更新单持有者 WALLET 角色时直接 add/replace，不先 clear，避免瞬间没有默认钱包。

## 从 sysystem 核对的全链路

样本为 `E:/MIO/sysystem` 的 OnePlus 13T 方案；反编译产物位于 `analysis/sysystem_mitsuha_payload_jadx` 和同名 smali 目录。当前手机为 OnePlus 13、Android 17、FinShell 5.44.9；对方的 13T 项目号/型号和 5.47 钱包混淆类不能直接当成本机配置。

| 环节 | sysystem 的实现 | 本项目处理 |
| --- | --- | --- |
| NFC 服务启动 | 为 Nfc_st 创建 `/dev/st21nfc` 到 NXP 节点的别名；屏蔽 `mi_nfc` 注册，补假 MiNfcAdapter | 本机 XMNfcNci 和真实 `mi_nfc` 正常，保留原实现 |
| 能力判断 | ColorOsNfcHooks/WalletHooks/OplusFeatureConfigManager 扩展 NFC、MIFARE、HCE、OMAPI、UICC 等判断 | 新增钱包进程内的较完整声明和 OPlus FeatureConfig 多方法兼容；不存在的 SET_CONFIG 仍走既有广播路径 |
| 默认钱包 | 写 Secure 默认组件、前台优先和 multise；延迟 10 秒刷新 AID | 新版维护真实角色、支付组件、Global multise，按事件补齐；继续使用既有路由重建队列 |
| 标签读卡/碰一下 | 所读 Hook 中未找到对应伴生 extended 名单的完整维护，也未找到替代 Xiaomi NDEF 分发的实现 | 搬入伴生已验证名单；保留 Xiaomi NDEF/AAR、Reader Mode、前台调度、HCE 和原生 TECH chooser |
| Off-host / eSE 路由 | ApduServiceInfo 解析/getter 兜底为 eSE1；把路由映射表中的 01 改成 C0 | 保留本项目对 eSE 数组、双向映射、多个缓存和协议/技术默认路由的完整修正 |
| 选卡、录入后新卡 | 在所读内嵌 Hook 中未发现完整 UPDATE_CITY_CONFIG / ENTER_SWIPE_PAGE 消费及动态选卡 AID/RF 管理 | 保留本项目的动态卡型/AID/参数索引；不绑定某张卡 |
| 加密门卡 RF | 未发现等价的 RF profile → DH85 → SAK → 提交状态链 | 保留本项目状态机；补充 A17 SAK 写入及已达目标的读回判断 |
| OMAPI/CPLC | SecureElementHooks 对多个钱包包直接构造无 APDU filter 的 ChannelAccess | 保留本项目已有签名范围内的服务兼容；新增客户端厂商权限别名。钱包声明通过不替代真实 SE 通道访问结果 |
| eID | 通用钱包与厂商桥接兼容 | 保留本项目的 OPlus eID HAL 声明兼容、服务选择、动态 AID 和切卡提示；不覆盖系统 SecureElement.apk |
| 框架依赖 | 钱包旁放 framework jar，另有类桥和 stub | 本项目 0.10.0 已支持 ROM jar + 随模块嵌入 jar，继续使用 |
| 电源键/快捷入口 | Hook SystemUI 和 SecurityCore，重命名/显示设置项，直接启动刷卡页 | 保留已工作的 Mi TSM 快捷入口重定向及锁屏会话连续性；不增加额外设置页 |
| NFC 卡住恢复 | 13T 专用，拦截省电/NightGuard；5 秒间隔有限检查，异常时最多重启 NFC 进程两次 | 本机未证实需要该 ST/NXP 补丁，不引入进程重启 watchdog |
| 钱包崩溃/序列化 | Hidden API 回调处理、Protostuff converter/morph、支付渠道列表兜底，另有吞掉后台未捕获异常的处理 | 对应 5.47 具体类；本机未证明这些问题存在，不整体替换正常 converter 或吞掉所有后台异常 |
| 请求身份/版本 | 13T 型号/OTA、OS 版本及 transit 请求头处理 | 保留本机 OnePlus 13 型号 PJZ110 和已有兼容；不套用 13T 身份 |

以上是对已发现相关实现的逐项静态核对，不等于对方所有 ROM 二进制都已逐字节证明没有其他修改。

## Android 17 实机发现和修复

- **multise 存储位置**：sysystem 还尝试写 `Settings.System.nfc_multise_active`，本机实测遭 SettingsProvider 拒绝。新版按伴生只写 Global；钱包通过已有读取兼容得到状态，避免一次镜像写入失败中断剩余配置。
- **SAK 写入门槛**：本机 `Feature.isRFCustomEnabled()` 取 `ro.vendor.nfc.customRF`，缺省为 false；`sendRFConfig()` 会直接返回 3。新版先读回判断寄存器是否已经符合目标，避免把不必要的写入失败报成恢复失败；确需写入且被该门槛拦截时，只对 A11B 使用同样的原生 CORE_SET 包，检查响应并读回验证，不打开小米整套自动 RF 配置。
- 原来“RF restore incomplete”已在本轮热重载变为“restored exact pre-access-card RF state”。本轮当前寄存器已符合快照，覆盖的是读回/恢复完成分支；新的实际 SAK 改写分支还需切入相应门卡测试。

## 默认策略

机主用户默认 WALLET 为 `com.finshell.wallet`，支付服务为 `com.nearme.wallet.nfc.CardService`，off-host 为 `eSE1`，multise 为 `Embedded SE`，`nfc_payment_foreground=1`。

标签开启名单：FinShell、支付宝、微信、招商银行、中国移动云盘、中国移动。其余已在旧伴生明确关闭的包沿用原值；未列出的包保持系统规则。NDEF/AAR 深链与前台 HCE 不被改写成钱包。

调度采用 ContentObserver、系统广播及 NFC 原有回调；350 ms 合并重复配置事件，值不同才写；只有一次 20 秒启动收尾和有限角色请求，无周期轮询、常驻 shell、WakeLock 或日志采集器。NFC 关闭时也能补设置，不临时强制开关 NFC。只修标签偏好不再触发 RF/路由重建，避免打断前台碰一下。

防冲突上限：15 秒内实际修改达到 6 轮时，停止本轮自动修复并取消待执行任务；没有计时恢复或循环重试，只等下一次解锁、NFC 开启、服务启动或相关 APK 安装更新重新检查。防止其他模块持续写回相反配置引发互相修改。正常读取已一致的配置不计入修复次数。

## 使用与固化

安装 APK，在 LSP 启用推荐作用域（新增 `android` 系统框架，其余为 NFC、SecureElement、设置、钱包/TAS、银联、eID、Mi TSM）。本次已通过手机 Vector 官方 CLI 追加 `android/0`。

热更新只重启 NFC/设置进程即可验证核心策略；系统框架内的开机权限 Hook 要等下一次正常开机加载。不要为此软重启系统。旧 action 不再是运行依赖；新 LSP 会纠正它写入的旧双模式设置。

LSP 不能代替 SELinux 和底层 HAL。伴生含 `platform_app` / `platform_app_36` 到 `hal_eid_client` 等规则；若将来完全删除伴生，需要把相关规则随 ROM 固化。此轮没有删除伴生、修改它的配置/脚本或替换 SecureElement。

## 验证与边界

本轮通过离线 release 构建、lintVital、原签名一致性、设备安装及热重载。`analysis/wallet_action_free_20260906/verify-policy.ps1` 实际改变配置后检查自动恢复，最终构建的结果在同目录 `verification-final.txt`。

实机通过：角色/组件/前台优先/旧关闭标志恢复，支付宝与微信标签偏好恢复，银行运营商名单保持开启，NFC OFF 时修复而不强制开启，重新开启后 ISO-DEP/A/B 路由为 C0，boot ID 不变。另验证 GMS 抢占角色后重新请求 OPPO 成功，钱包后台唤起 AppOp 被重置后由 LSP 的 Settings 热更新入口补回。

防冲突实测也通过（`verify-conflict-limit.ps1` / `verification-conflict.txt`）：连续反向改写达到上限后停止纠正；下一次 NFC ON 恢复修复。此前空闲观察 140 秒，当前 NFC 进程的模块日志计数保持 42 条，没有持续补配置或路由提交；这是无循环执行的观察证据，不宣称实测耗电绝对为零。

这证明本次配置控制面可以离开伴生脚本运行；不把状态检查写成门禁/公交/银行/eID 终端交易成功。真实门卡 SAK 切换、新卡录入、支付与会员碰一下仍需现场回归。系统框架开机入口本轮未重启验证。

## 构建

使用 JDK 17、Android SDK 36、仓库 Gradle wrapper：`gradlew.bat :app:assembleRelease --offline --no-daemon`。配置 SDK 路径使用本机 `local.properties` 或环境变量。生成的 unsigned APK 需用你自己的原签名密钥签名；源码包不包含私钥、`.gradle`、`app/build` 或历史 `coloros_wallet_compat.7z`。
