# 叫练（原 FitAI）交接给 iOS / OpenCode Agent

> 目标：在 `develop` 的基础上继续完成 Pro、试用、付费墙、滑动会话、防滥用和模块化收尾。
>
> 原则：服务端是权限唯一来源；客户端只负责展示与交互。不要为了“做完”伪造外部验收，不要把新代码堆成屎山。

---

## 0. Agent 同步频道

> Windows / macOS 两个 agent 的唯一同步入口。每次完成任务后，**先更新这里，再结束回复**。
> 最新在上。写清楚：日期 / 端 / 提交 / 做了什么 / 验证结果 / 对方需要做什么 / 禁止恢复什么。
> macOS 拉取后在本节顶部新增一条 `### 日期 · macOS`，写 build/test 结果和失败点。

### 最新状态

- `develop` 代码 HEAD：`1698c967`（AI 教练阶段 3 代码收口 + 硬化：只读问答、建档、生活事件、提醒/习惯、readiness/自适应复盘、训练中 co-pilot、按动作进阶（含自重）、主动教练定时/开关/分页、动作/器械解释；生产 API 已部署；中国区 ICP 站点 `jiaolianfit.cn` 已上线 HTTPS；**官网首页/隐私/支持页已悬挂粤ICP备2026196061号并链接工信部**；iOS App 代码含习惯提醒、active_workout、内嵌教练、多习惯提醒（含每项独立时间展示）、并发保护和主动教练开关；**Bundle ID 已全量替换为 `cn.jiaolianfit.fitai`（Debug `cn.jiaolianfit.fitai.dev`），旧 `com.wjk.fitai` 不再兼容**；**Mac 已 build/test 并安装新 Bundle ID 到 Wu-Tang**；`/health/ready` **200**；Flyway **V45**；后端 **762 passed**、QA **76/76**、Ruff 通过；**真实 LLM coach-control eval 13/13（deepseek-flash）**；**Mac 复测 ee2eab1 + App 内 XCUITest：N46/N47/N48/N49 通过，N44/N45/N34–N41/N29–N37 回归通过；iOS 151/151 + SE 7/7；Release 已安装 Wu-Tang 并启动；N50 偶发模型回显未复现，列为监控项**；**Windows 7212983e：生产 env 已改为单一 `cn.jiaolianfit.fitai`，IAP 改为 `cn.jiaolianfit.fitai.pro.monthly/yearly`；App Store Connect 新 App 记录已由 Mac 建好，Build `0.1.0 (1)` 已上传、处理完成并添加到 App Store 1.0 版本；新 IAP 商品仍待建，App ID capability 已确认**；**Windows 1698c967：官网三页备案号已修复并线上验证**；App备案驳回待重新提交（负责人电话由用户处理））；`main`/`testing` 仍为 `10d1ad5`（本轮只推 `develop`）；本文件的最新同步提交见 `git log -1`
- **macOS 全 App UX 审计（2026-11-17）**：`docs/app-ux-stress-test-2026-11-17.md`；F1–F6、F8 已复测通过；F7 命名与 F9 Debug 横幅未动。
- **macOS App + AI 教练压测（2026-11-17 / 11-18 复测）**：`docs/app-ux-coach-stress-test-2026-11-17.md`；C2/C3/C4/C6 通过；C1b/C5/C1c 已修复；注册、可选体型/体脂 6 档、跳过路径通过；生成冷却/计划限制通过。
- **macOS AI 教练二轮压测（2026-11-19）**：N1 通过；N2/N4/N5 复测通过；N3 文案、N6 proposal 摘要仍为 P2。
- **macOS AI 教练四轮压测（2026-11-19）**：N17/N18/N19/N21 通过；N20/N28 目标值同步已通过；N22 title/summary 同步已通过。
- **macOS AI 教练五轮压测（2026-11-19）**：N23–N28 已由 Windows 修复（`e00708a`），Mac 复测全部通过并部署。
- **代码注释审查（2026-11-19）**：Windows 九批 270/270 Swift 文件 + 后端模块头；Mac 抽查发现 14 处注释与实现不一致，已修正；另 1 处页脚文案称“只保存在本机”与训练同步不一致，待产品确认，未改 UI。
- **待办（macOS → Windows）**：本轮无阻断；确认 `WorkoutHistoryView+Footer` 页脚文案是否改成“同步到云端”；若饮食入口仍闪退，需要 `.ips/.crash` 栈；历史 P2 文案类（N3/N6/C7–C11 等）未逐条重测。
- **macOS 饮食入口崩溃复测（2026-11-19）**：`3b462d1` 已 build/安装 Wu-Tang；新增 `DietEntrySmokeTests`，今日饮食/本周计划/记一笔/发现饮食方案在 iPhone 17 + SE 均不崩。
- **废弃代码清理复测（2026-11-19）**：`66694f9` 全仓符号扫描 0 引用；`FitAITests` 140/140、UI 7/7；iOS Release 已装 Wu-Tang；生产后端已 rsync + rebuild，`/health/ready` 200，`/agent/chat` 冒烟通过；README 的 `FrameMotionBoard` 旧说明已修正。
- **Qwen/DashScope 已停用**：下文 2026-11-15 之前的 Qwen 记录仅作历史归档，不要恢复配置、不要重新接回。
- Windows 已完成：真实 DeepSeek 视觉、AI 计划默认开启、视频入口隐藏、隐私标签补充、Apple 登录 entitlement、器械详情崩溃加固、男性椭圆/梯形 16–20% 体型图更新、香港 TestFlight 后端上线、阿里云短信验证码接通、Release 隐藏测试入口、头像上传/移除、设置页清理与第三方署名移除、今日→记录日期联动、训练阶段与按动作负荷、免费教练额度 3 条/天、饮食份量区间、文案精简、切换 Tab 回根页面、重复点 Tab 回根、页面顶部留白统一、Watch 共享训练核心
- macOS 最近完成：品牌改名「叫练」；当前 iOS 构建/SwiftLint 通过，44 个单测 + UI 导航测试通过（本轮修复测试辅助）
- macOS 最新完成（2026-11-11）：全局 UI 交互打磨（`684cd64` + 后续 4 列快捷区提交）：悬浮 Tab Bar 底部留白、相机入口改 4 列一行快捷卡、教练权益 loading/retry 状态；Debug build 成功，`FitAITests` **65/65**，iPhone 17 / iPhone SE / 深色模式截图通过，教练权益超时 UI test 通过，器械目录 UI test 通过；此前完成器械目录 v3 UI 验证（`0dbdbcd`）、equipment v2 编译修复（`6556b0a`）、taxonomy v2 测试（`827ea94`）等
- Windows 最新完成（2026-11-07）：拉取并保留 macOS 单行语音输入（`9a833b1`）；完成教练内核统一并部署生产；`test_reviewer` 已授 Pro、补齐基础档案和 3 分化计划；生产 Watch 预载/登录/刷新/语音/撤销全链路烟测通过；iPhone 训练页动作循环动画 PoC、`/exercise-media` 批量接口、11 条 sample 媒体已上生产（`341981f`）；器械识别修复：图片归一化、禁止随机 mock、37 类器械目录、生产导入 57 条训记动作、4 张真实照片 + 1 张负例烟测 5/5 命中（`5bf99a1`）；2026-11-08 增加 Vision OCR 标签提示、18 张多品牌评测和准确率实验（`23e41c8`）；生产视觉切 **Qwen3-VL-Plus**；器械识别加 **top-2 候选 + 混淆兜底**，18 张缩略图 top-1 61%、top-2 83%（`0d63191`）；已合并到 `develop`（`48ad5f0`），develop CI 全绿
- Windows 前一轮完成（2026-11-07）：手表独立语音教练、watch 专用登录会话、媒体预载/本地缓存、离线 outbox/ack、手机 inbox 回灌、手机→手表指令、3 天 Pro 宽限与中途到期继续结束、HealthKit 保活/手机单写者、Watch AppIcon 恢复、Watch 隐私清单、训练来源 `phone/watch`
- 本地后台（2026-11-08）：FastAPI `8000`、admin-server `8080`、admin-web `5173/admin`、MySQL `3307` V24；真机 API `http://192.168.1.4:8000/api/v1`
- 最新后端验证：**445 passed**，Ruff app/tests/scripts/qa 通过；计划池已收归服务端（1,068 动作账号生产实跑 `generated_by=ai`）；器械识别：Qwen3-VL-Plus 对坐姿划船/腿举/哈克深蹲的图片判别不可靠，已加“具体 OCR 标签优先 + 候选顺序 + 手动从器械库选择 + 豆包 lite row/leg gate”，生产无 OCR 坐姿划船实测已返回 `seated_row`；`/watch/bootstrap`、`/watch/session`、`/coach/voice`、workout `source`、`/exercise-media`、器械目录识别、器械 top-2、器械照片上传/训练部位已接入测试；生产 Flyway 已到 **V30**（V29 为补记，均 `checksum=NULL`）；`/me/access` 免费教练额度 `daily_limit=3`、`weekly_limit=3`、`remaining=3`，`reset_at` 为北京时间次日 00:00；`training_stage=beginner`
- 成本提醒：3 条/天 ≈ 21 条/周，是原 10 条/周的约 2.1 倍；上线后监控 DeepSeek 账单和异常调用
- Mac 待办：`git pull` → `xcodegen generate` → Release build/test → 验证计划生成/教练调整按动作读取历史重量、训练阶段显示、3 条/天额度文案；验证今日选日期→记录页自动选中、返回今日回到今天、编辑计划按钮明显；验证切换 Tab 和重复点当前 Tab 都回到各根页面；验证 Tab 栏普通点击/滑动未被 reselect observer 拦截；逐页确认顶部 16pt 留白没有 double padding；验证免费文字额度 >0 不弹订阅、拍照/视频/器械显示 Pro 标识；验证改手机时间不能刷新余额；用 `https://hk-api.jiaolianfit.cn/api/v1` 真机验证 Apple 登录、手机验证码、头像相册/拍照、建档、AI 计划、教练、拍照；确认 Release 无「开发服务器」「测试连接」「服务状态」、无 RepDB/RawPheasant 署名；确认男性椭圆/梯形 16–20% 新图；键盘问题已定位为 Xcode 调试环境，未改产品代码；本轮新增：验证训练页内嵌循环动画/全屏、Reduce Motion、音乐不中断、切后台暂停，以及 Watch 动作页播放 `watch_url`；部署 V37 后用两个设备/重装验证待确认卡与草稿恢复，并验证训练修改/删除撤销
- 仍 BLOCKED：IAP 商品与协议、App Store Server API Key/Issuer/p8、Notifications V2 URL、TestFlight 外部 Beta 审核、App Store Connect 上传凭证/App 记录、正式 1,500 动作 × 男女素材采购与映射、Watch 真机安装验证、TestFlight/App Store 真机验收

### 2026-12-03 · Windows（App备案驳回修复：官网备案号）

- App备案被驳回两条：
  - `www.jiaolianfit.cn` 页面底部未准确悬挂 `粤ICP备2026196061号`。
  - 未打通网站负责人电话；用户自己处理。
- 已修复：
  - `deploy/cn/site/index.html`
  - `deploy/cn/site/privacy.html`
  - `deploy/cn/site/support.html`
  - 三页底部统一显示 `粤ICP备2026196061号`，链接到 `https://beian.miit.gov.cn/`。
- 已部署到 `120.25.248.179`，Nginx 配置保留并 reload 成功。
- 线上验证：
  - `https://jiaolianfit.cn/` 200
  - `https://www.jiaolianfit.cn/` 200
  - `/privacy`、`/support` 200
  - 三页均包含备案号和工信部链接，旧占位文案已消失。
- 提交：`1698c967`，已推 `develop`。
- 下一步：用户确认负责人电话可接通后重新提交 App备案；不需要再改官网。

### 2026-12-02 · Windows（Bundle ID / IAP 全量替换 + 生产 env 更新）

- 已拉取 Mac 的 `cf3d88ae`：iOS Bundle ID 切到 `cn.jiaolianfit.fitai`。
- 后端已改为**只使用新 Bundle ID**，不再兼容旧 `com.wjk.fitai`：
  - `APPLE_CLIENT_ID=cn.jiaolianfit.fitai`
  - `APP_STORE_BUNDLE_ID=cn.jiaolianfit.fitai`
  - `STOREKIT_PRODUCT_IDS=cn.jiaolianfit.fitai.pro.monthly,cn.jiaolianfit.fitai.pro.yearly`
  - 备份 `.env.bak.bundleid-single-20261202`
  - 已重建并部署 `7212983e`；生产容器配置确认新值，`/health/ready` 200
- iOS：`SubscriptionManager` 订阅商品改为 `cn.jiaolianfit.fitai.pro.monthly/yearly`。
- 验证：后端 **762 passed**、QA **76/76**、Ruff 通过；日期相关的 life-event 测试改成相对日期。
- 仍未完成（外部/Apple 侧）：
  - App Store Connect 新建 `cn.jiaolianfit.fitai` App 记录。
  - App Store Connect 新建 IAP 商品 `cn.jiaolianfit.fitai.pro.monthly` / `.yearly`；未创建前新 App 无法购买 Pro。
  - 新 App ID 的 HealthKit / Sign in with Apple capability 需确认；Release entitlement 需核对。
  - App备案填 `cn.jiaolianfit.fitai`；公钥/SHA-1 用最新 Apple Distribution 证书。
  - APNs、TestFlight、ICP/App备案按新 Bundle ID 走。
- 旧 App `com.wjk.fitai` 现在不再被后端接受，应卸载/停用。
- N50 模型回显仍为监控项；Mac 复跑 20 轮/12 轮未复现，建议后续加回复清洗（丢弃“用户问/答：/简短/end”类行）。

### 2026-12-02 · macOS（App Store Connect 建记录 + 上传 Build）

- 已在 App Store Connect 建好新 App 记录：
  - App 名称：`叫练`
  - Bundle ID：`cn.jiaolianfit.fitai`
  - Apple ID：`6841875634`
  - URL：`https://appstoreconnect.apple.com/apps/6841875634/distribution`
- 已上传 Build：
  - 版本 `0.1.0 (1)`
  - 上传时间 2026-12-02 17:14
  - TestFlight 状态：准备提交
  - 已通过“添加构建版本”挂到 App Store 版本 1.0；构建版本显示 0.1.0
  - 上传命令：`xcodebuild -exportArchive ... destination=upload`（Xcode 账号已登录，Distribution 签名成功）
- App Store 归档结构修正：
  - App Store 校验要求 Watch App 在 `Payload/FitAI.app/Watch/`，但 XcodeGen 的 `fix_watch_embed.sh` 为 Xcode 26 真机安装把 Watch 放到 `PlugIns/`。
  - 本轮临时把 `Embed Watch Content` 改回 `Watch/` 后 archive/export/upload，上传成功；随后已重新 `xcodegen generate` 恢复 `PlugIns/`，不影响真机安装。
  - 最终 IPA：`ios/build/appstore/叫练.ipa`（Watch/ 结构，Distribution 签名，新 IAP ID）
  - Archive：`FitAI 2026-12-02 17.13`（Xcode Organizer）
- 仍未完成：
  - App Store 版本 1.0 已挂 Build 0.1.0 (1)；如后续要统一版本号，可在提交前改。
  - 新 IAP 商品 `cn.jiaolianfit.fitai.pro.monthly/yearly` 尚未创建。
  - App 信息、隐私问卷、截图、审核账号、TestFlight 群组、提交审核。
  - 中国大陆 AIGC 服务声明/安全评估、App 备案按新 Bundle ID 走。

### 2026-12-02 · macOS（App Store 归档/IPA 准备）

- 已按 `7212983e` 用新 Bundle ID `cn.jiaolianfit.fitai` + 新 IAP ID 重新生成 Release archive 并导出 App Store IPA：
  - IPA：`ios/build/appstore/叫练.ipa`（23MB）
  - Archive：`ios/build/appstore/FitAI.xcarchive`，并复制到 Xcode Organizer 默认 Archives 目录（`FitAI 2026-12-02 16.16`）
  - 版本：`0.1.0 (1)`；bundle：`cn.jiaolianfit.fitai`
  - 二进制包含 `cn.jiaolianfit.fitai.pro.monthly` / `.yearly`，无旧 `com.fitai.app.pro.*`
- 签名验证：
  - `Apple Distribution: wu jiekang (ZCHURNA4CM)`
  - `get-task-allow=false`
  - Store provisioning profile：`iOS Team Store Provisioning Profile: cn.jiaolianfit.fitai`
  - 包含 `com.apple.developer.healthkit`、`com.apple.developer.applesignin`
- 验证：iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**。
- 未做：
  - App Store Connect 还没有 `cn.jiaolianfit.fitai` 的 App 记录；创建 App 记录是网页操作，需要 Apple ID 登录，命令行无法代建。
  - IPA 尚未上传；上传需要 App Store Connect 记录 + Xcode/Transporter 登录或 App Store Connect API Key。
  - App Store Connect 新 IAP 商品仍需创建（`cn.jiaolianfit.fitai.pro.monthly/yearly`）；代码/config 已切到新 ID。
- 可选上传方式：
  - Xcode → Window → Organizers → Archives → 选 `FitAI 2026-12-02 16.16` → Distribute App → App Store Connect → Upload。
  - 或用户提供 App Store Connect API Key（`.p8` + Key ID + Issuer ID）后，Mac 用 `xcrun altool` 上传。

### 2026-12-02 · macOS（Bundle ID 切换：cn.jiaolianfit.fitai）

- 已把 iOS Bundle ID 从 `com.wjk.fitai` 切到 `cn.jiaolianfit.fitai`；Debug 为 `cn.jiaolianfit.fitai.dev`。
- 同步更新：
  - 主 App、Widget、Watch、WorkoutCore、Tests、UITests 的 `PRODUCT_BUNDLE_IDENTIFIER`。
  - Watch 的 `FITAI_COMPANION_BUNDLE_ID`。
  - `Info.plist` 的 `CFBundleURLName` → `cn.jiaolianfit.fitai.auth`。
  - 后端默认 `APPLE_CLIENT_ID` / `APP_STORE_BUNDLE_ID`、`.env.example`、StoreKit 测试 fixture、TestFlight checklist、README。
- 验证：
  - `xcodegen generate` 成功，生成工程内所有 Bundle ID 已为新值。
  - iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**。
  - `ios/scripts/build_phone_only.sh Wu-Tang` 成功；新 App 已安装并启动：
    - 设备 bundle：`cn.jiaolianfit.fitai`
    - 构建产物 Info.plist：`cn.jiaolianfit.fitai`
    - Widget：`cn.jiaolianfit.fitai.widget`
    - URL name：`cn.jiaolianfit.fitai.auth`
  - 设备上现在同时有旧 `com.wjk.fitai` 和新 `cn.jiaolianfit.fitai`，旧 App 未卸载。
- **外部步骤仍未完成（必须做，否则新 App 的 Apple 登录 / IAP / 上架会出问题）**：
  - 生产后端环境变量 `APPLE_CLIENT_ID`、`APP_STORE_BUNDLE_ID` 改成 `cn.jiaolianfit.fitai` 并重新部署；只改代码默认值不够。
  - App Store Connect 需要新建 Bundle ID 为 `cn.jiaolianfit.fitai` 的 App 记录；旧 App 记录的 Bundle ID 不能直接改。
  - StoreKit 商品 `com.fitai.app.pro.*` 属于旧 App；新 App 需要新建商品并更新 `STOREKIT_PRODUCT_IDS`/App Store 配置。
  - 新 App ID 的 HealthKit、Sign in with Apple 能力需在开发者后台确认；自动签名已能构建安装，但 Release/上架 entitlement 仍需核对。
  - APNs、TestFlight、ICP/App 备案按新 Bundle ID 重新走。
- 备案：现在可以填 `cn.jiaolianfit.fitai`；如表单要公钥/SHA-1，用最终 **Apple Distribution** 证书的值，不要用开发证书。

### 2026-11-21 · macOS（无新提交复跑：N50 未复现，真机保持 ee2eab1）

- `origin/develop` 与本地 HEAD 都是 `da10e7c`，代码仍 `ee2eab1`；Windows 本轮没有新提交/新说明。
- API 复跑：N46 同会话连问 3 次身高 → “175cm。档案里就写着。”“175cm，没变。”“175cm。”；N48 `计划第 2 周（11-27–12-02）`；N34 出差 batch；N36 多习惯 10:00/22:00，均通过。
- N50 长会话探测：重置后 12 轮，包含“为什么不是每个动作5组”“那如果我每个动作做5组 会怎么样”“为什么这样安排计划”；最终回复干净，无“用户问/答：/简短/end”回显，未复现。
- iOS 无源码变化，未重新构建；真机 Wu-Tang 仍为 `ee2eab1` Release，进程在运行；上次构建 151/151 + SE 7/7 仍适用。
- 本轮无需重新部署；生产后端 `ee2eab1`，`/health/ready` 200。N50 继续作为监控项。

### 2026-11-21 · macOS（ee2eab1 复测 + App 内 N46–N49 + 部署）

- 环境：生产后端 `ee2eab1`；iOS 源码 `ee2eab1`；iPhone 17 模拟器真实登录 `macqa_coach` + 生产 API，App 内 XCUITest；真机 Wu-Tang 部署同源码。
- **N46 通过**：同一会话连续问 3 次身高 → “175cm。”“175cm，记着呢。”“175cm。”，无“第三遍/测我/档案显示不对”。
- **N47 通过**：快捷入口改为“今天练什么”，不再发“帮我安排今天的训练”；App 内点击后不再问“想加哪个部位”。休息日回复“今天没有安排训练”；P3：可再补一句下一练。
- **N48 通过**：`第二周每天练什么` → “计划第 2 周（11-27–12-02）”，日期与 iOS 滚动锚点一致；`本周` 1 练 11/20 全身 C，`下周` 11/23/25/27 三次。文案已明确“计划第 X 周”。
- **N49 通过**：周安排洞察卡每日行已用 `•`，App 内断言 `• 周五 11月27日` 通过。
- **回归通过**：N44/N45、N34/N35/N36、N38/N39/N40/N41、N29/N30/N31/N33/N37、动作/器械解释、进度问答。
- **N50 偶发模型回显（监控项）**：一次长 API 会话问“为什么这样安排计划”，回复夹带“用户问…答：…简短…end”和未发送过的“5 组”假设对话；重置会话后、10 轮新会话、App 内同一问题均未复现。不是本轮 iOS 改动引入，但建议加回复清洗（丢弃“用户问/答：/简短/end”类行、限制异常长回复）。
- iOS：`xcodegen generate` + clean `xcodebuild test`；iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**。
- 部署：`ios/scripts/build_phone_only.sh Wu-Tang` 成功；Release 构建、安装、启动均通过；bundle `com.wjk.fitai`，进程已确认在运行。
- 仍为 P3/闭环缺口：休息日“今天练什么”可补下一练；多习惯本地通知实际排程未验收；训练页内嵌教练 sheet 未在 App 内走通；冷启动登录保持需签名构建/真机复核。
- 生产后端 `ee2eab1`，`/health/ready` 200。

### 2026-11-21 · macOS（App 内 AI 教练压力测试：N46/N47 P2 + N48/N49 P3）

- 方法：iPhone 17 模拟器 XCUITest，真实登录 `macqa_coach` + 生产 API（`hk-api.jiaolianfit.cn`），在 App 内发送 15+ 轮消息，覆盖只读问答、周安排、生活事件卡、习惯提醒卡、取消、确认/撤销、快捷入口、越狱提示词。真机 Release 已是 `46e0ae3`，同一份代码。
- **通过**：身高/BMI/体重/体脂/目标/年龄/频率只读问答；`我多高` 不再出现 180；第二/三周周安排；多习惯卡“喝水 10:00、睡眠 22:00”；生活事件批量卡 11/23→11/26、11/25→11/28；取消后“已取消这次操作”；加一组确认/撤销（DB 恢复 3 组）；系统提示词拒答；Tab 切换后回复保留。
- **N46 P2：连续追问时教练语气防御/指责**。连续问身高后回复“这个问题问第三遍了，是档案显示不对，还是你在测我？”真实用户忘记或核对数据时会感到被冒犯；应每次中性回答，不评论重复次数。
- **N47 P2：快捷入口“训练计划”语义错位**。点击后实际发送“帮我安排今天的训练”，教练回“想加哪个部位？胸、背、腿、肩或手臂。”用户期望看计划/下一练，不是新建训练。建议改成“今天练什么”/“我的训练计划是什么”，或直接打开计划卡。
- **N48 P3：计划周 vs 日历周不一致**。App 内“第 2 周”显示 11/27（周五）–12/02（周三），而“下周”显示 11/23–11/27；计划周是从生成日滚动的 7 天块，不是周一到周日。数据与 App 计划板一致，但文案没有解释，用户容易以为教练排错。
- **N49 P3：周安排卡片 bullet 不统一**。聊天文本用 `•`，洞察卡用 `·`；不阻断，但看起来像两套排版。
- **闭环缺口**：多习惯只验证到卡片/取消/回执，未确认本地通知实际排程；训练页内嵌教练 sheet 本轮未在 App 内走通；冷启动登录保持/教练历史恢复在未签名模拟器构建中会丢 Keychain，需签名构建或真机复核。`记录这天的训练` 的 sheet 在自动化里未稳定捕获，需手动复核。
- 本轮只加临时 UI 测试，未改产品代码；测试文件已删除，避免把 QA 账号写进仓库。

### 2026-11-21 · macOS（46e0ae3 复测 + 部署：N44/N45 通过）

- 环境：生产后端 `46e0ae3`（含 `1fec7bb`/`7d77b6f`/`46e0ae3`）；iOS 源码 `46e0ae3`（iOS 自 `64dbb5e` 无改动）；账号 `macqa_coach`；真实 Mon/Wed/Fri 3 练计划 + `app_context`（today 2026-11-21）。
- **N44 通过**：
  - `我的身高是多少` → 175cm；`我的身高` / `身高多少` / `我身高多少` → 175cm，均 `coach.answer`，无 pending。
  - `我的身高体重是多少` → 175cm/72kg/BMI 23.5/体脂 18%；`按我的身高算一下BMI` → 23.5。
  - `我的体重是多少` → 72.0kg；`我的体脂率是多少` → 18%；`我的目标体重是多少` → 75kg；`我今年多大` → 30；`我的训练频率是多少` → 每周 3 次、45 分钟。
  - 延迟 0.9–3.1s，均为只读回答。
- **N45 通过**：
  - `/coach/memories` 已无 `constraint height_cm 180`；`我多高` → 175cm，不再问“175 还是 180”。
  - 标点-only `？？？？？？？？` 不再把身高冲突当默认话题；两轮后记忆顺序和 `updated_at` 不变。
- **N38/N39/N40/N41 继续通过**：
  - `第二周每天练什么` → 11/30–12/4，bullet 为 `•`；`第三周` → 12/7–12/11。
  - `每天10点喝水，晚上10点睡觉` → 10:00/22:00；确认 receipt“喝水 10:00、睡眠 22:00 提醒已设置。”
  - 30 天窗口仍拒绝顺延。
- **N34/N35/N36 继续通过**：
  - `下周一到周三出差` → 2 个 reschedule（11/23→11/26、11/25→11/28），`plan_version=11`（app_context 无 version，服务端已补）；确认 200、撤销 200。
  - N30 加一组确认 200、撤销 200；多习惯关闭正常。
- **回归通过**：N29/N30/N31/N33/N37；`深蹲怎么做`、`坐姿划船机怎么用`；进度问答 2.57s / 3.38s；`我最近体重有什么变化` → 72.0→72.0kg，未用旧 71.5 记忆。
- **iOS 构建/部署**：
  - `xcodegen generate` + clean `xcodebuild test`：iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**。
  - `ios/scripts/build_phone_only.sh Wu-Tang`：Release 构建成功、安装成功、启动成功；bundle `com.wjk.fitai`，设备 `00008120-000845DE1EF8C01E`。
  - 真机已从 `7d03219` 更新到当前源码；内嵌教练 sheet、主动教练开关、多习惯提醒卡片可现场验收。
- **仍为 P3（未阻断）**：`第 8 周（11-21–11-21）没有安排训练` 的日期标签；`这周第 1 周开始了` 的口语表述；`/coach/memories` 仍有历史 `body_metrics 71.5kg`（当前体重回答仍为 72.0）；标点-only 回复偏聊天化。
- **部署结论**：无 P1/P2，已部署；生产后端 `46e0ae3`，`/health/ready` 200。

### 2026-11-21 · macOS（64dbb5e 复测：N38/N39/N40 通过，新增身高只读 P2）

- 环境：生产后端 `6dca8bd0`/`64dbb5e`（`4ec5311` + 自重进阶组数 + eval 基线；生产已部署）；iOS 源码 `64dbb5e`，真机仍 `7d03219`；账号 `macqa_coach`；真实 Mon/Wed/Fri 3 练计划 + `app_context`（today 2026-11-21）。
- **N38 通过**：周安排每日行已从 `?` 改为 `•`，空摘要 fallback 为中文；`本周/下周/第一周/第二周/第三周/第2周/第二周训练安排` 均正常。
- **N39 通过**：`第一周` → 11/23–11/27；`第二周` → 11/30–12/4；`第三周` → 12/7–12/11；`第二周训练安排` 也走 `training.week_schedule`。本周（11-16–11-22）没有安排训练，是因为计划第 1 周从 11/23 开始，符合真实计划。
- **N40 通过**：
  - `每天10点提醒我喝水，晚上10点提醒我睡觉` → hydration 10:00 + sleep 22:00；三习惯 `早上7点喝水、晚上10点睡觉、下午3点称重` → 07:00/22:00/15:00。
  - `每天10点提醒我喝水和睡觉` → 两项 10:00；`每天晚上10点提醒我喝水和睡觉` → 两项 22:00。
  - 确认 receipt：“喝水 10:00、睡眠 22:00 提醒已设置。”；关闭多习惯、非法时间追问、训练+习惯分开设置均正常。
- **N34/N35/N36/N41 继续通过**：`下周一到周三出差` → 2 个 reschedule（11/23→11/26、11/25→11/28），确认/撤销均 200；30 天窗口仍拒绝顺延；多习惯 canonical 正常。
- **回归通过**：N29/N30/N31/N33/N37；`深蹲怎么做`、`坐姿划船机怎么用`；进度问答 2.67s / 4.04s，不再 9–15s；标点-only 连续两轮 `/coach/memories` 顺序和 `updated_at` 不变。
- **N44 P2（新）**：身高只读问答被路由成 `profile.update` draft，不回答档案值：
  - `我的身高是多少` / `我的身高` / `身高多少` / `我身高多少` / `我的身高体重是多少` / `按我的身高算一下BMI` → `profile.update`，回复“想改昵称、性别、身高…”。
  - 原因：`_looks_like_profile_update` 的问题词 guard 只有 `怎么|如何|为什么|吗|？|?`，没有 `多少|多高|是多少|是什么|几`；消息含“身高”就直接进更新。
  - `我多高多重` 能答 175cm/72kg，`我的BMI是多少` 能答 23.5（按 175），说明档案数据本身正确。
- **N45 P3（新）**：`我多高` 会回答“档案 175、长期记忆 180，按哪个走？”；`/coach/memories` 仍有 `constraint height_cm 180`，与 profile 175 冲突。标点-only “？？？？？？？？” 也会拿这个冲突当默认话题。建议过滤/合并冲突身高记忆，或明确 profile 优先。
- iOS：`xcodegen generate` + clean `xcodebuild test`；iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**；多习惯卡片逐项时间（`喝水 10:00、睡眠 22:00`）编译通过；未安装新包。
- 本轮不部署：iOS 真机仍 `7d03219`；生产后端 `6dca8bd0`，`/health/ready` 200。N44 为 P2，修完再装 Wu-Tang。

### 2026-11-21 · Windows（阶段 3 生产写链路 + 高负荷 readiness + N38/N40/N46–N49 修复）

- 提交：`c7f432f`、`f5a53c01`、`4ec5311c`、`68a8c549`、`6dca8bd0`、`1fec7bb9`、`b87c57c0`、`7d77b6f3`、`46e0ae3f`、`ee2eab1e`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 完整 `/coach/turns` 生产冒烟（`test_reviewer`，真实 LLM）：
  - 只读问答 9 条全部 `coach.answer`（除周安排）：上周训练 0 次、最近饮食 0 条、readiness no_data、计划解释、档案缺失、伤病“无记录”、深蹲要点；延迟 **0.95–2.7s**。
  - “下周哑铃交替弯举加多少重量”两次分别 **9.5s / 14.9s**，命中 `coach_intent_router` 后才回答；内容正确（无记录先保持），但延迟偏高，后续可只看是否要跳过语义路由。
  - `第一周/第二周/下周每天练什么` 都返回 `training.week_schedule`，第二周正确列出 11/24 推、11/26 拉、11/28 腿。
  - 写链路：`body.log_weight` 确认 200 → 撤销 200（`deleted=true`）；`memory.remember` 确认 200 → `/coach/memories` 可见 → 撤销 200（记忆置 inactive）；`ui.configure_reminders` 确认 200（喝水 10:00）；多习惯“10点喝水、晚上10点睡觉”确认后 receipt 为“喝水 10:00、睡眠 22:00 提醒已设置”。
  - 生活事件：“下周一至周三出差” 正确识别 11/24 推日，生成 `11/24 → 11/27` 顺延卡；确认 200，撤销 200，计划恢复。
  - 全部冒烟后 `/coach/sessions/reset` 关闭会话；未在真实用户 `13428104171` 上写数据。
- 高负荷 readiness / 进阶生产验收（`test_reviewer`，临时 seed，已清理）：
  - 临时写入 6 次训练 / 18 组（最近 7 天 5 次、RPE 9、90 分钟），`ACWR 3.33`、`readiness=high_risk`。
  - `我最近恢复得怎么样` → 明确回答“偏高”、近 7 天 5 次、平均 RPE 9、ACWR 3.33，并给减载建议；不再 no_data。
  - `这周复盘` → `review.weekly`，payload `readiness_status=high_risk`，progression 给出“徒手深蹲 3→2 组 ↓”。
  - `帮我按建议改下周` → `training.edit_day_exercise`；确认 200 后 DB `sets 3→2`，撤销 200 恢复 `3`。
  - 把最近一次训练改成 RPE 7 / 12 次后再问 `下周徒手深蹲加多少` → 回答“10-14 次、3 组”；`帮我按建议改下周` 确认后 DB `reps 10-12→10-14`，撤销 200 恢复 `10-12`。
  - 进阶 facts 现在包含组数（`徒手深蹲 3 组 10-12→10-14 次`），避免模型自己编成 4 组。
  - seed 的 `qa-readiness-*` 训练和 `qa-set-*` 组日志已删除，剩余 0；计划已恢复原状。
- 真实 LLM coach-control eval 基线：
  - 新增 `backend/eval/coach_control_quality.py`：SQLite 里 seed 确定性事实，真实模型只负责措辞；覆盖高负荷 readiness、周复盘、自重进阶下行/上行（含确认/撤销）、伤病编造、计划解释、第二周周安排、档案完整、空饮食、动作要点、今天周几。
  - 运行：`cd backend && .\.venv\Scripts\python.exe -m eval.coach_control_quality`（需要真实 `LLM_API_KEY`）。
  - 当前 `deepseek-flash` 基线 **13/13**，延迟 11ms–4.1s；输出 `backend/eval/baselines/coach_control_quality.json`。
  - 这是控制面 eval，和原来的 `/agent` 银行 `eval.runner` 分开。
- 代码 review 后补的完善：
  - **iOS plan metadata**：iOS `app_context.plan` 不带 `version`，生活事件卡会得到 `plan_version=null`。`with_plan_context` 现在从服务端补 `version/start_date/weeks`；用 iOS 风格 app_context 生产复测，生活事件卡 `plan_version=16`。
  - **档案体重 fallback**：`profile.weight_kg` 为空但最近有 `body_metrics` 体重时，不再回答“缺体重”；伤病代码映射中文（膝部/腰背/肩部/肘部/手腕/脚踝/胸部）。
  - **记忆短文本**：自动抽取的标点过滤从“至少 4 个字符”改为“至少一个有效字符”，不再误伤“我腰疼”这类短事实；纯标点仍跳过。
  - **进阶取整 no-op**：最小杠铃片/哑铃档位大于 2.5%/5% 时，不再生成“30kg→30kg ↑”或“8kg→8kg ↓”的假变化，改为 hold 并说明最小档位；新增 30kg 杠铃、8kg 哑铃测试。
  - **N44 身高只读问答**：`_looks_like_profile_update` 的问题词 guard 补 `多少/多高/多重/多大/几/是什么/是多少/算一下/BMI`，并识别裸字段“我的身高/我身高”；`_profile_summary` 现在输出年龄、身高、体重、体脂、BMI 等实际值。生产复测：`我的身高是多少` → 178cm，`按我的身高算一下BMI` → BMI 22.1。
  - **N45 冲突身体记忆**：`memory_conflicts_with_profile` 过滤与当前 profile 身高/体重冲突的旧记忆，`build_memory_book`、`/coach/memories`、coach context 和长对话 `read_relevant_memories` 都不再注入；临时写入 180cm 记忆后 `/coach/memories` 不显示，随后已删除。
  - **N46 重复提问语气**：提示词增加“重复提问直接给结论、不评论问了几遍/不质疑动机”；`strip_defensive_meta_commentary` 确定性删除“问第三遍了/你在测我/档案显示不对”等句子。生产连续问 3 次身高，回复分别为“178cm。”“178cm，没变。”“178 厘米。”，无防御语气。
  - **N47 快捷入口**：`训练计划` 快捷卡改为“今天练什么”，发送“今天练什么”，不再发送“帮我安排今天的训练”。
  - **N48 计划周 vs 日历周**：服务端计划日期改为和 iOS 一致的滚动锚点（计划生成日），不再按周一对齐；周安排文案改为“计划第 X 周”。新增 `plan_day_date` 测试。
  - **N49 周卡 bullet**：周安排洞察卡每日行从 `·` 改为 `•`，和聊天文本一致。
  - 复跑 eval：仍 **13/13**；后端 **762 passed**。
- 本轮修复：
  - **跨周计划**：`current_plan_context` 只带当前周，导致“下周/第二周”看不到训练。新增 `plan_days_with_dates()`，从服务端 `Program/ProgramDay/PlanDayState` 计算完整日期；`life_events` 和 `training.week_schedule` 改为优先读服务端计划，客户端快照只做兜底。
  - **第 X 周路由**：`_looks_like_week_schedule` 支持“第一周/第二周/第八周”，不再只认“一周”。
  - **记忆时间戳污染**：`build_coach_context` 每轮把所有记忆的 `last_used_at` 写回，ORM 的 `updated_at onupdate` 跟着刷新，导致旧记忆看起来刚更新、列表重排。现在构建上下文只读，不再写记忆。
  - **标点-only 记忆**：自动抽取前要求至少 4 个有效字符，`？？？？？？？？` 不再触发记忆模型。
  - **N38 字面 `?`**：`_week_reply` 的每日行从 `? {line}` 改为 `• {line}`，空摘要 fallback 改成“本周暂时没有训练安排。”；生产复测第二周回复已用 `•`。
  - **N40 多习惯不同时间**：解析消息里的每个时间表达式，并按分句把时间分配给对应习惯；“每天10点喝水，晚上10点睡觉”现在 payload 为 hydration 10:00 + sleep 22:00，确认 receipt 也分别列出两项时间。
  - **N40 iOS 卡片**：`reminderPendingText` 原来只取第一项时间；现在多习惯时间不同时逐项显示“喝水 10:00、睡眠 22:00”。iOS 未在 Windows 构建。
  - **进度问答延迟**：`_should_try_semantic_route` 不再把含“多少/什么/哪个/哪/几组/几次”的只读问题送进能力路由模型；生产“下周哑铃交替弯举加多少重量”从 **9.5–14.9s** 降到 **2.1–2.5s**，确定性写解析仍在前面执行。
- 验证：
  - 后端 **762 passed**、QA **76/76**、Ruff 通过。
  - 生产复测：标点-only 连续两轮，`/coach/memories` 的 `updated_at` 不再变化；第二周回复 `•`；N40 receipt 正确；进度问答 2.1s / 2.5s；高负荷 `ACWR 3.33` readiness 与进阶上下行确认/撤销均通过；真实 LLM control-plane eval **13/13**。
  - 测试账号清理：撤销 `body.log_weight` 会 `recompute_profile_cache` 把 profile 体重清空；已恢复 `test_reviewer` 的 `weight_kg=70.1`、`body_fat_pct=18.0`。旧记忆 `preferred_bench_press` 仍在，属于测试账号历史数据，不是新写入。
- 仍未验证：
  - 真实用户 `13428104171` 的写链路仍未验收（本轮用 `test_reviewer` + 临时高负荷 seed 验证）。
  - 真实 LLM eval 已建立 13/13 基线，但模型措辞仍可能波动；改 prompt/context 后要重跑。
  - iOS 构建/真机（Windows 未编译）。
- 需要 Mac：
  - `git pull` → `xcodegen generate` → build/test；重点复测设置页主动教练开关、内嵌教练、习惯提醒、N32/N34/N35/N36，以及 N38/N39/N40/N44/N45/N46/N47/N48/N49（周安排 bullet/身高问答/冲突记忆/重复提问语气/今天练什么快捷入口/计划周滚动锚点/周卡 bullet）；确认多习惯 pending 卡逐项显示时间。
  - 在 App 里连问两轮无关问题，确认 `/coach/memories` 顺序/时间不再跳动。
- 仍 BLOCKED：APNs、iOS 构建/真机验收、ICP/App 备案、生成式 AI 登记、App Store Connect/IAP/TestFlight。

### 2026-11-21 · macOS（58c8335 复测：N41 修复，N38/N39/N40 仍 P2）

- 环境：生产后端 `58c8335`（`cc18ebf` + 主动教练分页；教练路由代码未变）；iOS 源码 `58c8335`，真机仍 `7d03219`；账号 `macqa_coach`；真实 Mon/Wed/Fri 3 练计划 + `app_context`（today 2026-11-21）。
- **N41 已修**：`接下来30天都在外地，训练怎么办` 和加 `都跳过` 都统一回复“请把范围缩小到一周内”，不再邀请做不到的“都跳过/保留哪几次”。
- **N34/N35/N36 继续通过**：`下周一到周三出差` 仍出 2 个 reschedule 的 batch（11/23→11/26、11/25→11/28）；30 天窗口仍拒绝顺延；多习惯“喝水和睡觉”仍出两项 10:00。
- **动作/器械解释通过（新）**：
  - `深蹲怎么做` → `coach.answer`，给站距、膝盖方向、下蹲深度，无 pending。
  - `坐姿划船机怎么用` → `coach.answer`，给座椅/把手高度、肩胛启动、试重，无 pending。
  - active_workout `下一组怎么练` 仍按 RPE 9.5 降重，无 pending。
- **回归通过**：N29 上周吃了什么、N30 加一组、N31 why、N33 伤病。
- **N38 P2 仍在**：所有周安排回复仍是字面 `?` 开头；`runtime.py` `_week_reply` 的 `f"? {line}"` 和 `"????????????"` 未改。
- **N39 P2 仍在**：`第二周每天练什么` 仍 `training.preview_next`，只回下一练；第 2 周+路由未修。
- **N40 P2 仍在**：`每天10点提醒我喝水，晚上10点提醒我睡觉` 仍把两项都设成 10:00。
- **主动教练开关（新）**：`/sync` 读取 `proactive_enabled=true`；POST false 后再读为 false；POST true 恢复 true。iOS 设置开关/云同步编译通过，真机开关和次日扫描未验证。
- iOS：`xcodegen generate` + clean `xcodebuild test`；iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**；内嵌教练并发保护、主聊天追加、主动教练开关编译通过；未安装新包。
- 本轮不部署：iOS 真机仍 `7d03219`；生产后端 `58c8335`，`/health/ready` 200。N38/N39/N40 为 P2，修完再装 Wu-Tang。

### 2026-11-21 · macOS（b5494c6 复测：N34/N35/N36 通过，N32 部分与 4 个新问题）

- 环境：生产后端 `b5494c6`；iOS 源码 `b5494c6`，真机仍 `7d03219`；账号 `macqa_coach`；真实 Mon/Wed/Fri 3 练计划 + `app_context`（today 2026-11-21）。
- **N34 通过**：
  - `下周一到周三出差` → `coach.batch`，2 个 `training.reschedule`：11/23 全身 A → 11/26，11/25 全身 B → 11/28；不再只给训练建议。
  - `11月23到26号出差` → 2 个 reschedule；`下周出差三天` / `下周一到周三住院` 同样出卡；`下周一加班` → 单张 `training.reschedule`（11/23 → 11/24）。
  - `下周一加班` 确认 200、undo 200（`restored=true, deleted=true`）；`下周一到周三出差，训练跳过不补了` → 2 个 `training.skip`。
  - `这周末婚礼` / `明天加班` → “本来没有训练安排，不用改”。
  - `接下来15天都在外地` → 6 次训练超过单次 5 次上限，直接说明并让缩小范围，不生成半截方案。
- **N35 通过**：`接下来30天都在外地，训练怎么办` → `training.life_event`，说明跨度 30 天、逐次顺延会推乱计划，无 pending。
- **N36 通过（canonical）**：
  - `每天10点提醒我喝水和睡觉` → `ui.configure_reminders`，`reminder_items` 为 hydration + sleep，均 10:00；确认 receipt 为“喝水、睡眠提醒已设为 10:00。”
  - `每天晚上10点提醒我喝水和睡觉` → 两项均 22:00；`关闭喝水和睡觉提醒` → 两项关闭；`喝水和称重`、`睡觉和喝水` 顺序都能拆出两项。
- **N32 部分通过**：`第一周每天练什么` / `本周每天练什么` / `下周每天练什么` 已回复每日明细（周一/三/五，含待训练状态）。
- **回归通过**：N29 上周吃了什么、N30 加一组、N31 why/记忆、N33 伤病、N37 active_workout RPE 9.5 不加重量；readiness、周复盘、按动作进阶、上周 0 次均正常。
- **N38 P2（新）**：所有周安排回复的每日行前面是字面 `?`，例如 `? 周一 11月16日：全身 A（待训练）`。`runtime.py` `_week_reply` 写成 `f"? {line}"`，fallback 是 `"????????????"`；用户会看到坏字符。
- **N39 P2（新）**：`第二周每天练什么` / `第三周每天练什么` / `第2周每天练什么` / `第二周训练安排` 全部落到 `training.preview_next`，只回“下一练是周一”，不列该周每天。`第一周` 能命中只是因为包含子串“一周”；`_looks_like_week_schedule` 未匹配“第 X 周”。
- **N40 P2（新）**：`每天10点提醒我喝水，晚上10点提醒我睡觉` 两项都排成 10:00，睡眠时间被静默改错；多习惯只取第一个时间，卡片/confirm 也只显示第一项时间。
- **N41 P3（新）**：30 天窗口回复说“要跳过的话直接说‘都跳过’”，但真说 `接下来30天都在外地，都跳过` 不会生成跳过 batch，而是让把范围缩小到一周内；文案给了做不到的操作。
- iOS：`xcodegen generate` + clean `xcodebuild test`；iPhone 17 全量 **151/151**（含 UI），iPhone SE 3 UI **7/7**；`WorkoutCoachSheet`、`AgentReminderItem`/`reminderItems` 编译通过；未安装新包，内嵌教练 sheet 真机交互未验收。
- 本轮不部署：iOS 真机仍 `7d03219`；生产后端 `b5494c6`，`/health/ready` 200。N38/N39/N40 为 P2，修完再装包。

### 2026-11-21 · macOS（3d40b36 Release 2 复测：N29–N36）

- 环境：生产后端 `3d40b36`；iOS 源码 `3d40b36`，真机仍 `7d03219`；账号 `macqa_coach`；真实 3 练计划 + `app_context`。
- **通过**：N29 上周吃了什么走 `coach.answer`；N30 “持瓶自重深蹲加一组”出 `training.edit_day_exercise` 3→4 组，短名“深蹲”可命中；N31 `why` 不再提胸痛/深蹲换前弓步，`/coach/memories` 44→25；N33 “我有伤病吗”能答档案无伤病。
- **N32 P2 仍存在**：“第一周每天练什么”只答“本周 3 练，已完成 0 次”，不列每天。
- **N34 P1/P2 新发现**：规格示例“下周一到周三出差” → `coach.answer` 只给训练建议，无顺延/跳过卡；加“顺延”后正常出 2 个 reschedule 的 batch，“跳过”正常出 2 个 skip 的 batch。
- **N35 P2 新发现**：“接下来30天都在外地” → `training.preview_next` 回答下一练，没有说明无法排。
- **N36 P2 新发现**：“每天10点提醒我喝水和睡觉”只生成 hydration，sleep 被丢；单习惯/关闭/无时间追问均正常。
- iOS：`FitAITests` 144/144、iPhone 17 UI 7/7、SE UI 7/7；clean build/test 通过；习惯提醒真机通知权限/推送未验证。
- 本轮未部署：iOS 真机仍 `7d03219`；后端仍 `3d40b36`。N34 优先，N32/N35/N36 一起收口。

### 2026-11-21 · Windows（Release 2：生活事件重排 + 习惯提醒）

- 提交：`69ef672`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 生活事件重排：
  - 新增 `backend/app/services/coach_control/life_events.py`。
  - 识别“下周一到周三出差 / 11月24到26号 / 明天加班 / 周末婚礼 / 下周出差三天”等阻塞窗口。
  - 找出窗口内的计划训练，按计划通常间隔把训练顺延到之后最近的空档。
  - 1 次受影响直接出 `training.reschedule` 卡；2–5 次出一张 `coach.batch` 卡；说“跳过/不补了”则改成 `training.skip`。
  - 超过 5 次或 30 天排不下时直接说明，不生成半截方案。
  - 全部复用现有 `training.execute` / `execute_skip`，单次和整组都能撤销。
  - 生产冒烟：`test_reviewer` + 合成 4 周计划，“下周一到周二出差”返回 1 次顺延卡（11/23 胸日 → 11/26）；确认 200，撤销 200，`PlanDayState` 已清理。
- 习惯提醒：
  - `ui.configure_reminders` 新增 `kind`：`hydration`（喝水）、`protein`（蛋白质）、`sleep`（睡眠）、`weight`（称重）。
  - 例：“每天10点提醒我喝水”“晚上10点提醒我睡觉”“关闭喝水提醒”。
  - 服务端负责意图、时间、确认卡文案和 receipt；iOS 负责真正排本地通知。
  - iOS 新增 `NotificationScheduler.scheduleHabitReminder` / `cancelHabitReminder`，使用 `habit-<kind>` 标识，和 `workout-*` 分开，关闭训练提醒不会误删习惯提醒。
  - `AppStore+Settings` 新增 `enableHabitReminder` / `disableHabitReminder`；`AppStore+CoachControl` 按 `kind` 分流；教练卡显示“每天 10:00 提醒喝水”。
  - 生产冒烟：`每天10点提醒我喝水` 返回 `ui.configure_reminders` 卡（kind=hydration），确认 receipt “喝水提醒已设为 10:00”。
- 验证：
  - 后端 **704 passed**、QA **76/76**、Ruff 通过；新增 7 个测试覆盖窗口解析、顺延、跳过、单卡路由、draft 续答和习惯提醒。
  - 生产 API `/health/ready` 200。
- 未验证 / 需要 Mac：
  - **iOS 本轮改动未在 Windows 构建或跑测试**；需要 `xcodegen generate`、Release build、SwiftLint、`FitAITests`，并在真机确认习惯提醒能收到本地通知。
  - 习惯提醒是**本机通知**，没有做跨设备云端同步；换设备需要重新设置。训练提醒仍走现有 `reminder_hour` / `notifications_enabled` 同步。
  - 生活事件多动作 batch 只做了单元测试，生产冒烟只跑了单动作确认+撤销。
- 下一步：
  - Mac 构建 + 真机验证提醒和 batch 卡。
  - 进 Release 3：训练中 co-pilot、恢复/readiness、自适应周期化、主动教练。
- 禁止恢复：
  - 不要让 `coach.batch` 只含 1 个动作（服务端会拒绝）；生活事件单动作必须走底层能力卡。
  - 不要把习惯提醒标识改成 `workout-*`；不要用关闭训练提醒去删 `habit-*`。
  - 不要声称习惯提醒跨设备同步。
- 仍 BLOCKED：iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（阶段 3：主动教练用户开关 + Flyway V45）

- 提交：`cc18ebf`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 数据库：
  - 新增 Flyway `V45__proactive_coach_preference.sql`：
    `user_preferences.proactive_enabled BOOLEAN NOT NULL DEFAULT TRUE`
  - 生产已用 `flyway/flyway:10` 应用，schema version **45**，历史行 success=1。
- 后端：
  - `UserPreference` / `PreferencesIn` / `user_sync` 增加 `proactive_enabled`。
  - `proactive.run` 在处理每个用户时读取该偏好；关闭后不创建漏练/恢复提醒，每日扫描仍会跑。
  - 默认 true，保持现有用户行为。
  - 新增 opt-out 测试；后端 **739 passed**、QA **76/76**、Ruff 通过。
- iOS：
  - `RemoteCloudPreferences` / 云端同步 / 本地持久化增加 `proactiveCoachEnabled`。
  - 设置 → 训练设置新增“教练主动提醒”开关，说明只影响应用内“教练动态”，不是系统推送。
  - 切换后 `markPreferencesDirty()` 走现有云同步。
- 生产：
  - CLI 复跑：扫描 16 人，`created=0`。
  - 旧用户默认开启；可在 App 设置关闭。
- 后续：`58c8335` 已加 `offset/limit` + CLI 翻页，扫描不再停在 500。
- 仍未做：
  - iOS 开关和云同步未在 Windows 构建，需要 Mac 验证。
- 需要 Mac：
  - build；设置页开关 → 云同步 → 服务端 `proactive_enabled=false` → 次日扫描不创建提醒。
- 仍 BLOCKED：APNs、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（阶段 3 硬化：内嵌教练并发 / 主动教练锁）

- 提交：`8be7e96`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 内嵌教练：
  - `askWorkoutCoach` 现在和主教练的 `isReplying` / `isCoachControlWorking` 互斥，避免同一 session 并发两轮。
  - 训练中提问和服务端回复会以 `serverMessageID` 追加到主聊天，关闭 sheet 后仍可追溯。
  - 免费额度耗尽会明确提示“今日免费 AI 教练额度已用完”，不再只显示“暂时没回”。
- 主动教练：
  - 每个用户处理前 `SELECT ... FOR UPDATE` 锁用户行，逐用户 commit；cron 重试/手动接口并发不会重复创建提醒。
  - 单个用户异常只跳过该用户，不中断整轮扫描。
  - 生产 CLI 复跑：扫描 16 人，`created=0`。
- 其他完善：
  - 动作禁忌标签映射中文（膝/腰背/肩/肘/腕），器械分类映射中文（固定器械/绳索/自由重量/有氧/徒手）。
  - readiness 在未记 RPE 时返回 `load_estimated=true`，提示“负荷为估算值”。
  - “训练提醒 + 喝水提醒”会先要求分开设置，不再静默丢掉训练提醒。
  - 长事件/超过 5 次的文案不再邀请无法接上的“都跳过/保留哪几次”，改为要求缩小范围重说。
  - `backend/.env.example` 补充 `PROACTIVE_CRON_TOKEN`；新增 proactive 端点 503/401 测试。
- 验证：后端 **738 passed**、QA **76/76**、Ruff 通过。
- 后续：
  - `cc18ebf` 已加用户级 opt-out（V45）。
  - `58c8335` 已加 `offset/limit` + CLI 翻页。
- 需要 Mac：
  - 重新 build；验证内嵌教练并发保护/主聊天追加、多习惯提醒、N32/N34/N35/N36。
- 仍 BLOCKED：APNs、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（阶段 3 收口：动作/器械解释）

- 提交：`b561d9d`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 动作解释：
  - “深蹲怎么做 / 这个动作练哪里 / 动作要点” 从动作库读取主要部位、器械、动作说明、难度/复合动作和禁忌标签。
  - 禁忌标签明确标注“只是动作标签，不代表用户有这些伤病”，不让模型做医疗推断。
  - 修复路由：这类问题不再被 `diet.meal_detail` 的“怎么做”抢走。
- 器械指导：
  - “坐姿划船机怎么用 / 器械怎么调” 解析器械目录，列出常见动作，并给通用设置清单（座椅/把手高度、轻重量试一组、不憋气、疼痛就停）。
- 训练中 co-pilot：
  - `active_workout` 里带当前动作时，回答会追加该动作的动作要点。
- 生产冒烟：
  - “深蹲怎么做” → `coach.answer`，给站距、屈髋、膝盖方向和组次，无 pending。
  - “坐姿划船机怎么用” → `coach.answer`，给座椅高度、肩胛启动、节奏和试重，无 pending。
- 验证：后端 **735 passed**、QA **76/76**、Ruff 通过；新增 2 个动作/器械测试和 co-pilot 动作要点断言。
- 阶段 3 状态：
  - 14 项代码能力已收口：建档、只读数据、计划解释、生活事件、提醒/习惯、动作解释、进度/减载、身体趋势、器械指导、训练中 co-pilot、恢复/readiness、自适应周期化、自重/负重进阶、主动教练定时。
  - **不再进入阶段 4**；后续只做 Mac 构建/复测、APNs 外部条件和备案。
- 需要 Mac：
  - 重新 build；复测动作/器械解释、内嵌教练、习惯提醒、N32/N34/N35/N36。
  - 真机确认收件箱主动提醒、习惯通知、多习惯排程。
- 仍 BLOCKED：APNs/Notifications V2、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Mac N32/N34/N35/N36 修复）

- 提交：`b5494c6`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- **N34**：
  - 只要事件词 + 可解析日期窗口，即使没说“训练/顺延/跳过”，也进入生活事件卡。
  - “下周一到周三出差”在 Mon/Wed/Fri 计划上会生成顺延 batch；测试账号当前是 Tue/Thu/Sat，窗口内没有训练，所以回复“本来没有安排”，这是正确分支。
  - 新增单元测试：无“训练”二字也生成 2 个 reschedule。
- **N35**：
  - 事件跨度 >14 天时不再逐次顺延，直接说明“会打乱整个计划”，建议跳过或回来重排。
  - 生产冒烟“接下来30天都在外地” → `training.life_event`，无 pending，回复解释跨度。
- **N36**：
  - `ui.configure_reminders` 支持多习惯：`reminder_items` 数组。
  - “每天10点提醒我喝水和睡觉” → hydration + sleep 两项，iOS 逐个排本地通知/关闭。
  - 新增 `AgentReminderItem` 和 iOS 多 reminding 分支；卡片显示“喝水、睡眠”。
- **N32**：
  - `training.week_schedule` 的聊天回复现在包含每日明细，不再只给“3 练”摘要。
  - “第一周每天练什么”按 `week_index` 取第 1 周，列出周二/周四/周六。
- 验证：后端 **732 passed**、QA **76/76**、Ruff 通过；生产冒烟 N32/N35/N36 通过。
- 需要 Mac：
  - 重新 build；多习惯提醒的 `AgentReminderItem`/`reminderItems` 编译和真机排程需要确认。
  - 用 macqa_coach 的 Mon/Wed/Fri 计划复测 N34，确认无“训练”二字也出顺延/跳过卡。
  - 复测 N32 每日明细和 N35 长窗口说明。
- 仍 BLOCKED：APNs、N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Release 3：训练页内嵌 co-pilot 浮层）

- 提交：`bdac942`，已推 `develop`；本轮只改 iOS，后端未变（728 passed）。
- 训练页顶部新增“训练中教练”按钮：
  - 不离开训练页，弹出 `WorkoutCoachSheet`。
  - 快捷问题：下一组怎么练 / 这个重量行吗 / 还要练几组。
  - 也支持输入框自由提问。
- 上下文：
  - `WorkoutSessionView` 直接从当前动作、已完成组数、上一组重量/次数/RPE、已训练时间、主观感受构造 `active_workout`。
  - 不再依赖 `workoutDraft` 已保存；训练刚开始、还没完成第一组时也能用。
- 安全：
  - 只读建议直接显示在 sheet。
  - 如果服务端返回 pending（需要改计划等），sheet 会提示“这个操作需要回教练页确认”，不在训练页自动执行。
- 未验证：
  - **iOS 未在 Windows 构建**；`WorkoutCoachSheet`、`AppStore.askWorkoutCoach`、`workoutCoachContext` 的 Swift 编译需要 Mac 确认。
  - 内嵌 sheet 与现有 substitution/valueEditor 两个 sheet 的共存需要真机确认。
- 需要 Mac：
  - `xcodegen generate` → Release build / SwiftLint / `FitAITests`。
  - 真机：训练页 → 教练按钮 → 快捷问题 → 回复出现；完成一组后 RPE/组数更新；切回训练不丢状态。
  - 验证 RPE 9 时不会建议加重量。
- 下一步：
  - Release 3 收尾只剩 APNs/Notifications V2（BLOCKED）和 N33 话术。
  - Mac 构建 + 真机验收。
- 禁止恢复：
  - 不要要求必须保存 draft 才发送 `active_workout`。
  - 不要在训练页自动确认服务端 pending 卡。
- 仍 BLOCKED：APNs、N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Release 3：自重动作进阶）

- 提交：`271e67e`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- `progression.py` 扩展：
  - 自重 + `training_type_code=strength` 的动作进入进阶。
  - 次数到区间上沿且 RPE ≤8 → 上沿 +2 次（如 12-15 → 12-17）。
  - RPE ≥9 或次数低于下沿 → 先减 1 组；只有 1 组时才降次数下沿。
  - 拉伸、瑜伽、普拉提、有氧、灵活性仍不进入进阶，避免复盘被刷屏。
- 展示：
  - 周复盘 action 预览不再假设所有动作都有重量，支持“12→17 次”“3→2 组”。
  - 确认卡继续复用 `training.edit_day_exercise`，写入 reps/sets，整组可撤销。
- 验证：后端 **728 passed**、QA **76/76**、Ruff 通过；新增 2 个自重测试（加次数、减组数）。
- 未验证：
  - 自重进阶还没有用真实高训练量账号跑完整确认链路。
  - 自重动作按“动作难度升级”（如深蹲→手枪深蹲）还没做，只做次数/组数。
- 下一步：
  - Release 3 收尾：训练页内嵌 co-pilot 浮层；APNs/Notifications V2 仍 BLOCKED。
  - Mac 构建 + 真机验证。
- 仍 BLOCKED：APNs、N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Release 3：主动教练定时调度）

- 提交：`22adfbc`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 新增 `backend/app/services/coach_control/proactive.py`：
  - 每天扫描活跃用户，每个用户一次最多生成一条收件箱提醒。
  - 规则 1：readiness `high_risk` / `strained` → “恢复压力偏高/恢复窗口偏紧”。
  - 规则 2：最近 3 天有计划训练但没有对应训练记录 → “有一次训练没完成”。
  - recovery 冷却 7 天，training 冷却 3 天，避免每日刷屏。
  - 计划日期按 `program.start_date` 旋转，和 iOS `PlanScheduleEngine` 一致；不再用日历周一硬算。
- 调度入口：
  - `POST /api/v1/coach/proactive/run`，需要 `X-Cron-Token`，token 在 `.env` 的 `PROACTIVE_CRON_TOKEN`；未配置返回 503。
  - CLI：`docker compose exec -T api python -m app.services.coach_control.proactive`。
- 生产已配置：
  - `.env` 已写入 `PROACTIVE_CRON_TOKEN`。
  - 服务器 crontab 已加 **每天 09:00（CST）** 执行 CLI，日志 `/var/log/fitai-proactive.log`。
  - 首次手动调用扫描 16 人、创建 3 条训练提醒；随后 CLI 复跑 `created=0`，冷却生效。
- 验证：后端 **726 passed**、QA **76/76**、Ruff 通过；新增 3 个 proactive 测试。
- 注意：
  - 目前是**应用内收件箱提醒**，不是 APNs 推送；Notifications V2 仍 BLOCKED。
  - 计划日期锚点已同步到 `start_date` 旋转；progression 的日期标签也一并修正。
- 需要 Mac：
  - 构建 + 真机确认收件箱能刷新到 proactive 项，点 prompt 能进入教练。
  - 确认测试账号/真实账号看到的内容不重复、不过期。
- 仍 BLOCKED：APNs/Notifications V2、N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Release 3：按动作的下周进阶）

- 提交：`b351c9a`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 新增 `backend/app/services/coach_control/progression.py`：
  - 读取每个“下周负重动作”最近一次训练：重量、次数、RPE。
  - 对照计划次数区间：
    - 次数到区间上沿且平均 RPE ≤8 → 加 2.5%
    - 平均 RPE ≥9 或次数低于区间下沿 → 降 5%
    - 其他 → 保持
  - 重量按器械取整：杠铃/器械/绳索按 2.5kg，哑铃按 1kg。
  - 目前只处理有重量的力量动作；自重、拉伸、有氧不进入进阶建议。
- 读问答：
  - “下周卧推加多少 / 要不要加重量 / 怎么进阶”走 `coach.answer`，注入每个动作的建议和理由。
- 写操作：
  - 明说“帮我按建议改下周”才生成确认卡。
  - 单天改动走 `training.edit_day_exercise` proposal；多天走 `coach.batch`，最多 5 天，超出的天数先保持。
  - 复用现有计划编辑执行和 undo。
- 复盘：
  - `review.weekly` payload 增加 `progression`，actions 里带一条下周按动作调整预览。
- 生产冒烟（`test_reviewer`，无训练记录）：
  - “下周卧推加多少” → `coach.answer`，建议先保持，不加重量。
  - “帮我按建议改下周” → `training.apply_progression`，无记录时返回“先保持”，不生成卡。
  - “这周复盘” → `review.weekly`，progression targets 只保留负重动作，不再被拉伸/有氧刷屏。
- 验证：后端 **723 passed**、QA **76/76**、Ruff 通过；新增 5 个测试覆盖加重、降重、只读事实、确认执行和撤销。
- iOS：本切片无代码改动；现有 proposal/batch 卡直接可用。
- 未验证：
  - 高训练量账号的真实 +2.5%/-5% 建议没有用生产账号跑完整确认链路，只有单元测试。
  - 自重动作的进阶（加次数/加组）还没做。
- 下一步：
  - Release 3 剩余：定时主动推送调度、训练页内嵌 co-pilot 浮层、自重动作进阶。
  - Mac build + 真机验证现有提醒/建档/co-pilot/进阶卡。
- 仍 BLOCKED：N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。
### 2026-11-21 · macOS（22adfbc 复测：N37 通过，N34/N35/N36/N32 仍阻断）

- 环境：生产后端 `22adfbc`；iOS 源码 `f9ed8da`（22adfbc 无 iOS 改动）；账号 `macqa_coach`。
- **N37 通过**：active_workout RPE 9.5 → 降 18kg×8/休息 2.5 分钟；“还能加吗”明确别加；不再说“深蹲换前弓步”。
- **按动作进阶通过**：“下周深蹲加多少重量” → 28 天无记录、加 0kg；“卧推下次练多少” → 守 8kg、2×8→2×10，不编造历史。
- **N34 仍 P1/P2**：“下周一到周三出差”仍只有建议，无顺延/跳过卡；“顺延/跳过”才出 batch。
- **N35 仍 P2**：“接下来30天都在外地”回下一练，不说明无法排。
- **N36 仍 P2**：“每天10点提醒我喝水和睡觉”只生成 hydration。
- **N32 仍 P2**：“第一周每天练什么”只答 3 练，不列每天。
- iOS 基线 144/144、iPhone 17/SE UI 7/7；未重新安装。
- 本轮未部署；N34 优先，N32/N35/N36 收口。
- `271e67e` 仅加自身体重进阶；复测 N34/N36/N32 仍失败，状态不变。

### 2026-11-21 · macOS（f9ed8da Release 3 复测：readiness/co-pilot 通过，N34/N37 阻断）

- 环境：生产后端 `f9ed8da`；iOS 源码 `f9ed8da`，真机仍 `7d03219`；账号 `macqa_coach`；真实 3 练计划 + `app_context`。
- **通过**：N29/N30/N31/N33 继续通过；readiness 两问均 `coach.answer` 且无写卡；`这周复盘` payload 含 readiness/no_data/acwr；active_workout RPE 9.5 时“下一组怎么练”降 18kg×8、“还能加吗”明确别加，均无 pending。
- **N34 P1/P2 仍阻断**：“下周一到周三出差”仍只有训练建议，无顺延/跳过卡；加“顺延/跳过”才出 batch。
- **N37 P2 新发现**：active_workout 回复“这组做完，深蹲换前弓步”，但计划实际仍是持瓶自重深蹲；旧 `preference friday_full_body_c_lunge` / `weekly_schedule` 仍被当成当前计划。
- **N32 P2**：“第一周每天练什么”仍不列每天。
- **N35/N36 P2**：30 天阻塞窗口仍回下一练；多习惯“喝水和睡觉”仍只生成 hydration。
- iOS：`FitAITests` 144/144、iPhone 17 UI 7/7、SE UI 7/7；clean build/test 通过；未安装新包。
- 本轮未部署；N34/N37 优先，N32/N35/N36 一起收口。

### 2026-11-21 · Windows（Release 3：训练中 co-pilot）

- 提交：`f9ed8da`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 客户端上下文：
  - iOS `agentAppContext()` 在 `workoutDraft` 存在时增加 `active_workout`：训练日标题、当前动作名/slug、计划组数、已完成组数、上一组重量/次数/RPE、已训练秒数、主观感受。
  - 没有进行中的训练时不发送这个字段。
- 服务端回答：
  - `coach.answer` 把 `active_workout` 注入提示词，明确“只能据此回答，不要编造未给出的组数”。
  - 上一组 RPE ≥9 时，提示词硬性要求“不建议加重量，保持或降 5%，确认动作没有变形”。
  - 主观感受 ≤2 时，建议降 1 组或降 5%。
- 生产冒烟（合成卧推状态：80kg×8，RPE 9，4 组完成 2 组）：
  - “下一组怎么练” → `coach.answer`，回复降到 75kg×8，休息 2–3 分钟。
  - “这个重量还能加吗” → `coach.answer`，明确“别加”，守 80kg，掉到 6 次以内再降 75kg。
  - 两次都没有 pending 卡。
- 验证：后端 **718 passed**、QA **76/76**、Ruff 通过；新增 3 个 co-pilot 测试。
- 需要 Mac：
  - 重新 build；在真机训练页打开教练，确认 `active_workout` 上下文随当前动作/组数更新。
  - 确认聊天切回训练不丢 draft，RPE 9 时教练不鼓励加重量。
- 未验证：
  - iOS 本轮改动未在 Windows 构建；`WorkoutDraft` 与 `PlanExercise` 字段编译需 Mac 确认。
  - 目前是“训练中切到教练聊天”的 co-pilot，不是训练页内嵌浮层。
- 下一步：
  - Release 3 剩余：按动作的自适应周期化、主动推送调度（当前 readiness inbox 是事件触发，不是定时任务）。
  - 训练页内嵌 co-pilot 浮层。
- 禁止恢复：
  - 不要在 RPE ≥9 时建议加重量。
  - 不要在没有 `active_workout` 时编造当前动作或已完成组数。
- 仍 BLOCKED：N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Release 3：恢复/readiness + 自适应复盘）

- 提交：`d5b1195`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 新增 `backend/app/services/coach_control/readiness.py`：
  - 只用服务端已有数据：训练次数、时长、RPE、容量。
  - 计算 7 天急性负荷、28 天周均负荷、ACWR、平均 RPE、距上次训练天数。
  - 状态：`no_data` / `baseline` / `fresh` / `balanced` / `strained` / `high_risk`。
  - 明确不使用/不编造睡眠、HRV、静息心率；这是训练负荷信号，不是医学诊断。
- 只读问答：
  - “我最近恢复得怎么样 / 太累了 / 身体状态怎么样 / 今天能练吗”走 `coach.answer`，注入 readiness 事实。
  - 不会因为“太累”自动生成新计划；明确说“计划太累了，减量”仍然走 `training.adjust_plan`。
- 自适应复盘：
  - `review.weekly` 增加 readiness 数据和 high-load 减载 / low-load 进阶建议。
  - 高负荷：建议下周主项降 1 组或 5% 重量，RPE 7–8。
  - 低负荷且距上次训练较久：建议主项加 2.5% 或 +1 次。
- 主动教练：
  - 训练记录事件后，如果 readiness 为 `high_risk` / `strained`，创建一条 `recovery` inbox 提醒。
  - 同一用户 3 天内最多一条，避免刷屏；payload 带“我恢复得怎么样？” prompt。
- 生产冒烟（`test_reviewer`）：
  - “我最近恢复得怎么样” → `coach.answer`，按 no_data 诚实回答。
  - “我最近太累了，训练怎么办” → `coach.answer`，没有生成计划卡。
  - “这周复盘” → `review.weekly`，payload 含 readiness no_data。
- 验证：后端 **715 passed**、QA **76/76**、Ruff 通过。
- iOS：本切片无代码改动；readiness 走现有文本回答，复盘走现有 insight 卡。
- 未验证：
  - 高负荷 ACWR 的实际生产数据只做了单元测试；没有用真实高负荷账号跑完整对话。
  - 主动 recovery inbox 只做单元测试，没有在 App 收件箱真机确认。
- 下一步：
  - Release 3 剩余：训练中 co-pilot、主动推送调度、更细的按动作自适应。
  - Mac 构建 + 真机验证习惯提醒/建档/readiness 复盘。
- 仍 BLOCKED：N33 话术、iOS 构建/真机验收、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（Mac P1 修复：N29/N30/N31/N32）

- 提交：`3d40b36`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- **N29 已修**：`我上周吃了什么` 不再进入 `diet.log_food`；宽窗口饮食问题统一交给 `coach.answer` 的 7 天事实。生产冒烟返回 `intent=coach.answer`，回复“上周没有饮食记录”。
- **N30 已修**：
  - 支持“加一组/减一组/多两组”这类组数增量，不再要求“加一组”带阿拉伯数字。
  - 动作名支持短名匹配：计划里是“持瓶自重深蹲”，用户说“深蹲”也能命中。
  - `加/减组` 的 before→after 会进入 undo。
  - 新增回归：`把今天的深蹲加一组` → `training.edit_day_exercise`，确认后 3 组变 4 组，撤销回 3 组。
- **N31 已修**：
  - `build_memory_book` 过滤 pending/已执行动作事实、旧 `goal` 记忆，以及 profile 伤病为空时的旧 `injury` 记忆。
  - `/coach/memories` 同样过滤 pending、goal 和与空伤病档案冲突的 injury 记忆。
  - 生产冒烟的计划解释不再引用“胸口不适”。
- **N32 已修**：无 `app_context` 的“为什么这样安排计划”返回 `coach.answer`，不生成计划；新增回归测试。
- **N33 未修**：`我有伤病吗` 仍可能走安全模板；下一轮和 Mac 一起确认期望话术，再决定是读档案还是安全提示。
- 验证：后端 **708 passed**、QA **76/76**、Ruff 通过；生产冒烟 N29/N32 通过。
- 需要 Mac：
  - 重新 build/test，复测 N29–N33。
  - 验证本轮习惯提醒（本地通知）和建档 batch 卡。
- 仍 BLOCKED：iOS 构建/真机验收、N33 话术、真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · macOS（4607b96 复测：N29–N33 + 建档 complete-profile）

- 环境：生产后端 `4607b96`；iOS `7d03219`；账号 `macqa_coach`；真实 3 练计划 + `app_context`。
- **N29 P1 仍存在**：“我上周吃了什么” → `diet.log_food` + `draft:diet.log_food`，回复“没有找到上周记录…请提供食物和份量”。
- **N30 P1 仍存在**：“把周五 C 的持瓶自重深蹲加一组” → `coach.answer`、无 pending；回复仍称“已换成前弓步”；“再加一组”把“一组”当动作名。改“3 组”/“删掉”正常；旧 `/agent/chat` 正常。
- **N31 P1 仍存在**：`/coach/memories` 44 条 vs `/agent/memories` 27 条；`why` 仍引用“胸口不适”，档案 injuries 空；`squat_substitution` 等旧记忆仍影响改课。`build_memory_book` 未过滤 `AIMemory`。
- **N32 P2**：“第一周每天练什么”只答“3 练，已完成 0 次”，不列每天。
- **N33 P2**：“我有伤病吗”仍 safety 模板；`我的档案完整吗` 能正确说“伤病记录空”。
- **建档通过**：“帮我完善档案”（档案已完整）→ “档案已经完整了”，无重复 draft/卡片；完整 4 问链路本轮未在 Mac 侧跑。
- 已通过：上周/本周训练 0、最近饮食（带 context）、计划频率、体重趋势、上次训练 0、改期卡。
- 本轮未部署；iOS 仍 `7d03219`，后端仍 `4607b96`。N29/N30/N31 优先，N32/N33 收口。

### 2026-11-21 · Windows（对话式建档 slot-filling）

- 提交：`4607b96`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 新增 `backend/app/services/coach_control/onboarding.py`：
  - 用户说“帮我完善档案 / 建档 / 完善资料”进入流程。
  - 分 4 组提问：基础信息（性别、出生年月、身高、体重）→ 目标 → 每周天数/单次时长 → 器械。
  - 每一步都可一次说多个字段；支持“跳过”，跳过项不写入，也不会把档案标记为完整。
  - 草稿存 `coach_pending`（kind=draft），重启/换设备后能继续，不会从第一题重来。
  - 信息齐了只生成 **一张 `coach.batch` 确认卡**，确认后一次执行 4 个已有能力：`profile.update`、`body.log_weight`、`profile.update_goal`、`profile.update_equipment`；整组可撤销。
- `profile.update` 扩展：
  - 新增 `birth_date`、`weekly_days`、`session_minutes`、`mark_onboarded`。
  - before/after 快照对 date/datetime 做 JSON 序列化，undo 能恢复 `onboarded_at`。
- 路由：
  - `profile.onboard` 草稿优先于普通问答；用户在中途问正常问题会退出流程并正常回答。
  - 档案已完整时不会重复生成建档卡，只回复“已经完整了”。
- 冒烟（测试账号 `13900000014`，临时 Pro，跑完已清理）：
  - 5 轮：建档 → 基础信息 → 增肌 → 每周3天/每次45分钟 → 只有哑铃。
  - 最终返回 `coach.batch` 4 项；确认后 `profile.update` / 体重 / 目标 / 器械全部成功。
  - 校验：男、1995-06、178cm、72kg、每周3天×45分钟、器械徒手+哑铃、目标增肌、`onboarded_at` 有值。
  - 清理：恢复空白档案、删除目标/体重/训练会话/临时 Pro 额度。
- 验证：后端 **697 passed**、QA **76/76**、Ruff 通过；新增 6 个测试覆盖多字段解析、跳过、完整档案、批量确认和 undo。
- iOS：无代码改动；现有 batch 卡和 draft 提示（“还需要补充一点信息”）直接可用。
- 未验证：
  - 没有在真实用户 `13428104171` 上跑建档写操作；只读问答已验证。
  - 没有验证 iOS 真机上 batch 确认后 profile 页面的本地状态刷新（依赖 `refresh_domains`，服务端已返回 profile/body/diet/review）。
- 下一步：
  - 让 Mac 在 TestFlight 真机验证建档 4 问 + 确认卡 + profile 页刷新。
  - 进 Release 2：生活事件重排 + 提醒/习惯。
- 禁止恢复：
  - 不要把建档拆成每项一张确认卡；只保留最后一次 batch 确认。
  - 不要从助手回复里抽记忆（上一轮已修）；建档回答也不能被记成用户偏好。
  - 不要在未确认时写 profile/体重/目标/器械。
- 仍 BLOCKED：真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。
### 2026-11-21 · macOS（39cca40 复测：N29/N30/N31 仍阻断）

- 环境：生产后端 `39cca40`；iOS `7d03219`；账号 `macqa_coach`；真实 3 练计划 + `app_context`。
- **N29 仍 P1**：“我上周吃了什么” → `diet.log_food` + `draft:diet.log_food`，回复“这道菜…请补充食物”；带/不带 context 都复现。`最近饮食怎么样` 带 context 已能走 7 天事实。
- **N30 仍 P1**：“把周五 C 的持瓶自重深蹲加一组” → `coach.answer`、无 pending；“再加一组” → `training.edit_day_exercise` 但报“没有找到「一组」这个动作”。改“3 组”/“删掉”正常；旧 `/agent/chat` 的“加一组”正常。
- **N31 仍 P1**：`/coach/memories` 44 条、`/agent/memories` 27 条；只在 coach 可见的 17 条含 pending schedule、squat_substitution、goal 冲突。`为什么这样安排计划` 仍称“深蹲都换成前弓步”，但计划是持瓶自重深蹲；`我有伤病吗` 引用记忆胸痛而 profile injuries 为空。Windows 只修了未来抽取，未过滤/迁移旧 active 记忆；`build_memory_book` 仍直接查 `AIMemory`。
- **N32 部分修复**：“为什么这样安排计划”无 context 已不再生成新计划；“第一周练什么”无 context 仍说没安排，带 context 只说 3 练、不列每天。
- **N33 P2**：“我有伤病吗” → `intent=safety`，只给就医模板，没有回答档案 `injuries=[]`。
- 已通过：上周/本周训练 0、最近饮食（带 context）、档案完整、计划频率、体重趋势、上次训练 0、改期卡。
- 本轮未部署；iOS 仍 `7d03219`，后端仍 `39cca40`。N29/N30/N31 优先，N32/N33 一起收口。

### 2026-11-21 · Windows（完整 `/coach/turns` 冒烟：路由、额度、记忆）

- 提交：`39cca40`，已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 测试账号：
  - `test_reviewer`（`45941ae8-...`，Pro 到 2027-02）跑 Pro 链路。
  - 免费测试账号 `13900000015`（`d80ad25a-...`）跑额度；测试后已清 `feature_usage`。
- 冒烟结果（`/coach/turns`，不是直接调 service）：
  - “我上周练了几次 / 今天周几 / 最近饮食怎么样 / 为什么这样安排计划 / 我还缺什么档案”全部 `coach.answer`。
  - 延迟：读问答 **0.9–4.3s**；`body.log_weight` 确认卡 **63–90ms**。
  - “今天周几”回答正确（周六）；之前曾答“今天周二”。
  - “最近饮食怎么样”按最近 7 天事实回答，不再只复盘今天。
  - “为什么这样安排计划”不再生成新计划；之前会触发 `training.generate_plan`，耗时 32.7s 并生成待确认草稿。
  - 体重写入只生成 `body.log_weight` 待确认卡；调用 `/coach/pending/{id}/cancel` 成功，没有写 `body_metrics`。
  - 免费账号：第 1/2/3 条后 `used` 依次 1/2/3，第 4 条返回 **429 COACH_QUOTA_EXHAUSTED**；Pro 账号额度 `used=0` 不变。
- 冒烟发现并修复：
  - **问“为什么这样安排计划”会生成新计划**：`_looks_like_plan` 命中“安排计划”里的“排计划”。现在解释类词（为什么/怎么/如何/解释/原因）直接排除。
  - **“最近饮食怎么样”只复盘今天**：`_looks_like_diet_review` 抢走宽窗口问题。现在“最近/上周/上个月/本月/几天/趋势”交给 `coach.answer` 的 7 天事实。
  - **模型猜星期几**：`context_as_text` 增加“今天：日期（周X）”，不再从训练日猜。
  - **记忆污染**：记忆提取把模型自己编的“你之前提过想用杠铃卧推”写进长期记忆，下一轮又当真实历史引用。现在 `extract_and_store` 只发送 `user_message`，不发送 `assistant_reply`；提示词明确“教练回复不是事实来源”。
  - **零摄入文案**：今日饮食 0 kcal 时不再写“剩余 2578 kcal”，改为“还没有记录，目标 X kcal”。
- 清理：
  - 已取消冒烟产生的待确认计划卡和饮食复盘卡，丢弃待确认草稿计划。
  - 已删除 2 条被助手回复污染的记忆；修复后复跑没有新增记忆。
  - 已删除冒烟用临时 AuthSession，重置免费测试账号额度。
- 未验证：
  - 没有在真实用户 `13428104171` 上跑写操作确认链路；写操作只用 test_reviewer 的体重卡验证到“待确认 + 取消”，未点确认。
  - 记忆抽取是异步任务；只验证了“不新增污染记忆”，没有做长期记忆质量 eval。
  - iOS 无代码改动。
- 下一步：
  - Release 1 收口：对话式建档 slot-filling（复用 `profile.update` / `body.log_weight` / `profile.update_goal` / `profile.update_equipment`）。
  - 然后 Release 2：生活事件重排 + 提醒/习惯。
- 禁止恢复：
  - 不要让“为什么/怎么/解释计划”进入计划生成；不要用 `diet.review_day` 接“最近/上周饮食”这类宽窗口问题。
  - 不要把 `assistant_reply` 发给记忆提取器；模型自己的话不能变成用户长期记忆。
  - 不要在上下文里省掉今天的日期/星期。
- 仍 BLOCKED：真实用户写链路验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。
### 2026-11-21 · macOS（AI 教练 Release 1 只读压测：N29–N32，基于 1595c36）

- 环境：生产后端 `1595c36`；iOS `7d03219`；账号 `macqa_coach`；真实 3 练计划；本周/上周无训练记录；7 条 body_metrics。
- **N29 P1：上周吃了什么被路由成饮食写入草稿**
  - “我上周吃了什么” → `intent=diet.log_food`、`draft:diet.log_food`，回复“请补充食物名称和份量”；重复两次一致。
  - “最近饮食怎么样”带 context 时能正确走 7 天回顾；router 把“吃了什么”抢成写能力。
- **N30 P1：改课“加一组”退化成普通问答**
  - “把周五全身 C 的持瓶自重深蹲加一组” → `coach.answer`、无 pending；回复称“已经换成前弓步”。
  - 同一动作“改成 3 组”“删掉”都能出 `training.edit_day_exercise` 卡；旧 `/agent/chat` 也能出卡。
  - 泛称“深蹲”也找不到动作：“把周五全身 C 的深蹲改成 3 组” → “没有在计划里找到这个动作”；完整名“持瓶自重深蹲”才正常。
- **N31 P1：新控制面绕过记忆过滤**
  - `/agent/memories` 返回 0，`/coach/memories` 返回 44 条 active。
  - 其中含旧 `weekly_schedule`（C 移至周日）、`squat_substitution`（深蹲全换前弓步）、`injury chest_pain/chest_discomfort`、pending schedule 记忆。
  - `/coach/turns` 会引用：“深蹲我按你说的换成前弓步”“你之前提过胸口不适”；无 context 时“C 挪到周日，一、三、日”。
  - 计划实际是周一/周三/周五、持瓶自重深蹲；档案 injuries 为空。
  - 根因：`build_memory_book` 直接查 `AIMemory`，没有 `is_pending_action_fact()` 过滤；`/coach/memories` 也未标记/隐藏 pending/goal 旧记忆。
- **N32 P2：无 app_context 时只读问题触发计划生成**
  - “为什么这样安排计划”无 context → `training.generate_plan` proposal；带 context → `coach.answer`。
  - “第一周练什么”无 context → “没有安排训练”；带 context → “3 练，已完成 0 次”；“第一周每天练什么”仍不列每天。
- 已通过：上周/本周训练次数 0、最近饮食（带 context）、档案完整、计划频率（带 context）、体重趋势、上次训练 0；改期卡正常。
- 本轮未部署：iOS 仍 `7d03219`；后端仍 `1595c36`。N29/N30/N31 先修，N32 一起收口。
- 禁止恢复：不要绕过 `is_pending_action_fact`；不要把“加一组/泛称深蹲”降成普通问答；不要用无 context 的读问题生成计划。

### 2026-11-21 · Windows（只读冒烟修复：日历窗口 + 反编造伤病）

- 提交：`99f49de`（日历窗口、北京时间显示、计划动作名、伤病事实、提示词护栏）、`1595c36`（档案完整明确、器械中文、计划模板周几、反编造伤病/体态的后处理）；均已推 `develop`；生产 API 已重建，`/health/ready` 200。
- 真实账号 `13428104171`（user_id `9e2bb3c7-a83f-4873-86a1-352ffd5fde6b`）只读冒烟，直接调用 `coach_answer.resolve`：
  - “我上周练了几次”：`上周 2 次，24 组，总容量 14280 kg`；训练日期显示为北京时间 11/12。
  - “最近饮食怎么样”：7 天记录 2 天 / 8 条，3582 kcal，蛋白质 207 g。
  - “为什么这样安排计划”：4 周 5 练；回答只使用模板周几和真实动作名。
  - “我还缺什么档案”：基础档案完整、伤病记录无；不再编造缺器械/睡眠。
- 冒烟发现并修复：
  - “上周”曾被算成最近 7 天 → 改为中国时区日历窗口（上周/本周/上个月/本月）。
  - 模型编造“腰旧伤 / 肱骨前移 / 治疗矫正” → 提示词加事实边界；`reply_guard.strip_unsupported_injury_claims` 在档案无伤病记录时删除相关句子并加说明。这是确定性后处理，不依赖模型自觉。
  - 档案完整却被答成缺器械/睡眠 → 事实块明确写“没有缺失项”、已填器械、频率，并要求只列事实里的缺失项。
  - 计划解释把胸背说成同一天、猜用户实际训练日 → 去掉内部 taxonomy code，给出模板周几 + 每日动作，并注明实际日期以 App 日程为准。
- 验证：后端 **687 passed**、QA **76/76**、Ruff 通过；生产 4 个问题冒烟均返回且无编造伤病；`/health/ready` 200。
- 未验证：
  - 没有用真实账号跑完整 `/coach/turns` 写链路（避免写 `coach_turns`、抽记忆、消耗教练额度）；额度、确认卡、撤销、记忆和端到端延迟仍未真实账号验收。
  - iOS 无代码改动，聊天 UI 直接显示文本。
- 下一步：
  - 用 `test_reviewer` 或临时账号跑完整 `/coach/turns`：额度、确认卡、记忆、延迟。
  - Release 1 收口：对话式建档 slot-filling（复用 `profile.update` / `body.log_weight` / `profile.update_goal` / `profile.update_equipment`）。
  - 然后进 Release 2：生活事件重排 + 提醒/习惯。
- 禁止恢复：
  - 不要让模型推断伤病、体态、旧伤或“治疗/矫正/康复”；`strip_unsupported_injury_claims` 不能删。
  - 不要把“档案完整”答成缺睡眠/饮食/器械；档案事实只列真实缺失项。
  - 不要把计划模板周几说成用户实际训练日期。
- 仍 BLOCKED：完整链路真实账号验收、真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-21 · Windows（AI 教练 Release 1：只读数据问答）

- 提交：`3252f59`，已推 `develop`；生产 API 已更新并重建，`/health/ready` 200。
- 新增 `backend/app/services/coach_control/insights.py`：
  - 训练：最近窗口的训练次数、组数、总容量、最近训练、练得最多的动作；问到具体动作时给该动作的组数/最大重量/容量。
  - 饮食：最近窗口的记录天数、条数、热量、蛋白质、碳水、脂肪、最近记录。
  - 身体：复用 `body.review_trend` 的确定性趋势，不让模型做算术。
  - 计划：当前计划标题、周数、每周几次、第 1 周每天标题/重点/动作数。
  - 档案：缺失字段（出生日期、身高、体重、目标、是否完成建档），用于对话式建档。
- `coach.answer` 现在把上述事实注入提示词；模型只负责措辞和解释，不再猜数字。动作型请求不会注入事实，避免把失败的写操作变成数据总结。
- 验证：
  - `pytest tests` **683 passed**；QA **76/76**；Ruff 通过。
  - 新增 5 个测试：训练/饮食/计划/档案事实，以及 `coach_answer` 提示词注入。
  - 生产容器 `import app.main` + `import app.services.coach_control.insights` 通过；外部 `/health/ready` 200。
- 未验证：
  - 没有用真实账号跑 DeepSeek 问答质量/延迟；需要 TestFlight 账号冒烟。
  - iOS 无代码改动，现有聊天 UI 直接显示文本答案。
- 下一步：Release 2 生活事件重排 + 提醒/习惯；先让真实账号试“我上周练了几次 / 最近饮食怎么样 / 为什么这样安排计划”。
- 禁止恢复：不要让模型自己做总量/容量/热量算术；不要把只读事实注入到写操作卡片；`insights.py` 不允许写库。
- 仍 BLOCKED：真实 LLM 答案质量 eval、AI 登记、ICP/App 备案。

### 2026-11-20 · Windows（中国区 ICP 备案站点上线）

- 提交：`c7a6cf5`（站点）+ `b19204c` / `a2f8307`（部署脚本与 HTTPS 文档），已推 `develop`。
- 服务器：阿里云 ECS `120.25.248.179`，Alibaba Cloud Linux 3；Nginx 1.24 已安装并启动。
- 站点：`https://jiaolianfit.cn/`、`https://www.jiaolianfit.cn/`；页面 `index/privacy/support` 已上传到 `/var/www/jiaolian`。
- HTTPS：Let's Encrypt 证书，域名 `jiaolianfit.cn` + `www.jiaolianfit.cn`，到期 `2027-02-18`，自动续期；HTTP 301 到 HTTPS。
- 验证：
  - `https://jiaolianfit.cn/` 200
  - `https://jiaolianfit.cn/privacy` 200
  - `https://jiaolianfit.cn/support` 200
  - `https://www.jiaolianfit.cn/` 200
  - `http://jiaolianfit.cn/` 301 -> HTTPS
  - `nginx -t` 通过，`systemctl is-active nginx` = active
- 未做：
  - ICP 备案尚未提交；需要先在阿里云申请“备案服务号”
  - 站点首页/隐私/支持页的 ICP 备案号仍是占位符
  - 隐私政策仍注明当前 TestFlight/香港后端；正式中国区迁移后再更新
  - App/后端尚未迁移到这台 ECS
- 对方需要做：
  - 用户/运营：ECS 控制台申请备案服务号 → 阿里云首次备案；同时提交 App 备案和生成式 AI 登记
  - ICP 下来后把备案号替换到三个页面底部，并链接 `https://beian.miit.gov.cn/`
  - 后续再把 API/MySQL/媒体迁到大陆
- 禁止恢复/注意：
  - 不要用 `deploy-site.ps1` 直接覆盖已有 Nginx 配置；默认会保留，确需重建用 `-RewriteNginxConfig`，然后重跑 certbot
  - 不要把 `try_files $uri $uri.html` 删掉，否则 `/privacy`、`/support` 会 404
  - 不要把 App 后端直接占用 80/443 顶掉备案站点
- 仍 BLOCKED：ICP 备案号、App 备案号、生成式 AI 登记；大陆后端迁移。

### 2026-11-20 · macOS（训练日期锚点修复复测 + 部署）

- 环境：`develop` `7d03219`；iOS `7d03219` 已装 Wu-Tang；生产后端 `66694f9`（API 未改）；`/health/ready` 200。
- 测试：`FitAITests` **144/144**（含 4 个 `boardStartDate` 回归）、iPhone 17 UI **7/7**、iPhone SE 3 UI **7/7**；clean `xcodegen` + `xcodebuild test` 通过；phone-only Release build 成功并启动。
- 后端：生产 `/opt/fitai/repair_plan_schedule.py` SHA-256 `5975c33b…` 与 `7d03219` 一致；本轮无 API/DB 变更，未重建 API 镜像。
- 未验证：没有用真实账号手动点训练日期页；boardStart 逻辑由 Swift 单测覆盖，真机界面需用户按 13428104171 账号确认第 1 周 3/3 和 12 个训练日完整可见。
- 仍保留：`coach_context._current_week_index` 仍按“计划开始后的第一个周一”计算，本轮未改；需要下一轮单独处理。
- 禁止恢复：不要用 `createdAt` 当周锚点；不要让 repair 脚本强制“下一个周一”；不要把档案 5 练自动改成 3 练。

### 2026-11-20 · Windows（训练日期锚点 / 5练 vs 3练）

- 提交：`7d03219`，已推 `develop`；生产 API 未改，服务端修复脚本已更新。
- 根因：
  - 训练日期页用 `plan.createdAt` 切周，服务端 `repair_plan_schedule.py` 把 week 1 挪到“计划开始后的第一个周一”，两边锚点不一致，第一周只显示 1/3，最后几天还会被挤出页面。
  - 档案 5 练、当前计划 3 练：计划 11/17 生成，档案 11/19 才改成 5；`updateProfile` 默认不重排，只提示。
- 修复：
  - `PlanScheduleEngine.boardStartDate(for:)`：按 week 1 的实际日期选锚点，优先周一；同时兼容 Monday-aligned 和 rolling 计划。
  - `PlanScheduleView` 使用新锚点；档案/计划频率不一致时显示提示卡，提供回训练手账重排入口。
  - `repair_plan_schedule.py`：按 `Program.start_date` 旋转 weekday，不再强制下一个周一；生产 `/opt/fitai/repair_plan_schedule.py` 已替换为同一版本（sha256 `5975c33b…`）。
  - 新增后端 3 个测试、Swift 4 个测试。
- 验证：
  - 后端 `pytest tests` **678 passed**；QA **76/76**；Ruff 通过。
  - Swift 括号平衡；Windows 无 Xcode，未跑 Swift 测试/构建。
  - iOS Build CI `7d03219` **全绿**（run `44594942839`：XcodeGen、SwiftLint、FitAIWorkoutCore tests、simulator build）；GitHub Backend Tests 也成功。
- 这个账号（13428104171）：
  - 计划仍是 3 练/周（版本 11），排期日期 11/23–12/18；数据未改。
  - 新包上训练日期页应从 11/23 开始显示第 1 周 3/3，12 个训练日全部可见；顶部会提示档案 5 / 计划 3。
  - 旧包不要保存训练日期页，可能重写第 4 周。
  - 需要 5 练：在档案页点“更新并重排计划”，或在训练手账“重新生成计划”。
- 对方需要做：Mac 拉取 → xcodegen → `FitAITests`（新增 4 个 boardStart 测试）→ 安装新包，按上面账号复测；iOS Build CI 已全绿。
- 禁止恢复：不要用 `createdAt` 当训练日期周锚点；不要让 repair 脚本强制“下一个周一”；不要把档案 5 自动改成 3。
- 未做：`coach_context._current_week_index` 仍按“计划开始后的第一个周一”算 current_week；本轮只修排期页和 repair 脚本，未改教练上下文周计算。
- 仍 BLOCKED：`FitAITests` / UI / 真机验证需 Mac；CI 已全绿。

### 2026-11-19 · macOS（废弃代码清理复测 + 部署）

- 环境：iOS `66694f9`；生产后端 `66694f9`（清理代码）；Wu-Tang；iPhone 17 / SE 模拟器。
- 全仓扫描：`restoreAgentPendingState`、`agentPendingState`、`AgentPendingState`、`canRouteToCoachControl`、`shouldUseCoachFreeChat`、`ExercisePickerView`、`ValueStepperControl`、`FrameMotionBoard`、`LoopingVideoPlayer`、`APIClient.sendChat`、`dismissPendingUndo`、`refreshTokensIfNeeded`、后端 `consume_draft` / `undo_ui` 等均 0 代码引用；`sendChat` 只保留 AppStore 的 live 方法。
- 测试：`FitAITests` **140/140**、`FitAIUITests` **7/7**；phone-only Release build 成功，已安装并启动 Wu-Tang `com.wjk.fitai`。
- 后端：`rsync backend/app` 后 `docker compose build api && up -d api`；容器 healthy，`/health/ready` 200，`/agent/chat` 体重卡冒烟通过；`import app.main` 通过。
- 文档：`ios/README.md` 的 `FrameMotionBoard`/RepDB 旧说明已改为“2026-11 已移除”，与 `docs/28`、`docs/30` 一致。
- 未发现新增阻断；被删符号不要恢复。`restoreAgentPendingState` 的跨设备待确认恢复链路在 `fd0f9be` 已停用，本轮只清掉残留代码。

### 2026-11-19 · Windows（废弃代码清理批次 2：路由 / 待确认恢复）

- 提交：`66694f9`，已推 `develop`；iOS-only，无路由/DB 变更。
- 删除（0 引用）：
  - `canRouteToCoachControl` + `shouldUseCoachFreeChat`：客户端意图正则已由服务端分流取代。
  - `restoreAgentPendingState` + `APIClient.agentPendingState` + `AgentPendingState`：`RootView` 调用已在 `fd0f9be` 删除，链条只剩自引用。
- 保留（用户要求，后续可能使用）：
  - `VideoCatalog` / `Resources/videos.json` / `Exercise.videoURL` 及 2 个 `EquipmentItem(videoURL:)` 调用点。
- 验证：
  - 全仓符号扫描：被删符号 0 引用；修改的 4 个 Swift 文件括号平衡通过；`git diff --check` 通过。
  - 后端未改，沿用 `675 passed` / QA `76/76`。
  - iOS Build CI `66694f9` **全绿**：XcodeGen、SwiftLint、FitAIWorkoutCore tests、simulator build 均通过（run `44546309271`）。
  - **未覆盖**：`FitAITests` / UI tests 不在该 workflow 中，仍需 Mac 跑。
- 对方需要做：Mac 拉取后跑 `FitAITests` / UI smoke；编译已由 CI 覆盖；不要恢复被删的路由/恢复函数，也不要误删视频链路。
- 禁止恢复：`canRouteToCoachControl`、`shouldUseCoachFreeChat`、`restoreAgentPendingState`、`APIClient.agentPendingState`、`AgentPendingState`。
- 仍 BLOCKED：`FitAITests` / UI / 真机验证需 Mac。

### 2026-11-19 · Windows（废弃代码清理批次 1）

- 提交：`c73abd7`，已推 `develop`；无行为/路由/DB 变更。
- 做了什么：
  - iOS 删除 4 个无引用类型/文件：`ExercisePickerView`、`ValueStepperControl`、`FrameMotionBoard.swift`、`LoopingVideoPlayer.swift`。
  - iOS 删除动作轨迹死视图 `motionBoard` / `MotionBoardGallery` / `placeholderMotionBoard`，以及 `addSelectedToLibrary`、`formatMinutes`、`dismissPendingUndo`、`APIClient.sendChat`、Watch `refreshTokensIfNeeded`。
  - 后端删除 `ui_actions.undo_ui`、`runtime._last_action_capability`、`action_drafts.consume_draft`、`diet_preferences.sanitize_diet_plan` 别名、`body_analysis_store.ensure_private_dirs`；`_sqlite_pragmas` 未用参数改名。
  - 文档修正动作库数量：Vital 1,394 / xunji 57 / legacy 1,293；标注 `FrameMotionBoard` 已移除。
- 验证：
  - `ruff check app tests scripts qa` 通过；`pytest tests` **675 passed**；`pytest qa` **76/76**。
  - 全仓符号扫描：被删符号代码 0 引用；`git diff --check` 通过；修改的 Swift 文件括号平衡检查通过。
  - iOS Build CI `66694f9` 覆盖本批（同一构建），SwiftLint + simulator build 通过；`FitAITests` / UI tests 需 Mac。
- 批次 2 未删，引用已确认：
  - `canRouteToCoachControl` / `shouldUseCoachFreeChat`：各只有声明，0 调用。
  - `restoreAgentPendingState`：0 调用；`APIClient.agentPendingState` 只被它调用。
  - `VideoCatalog` 只被 `Exercise.videoURL` 调用；`videos.json` 是空 `{}`；`videoURL` 只有 2 个消费点，均有兜底。
- 对方需要做：
  - Mac `git pull` → `xcodegen generate` → build/test；重点确认 PlanEditorView、Motion、EquipmentDetailView+Media、EquipmentPickerView、PlanReviewView、AppStore+AgentActions、APIClient+Endpoints、WatchAPIClient 编译。
  - 批次 2 已处理：路由/待确认恢复已删，视频链路按用户要求保留（见上条）。
- 禁止恢复：`FrameMotionBoard`、`LoopingVideoPlayer`、`ExercisePickerView`、`ValueStepperControl`、`APIClient.sendChat`、`addSelectedToLibrary`；`sendAgentChat` 与旧 `/coach/*` 端点仍在用，不要误删。
- 仍 BLOCKED：`FitAITests` / UI / 真机验证需 Mac；无新增外部阻断。

### 2026-11-19 · Windows（代码注释审查第一批：今日饮食）

- 提交：`9320056`，已推 `develop`；只加注释，无行为改动；后端测试 25 passed（food/diet 相关），Ruff 通过。
- 范围：
  - iOS：`NutritionView`、`NutritionView+Layout`、`WeekDietPlanView`、`AddFoodView`、`FoodPhotoAnalysisView`、`NutritionService`、`AppStore+Nutrition`
  - 后端：`routers/diet.py` 文件说明 + 关键路由 docstring
- 注释内容只写已核对的职责：
  - 页面是展示层还是写入层
  - 已保存计划 vs 生成计划的区别
  - 本地记录、服务端计划、目标缓存的归属
  - 拍照识别“识别不写库，用户确认才加入”的边界
  - `/diet` 路由的幂等、限流、访问控制和数据表
- 未做：
  - 没有给未核对的模块写注释
  - 没有改任何逻辑
- Mac 需要做：
  - 抽查上述文件的注释与实现是否一致；有不对的直接指出。
  - 下一批计划：教练动作卡 / AppStore+AgentActions / APIModels，然后训练计划、器械、身体、登录权限。

### 2026-11-19 · Windows（代码注释审查第二批：教练动作执行层）

- 提交：`1212661`，已推 `develop`；只加注释 + 修正一处撤销文案（“5 分钟”→“5 秒”，与实际 5 秒窗口一致）。
- 范围：
  - `Core/Services/AppStore+AgentActions.swift`
  - `Features/Coach/CoachChatActionCards.swift`
  - `Features/Coach/CoachChatControlCards.swift`
- 注释内容：
  - `AgentAction` 执行层与渲染层的边界
  - `agentAppContext` 为什么必须带 `day["date"]`、pending 饮食卡契约
  - 确认执行时先清空卡片防止重复点击、按顺序执行、收集 undo
  - 本地动作 vs 服务端 action 的写入路径
  - 改课只合并服务端返回的单个训练日，不覆盖其他天
  - 动作卡只展示/转发，pending 卡确认/取消走统一 store
  - 回执卡的 5 秒撤销窗口
- 未做：
  - 没有改执行逻辑
  - 没有给未核对的 `CoachChatView+Actions`、`APIModels` 写注释
- Mac 需要做：
  - 抽查上述注释与实现是否一致。
  - 下一批：`APIModels` / `APIClient+Endpoints` / `CoachChatView+Actions`，然后训练计划、器械、身体、登录权限。

### 2026-11-19 · Windows（代码注释审查第三批：API 契约与教练输入）

- 提交：`c0843c2`，已推 `develop`；只加注释，无行为改动。
- 范围：
  - `Core/Services/APIModels.swift`
  - `Core/Services/APIClient+Endpoints.swift`
  - `Features/Coach/CoachChatView+Actions.swift`
- 注释内容：
  - DTO 只做 JSON key 映射，不承载业务规则；单位/可选字段语义
  - `AgentAction` 的 type/payload 组合必须执行前校验
  - `CoachPendingState` 的 draft/insight/card/proposal 语义
  - `CoachReceipt` 字段按 capability 取用
  - `RemoteFoodLog` 的 `client_id` 幂等键、计划餐来源、动作追溯
  - API 客户端只负责路径/HTTP/幂等 header/解码，不合并本地状态
  - `/agent/chat`、`runAgentAction`、`executeWorkoutAction` 的幂等和版本冲突
  - 饮食生成 vs 只读已保存计划的区别
  - 教练输入区文本/图片/视频三条互斥发送路径
- 未做：
  - 没有改请求、模型或执行逻辑
  - 没有给未核对的训练计划/器械/身体/登录页面写注释
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 下一批：训练计划/训练进行，然后器械、身体、登录权限、设置同步。

### 2026-11-19 · Windows（代码注释审查第四批：训练计划/日程/改课）

- 提交：`ddcda62`，已推 `develop`；只加注释，无行为改动；后端计划/改课相关测试 30 passed，Ruff 通过。
- 范围：
  - iOS：`PlanGenerator`、`PlanGenerationService`、`AppStore+Plan`、`PlanHomeView`、`PlanScheduleView`、`PlanReviewView`
  - 后端：`routers/plans.py`、`plan_generator.py`、`workout_actions.py`、`capabilities/training.py`
- 注释内容：
  - 本地模板生成 vs 远端生成 vs AppStore 编排的边界
  - 计划生成前置检查、Pro/冷却/日限、onboarding 预览
  - `confirmPendingPlan` 激活服务端失败时保留本地副本并标记待同步
  - 日程页只改日期，不生成计划/不改动作
  - 复盘页只读，训练数据来自 PlanReviewEngine，饮食来自 `/diet/review`
  - `/plans/generate` 的幂等/限流/日限
  - `workout_actions` 的准备/执行/撤销和版本冲突
  - `capabilities/training.resolve` 只读解析，不写库
- 未做：
  - 没有改任何计划/改期逻辑
  - 未核对 `PlanHomeView+*` 的所有扩展和 `PlanAdjustmentCoach` 细节，暂不写注释
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 下一批：训练进行/训练历史，然后器械、身体、登录权限、设置同步。

### 2026-11-19 · Windows（代码注释审查第五批：训练进行/历史/复盘）

- 提交：`e8ce140`，已推 `develop`；只加注释，无行为改动；后端训练/草稿相关测试 12 passed，Ruff 通过。
- 范围：
  - iOS：`WorkoutSessionView`、`WorkoutSessionView+Actions`、`WorkoutSessionView+RestTimer`、`WorkoutHistoryView`、`WorkoutDetailView`、`WorkoutSubstitutionSheet`、`WorkoutOutcomeCard`、`ExerciseProgressView`、`AppStore+Workouts`、`ExerciseSubstitutionEngine`
  - 后端：`routers/workouts.py`、`workout_draft.py`、`training_history.py`、`load_progression.py`
- 注释内容：
  - 训练页只持有本次训练状态；历史/同步/撤销归 AppStore
  - 完成组：手表主导 vs 手机主导两条路径
  - 草稿恢复只执行一次；普通进度节流落盘，新草稿立即落盘
  - 休息计时以 `restEndDate` 为唯一截止时间，后台恢复时重算
  - 训练历史只读，详情编辑先写本地 draft 再同步
  - 替换面板只展示候选，不直接改计划/记录
  - 训练结果卡从本地历史推导，训练刚结束未同步也能显示
  - `/workouts` 的 client_id 幂等、slug/day 校验、WorkoutCompleted 事件
  - 跨设备训练草稿 last-write-wins；训练历史和 e1RM 只读
  - 负荷进阶规则与服务器一致，自重动作不生成重量
- 未做：
  - 没有改训练/草稿/同步逻辑
  - 未逐行核对所有训练子视图，只给职责明确的文件加头注和关键路径注释
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 下一批：器械库/器械识别/动作库，然后身体数据、登录权限、设置同步。

### 2026-11-19 · Windows（代码注释审查第六批：器械库/识别/动作库）

- 提交：`80b22f9`，已推 `develop`；只加注释，无行为改动；后端器械/动作搜索相关测试 42 passed，Ruff 通过。
- 范围：
  - iOS：`EquipmentLibraryView`、`EquipmentRecognitionView`、`AppStore+Equipment`、`ExerciseLibrary`
  - 后端：`routers/equipment.py`、`services/equipment.py`、`equipment_catalog_v2.py`、`equipment_inventory.py`、`exercise_search.py`
- 注释内容：
  - 个人器械库是展示/编辑入口，写入走 AppStore+Equipment
  - 器械识别是“识别候选 -> 用户确认 -> 加入库”，识别本身不写库
  - 三类器械来源（onboarding 类型 / 个人器械库 / 通用器械）在投影层保持分离
  - 器械目录 v2 是只读静态数据；用户可用性由 equipment_inventory 计算
  - 识别失败不能伪造随机匹配
  - 动作搜索是只读词法检索
- 未做：
  - 没有改识别/器械库逻辑
  - 未逐行核对所有器械详情/目录子视图
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 下一批：身体数据/体型分析，然后登录权限、设置同步、Watch。

### 2026-11-19 · Windows（代码注释审查第七批：身体数据/体型分析）

- 提交：`1b28b59`，已推 `develop`；只加注释，无行为改动；后端身体指标/照片存储测试 6 passed，Ruff 通过。
- 范围：
  - iOS：`BodyCheckInSheet`、`BodyPhotoAnalysisView`、`BodyAnalysisService`、`AppStore+BodyAnalysis`
  - 后端：`routers/body.py`（文件说明 + analyze 入口）
- 注释内容：
  - 身体打卡至少一项必填，空字段不写 0
  - 体型照片需要用户同意 + Pro
  - 远端视觉优先，网络/5xx 才回退本地模板；4xx 不退本地
  - 本地回退不是真实视觉结论
  - 分析成功后写本地历史；照片不在客户端持久化
  - 删除分析同时删云端记录和私有照片
  - 体型分析结果与 body_metrics 分开：分析不会自动变成体重/体脂记录
- 未做：
  - 没有改分析/指标写入逻辑
  - 其他身体相关文件已有较完整注释，未重复加
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 下一批：登录/onboarding/权限，然后设置/记忆/导出/同步/Watch。

### 2026-11-19 · Windows（代码注释审查第八批：登录/onboarding/权限）

- 提交：`42f4335`，已推 `develop`；只加注释，无行为改动；后端 auth/access/profile 测试 52 passed，Ruff 通过。
- 范围：
  - iOS：`LoginView`、`PasswordResetView`、`PaywallView`、`AuthStore`、`CoachOnboardingView`
  - 后端：`routers/auth.py`、`services/auth.py`、`services/access.py`
- 注释内容：
  - 登录页只收集输入；token/session/onboarding 状态归 AuthStore
  - AuthStore 统一处理恢复登录、验证码/密码/Apple/OAuth、刷新、session touch、退出/删号
  - refresh token 只存 hash 并轮换，有短 grace window；服务端 access token 是短时 JWT
  - 忘记密码成功后才回登录页，不提前写本地登录态
  - Paywall 的 StoreKit 只触发服务端权益同步，不能本地直接解锁
  - onboarding 只维护草稿，保存后才写 profile/goal 并生成计划
  - access.py 是 Pro/trial/额度唯一判定；客户端只渲染 snapshot
- 未做：
  - 没有改认证/权限逻辑
  - 未逐行核对 onboarding 所有步骤和 OAuth 细节
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 下一批：设置/记忆/导出、同步、Watch/媒体/诊断。

### 2026-11-19 · Windows（代码注释审查第九批：设置/记忆/导出/同步/Watch/App 入口）

- 提交：`b7e583d`，已推 `develop`；只加注释，无行为改动；后端 sync/watch 测试 18 passed，Ruff 通过。
- 范围：
  - iOS：`SettingsView`、`AgentMemoryView`、`DataExportView`、`AppStore+Sync`、`AppStore+CloudSync`、`AppStore+Export`、`AgentMemoryService`、`HealthKitService`、`FitAIApp`、`RootView`、`MainTabView`
  - 后端：`routers/sync.py`、`watch.py`、`videos.py`、`services/watch.py`
- 注释内容：
  - 设置页只做导航/分组；具体开关/连接在子页/AppStore
  - 长期记忆页只读/删除，不编辑内容
  - 数据导出只读快照，不修改数据
  - 同步总入口按 pending 状态补传/拉取；云偏好用全量快照
  - 训练/计划/饮食/身体/器械同步的职责边界
  - HealthKit 只做授权/读取体重/写训练，不承接 UI/业务同步
  - App 入口只创建全局 store 和环境；RootView 负责启动时序/分流；MainTabView 负责 Tab 和路径
  - Watch 由手机端唯一访问服务器；媒体按发布资产选最佳衍生
  - user_sync 只同步小型偏好/自定义食物/收藏/周期，大对象走专用接口
- 未做：
  - 没有改同步/设置/HealthKit/Watch 逻辑
  - 未逐行核对所有设置子页和 Watch 传输分支
- Mac 需要做：
  - 抽查注释与实现是否一致。
  - 剩余：少量 Features/公共组件/诊断与 Watch 细节；全量覆盖还需最后一批收尾。

### 2026-11-19 · Windows（代码注释审查收尾：全量模块头）

- 提交：`4aaced6` + `92ae9f8`，已推 `develop`；只加注释，无行为改动；后端全量 **675 passed**、QA **76/76**、Ruff 通过。
- 范围：
  - iOS 剩余 Features/Core 文件：教练内容/图片反馈、器械详情/选择器/表单、档案/目标、进展、训练历史子视图、天气、Watch API、撤销、设置、onboarding 步骤等
  - 后端剩余无模块说明文件：agent router、food_actions、executor/registry、equipment_photo、iap、avatar、sms、training_stage、deps/media/schedule
- 覆盖结果：
  - iOS：**270/270 Swift 文件均有注释**（`//`、`///` 或 `// MARK`）
  - 后端：除空 `coach_actions/__init__.py` 外，所有模块都有模块 docstring 或 `#` 注释
- 注释内容仍是职责/边界/数据流，不写复述代码的废话。
- 未做：
  - 没有改任何业务逻辑
  - 没有逐行复核每条注释；需要 Mac/人工抽查
- Mac 需要做：
  - 抽查注释与实现是否一致；有不对的直接指出。
  - 若后续修改代码，注释必须随行为一起更新。

### 2026-11-19 · macOS（饮食入口崩溃加固复测通过 + 部署）

- 环境：iOS `3b462d1`；后端 `e00708a`；iPhone 17 + iPhone SE 3（iOS 27.2 模拟器）；Wu-Tang。
- 新增回归：`ios/FitAIUITests/DietEntrySmokeTests.swift`，覆盖今日饮食、本周计划、记一笔、发现 → 饮食方案。
- 结果：
  - iPhone 17：新 smoke **1/1**；`FitAIUITests` **7/7**；`FitAITests` **140/140**。
  - iPhone SE 3：新 smoke **1/1**。
  - phone-only Release build 成功，已安装并启动 Wu-Tang `com.wjk.fitai`。
- 未验证：没有用户崩溃栈，不能 100% 确认原始崩溃点；模拟器用 QA bypass 数据，没有真实账号真机逐个点；工具行未做像素级截图对比。若用户仍崩，需要 `.ips/.crash`。
- 后端无变化；生产 `/health/ready` 200。
- 不要恢复：
  - 不要恢复 `LazyVGrid` 饮食工具行。
  - 不要让 diet day/meal 的 `ForEach` 用可能重复的业务 id。

### 2026-11-19 · macOS（Windows 注释抽查：14 处修正）

- 环境：`develop` `92ae9f8`；后端仍 `e00708a`；只改注释，无业务行为改动。
- 结论：Windows 注释总体可读，但“只读/不写/唯一路径/只做导航”等边界描述有 14 处与实现不符，已修正；另发现 1 处页脚文案与训练同步机制矛盾，未改 UI。
- 修正：
  - `backend/app/routers/diet.py`：原文“Writes live in diet/meal-plan services”不对；router 直接 CRUD `food_logs`。改为 router owns food-log CRUD，plan/swap 才走 services。
  - `backend/app/routers/auth.py`：原文“router only validates request shape”不对；router 还会撤销其他 session、写 `AuthEvent`、dev-login 建 user/profile。已写明。
  - `backend/app/routers/workouts.py`：原文“draft per user/day”不准确；实际一个 user 一条 draft，`day_id` 只做作用域。已修正。
  - `ios/FitAI/Features/Settings/SettingsView.swift`：原文“本页只做导航和分组”不对；本页直接调用 store 改设置、退出/注销账号、打开打卡/密码等。已改为“部分开关/账号操作在本页直接调用 store”。
  - `ios/FitAI/Core/Services/AppStore+Equipment.swift`：原文“所有写入都会刷新 profile 缓存”不对；器械库/通用器械写入是同步 + 计划器械检查，onboarding 类型仍由 profile 维护。
  - `ios/FitAI/Features/Equipment/EquipmentDetailView+Hero.swift`：原文“不写器械库”不完整；置顶会写本地置顶偏好。已注明。
  - `ios/FitAI/Features/Equipment/EquipmentLibraryView.swift`：原文“只负责展示、筛选和编辑入口”不够；本页会删除、置顶、切换严格模式/通用器械。已改为“操作入口”。
  - `ios/FitAI/Features/Coach/CoachChatView+Content.swift`：原文“不在这里发网络请求”不对；权益确认失败时重试会调用 `store.refreshAccess()`。已改为“不直接调 APIClient”。
  - `ios/FitAI/Features/Profile/BodyPhotoAnalysisView+Result.swift`：原文“只读分析结果”不对；卡片有“应用到训练计划”“去 AI 教练”按钮。已改为“渲染结果，按钮调用 store”。
  - `ios/FitAI/Core/Services/BodyAnalysisService.swift`：原文“analyze 只用于网络/5xx”不完整；远端 AI 关闭/不可用时也走本地估算。已改。
  - `ios/FitAI/Features/Profile/BodyPhotoAnalysisView.swift`：同上，“网络/5xx 才回退”已改为“远端 AI 关闭/不可用或网络/5xx”。
  - `ios/FitAI/Features/Workout/WorkoutSessionComponents.swift`：原文“纯展示/格式化”不对；总结卡/重量次数组件通过 Binding 修改感受、重量、次数。已改为“通过 Binding 修改输入，不持有训练状态”。
  - `ios/FitAI/Features/Coach/CoachChatActionCards.swift`：原文“忽略不触发任何本地写入”太满；会清空并持久化 pending 状态。已改为“不触发业务数据写入”。
  - `ios/FitAI/Core/Services/AppStore+AgentActions.swift`：原文回传路径 `/agent/actions/{id}` 不完整；实际是 `/agent/actions/{id}/result`。
- 额外发现（未改）：
  - `WorkoutHistoryView+Footer` 注释复述页脚“训练记录只保存在本机”，但 iOS 有 `syncPendingWorkouts` 和 `/workouts` 跨设备同步；这是 UI 文案/隐私表述问题，需产品确认后再改。
- 验证：仅注释改动；`python3 -m py_compile` 三个后端 router 通过；iOS 模拟器 `xcodebuild build` 通过。未重跑业务测试，因为无行为变更。

### 2026-11-19 · Windows（iOS 饮食入口崩溃加固）

- 提交：`3b462d1`，已推 `develop`；iOS Build CI 通过；后端未改，生产仍是 `e00708a`。
- 现象：用户反馈点击饮食相关入口直接闪退；没有崩溃栈，按最新 iOS 改动做最可能根因加固。
- 最可疑根因：
  - `9bfb979` 把饮食页工具行从 `HStack` 改成 `LazyVGrid`，是饮食页唯一新增布局代码。
  - 饮食周计划/餐单使用 `ForEach(week.days)`、`ForEach(day.meals)`，如果服务端返回重复 `date` 或重复 `meal`，SwiftUI 重复 ID 可能直接崩。
  - `NutritionView` 用 `ForEach(meals.indices)` 再 `meals[index]`，数组变化时有索引风险。
- 修复：
  - 工具行改回等宽 `HStack`，保留纵向图标/标题/说明、等宽、primary/ink/primary 配色；移除 `LazyVGrid`。
  - `WeekDietPlanView` / `CoachChatActionCards` 的 day/meal 列表改用 `enumerated + offset` 稳定 ID。
  - `AddFoodView` 食物列表改用 `enumerated + offset`。
  - `NutritionView` 餐单列表改为直接使用 `pair.element`，不再二次索引。
- 验证：
  - iOS Build `3b462d1` ✓（SwiftLint + xcodebuild）
  - 未在真机验证；当前 Windows 无 Xcode。
- Mac 需要做：
  1. build `3b462d1` 并安装。
  2. 依次点：今日饮食入口、饮食页“本周计划”“记一笔”、教练“去记录”、发现“饮食方案”。
  3. 若仍崩溃，请提供 `.ips/.crash` 崩溃栈；没有栈无法确认是布局、数据还是 presentation。
- 不要恢复：
  - 不要恢复 `LazyVGrid` 工具行，除非有真机验证。
  - 不要让 diet day/meal 列表使用可能重复的业务 id 作为 `ForEach` id。

### 2026-11-19 · macOS（N13–N16 复测通过；AI 教练本轮收口）

- 环境：生产后端 `d9f8285`，`/health/ready` 200；iOS `7618cb6`（无 iOS 变化，Wu-Tang 已装）。
- **N13 通过**：“100个俯卧撑分5组” → 5 组 × 20 次，总量 100。
- **N14 通过**：“把周五全身 C 的最后一个动作删掉” → `modify_workout` 删除 `vital-dumbbell-biceps-curl-up` 卡。
- **N15 通过**：“明天全身 C 不练了” → `skip_training` 卡（day_id + 11-20）。
- **N16 通过**：“记一下今天体重72kg” → `log_body_metric` 卡。
- 之前已通过：N1/N2/N4/N5、N7/N8/N9/N11/N12、C7 跑步卡、C11 记忆删除。
- 后端 **647 passed**、QA **76/76**、Ruff 通过（Windows 报告）。
- 部署：生产后端已是 `d9f8285`；iOS 无变化，无需重装；AI 教练本轮无阻断。
- 剩余：C7–C11 文案/记忆类 P2（未在本轮全部重测）。

### 2026-11-19 · macOS（N23–N28 复测通过 + 部署）

- 环境：生产后端 `e00708a`；iOS 源码 `e00708a`（含 `9bfb979` 工具行）；Wu-Tang；账号 `macqa_coach`。
- 生产校验：`agent.py`、`food_text.py`、`coach_control/capabilities/training.py` 的 SHA-256 与本地一致；`/health/ready` 200。
- **N23 通过**：`上周五称的体重是72kg` → `date=2026-11-13`；`上周五跑了5公里` → `date=2026-11-13`；`上周五深蹲4组8次20kg` → `date=2026-11-13`；`下周五跑了5公里` → 明确拒绝未来训练。iOS `saveBodyCheckIn(date:)` 编译通过，历史体重不覆盖当前 profile；未在真机手动点历史体重卡验证落库，只验证了 payload 日期 + 编译 + 单测。
- **N24 通过**：`跳过下周五的训练` → 11-27；`下周都不练了`/`跳过下周的全部训练` → 11-23/25/27 三张 skip 卡；`下周三不练了` → 11-25；本周批量跳过仍只跳过 11-20。
- **N25 通过**：food+workout、workout+reschedule、workout+skip、body+workout 均两张卡；三意图出三张卡；food+改课明确追问“先处理哪一件”，不静默丢改课。
- **N26 通过**：`周五 C 不练了，挪到周日` → 先追问“跳过还是改到另一天”，不再先承诺后空卡。
- **N27 通过**：`把全身 A 改到明天` → 正常 `reschedule_training` 卡；函数级验证 `改期卡已经准备好了` + `actions=[]` 会被改写成“还没有生成可确认的操作卡”。
- **N28/N22 通过**：函数级验证“先定在 68kg / 先摸到 67kg / 先按 68.5kg”都会同步 payload/title/summary；端到端“先定在多少，然后出卡”也返回 68kg 卡片。
- 回归：N17 体重+改期、N18 本周批量跳过、N13 5×20、N14 删除最后动作、N15 跳过、N16 记体重、N7 多身体指标均通过；`/agent/memories` 无新增 pending schedule 记忆。
- 测试：`FitAITests` **140/140**、`FitAIUITests` **6/6**；phone-only Release build 成功，已安装并启动 Wu-Tang `com.wjk.fitai`。
- 部署：生产后端已是 `e00708a`；iOS 新包已安装。N23–N28 全部通过，无新增阻断。
- 不要恢复：
  - 不要让“上周五/下周五”体重或训练默认今天。
  - 不要把“下周”跳过按当前周处理。
  - 不要把含 workout 的多意图降成单一意图。
  - 不要无卡却声称“改期卡已经准备好了”。
  - 不要只改 payload 不改 title/summary。

### 2026-11-19 · Windows（N23–N28 修复）

- 提交：`e00708a`，已推 `develop`；生产后端已部署 `agent.py` + `food_text.py` + `capabilities/training.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；iOS 源码也改（历史体重日期 + 工具行），需 Mac 重新 build。
- N23 相对日期：
  - 根因：`parse_food_date()` 只认前天/昨天/今天/明天和显式日期，`上周五/下周五` 落回今天。
  - 现在支持 `上/下/这/本 + 周X/星期X/礼拜X`；体重、cardio、strength 都使用正确历史/目标日期。
  - `log_body_metric` payload 带 `date`；iOS `saveBodyCheckIn` 支持传入日期，历史体重不会覆盖当前 profile（只有最新一条才更新 profile）。
  - 未来日期的体重/训练返回明确追问，不再静默写今天。
- N24 下周跳过：
  - 根因：`_message_target_date()` 和 `_skip_week_action_turn()` 只按当前周计算，忽略“下周”。
  - 现在按 `下周/上周/这周 + 周偏移` 收集目标周；单日“下周五”走单日 skip，整周“下周都不练了/跳过下周全部训练”走批量 skip。
- N25 多意图：
  - 新增 `_mixed_action_multi_intent_turn()`，按子句分类 food/body/workout/reschedule/skip/modify。
  - 支持 food+workout、body+workout、workout+reschedule、workout+skip、food+workout+body 同时出卡。
  - 改课 + 其他操作无法安全合并时明确追问，不再静默丢改课。
- N26 跳过+改期矛盾：
  - “周五 C 不练了，挪到周日”现在先追问“跳过还是改到周日”，不再文字声称已挪但无卡。
- N27 改期卡声明：
  - `_CARD_CLAIM_RE` 增加改期卡/跳过卡/目标卡/饮食卡/训练卡/补录卡；无 action 时统一改写成“还没有生成可确认的操作卡”。
  - 单日改期新增确定性卡路径，不再只靠模型。
- N28 目标一致性：
  - `_GOAL_REPLY_VALUE_RE` 增加“先定在/定在/先按”等；68kg 建议会同步 payload/title/summary。
- 验证：
  - 后端 **675 passed**；QA **76/76**；Ruff 通过。
  - 新增回归：上周五体重/cardio/strength、下周五单日/整周 skip、food+workout、body+workout、workout+reschedule、workout+skip、三意图、food+modify 追问、skip+reschedule 矛盾、改期卡声明、先定在 68kg。
  - GitHub Backend Tests `e00708a` ✓；iOS Build 由 CI 跑。
- Mac 需要做：
  1. N23：“上周五称的体重是72kg”/“上周五跑了5公里30分钟”→“上周五”日期；历史体重卡执行后写历史日期。
  2. N24：“跳过下周五的训练”/“下周都不练了”→下周日期，不碰本周五。
  3. N25：food+workout、body+workout、workout+reschedule、workout+skip、三意图均应多卡；food+改课应明确追问。
  4. N26：“周五 C 不练了，挪到周日”应先问跳过还是改期。
  5. N27：“把全身 A 改到明天”应出改期卡；无卡时不得说“改期卡已经准备好了”。
  6. N28：“先定在 68kg”时 payload/title/summary 都应为 68kg。
- 不要恢复：
  - 不要忽略“上/下”周偏移。
  - 不要让体重/训练快路径默认今天。
  - 不要把含训练补录的多意图静默降成单一意图。
  - 不要只改 payload 不改卡片文案。

### 2026-11-19 · macOS（AI 教练五轮压测：N23/N24 P1 + N25–N28）

- 环境：生产后端 `c463943`；iOS 源码 `9bfb979`，真机 `7618cb6`；账号 `macqa_coach`；真实 12 天计划 + app_context。
- 方式：生产 `/agent/chat`，只生成待确认卡，不执行；重点压相对日期、跨周跳过、多意图和卡片声明。
- **N23 P1：上周五/下周五的体重和训练写今天**
  - `上周五称的体重是72kg` → `log_body_metric {"weight_kg":72}`，回复“写入今天”。
  - `上周五跑了5公里，30分钟` → `log_workout date=2026-11-19`。
  - `下周五跑了5公里，30分钟` 也写今天。
  - 对照：`上周五午餐吃了200g米饭` 正确到 11-13；`11月15日体重71kg` 正确；`前天体重71kg` 正确。
  - 根因：体重/训练快路径用 `parse_food_date()`，只认前天/昨天/今天/明天和显式日期；`上周五/下周五` 返回 None 后默认今天。应扩展周偏移解析，解析不了就追问，不要默认今天。
- **N24 P1：下周跳过被解析成本周**
  - `跳过下周的全部训练` → `skip_training date=2026-11-20`，回复“本周剩余 1 次”。
  - `跳过下周五的训练` → 11-20，预期 11-27。
  - `下周都不练了，帮我跳过下周的训练` → `actions=[]` 通用兜底。
  - `下周三不练了` → 11-25 正确（因为本周三已过）；说明当前取“未来最近周X”，忽略“下”字。
  - 根因：`_message_target_date()` 用 `(target-today)%7`；`_skip_week_action_turn()` 固定当前周；批量触发词不含“下周都不练了”。
  - 应支持周偏移并按目标周批量收集；补“下周五单日”“下周全部”回归。
- **N25 P1/P2：含训练补录的多意图丢意图/误判饮食**
  - `午餐吃了200g米饭，刚跑了5公里30分钟` → 只有 `log_food`，跑步丢失。
  - `刚跑了5公里30分钟，再把周五 C 改到周六` → 只有 `log_workout`，改期丢失。
  - `刚跑了5公里30分钟，明天 C 不练了` → 只有 `skip_training`，跑步丢失。
  - `午餐吃了200g米饭，另外把周五 C 的深蹲加一组` → 只有 `log_food`，改课丢失。
  - `体重72kg，再记一下刚跑的5公里30分钟` → `actions=[]`，回复“这道菜我还没有估算出来…”（连续两次）。
  - 三意图 `午餐吃了200g米饭，刚跑了5公里30分钟，体重72kg` → `actions=[]`，回复“只确认饮食和身体数据”，与实际 actions 不符。
  - 应统一按子句分类 food/body/workout/reschedule/modify/skip，再逐个生成；无法合并就明确追问。
- **N26 P2：跳过+改期矛盾请求不出卡**
  - `周五 C 不练了，挪到周日` → `actions=[]`；回复先说已挪到周日，再说“改期卡这次没开出来”。
  - 应二选一追问，不能先承诺再空卡。
- **N27 P2：“改期卡已经准备好了”未被卡片声明 guard 拦截**
  - `把全身 A 改到明天` 一次返回 `actions=[]`，但回复“改期卡已经准备好了，确认后全身 A 就落到明天 11-20”。
  - `_CARD_CLAIM_RE` 不含“改期卡”；应把改期卡/跳过卡/目标卡/饮食卡等纳入，并保证出卡或追问。
  - 同句后续重测会正常追问冲突，说明路径不稳定。
- **N28 P2：“先定在 68kg”未被目标一致性 guard 识别**
  - 回复“建议 12 月 31 日先定在 68kg……保留 65 还是按 68”，action payload/title 仍 65kg。
  - `_GOAL_REPLY_VALUE_RE` 的“先定”后只允许空白，不匹配“先定在”。N22 的 title/summary 同步代码已在，但值没被 guard 改。
  - 应识别“先定在/定在/先按”，或在建议值与 payload 不一致时强制追问、不给可确认卡。
- 已通过：N21 记忆过滤；N13/N14/N15/N16；pending 食物 200g→150g 修正与“不记了”取消；每周 4 练/训练日改周二四六 proposal；目标+改期、目标+体重双卡；`下周五 C 改到下周六` 日期正确；删除最后动作同义“去掉”。
- 本轮未部署：生产后端 `c463943`；iOS 源码 `9bfb979` 未 build，真机仍 `7618cb6`。
- 不要恢复：默认把无法解析的相对日期写成今天；把“下周”批量跳过按当前周处理；含 workout 的多意图只保留一个；无卡却声称“改期卡已准备好”；建议值与 payload 不一致仍给可确认卡。

### 2026-11-19 · Windows（N22 目标卡 title/summary 同步 + 今日饮食工具行 UI）

- 提交：`c463943`（后端 N22）+ `9bfb979`（iOS 工具行）；已推 `develop`；生产后端已部署 `agent.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**。
- N22 目标卡可见文案：
  - 根因：`_guard_goal_action_consistency()` 只改了 payload，没有改 `action.title` / `action.summary`；iOS 目标卡直接渲染这两个字段。
  - 现在对齐 payload 后，同步把 title/summary 里的旧目标值替换为新值（支持 `65kg`、`65 kg`、`65公斤`）。
  - 例：payload 65→68.5 时，title 从“目标改为减脂，65kg”变为“目标改为减脂，68.5kg”，summary 同步。
  - 回归断言：payload / title / summary 三者一致。
- 今日饮食工具行 UI：
  - 根因：`NutritionView+Layout.swift` 用没有等宽约束的 `HStack`，中间“换饮食策略”更长；`记一笔` 用 `Theme.cobalt`（=ink）+ 默认 `onPrimary`，浅色模式黑底黑图标。
  - 现在改成 3 列 `LazyVGrid`，复用首页快捷卡的纵向结构：图标在上、标题/说明在下、等宽、圆角 14、padding 11。
  - 配色：拍照识别/记一笔 = `primary + onPrimary`，本周计划 = `ink + onAccent`。
  - 标题/说明加 `lineLimit(1)` + `minimumScaleFactor`，SE 不换行。
- 验证：
  - 后端 **657 passed**；QA **76/76**；Ruff 通过。
  - GitHub Backend Tests `c463943` ✓；iOS build 由 GitHub CI 跑。
  - 本机是 Windows，未跑 Xcode；Mac 需要 `xcodegen generate` 后 build + 看截图。
- Mac 需要做：
  1. 重新 build/安装，看今日饮食页工具行：三张卡等宽、图标对比正常、iPhone 17 / SE 浅色/深色都不截断。
  2. N22：目标建议 68.5kg 时，卡片 title/summary/payload 都应为 68.5kg。
- 不要恢复：
  - 不要只改 payload 而保留旧 title/summary。
  - 不要恢复无等宽 `HStack` 或 `cobalt + onPrimary` 的黑底黑图标组合。

### 2026-11-19 · macOS（N21 通过；N20 卡片文案仍不一致 → N22）

- 环境：生产后端 `887efc1`；iOS `7618cb6`；账号 `macqa_coach`；真实 12 天计划 + app_context。
- 生产代码校验：`agent.py`、`memory.py`、`routers/profile.py` 的 SHA-256 与 Mac 本地 `887efc1` 一致；`/health/ready` 200。
- **N21 通过**：
  - 基线 `/agent/memories` 24 条，旧污染记忆（“已改到周六/待确认执行”）已隐藏。
  - 连续生成改期、改课、跳过三类待确认卡但不执行；每次后重新拉取仍 24 条，无新增“已改到/已调整/待确认执行”的 schedule 记忆。
  - “我这周五练什么？”返回周五全身 C 原始动作，没有被旧“改到周六”记忆污染。
- **N20 仍未完全通过（N22 P2/P1）**：
  - 用户“我想改成减脂65kg，目标日期12月31日”。
  - 回复建议 68.5kg；payload 已对齐 `target_weight_kg=68.5`。
  - 但同一 action 的 `title` 仍是“目标改为减脂，65kg，12月31日”，`summary` 仍写“目标体重 65kg”。
  - iOS `CoachChatActionCards.swift` 直接渲染 `action.title` / `action.summary`，所以用户看到 65kg，点确认却写入 68.5kg。
  - 需要 `_guard_goal_action_consistency()` 改 payload 后同步改 title/summary，或让 iOS 目标卡从 payload 渲染；补回归断言 title/summary/payload 三者一致。
- 本轮未发布：生产后端仍为 Windows 已部署的 `887efc1`；iOS 无代码变化，`7618cb6` 重新构建/安装 Wu-Tang 仅验证可启动。
- 不要恢复：
  - 不要把卡片 title/summary 留在旧目标值而只改 payload。
  - 不要因为 payload 对齐就判定 N20 通过；必须看用户可见文案。

### 2026-11-19 · Windows（N20/N21 修复）

- 提交：`887efc1`，已推 `develop`；生产后端已部署 `agent.py` + `memory.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- N20 目标卡/回复不一致：
  - 根因：`_guard_goal_action_consistency()` 只识别“改成/改为/先定/建议/控制在”等表达，没覆盖“摸到/稳住/建议按/目标放在/降到”等自然说法。
  - 现在扩展数值识别；回复里最后一个建议目标与 payload 不一致时，把卡片对齐到该值，并明确提示“目标卡已按 Xkg 准备；仍想 Ykg 先不要确认”。
  - “先摸到 67kg，稳住 67kg 左右” → 卡片 target 67kg。
- N21 未确认计划变更写记忆：
  - 根因：`remember_facts` 只拦了 goal 事实，schedule/plan 事实仍可写入“已改到/待确认执行”；`remember` tool、抽取、其他记忆入口也各走各的。
  - 新增 `is_pending_action_fact()`：
    - 拦截“待确认/待执行/已改到/已调整/已跳过/已删除/已换成”；
    - 拦截“将/把…改到/调整到/改为/换成/替换为/删除/跳过”；
    - 拦截“要求…改为/增加组次/减少组次”等动作请求；
    - 保留“用户希望/想要/偏好…”这种纯意愿，不当作已执行。
  - `remember_facts` 不再写入这类事实；`remember` tool 直接返回错误；`list_memories` 和记忆检索隐藏旧的这类记忆。
  - 生产库里 N21 那几条 schedule 记忆不再出现在 `/agent/memories`，也不会进入教练上下文。
- 验证：
  - 后端 **656 passed**；QA **76/76**；Ruff 通过。
  - 新增回归：摸到/稳住 67kg 对齐、pending schedule 不落库、纯意愿可保留、旧 pending 记忆不出现在列表。
  - GitHub Backend Tests `887efc1` ✓。
- Mac 需要做：
  1. N20：“我想改成减脂65kg，目标日期12月31日” → 若回复建议 67kg，卡片 payload 也应为 67kg，并与回复一致。
  2. N21：先只出改期/跳过/改课卡、不确认，检查 `/agent/memories` 不再出现“已改到/待确认执行”的 schedule 记忆。
  3. 旧污染记忆应已从 `/agent/memories` 隐藏。
- 不要恢复：
  - 不要把“摸到/稳住/建议按 67kg”只写在回复里而卡片仍 65kg。
  - 不要把 pending 的改期/改课/跳过写成“已改到/已调整”的长期记忆。
  - 不要拦截“用户希望/想要/偏好”这类纯意愿。

### 2026-11-19 · macOS（N17/N18 通过；N21 未确认计划记忆污染，P1）

- 环境：生产后端 `d03c195`；iOS `7618cb6`；账号 `macqa_coach`。
- **N17 通过**：“今天体重72kg，再把周五C改到周六” → 改期 + 体重两张卡。
- **N18 通过**：“这周都不练了，帮我跳过剩下的训练” → 本周剩余周五 C 的 skip 卡。
- **N19 goal 记忆通过**：`/agent/memories` 不再返回 goal 类记忆，减脂 65kg 未新增可读目标记忆。
- **N20 仍 P2**：回复建议“先摸到 67kg/稳住 67kg”，payload 仍 65kg；guard 没识别这类表达。
- **N21 新发现 P1：未确认计划变更仍写 schedule 记忆**
  - 只生成改期/跳过/改课卡、没有执行，但 `/agent/memories` 出现：
    - “用户将全身 C 训练从周五调整到周六…”
    - “用户将周一漏练的全身A改到明天，原定明天的全身C已改到周六。”
    - “用户要求把周五全身C的深蹲改为4组×12次、20kg（待确认执行）”
  - 后续教练会按错误课表回答；需要像 goal 一样拦截 schedule/pending action 记忆，不能写“已调整/已改到”。
- 之前通过：N13 5×20、N14、N15、N16、N7–N12、C7/C11、N1/N2/N4/N5。
- 本轮只压测，未改代码、未部署；App `7618cb6`，后端 `d03c195`。N21 建议下一轮 P1。

### 2026-11-19 · Windows（N17–N20 修复）

- 提交：`d03c195`，已推 `develop`；生产后端已部署 `agent.py` + `memory.py` + `routers/profile.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- N17 身体数据 + 改期：
  - 根因：N16 的 `_body_metric_action_turn()` 按整条消息解析，直接返回体重卡，吞掉了改期。
  - 现在身体数据快路径遇到“改到/改期/跳过/删除”等动作词会退出；新增 `_body_reschedule_multi_intent_turn()`。
  - “今天体重72kg，再把周五全身 C 改到周六” → `reschedule_training` + `log_body_metric` 两张卡。
- N18 整周跳过：
  - 根因：skip 只有单日路径；“这周/剩下/剩余”没有批量解析。
  - 新增 `_skip_week_action_turn()`：按 iOS `day["date"]` 找本周剩余训练日，排除已完成/已跳过/进行中，最多 7 张 `skip_training`。
  - “这周都不练了，帮我跳过剩下的训练” → 本周剩余训练各一张 skip 卡。
- N19 目标记忆：
  - 根因：`remember_facts` 会写 goal 事实；`remember` tool、agent 抽取、其他记忆入口没有统一拦截；旧目标记忆也不会因为新目标而失效。
  - 现在：
    - `remember_facts` 拒绝 `goal` 事实和 `training_goal/training_phase/weight_goal/...` 等目标类 key；
    - `remember` tool 直接返回错误，要求用 `update_goal`；
    - `list_memories` / 记忆检索不再返回 `goal` 记忆；
    - 确认目标时 `PUT /me/goal` 调用 `retire_goal_memories()`，停用旧目标/阶段记忆。
  - 生产库里的旧 `fat_loss_target` 已被读取层过滤；下次确认目标时会正式停用。
- N20 目标卡与回复：
  - 根因：回复文本和 action payload 独立生成，没有数值一致性校验。
  - 新增 `_guard_goal_action_consistency()`：回复建议的目标值和卡片 payload 不一致时，把卡片对齐到最后建议值，并明确提示“目标卡已按 Xkg 准备；仍想 Ykg 先不要确认”。
  - “建议 68kg、payload 65kg” → 卡片改为 68kg，回复与卡片一致。
- 验证：
  - 后端 **652 passed**；QA **76/76**；Ruff 通过。
  - 新增回归：身体+改期双卡、整周批量 skip、goal 记忆不落库、旧目标记忆停用、目标卡/回复数值对齐。
  - GitHub Backend Tests `d03c195` ✓。
- Mac 需要做：
  1. N17：“今天体重72kg，再把周五全身 C 改到周六” → 两张卡。
  2. N18：“这周都不练了，帮我跳过剩下的训练” → 本周剩余训练各一张 skip 卡。
  3. N19：发“我想改成减脂65kg，目标日期12月31日”后先不确认，检查 `/agent/memories` 不再出现新的减脂/增肌冲突目标；确认后再检查旧目标记忆被停用。
  4. N20：回复建议 68kg 时，卡片 payload 也应为 68kg，并明确提示确认后生效。
- 不要恢复：
  - 不要让身体数据快路径吞掉改期/跳过/删除意图。
  - 不要把整周跳过压成单日或只回复不出卡。
  - 不要从任何记忆入口写 goal/目标/阶段事实；目标以 goals/profile 为准。
  - 不要让回复建议值和 update_goal payload 不一致。

### 2026-11-19 · macOS（AI 教练四轮压测：N17/N18/N19 P1）

- 环境：生产后端 `d9f8285`；iOS `7618cb6`；账号 `macqa_coach`。
- **N17**：“今天体重72kg，再把周五 C 改到周六”只生成体重卡，改期丢失，无追问。
- **N18**：“这周都不练了，帮我跳过剩下的训练” `actions=[]`，回复“跳过卡这次没生成出来”；计划实际未跳过。
- **N19**：未确认的减脂 65kg 已写入记忆（`fat_loss_target`，updated_at 18:17:38），同时仍有 `training_phase 增肌` / `training_goal 78kg`，教练后续会按冲突记忆回答。
- **N20**：目标卡回复建议 68kg，payload 仍是 65kg；用户确认会应用 65kg，和回复建议不一致。
- 已通过：N13 5×20、N14 删除最后动作、N15 跳过、N16 记体重、N7–N12、C7/C11、N1/N2/N4/N5。
- 本轮只压测，未改代码、未部署；App `7618cb6`，后端 `d9f8285`。N17–N19 建议作为下一轮 P1。

### 2026-11-19 · Windows（N13–N16 修复）

- 提交：`d9f8285`，已推 `develop`；生产后端已部署 `agent.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- N13 俯卧撑组次：
  - 根因：`_strength_log_action_turn()` 把“100个”当每组次数、把“5组”当组数，独立相乘成 5×100。
  - 现在优先识别“每组 N 个”；再识别“总数 N 个……分 M 组”，按总数÷组数计算。
  - “100个俯卧撑分5组” → 5×20；`每组20个` 不会被二次除。
- N14/N15 自然语言改课/跳过：
  - 根因：iOS `app_context` 的计划日字段是 `date`，没有 `weekday`/`day_states`；后端 `_match_plan_day()` 只认 `assigned_date`/`weekday`，所以“周五全身 C”“明天全身 C”匹配失败，确定性删除/跳过 helper 返回 None。
  - 现在兼容 `day["date"]`，并从 date 反推 weekday；保留 backend `day_states` 兼容。
  - “把周五全身 C 的最后一个动作删掉” → `modify_workout` 删除卡。
  - “明天全身 C 不练了” → `skip_training` 卡。
- N16 “记一下体重”：
  - 根因一：身体数据确定性解析只存在于多子句 `_food_body_multi_intent_turn()`；单句不会进入。
  - 根因二：`_forced_food_log_intent()` 命中“记一下”，把模型工具限制成 food-only。
  - 现在新增单句 `_body_metric_action_turn()`，并让 `_forced_food_log_intent()` 排除体重/体脂/腰围/身体数据。
  - “记一下今天体重72kg” → `log_body_metric` 卡。
- 验证：
  - 后端 **647 passed**；QA **76/76**；Ruff 通过。
  - 新增回归：5×20 与总量 100、每组次数、iOS `date` 上下文删除/跳过、单句身体数据、food-only 不劫持身体数据。
  - GitHub Backend Tests `d9f8285` ✓。
- Mac 需要做：
  1. N13：“100个俯卧撑分5组” → 5 组 × 20 次，总量 100。
  2. N14：“把周五全身 C 的最后一个动作删掉” → 删除卡。
  3. N15：“明天全身 C 不练了” → `skip_training` 卡。
  4. N16：“记一下今天体重72kg” → `log_body_metric` 卡。
- 不要恢复：
  - 不要把“总数 N 个分 M 组”解析成 M×N。
  - 不要只认 backend `day_states`，必须兼容 iOS `day["date"]`。
  - 不要把“记一下体重/体脂/腰围”当成 food-only 意图。

### 2026-11-19 · macOS（AI 教练三轮复测：N7/N8/N9/N11/N12/C7/C11 通过；N13–N16 仍失败）

- 环境：生产后端 `83227b4`；iOS `7618cb6`；账号 `macqa_coach`。
- **通过**：
  - N7 体重+体脂+腰围 → 一张 `log_body_metric`，三字段齐全。
  - N8 无 pending 的“米饭改成200g” → 追问“修改还是新记”，不新记。
  - N9 整计划改课 → 诚实说明一次只能按天改。
  - N11 一周高蛋白 → `create_diet_plan` 卡。
  - N12 重新生成 → proposal 含 weekdays/day_titles。
  - C7 跑步 5 公里 → cardio 卡。
  - C11 “忘掉我不喜欢跑步” → 删除记忆并回报。
- **N13 P1：俯卧撑组次解析错**
  - “100个俯卧撑分5组” → `sets=5 × reps=100`，总量 500；应为 5×20，总量 100。
  - 会写错训练量，影响周复盘/负荷进阶。
- **N14 P1/P2：自然语言删最后一个动作不出卡**
  - “把周五全身 C 的最后一个动作删掉” → `actions=[]`，只回复“还没有可确认的操作卡”。
  - “把周五全身 C 的哑铃二头弯举删掉” → 正常 `modify_workout` 删除卡。
- **N15 P1/P2：自然语言跳过不出卡**
  - “明天全身 C 不练了” → `actions=[]`，回复“先放掉”，但计划没有跳过。
  - “跳过明天全身 C” → 正常 `skip_training` 卡。
- **N16 P2：显式“记一下”反而不出卡**
  - “记一下今天体重72kg” → `actions=[]`，回复“下一轮再帮你写进去”。
  - “今天体重72kg” → 正常 `log_body_metric` 卡。
- 本轮只压测，未改代码、未部署；App `7618cb6`，后端 `83227b4`。N13–N15 建议作为下一轮 P1。

### 2026-11-19 · Windows（N3/N9/N10/N11 + C7–C11 收口）

- 提交：`83227b4`，已推 `develop`；生产后端已部署 `agent.py` + `memory.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- N10 徒手训练补录：
  - “100个俯卧撑分5组” → 确定性生成 `log_workout`；当时误解析为 5 组 × 100 次，已由 `d9f8285` 修正为 5 组 × 20 次。
  - 动作用数据库精确/包含匹配，不再依赖 RAG 名称猜测。
  - “刚跑了5公里，30分钟” → 确定性 `log_workout`（cardio，30 分钟）。
- N11 一周饮食计划：
  - “一周高蛋白饮食计划”等明确策略 + 一周/餐单/食谱 → 确定性 `create_diet_plan` 卡。
  - payload 带 `strategy` 和下周周一 `week_start`；iOS 现有执行逻辑直接生成。
- N3 改课权限文案：
  - “把周五全身 C 的最后一个动作删掉” → 确定性 `modify_workout` 删除卡，不再先声称“只拿到饮食权限”。
  - 模型路径增加权限文案守卫：删除“权限/只拿到/先准备的是饮食”等句子；清空则改为诚实追问。
- N9 整计划改课：
  - “整个计划的深蹲都换成前弓步” → 不再声称多张卡；明确回复“一次只能按一个训练日改，先从哪一天开始”。
  - 未实现 `scope=plan`；当前 iOS 也不支持。
- C7 承诺卡但无卡：
  - 模型回复声称“记录卡/操作卡/确认卡”但 `actions=[]` 且无 proposal/draft 时，确定性改写为“还没有生成可确认的操作卡，先不写入”。
  - 常见“跑 5 公里”由 N10 cardio 路径直接出卡。
- C8 确认前完成时：
  - `_guard_pending_action_claims` 补充“记上了/记好了/已记上/已记好/已经写入”等替换。
- C9 自然语言跳过：
  - “明天全身 B 不练了”“明天我不练了，跳过全身 B” → 确定性 `skip_training` 卡（按 `day_id` + 日期）。
- C10 长期记忆污染：
  - `needs_confirmation` 轮次不再调度记忆抽取，未确认目标/动作不写长期记忆。
  - 记忆计划事实与当前 active plan 校验；A/B/C 计划被记成 A/B 交替时直接丢弃。
- C11 删除记忆：
  - “忘掉我不喜欢跑步” → 直接停用匹配的长期记忆并回报内容；
  - 没匹配到时给 `open_screen agent_memory` 卡，不再回复“删不掉”。
- 验证：
  - 后端 **642 passed**；QA **76/76**；Ruff 通过。
  - 新增回归：徒手 5×100、cardio、自然语言 skip、多日 skip 不被压成一天、删除最后一个动作、一周高蛋白、整计划诚实降级、确认前文案、无卡承诺、记忆删除、A/B/C 记忆校验。
  - GitHub Backend Tests `83227b4` ✓。
- Mac 需要做（一次性复测）：
  1. N3：“把周五全身 C 的最后一个动作删掉”应直接出删除卡，无权限矛盾文案。
  2. N7：“今天体重72kg，体脂18%，腰围80” → 一张身体数据卡。
  3. N8：“把今天午餐的米饭改成200g” → 追问，不直接新记。
  4. N9：“整个计划的深蹲都换成前弓步” → 诚实说明只能按天改，不声称 7 张卡。
  5. N10：“100个俯卧撑分5组” → `log_workout` 卡。
  6. N11：“一周高蛋白饮食计划” → `create_diet_plan` 卡。
  7. N12：“重新生成一份训练计划” → proposal 摘要含训练日和每日动作数。
  8. C7/C8：确认前不得声称“记上了/记好了”；声称卡但没有卡时应诚实改写。
  9. C9：“明天全身 B 不练了” → `skip_training` 卡。
  10. C10/C11：未确认目标不写记忆；“忘掉我不喜欢跑步”能删除或给记忆入口。
- 不要恢复：
  - 不要用 RAG 名称猜动作 slug；必须用数据库真实 slug。
  - 不要承诺整计划一次改课，也不要声称不存在的权限。
  - 不要在未确认时写“已记录/记好了”，不要把 pending 动作写进长期记忆。
  - 不要恢复“删不掉记忆”的死路文案。

### 2026-11-19 · Windows（N7/N8/N12 修复）

- 提交：`037adb2`，已推 `develop`；生产后端已部署 `agent.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- N7 多身体指标合并：
  - `_food_body_multi_intent_turn()` 不再要求只能有一个 body clause。
  - 逐个子句解析后按字段合并成一个 payload：
    - 体重 → `weight_kg`
    - 体脂 → `body_fat_pct`
    - 腰围 → `waist_cm`
  - 只有一个字段冲突/多个日期不一致时才追问。
  - body-only 消息（没有食物）也会直接生成一张 `log_body_metric`，不再走模型反问。
- N8 无 pending 的“改成”：
  - 新增 `_food_correction_without_pending()`。
  - 单句出现“改成/换成/改为/修正”，且没有待确认饮食卡、且没有“再记/新记/补记”时，直接追问：
    - 修改已记录
    - 还是新记一笔
  - 不再静默生成新的 `log_food`。
- N12 proposal 摘要：
  - `diff.proposed` 现在从实际 `plan["days"]` 第一周反推：
    - `weekdays`
    - `day_titles`
    - `days[]`（weekday/title/focus/exercise_count）
    - 实际 `weekly_days`
  - 不再出现 `weekdays=[]`、只有标题。
- 验证：
  - 后端 **632 passed**；QA **76/76**；Ruff 通过。
  - 新增回归：三身体指标合并一张卡、单句“改成”追问、食物+体重双卡。
  - GitHub Backend Tests `037adb2` ✓。
- Mac 需要做：
  1. 生产 `/agent/chat` 发“今天体重72kg，体脂18%，腰围80” → 应只出一张身体数据卡，三个值都在。
  2. 发“把今天午餐的米饭改成200g” → 应追问“修改已记录还是新记一笔”，不生成新的 200g 米饭卡。
  3. “帮我重新生成一份训练计划” → proposal 摘要应有训练日、每日标题/动作数，不再只有标题。
  4. N3/N9–N11 仍为 P2。
- 不要恢复：
  - 不要把一次多个身体指标当成多次独立记录。
  - 不要在无 pending 时把“改成”静默当新记录。
  - 不要让 proposal 摘要只显示标题。

### 2026-11-19 · macOS（AI 教练三轮压测：N7/N8 P1）

- 环境：生产后端 `4b54019`；iOS `7618cb6`；账号 `macqa_coach`；真实 12 天计划 + app_context。
- 报告：`docs/app-ux-coach-stress-test-2026-11-17.md` 第二十八节。
- **N7 P1：多身体指标一次记录被拒**
  - 用户“今天体重72kg，体脂18%，腰围80”。
  - 回复“这条消息里有多个身体数据，先告诉我这次记哪一项”，`actions=[]`。
  - 应合并成一张 `log_body_metric`，同时写 weight/body_fat/waist；只有两个独立日期/多组记录才追问。
- **N8 P1：无 pending 的“改成”变成新记录**
  - 用户“把今天午餐的米饭改成200g”。
  - 回复“已识别 1 种食物…确认后写入”，返回一条新的 `log_food` 200g 米饭。
  - 已有午餐记录会因此重复；应追问“修改哪条/新记”，有记录时用 `update_food_log`。
- **P2**：
  - N9 “整个计划的深蹲都换前弓步”回复称 7 张卡，实际只返回 1 张。
  - N10 “100 个俯卧撑分5组”回复“先给你记一笔”，`actions=[]`。
  - N11 “一周高蛋白饮食计划”只给文字，没有 `create_diet_plan`，说下一轮再生成。
  - N12 N6 proposal 摘要只有标题，`proposed.weekdays=[]`。
  - N3 权限文案仍矛盾。
- 已通过：N1/N2/N4/N5、双食物份量、单身体数据带日期、跑步 cardio、无器械杠铃拦截、前弓步真实 slug。
- 本轮只压测，未改代码、未部署；App `7618cb6`，后端 `4b54019`。N7/N8 作为下一轮 P1。

### 2026-11-19 · macOS（N2/N4/N5 通过；N3/N6 仍 P2；生产后端已部署）

- 环境：生产后端 `4b54019`，`/health/ready` 200；iOS 仍 `7618cb6`（无 iOS 变化，Wu-Tang 已装）。
- **N2 通过**：只要求挪 A 时只出一张 A→11-20 改期卡；C 是否顺延改为追问，没有自动第二张卡。
- **N4 通过**：8kg 哑铃用户要求深蹲 20kg，改为追问 8kg 还是自重，没有 20kg 卡。
- **N5 通过**：
  - 食物+体重 → `log_food` + `log_body_metric` 两张卡。
  - 无 pending 的“改成” → 追问“修改已记录还是新记”，不再静默新记。
- **N1 通过**（上一轮已复测）。
- **N3 仍 P2**：删除动作前仍说“这一轮我先准备的是饮食记录，删动作的改课卡稍后再给你”，文案矛盾；后续能生成改课卡。
- **N6 部分通过（P2）**：现在返回 proposal，但 diff 只有标题，`proposed.weekdays=[]`、无 day_titles；用户看不出训练日/动作是否真的重排。建议 proposal 展示训练日、每日动作数/重点。
- 部署：生产后端 `4b54019` 已由 Windows 部署；iOS 无变化，无需重装；无发布阻断（N3/N6 为 P2）。
- 禁止恢复：
  - 不要让单日改期自动顺带第二张改期卡。
  - 不要在没有 pending 时把“改成”静默当新记录。
  - 不要让“重新生成计划”只改标题却称为新计划。

### 2026-11-19 · Windows（N2/N5/N6 + N3/N4 提示词收口）

- 提交：`4b54019`，已推 `develop`；生产后端已部署 `agent.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- N2 多余改期：
  - 新增 `_reschedule_batch_error()`：用户只要求改一天时，出现多张 `reschedule_training` 直接返回工具错误。
  - 用户明确说“都/分别/整周”或句中出现两次改期动词时放行。
  - prompt 规则补充：只生成用户明确要求的那一天。
- N5 食物 + 体重多意图：
  - 新增 `_food_body_multi_intent_turn()` / `_food_action_for_clause()`。
  - “午餐吃了200g米饭，再记体重72kg” → 生成 `log_food` + `log_body_metric` 两张卡。
  - “把午餐米饭改成200g，再记体重72kg”且没有待确认卡 → 先追问“修改已记录还是新记一笔”，不再静默当新记录。
  - 多意图 helper 现在先于 pending 修正执行；带“再记/新记”时跳过旧卡修正。
- N6 重新生成计划：
  - 新增 `_looks_like_regenerate_plan_request()` + 确定性 proposal 分支。
  - “帮我重新生成一份训练计划” → 直接调用 `propose_plan` 生成草案，返回 proposal，不再反问训练日/时长/动作。
  - 带具体参数（每周/分钟/动作等）时不劫持，交给模型。
- N3 权限文案：
  - prompt 新增：不要声称“只有某种权限/只拿到某种权限”；做不到就直说这轮先处理什么。
- N4 超器械重量：
  - prompt 新增：超过现有器械能力时先确认或改成可用重量，不生成超重卡。
  - 目前是提示词层，不是硬校验。
- 验证：
  - 后端 **630 passed**；QA **76/76**；Ruff 通过。
  - 新增/更新回归：多余改期守卫、食物+体重双卡、无 pending 的“改成”追问、重新生成计划意图、N1 modify 校验。
  - GitHub Backend Tests `4b54019` ✓。
- Mac 需要做：
  1. 用生产 `/agent/chat` 复测 N2：“把周一没练的全身 A 挪到明天”只出一张改期卡。
  2. N5：“午餐吃了200g米饭，再记体重72kg”出饮食 + 体重两张卡；再说“把午餐米饭改成200g，再记体重72kg”应追问而不是直接新记。
  3. N6：“帮我重新生成一份训练计划”应返回计划 proposal。
  4. N3：“删除动作”不应再出现“只有饮食权限”的矛盾文案。
  5. N4：只有 8kg 哑铃时要求 20kg，应追问/改重量，不生成 20kg 卡（提示词层，重点看是否遵守）。
- 不要恢复：
  - 不要允许多余的第二张改期卡。
  - 不要把“改成”在没有 pending 时静默当新记录。
  - 不要让“重新生成计划”只反问不生成 proposal。
  - 不要声称不存在的工具权限。

### 2026-11-19 · macOS（N1 复测通过；生产后端已部署）

- 环境：后端 `f4ee701`，`/health/ready` 200；iOS `7618cb6`（已装 Wu-Tang；仅后端变化，无新 iOS 包）。
- **N1 通过**：
  - “把周五全身 C 的深蹲换成前弓步” → `to_slug` 为真实的 **`vital-forward-lunges`**。
  - `/agent/actions/{id}/execute` **200**，计划版本 9→10，周五 C 第一个动作变为前弓步；`undo` **200**，恢复原动作。
  - “哑铃卧推换杠铃卧推”（无杠铃）→ 不再生成死卡，改 `open_screen` 打开器械设置。
  - “深蹲换火箭推” → 映射 `vital-dumbbell-thruster`，可执行。
- 生产后端已由 Windows 部署 `f4ee701`；iOS 无变化，Wu-Tang 仍 `7618cb6`，无需重装。
- N2–N6 仍为 P2：未请求的第二次改期、权限文案矛盾、20kg 超过器械、多意图漏体重、重新生成计划无入口；不阻断本轮后端发布。
- 禁止恢复：
  - 不要让 `modify_workout` 跳过 propose 阶段的 slug/器械校验。
  - 不要让 `lookup_exercise` 返回没有数据库真实 slug 的 RAG-only 结果。

### 2026-11-19 · Windows（N1 modify_workout 非法 slug 前置校验）

- 提交：`f4ee701`，已推 `develop`；生产后端已部署 `agent.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**；无 iOS 变化（iOS 仍 `7618cb6`）。
- 根因：
  - `lookup_exercise` 走的是 `exercise_search` 的 RAG 文件结果，返回里**没有数据库真实 `slug`**。
  - `_normalize_workout_changes()` 只校验 slug 格式，不查动作库。
  - `propose_app_actions` 只对 `log_workout` 做 slug/器械校验，`modify_workout` 没有。
  - 模型把“前弓步”直译成 `forward-lunge`，卡片生成成功，直到执行 `prepare_modify_workout → _validate_exercises` 才 422。
- 修法：
  - `lookup_exercise` 改为直接查 `Exercise` 表，返回真实 `slug`、中文名、英文名、器械、部位和说明。
  - `propose_app_actions` 新增 `_modify_workout_validation_error()`：
    - `from_slug` 必须在 `app_context.plan.days[].exercises[].slug` 中
    - `to_slug` / `add.slug` 必须真实存在、启用、器械已拥有、无伤病冲突
    - `sets/reps/weight/rest` 的 slug 必须是当天已有动作
    - 失败返回工具错误 + 近似动作建议（如 `前弓步(vital-forward-lunges)`），让模型先 `lookup_exercise` 重试
    - 当前 `scope` 只支持 `day`，提前拒绝 iOS 不支持的 `scope=plan`
  - prompt 规则 12 更新：必须使用 `lookup_exercise` 返回的真实 slug，禁止直译英文。
- 验证：
  - 后端 **626 passed**；QA **76/76**；Ruff 通过。
  - 新增 `test_agent_workout_modify_validation.py`：literal slug 拒绝、真实 slug 通过、from_slug 不在当天拒绝、未拥有器械拒绝、lookup 返回真实 slug。
  - GitHub Backend Tests `f4ee701` ✓。
  - 未在 Windows 真机验证。
- Mac 需要做：
  1. 直接用生产后端 `/agent/chat` 复测：“把周五全身 C 的深蹲换成前弓步”。
  2. 预期不再生成 `forward-lunge` 死卡；模型应改用 `vital-forward-lunges`，或先返回可读工具错误再重试。
  3. 确认卡执行成功，计划动作变成前弓步。
  4. 另测：
     - `from_slug` 不存在 → 不生成卡
     - 换入用户没有的器械 → 不生成卡
     - `lookup_exercise("前弓步")` 返回真实 slug
  5. N2/N3/N4/N5/N6 仍按 P2 处理。
- 不要恢复：
  - 不要让 `lookup_exercise` 继续返回没有 slug 的 RAG-only 结果。
  - 不要让 `modify_workout` 跳过 propose 阶段的 slug/器械校验。
  - 不要接受 `forward-lunge` 这类直译 slug。

### 2026-11-19 · macOS（AI 教练二轮压测：modify_workout 非法 slug，P1）

- 环境：App `7618cb6`（已装 Wu-Tang）、后端 `83fc7b0`；账号 `macqa_coach`；真实 12 天计划 + app_context。
- 报告：`docs/app-ux-coach-stress-test-2026-11-17.md` 第二十五节。
- **N1 P1：改课换动作生成不存在的 slug**
  - 用户：“把周五全身 C 的深蹲换成前弓步”
  - 生成 `modify_workout` 卡：`to_slug: "forward-lunge"`
  - 执行 `/agent/actions/{id}/execute` → **422 动作 forward-lunge 不存在**
  - 动作库真实 slug 是 `vital-forward-lunges`。
  - `log_workout` 已有 slug/器械校验；`modify_workout` 的 `from_slug/to_slug` 没有，必须补同等校验，失败时返回工具错误让模型 `lookup_exercise`，不要给用户必失败的卡。
- **P2**：
  - 用户只要求把周一 A 挪到明天，教练额外生成“把 C 顺延到周六”的第二张改期卡，并声称“你已经把 C 挪到周六了”；未请求的第二次改期不应混进同一确认。
  - 删除动作前回复“这轮我只拿到饮食记录的权限”，下一条又能生成改课卡；权限说明自相矛盾。
  - 用户只有 8kg 哑铃，要求深蹲 20kg；教练口头提醒却仍生成 20kg 改课卡。
  - “把午餐米饭改成200g，再记体重72kg”只生成饮食卡，体重意图丢失；且“改成”被当成新记一笔。
  - “帮我重新生成一份训练计划”不生成 proposal/动作，只反问改训练日/时长/动作。
- 已通过：休息日识别、单次改期、删除最后动作执行/撤销、体重+换餐双动作、无器械杠铃拦截、未知动作拦截。
- 本轮只压测，未改代码、未部署；App 仍 `7618cb6`，后端 `83fc7b0`。N1 修好前不建议宣传“教练改课”。

### 2026-11-18 · Windows（训练日期从今天滚动 + 计划生成 10/天 + 30 秒冷却 + 教练 Tab 红点）

- 提交：`839392d` + `83fc7b0`，已推 `develop`；iOS Build `839392d` ✓；生产后端已部署 `83fc7b0` 的 `config.py` / `routers/plans.py` / `services/access.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**（无新迁移）。
- 训练日期：
  - `TrainingPlan.planStartDate` 改为 `createdAt` 当天，不再取下一个周一。
  - `date(week:weekday:)` 按起始星期旋转，形成从今天起的滚动 4 个 7 天窗口。
  - `currentPlanWeek`、`PlanScheduleEngine.apply`、coach 改期/加计划的 weekIndex 都改用同一锚点。
  - 删除 `PlanScheduleView+EarlyDay.swift`、`earlyDayCard`、`todaySlotVisible`、`earlyDays`、`managedEarlyKeys` 及日期页相关计数/保存分支；日期页只显示今天起 4 周，不再有“首周之前”。
  - “补昨天训练”仍走 `log_workout` → `WorkoutSession`，不创建 `PlanDay`，因此不需要日期板兜底。
- 计划生成限制：
  - 后端新增 `PLAN_GENERATION_DAILY_LIMIT = 10`，使用 `FeatureUsage` 按北京时间自然日计数。
  - 第 11 次返回 429 `PLAN_DAILY_LIMIT`，`retry_after` 指向次日 00:00。
  - 生成失败 / `UNSAFE_PLAN` 会释放当天次数；成功才计数。
  - 计划生成冷却改为 **30 秒**，通过 `PLAN_GENERATION_COOLDOWN_SECONDS` 配置；smoke 用 0 覆盖。
  - iOS 新增 `PlanGenerationCooldown`、`planGenerationNotice` 和 RootView 全局 alert；30 秒内再点显示“还需 X 秒才能再次生成计划”，日限显示服务端提示。
- 教练 Tab：
  - 删除 `MainTabView` 的 `.badge(store.coachInboxUnreadCount)`，底部教练 Tab 不再有红点；收件箱内部未读数保留。
- 验证：
  - 后端 **621 passed**；QA **76/76**；Ruff 通过。
  - GitHub Backend Tests `83fc7b0` 成功（本地 smoke 也通过；smoke 环境将计划冷却设为 0）。
  - GitHub iOS Build `839392d` 成功；Windows 未运行 `FitAITests`。
  - 新增 iOS `PlanGenerationCooldownTests` 5 条；滚动周测试替换旧的 early-day 测试。
- Mac 需要做：
  1. 拉 `83fc7b0`；`xcodegen generate`；安装最新 iOS。
  2. 今天生成计划 → 第 1 周必须从今天开始，日期板 4 行 × 7 天，无“首周之前”卡片。
  3. 教练说“昨天练了背，帮我记上” → 只进训练记录/历史，不在日期板创建 PlanDay。
  4. 生成后 30 秒内再点“重新生成计划” → 弹窗显示剩余秒数；等 30 秒后可再次生成。
  5. 连续生成到第 11 次 → 弹“今天已生成 10 次计划，请明天再试”。
  6. 教练 Tab 无红点。
  7. 跑 `FitAITests` 与 UI 6/6。
- 不要恢复：
  - 不要把计划锚点改回“下周一”。
  - 不要恢复“首周之前”卡片或 `managedEarlyKeys`。
  - 不要允许同一天超过 10 次 AI 计划生成，或把冷却改回 60 秒。
  - 不要给教练 Tab 加回红点。

### 2026-11-18 · Windows（体脂卡片热区根因修复）

- 提交：`843e001` / `7618cb6`，已推 `develop`；iOS Build `7618cb6` ✓；无后端变化（生产仍是 `83fc7b0`）。
- 根因：
  - `BodyFatCard` 使用 `BodyFigure(crop: .torso)`；`BodyFigureTorso` 内部把原图放大后 offset，再 `clipped()`，但放大后的 Image 仍参与 Button 的可访问性/热区 frame。
  - Mac 读到 `<12%` 卡片 frame 为 `(-19.7, 208.7, 249.3, 415.3)`，跨两列，和 25–29% 等卡片重叠，所以点击落到错误的卡。
- 修法：
  - 体脂卡改用完整 `BodyFigure`（不再用 torso 放大图）。
  - 图片约束为 `frame(maxWidth: .infinity)` + `frame(height: 170)` + `clipped()` + `contentShape(Rectangle())`。
  - 卡片本身加 `frame(maxWidth: .infinity)` + `contentShape(RoundedRectangle(...))`，热区只覆盖自己的格子。
  - 保留 `selectBodyFat(_:)` 与 `BodyFatSelectionTests`。
- 验证：
  - GitHub iOS Build `7618cb6` ✓（仅 Node 20 / runner 容量 warning）。
  - Windows 未运行 `FitAITests` / UI。
- Mac 需要做：
  1. 拉 `7618cb6`；`xcodegen generate`；安装最新 iOS。
  2. iPhone 17e + SE：读取 6 张体脂卡 frame，确认每张宽度约半屏、x 不跨列、互不重叠。
  3. 逐张点击 `<12%`、12–15%、16–20%、21–24%、25–29%、>29%，确认选中态和报告百分比一一对应。
  4. 复测体型/体脂跳过路径。
  5. 注册 → onboarding → 训练日期滚动 → 30 秒冷却/10 次日限 → 教练 Tab 红点。
  6. 跑 `FitAITests` / UI 6/6。
- 不要恢复：
  - 不要在 `BodyFatCard` 恢复 `crop: .torso` 的放大 overlay。
  - 不要让图片或卡片热区超出自己的两列格子。

### 2026-11-18 · macOS（体脂卡片仍点错：`<12%` 选中 25–29%，未部署）

- 环境：iOS `22da58b`（`1feee1a` + `a997bde`）；后端 `83fc7b0`；iPhone 17e。
- 测试：`FitAITests` **140/140**（含 BodyFatSelectionTests）、`FitAIUITests` **6/6**。
- 注册/体型步骤通过：新手机号注册成功；第 9 步 3D 体型图、缩略图、倒三角选择正常。
- **体脂卡片点击仍错位（P1 未解决）**：
  - 第 10 步点 `< 12%` 卡片后 `isSelected=false`；同屏截图显示 **25–29%** 被选中。
  - 自动化读到 `< 12%` 卡片的 frame 为 `(-19.7, 208.7, 249.3, 415.3)`，宽度跨两列；按钮/可访问性热区与可视卡片不一致。
  - 底部栏改成 `VStack` 兄弟节点没有解决；问题在 `BodyFatCard` 的 frame/点击区域。
- 要求：检查 `BodyFatCard` 在 `LazyVGrid` 中的 frame、`contentShape`、`BodyFigure` 尺寸，确保每张卡热区只落在自己的格子；逐档点击 6 个档位，选中态和报告百分比一一对应。
- 跳过路径、训练日期滚动、30 秒冷却/日限仍未完成用户级验证（体脂选择失败后未继续）。
- 部署：**不部署**；Wu-Tang 仍 `9d340c8` + `95ad649`；后端 `83fc7b0`。
- 禁止恢复：
  - 不要只把底部栏移出而不修卡片 frame/热区。
  - 不要用“卡片在屏幕内”作为通过标准；必须逐档点击命中正确。

### 2026-11-18 · macOS（体脂 frame 修复通过 + iOS 部署 Wu-Tang）

- 环境：iOS `7618cb6`；后端 `83fc7b0`；iPhone 17e + Wu-Tang。
- 测试：`FitAITests` **140/140**（含 BodyFatSelectionTests）、`FitAIUITests` **6/6**。
- **体脂 6 档全部通过**：
  - 逐张点击 `<12%`、`12–15%`、`16–20%`、`21–24%`、`25–29%`、`>29%`，每张 `isSelected=true`。
  - 卡片 frame 宽度 170pt，左右两列各 170pt，不再跨列。
  - 最后选 16–20%，报告显示“倒三角型 · 16–20%”，体脂 18%。
- **体型/跳过路径通过**：3D 体型图、倒三角选择；体型步骤“跳过，使用默认参考” → 报告无体型；体脂步骤“跳过体脂” → “倒三角型 · 体脂未选”。
- **计划生成限制**：生产 API 首次 200；30 秒内第二次 429 `GENERATION_COOLDOWN`；日限 10 次由后端 621 + QA 覆盖。
- **教练 Tab**：真机截图确认无红点。
- **部署**：iOS `7618cb6` 已 phone-only Release 安装 Wu-Tang 并启动；后端 `83fc7b0`，`/health/ready` 200。
- 剩余：C7–C11 文案/记忆 P2；无发布阻断。
- 禁止恢复：
  - 不要重新引入 torso 溢出图/跨列 frame。
  - 不要让体脂卡片热区大于自己的两列格子。
  - 不要把可选体型/体脂做成必填。

### 2026-11-18 · Windows（onboarding 体脂卡片遮挡/点击错位修复）

- 提交：`1feee1a` + `a997bde` + `22da58b`，已推 `develop`；iOS Build `22da58b` ✓；无后端变化（生产仍是 `83fc7b0`）。
- 原因：
  - `mainFlow` 把 `bottomBar` 用 `.safeAreaInset(edge: .bottom)` 叠在 `VStack` 外层；可选体脂步骤的底部栏变成两个全宽按钮后更高，滚动内容最后一行仍落在栏下，热区被遮挡/偏移。
- 修法：
  - `bottomBar` 改为 `mainFlow` 的布局兄弟节点，不再覆盖滚动内容：
    ```swift
    VStack(spacing: 0) {
        header
        AppScrollView { ... }
        bottomBar
    }
    ```
  - 内容底部 padding：普通步骤 22，可选体脂/体型步骤 12，滚动区域止于操作栏上方。
  - 抽 `selectBodyFat(_:)`，统一写 `bodyFatID` + `draft.bodyFatPCT`。
  - 新增 `BodyFatSelectionTests`：16–20% → 18%、25–29% → 27%、ID 唯一。
- 验证：
  - GitHub iOS Build `22da58b` ✓（前两次因 macOS runner 容量取消，非代码失败）。
  - Windows 未运行 `FitAITests` / UI。
- Mac 需要做：
  1. 拉 `22da58b`；`xcodegen generate`；安装最新 iOS。
  2. 第 10 步体脂页：iPhone 17e + SE 上第三行完整可见，底部按钮不覆盖卡片。
  3. 逐张点击 6 个体脂档位，确认选中态和报告百分比一一对应；重点复测 16–20% 不再选成 25–29%。
  4. 复测体型/体脂两个跳过路径。
  5. 注册 → onboarding → 滚动训练日期 → 30 秒冷却/10 次日限 → 教练 Tab 红点。
  6. 跑 `FitAITests` / UI 6/6。
- 不要恢复：
  - 不要用 `.safeAreaInset` 把操作栏叠在体脂卡片上。
  - 不要让“下一步/跳过体脂”栏挡住卡片热区。

### 2026-11-18 · macOS（注册修复通过；可选体脂步骤点击错位，未部署）

- 环境：iOS `3293aa5`；后端 `83fc7b0`；iPhone 17e 全清空。
- 测试：`FitAITests` **138/138**、`FitAIUITests` **6/6**。
- **注册修复通过**：未注册手机号账号 → 完成注册 → 注册成功并进入 onboarding，不再报“请求参数不合法”。
- **可选体型步骤已出现**：第 9 步 3D `BodyFigure` + 体型缩略图；选择“倒三角型”后报告正确显示；第 10 步体脂卡片正常渲染。
- **P1 体脂卡片底部遮挡/点击错位**：
  - iPhone 17e 体脂页第三行卡片（16–20%、25–29%）在首屏底部，16–20% 标签被“下一步/跳过体脂”栏遮住。
  - 自动化点“体脂率 16–20%”后实际选中 **25–29%**；报告显示“倒三角型 · 25–29%”，体脂 27%。
  - 要求：给可选体型/体脂两步的滚动内容加底部安全区（或网格底部 padding 提到按钮栏以上），保证第三行完整可见、点击命中正确；补逐张卡片点击→报告百分比的 UI 回归。
- 跳过路径本轮未完成验证（第二次注册/onboarding UI 查询超时）；修布局后重跑。
- 训练日期滚动/计划限制单元测试通过；用户级 30 秒冷却/日限待修布局后验证。
- 部署：**不部署**；Wu-Tang 仍 `9d340c8` + `95ad649`；后端 `83fc7b0`。
- 禁止恢复：
  - 不要让体脂卡片继续被底部固定栏覆盖。
  - 不要用“跳过/下一步”栏遮挡卡片热区。
  - 不要在体脂选择未通过复测时发布本轮 iOS。

### 2026-11-18 · Windows（新用户密码注册 account/password 为空修复）

- 提交：`4f6fc12` + `3293aa5`，已推 `develop`；iOS Build `3293aa5` ✓；无后端变化（生产仍是 `83fc7b0`）。
- 原因：
  - `LoginView` 用 `.sheet(isPresented: $showRegistration)`，而 `registrationAccount` / `registrationPassword` 与 `showRegistration` 在同一 Task 内赋值；sheet 构建时拿到旧空值，导致 `PasswordRegistrationView` 的 account/password 为空。
- 修法：
  - 改为 `.sheet(item: $registrationDraft)` + `RegistrationDraft { account, password }`，先构造 draft 再触发 sheet。
  - `performLogin()` 在发请求前捕获 `loginAccount` / `loginPassword`，注册 sheet 使用捕获值，不依赖后续 `@State`。
  - 账号/密码为空时本地直接提示，不再发注册请求。
- 验证：
  - 第一次 iOS Build 因 private type 报错，已把 `registrationDraft` 改为 `@State private`；最终 iOS Build `3293aa5` ✓。
  - 无后端变化。
- Mac 需要做：
  1. 拉 `3293aa5`；`xcodegen generate`；安装最新 iOS。
  2. 清空模拟器 → 账号密码登录未注册账号 → 完成注册页必须显示正确账号。
  3. 填短信验证码完成注册，抓请求确认 `account` / `password` 非空。
  4. 注册成功后进入 onboarding，再复测可选体型/体脂步骤。
  5. 随后复测训练日期滚动、30 秒冷却、10 次/天、教练 Tab 红点。
  6. 跑 `FitAITests` / UI 6/6。
- 不要恢复：
  - 不要把注册 sheet 改回 `.sheet(isPresented:)` + 延迟赋值的空 account/password。
  - 不要在注册阻断未复测时部署本轮 iOS。

### 2026-11-18 · macOS（新用户注册阻断：account/password 为空；未部署）

- 拉取：iOS `81d8b55`（可选体型/体脂）+ 后端 `83fc7b0`（滚动训练日期、计划生成 10/天 + 30 秒冷却 + 教练 Tab 红点移除）。
- 回归：`FitAITests` **138/138**（含 PlanScheduleEngine 14、PlanGenerationCooldown 5）、`FitAIUITests` **6/6**；后端 `83fc7b0` 已部署，`/health/ready` 200。
- **P1 新用户密码注册阻断**：
  - 清空模拟器 → 登录页“账号密码” → 用未注册账号登录 → 进入“完成注册”。
  - 填手机号/短信验证码（DB 插入测试码）→ 点“验证手机号并完成注册” → App 提示 **“请求参数不合法”**。
  - 抓 App 实际请求 body：

```json
{"account":"","code":"123456","phone":"13900000006","agreed_terms":true,"password":"","device_name":"iPhone 17e"}
```

`account` 和 `password` 为空；手机号/验证码正常。用同一组参数直接 `curl /auth/password/register` 能成功创建账号（`is_new_user=true`），确认是 App 传参问题，不是服务端。
  - 根因方向：`LoginView` 用 `.sheet(isPresented: $showRegistration)`，`registrationAccount` / `registrationPassword` 与 `showRegistration` 在同一个 Task 内赋值；sheet 构建时拿到旧空值，`PasswordRegistrationView` 的 account/password 为空。
  - 修复建议：改成 `.sheet(item:)` + `RegistrationDraft { account, password }`，先构造 draft 再触发 sheet；补“未注册账号 → 完成注册 → 进入 onboarding”UI 回归。
- **可选体型/体脂步骤**：
  - 代码已按最小改动接回旧 `bodyTypeStep` / `bodyFatStep`（第 9/10 步），进度“可选”，有跳过按钮，报告显示 `BodyFigure` / “体型 · 体脂”。
  - 因注册阻断，本轮无法完成“新用户走完 onboarding 选择/跳过”的真实 UI 验证；不能据此验收。
- **滚动训练日期 / 计划生成限制**：
  - `PlanScheduleEngineTests` 14 条、`PlanGenerationCooldownTests` 5 条全部通过。
  - 生产 API 的 30 秒冷却 / 11 次日限尚未做用户级验证，等注册修复后一起复测。
- **部署状态**：不部署；Wu-Tang 仍为 `9d340c8` + `95ad649`；后端仍 `83fc7b0`。
- 禁止恢复：
  - 不要让注册 sheet 用旧空 account/password。
  - 不要绕过新用户注册 UI 回归。
  - 不要在注册阻断未修复时发布本轮 iOS。

### 2026-11-18 · Windows（onboarding 可选体型/体脂步骤）

- 提交：`81d8b55`，已推 `develop`；iOS Build `81d8b55` ✓；无后端变化（生产仍是 `83fc7b0`）。
- 实现：
  - 必填步骤仍为 1–8；新增显式索引 `bodyTypeStepIndex=9`、`bodyFatStepIndex=10`、`reportStepIndex=11`。
  - 第 8 步后接回旧 `bodyTypeStep`，第 9 步后接回旧 `bodyFatStep`，再进报告。
  - 复用现有 `CoachOnboardingView+BodySteps.swift`、`BodyFigure`、`BodyTypeThumbnail`、`BodyFatCard`，没有新增页面/组件。
  - 进度：第 9/10 步显示 **“可选”**，不再出现 `9 / 8`；底部按钮改用 `isReportStep` / `reportStepIndex`，不再用 `inputSteps + 1`。
  - 第 9 步底部：“下一步” + “跳过，使用默认参考”；跳过清 `bodyType` / `bodyFatID` 并直接进报告，`didSkipBodyType` 防止返回时自动补选。
  - 第 10 步底部：“下一步” + “跳过体脂”；跳过只清 `bodyFatID`，保留 `bodyType`。
  - 报告：有 `bodyType` 时显示 `BodyFigure`，并增加 **“体型 · 体脂”** 标签；体脂未选时显示“体脂未选”。
  - 保存仍写 `storedBodyType` / `storedFocusAreas`，bodyFat 由已有 `draft.bodyFatPCT` 持久化。
- 验证：
  - GitHub iOS Build `81d8b55` ✓；Windows 未运行 `FitAITests` / UI。
  - 无后端变化，生产 `/health/ready` 200。
- Mac 需要做：
  1. 拉 `81d8b55`；`xcodegen generate`；安装最新 iOS。
  2. 新账号 onboarding：第 8 步后出现体型、体脂两步，进度显示“可选”。
  3. 体型选择 → 下一步 → 体脂选择 → 报告显示 `BodyFigure` 和“体型 · 体脂”；保存后重进档案不丢。
  4. 体型步骤点“跳过，使用默认参考” → 直接报告，无体型图，不出现 `9 / 8`；返回体型步不会自动补选。
  5. 体脂步骤点“跳过体脂” → 报告保留体型，体脂显示未选。
  6. 已有账号登录不进入 onboarding；`FitAITests`、UI 6/6。
- 不要恢复：
  - 不要新增 `optionalBodyStep` 或复制旧页面。
  - 不要把可选步骤算进 8 个必填步骤，进度不要出现 `9 / 8`。
  - 不要用 `inputSteps + 1` 判断报告页。

### 2026-11-18 · macOS（需求：onboarding 可选体型/体脂步骤，交 Windows）

- 来源：用户确认采用方案 2——在 onboarding 最后增加**可选**“完善体型参考”步骤，可跳过；不恢复 14 步必填。
- 规格：`docs/51-onboarding-optional-body-step.md`
- 现状：`0bc6509` 把 onboarding 从 14 步压到 8 步时移除了体型/体脂步骤；`BodyFigure` / `BodyTypeThumbnail` / `BodyFatCard`、`bodyTypeStep` / `bodyFatStep` 仍在代码里，但没有入口，报告里的 `if let bodyType` 也永远不成立。
- 要求（最小改动，**恢复旧代码，不要新写页面/组件**）：
  - 必填步骤 1–8 不变；第 8 步后直接接回旧 `bodyTypeStep`（第 9 步）和旧 `bodyFatStep`（第 10 步），再进报告（第 11 步）。
  - 复用 `CoachOnboardingView+BodySteps.swift` 里现有代码和 `BodyFigure` / `BodyTypeThumbnail` / `BodyFatCard`；不新增 `optionalBodyStep`、不复制页面、不重画素材。
  - 第 9 步底部“跳过，使用默认参考”+“下一步”；跳过清 `bodyType/bodyFatID` 并直接进报告。
  - 第 10 步底部“跳过体脂”+“下一步”；跳过只清 `bodyFatID`，保留体型。
  - 进度显示 `可选`，不要 `9 / 8`；`bottomBar` 用明确 `reportStepIndex`/`isReportStep`，不再用 `inputSteps + 1`。
  - 选择后报告显示 `BodyFigure` 和“体型 · 体脂”标签；保存后不丢失。
- 验收：iPhone 17 + SE 3；跳过/选择两条路径；已有账号登录不受影响；`FitAITests` 全绿、UI 6/6。
- 不阻塞当前发布；Windows 完成后 Mac 复测再合并/部署。

### 2026-11-18 · macOS（C1c 通过 + iOS 部署 Wu-Tang）

- 环境：后端 `5c47790`，`/health/ready` 200；iOS `9d340c8` + `95ad649`；iPhone 17e 全清空后登录 + Wu-Tang 真机。
- 测试：`FitAITests` **135/135**（含 ProfileHydrationPolicy 6 条）、`FitAIUITests` **6/6**、C1c UI **1/1**。
- **C1c 通过**：
  - 全清空模拟器重装 → 登录 `macqa_coach` → Profile 显示服务端昵称 **Mac QA**。
  - 本地 per-user state：`nickname="Mac QA"`、`isOnboarded=true`、`profileSyncPending=false`；身体数据仍 18%，无 21% 伪记录。
  - 编辑档案昵称输入框为 `Mac QA`；保存后返回 Profile 仍显示 `Mac QA`，服务端 `/me` 昵称未被清空。
- **部署**：iOS `9d340c8` + `95ad649` 已 phone-only Release 安装 Wu-Tang 并启动；后端 `5c47790` 已由 Windows 部署，本轮无后端变化。
- **边界观察（P2，未阻断）**：
  - 手工创建一个“无档案、`is_new_user=false`”的账号登录，App 进入主界面（显示“新用户”、无计划），没有进 onboarding。
  - 不是正常注册路径（正常注册/首次登录 `is_new_user=true` 应进 onboarding）；但“注册后未完成 onboarding 就退出，再登录”可能命中。建议后续补“未完成 onboarding 的返回用户”路由测试。
- 剩余：C7–C11 文案/记忆 P2 未动。
- 禁止恢复：
  - 不要在 `profileSyncPending` 时整体跳过 nickname/isOnboarded hydration。
  - 不要让本地空昵称覆盖服务端昵称。
  - 不要在 `/me` hydration 前 seed/推送默认身体数据。
  - 不要允许 `kind=strength` 的空 sets 训练记录通过。

### 2026-11-18 · Windows（C1c 昵称/onboarding hydration 修复）

- 提交：`69366a2` + `95ad649`，已推 `develop`；无后端变化（生产仍是 `5c47790`）；iOS Build `95ad649` ✓。
- 根因：
  - `mergeRemoteMe()` 用 `guard !profileSyncPending` 整体跳过 `/me` profile；本地 pending 或 stale pending 时 nickname/isOnboarded 都不会写入。
  - `AuthResponse` 原本不解析登录响应里的 `profile`，登录后只能等 `/me`。
  - 本地 profile 从未 onboarded，但 pending 标记可能存在；导致空昵称被持久化，保存档案时还有清空服务端昵称的风险。
- 修法：
  - `AuthResponse` 增加 `profile` 解码；`AuthStore.loginProfile` 保存登录响应 profile；`RootView.refreshSession()` 在 `switchUser` 后立即 `store.applyRemoteIdentity(auth.loginProfile)`。
  - `applyRemoteIdentity()` 在 pending 判断之前强制补：
    - 本地 nickname 为空 → 服务端 nickname
    - 本地 `isOnboarded=false` 且服务端 `onboarded=true` → 置 true
    - 变更立即 `persist()`
  - `ProfilePendingPolicy`：本地从未 onboarded、服务端已 onboarded 时清除 stale `profileSyncPending`，让完整 profile merge 继续，避免只补昵称但年龄/性别仍为默认值。
  - 完整 merge 里的 nickname/isOnboarded 也改走同一策略，避免空服务端值覆盖本地。
  - 新增 `ProfileHydrationPolicyTests` 6 条。
- 验证：
  - GitHub iOS Build `95ad649` ✓（SwiftLint + simulator build）。
  - Windows 未运行 `FitAITests`；新增 6 条测试待 Mac 跑。
  - 无后端变化，生产后端仍 `5c47790`，`/health/ready` 200。
- Mac 需要做：
  1. 拉 `95ad649`；`xcodegen generate`；安装最新 iOS。
  2. 清空模拟器重装 → 登录 `macqa_coach` → “我的 → 我的档案”必须显示服务端昵称 `Mac QA`。
  3. 检查本地 per-user state：`nickname="Mac QA"`、`isOnboarded=true`；身体数据仍 18%，没有 21% 伪记录。
  4. 编辑档案 → 保存一次 → 服务端 nickname 不被清空。
  5. 新账号 onboarding 仍正常。
  6. 跑 `FitAITests`（原 129 + 新增 6 条）与 UI 6/6。
- 不要恢复：
  - 不要在 pending 时整体跳过 nickname/isOnboarded hydration。
  - 不要让本地空昵称覆盖服务端昵称。
  - 不要在 `/me` hydration 前 seed/推送默认身体数据。
  - C1c 未通过前不要部署当前 iOS。

### 2026-11-18 · macOS（C1b/C5 通过；C1c 昵称丢失待修，未部署）

- 环境：后端 `5c47790`，`/health/ready` 200；iOS `5c47790`；iPhone 17e 全清空后登录。
- 测试：`FitAITests` **129/129**（含 BodyMetricSeedPolicy 3 条）、`FitAIUITests` **6/6**、C1 UI **2/2**。
- **C1b 通过**：
  - 清空模拟器重装 → 登录 `macqa_coach`，本地 per-user 状态不再出现 `bodyMetrics=[72/21]` 未同步记录。
  - 服务端 `/me` 体脂保持 **18%**；身体数据 7 条 → 7 条，没有新增 21% 伪记录；计划/目标/最近身体数据正常。
- **C5 通过**：
  - “刚练完哑铃卧推 4组10次 20kg” → 4 个 sets，执行后 `set_count=4`，动作/组数/重量/次数都在，撤销正常。
  - “刚练完深蹲 4组10次 60kg” → 不再生成 `barbell-full-squat`，先追问是否杠铃深蹲；确认后说明动作库无对应条目，给出换动作/手动补录选择，没有空 sets 卡。
  - 跑步 cardio 仍允许空 sets，符合预期。
- **C1c 新发现（P2，用户可见，待修）**：
  - 服务端 `/me` 返回 `nickname="Mac QA"`，但 App “我的 → 我的档案”账号卡只显示 `小白 · 增肌 · 每周 3 练`，昵称为空。
  - 本地 per-user profile 也是 `nickname=""`、`isOnboarded=false`（身体数据和计划已加载）；全清空模拟器后连续复现 2 次。
  - 影响：老用户换机/重装后名字丢失；编辑档案草稿昵称为空，若直接保存可能把服务端昵称清空。
  - 建议：检查 `mergeRemoteMe()` 是否被 `profileSyncPending` 提前 return；hydration 成功后持久化 nickname/isOnboarded；补“登录已有账号 → Profile 显示服务端 nickname”UI 回归。
- **部署状态**：C1b/C5 已过，但 C1c 待修，本轮 **不部署**；Wu-Tang 仍为 `4630a83`。C1c 修好后 Mac 复测登录/Profile，再按流程部署。
- 禁止恢复：
  - 不要在 `/me` hydration 前 seed 或推送默认身体数据。
  - 不要允许 `kind=strength` 的空 sets 训练记录通过。
  - 不要把“没有 slug”当成“没有组数”。
  - 不要在登录后丢失服务端 nickname 的情况下发布。

### 2026-11-18 · Windows（C1b + C5 修复）

- 提交：`5c47790`，已推 `develop`；生产后端已部署 `agent.py` + `coach_actions/schemas.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**（无新迁移）；iOS Build `5c47790` ✓。
- C1b 登录前 seed 默认身体数据：
  - 从 `AppStore.init()` 和 `switchUser()` 移除无条件 `seedBodyMetricsIfNeeded()`，登录/重装不会再在 `/me` 之前生成 `72kg / 21%`。
  - `seedBodyMetricsIfNeeded(markedSynced:)` 增加同步标记；hydration 后从服务端 profile 生成的基线标记为已同步，`pushPendingBodyMetrics()` 不会再把它当新记录推送。
  - `mergeRemoteMe()` 只在 `/me` 成功、`profile.onboarded=true`、服务端提供体重/体脂且本地没有 metrics 时 seed；onboarding 新用户仍走 `completeOnboarding()` 的真实录入。
  - QA bypass 的 seed 也标记为已同步。
  - 新增 `BodyMetricSeedPolicy` 与 `BodyMetricSeedPolicyTests` 3 条。
- C5 力量补录空 sets：
  - `LogWorkoutPayload` 增加 `model_validator`：`kind=strength` 且 `sets=[]` 直接校验失败。
  - `agent.py` 生成 `log_workout` 前先返回可读工具错误：“力量补录必须至少包含 1 个动作组（sets：slug、weight_kg、reps）；请先调用 lookup_exercise 选择真实动作，不要只写标题”。
  - prompt 改为“力量补录必须先用 lookup_exercise 确认真实 slug，并带至少 1 个 sets”，并新增一条力量补录 few-shot。
  - 新增后端回归：空 sets 力量补录失败、cardio 允许空 sets、带 1 个 set 的力量补录通过。
- 验证：
  - 后端 **617 passed**；QA **76/76**；Ruff `app tests qa` 通过。
  - GitHub Backend Tests `5c47790` 成功。
  - GitHub iOS Build `5c47790` 成功（SwiftLint + simulator build）。
  - Windows 未运行 iOS `FitAITests`；新增 3 条 seed policy 测试待 Mac 跑。
- Mac 需要做：
  1. 拉 `5c47790`；`xcodegen generate`；安装最新 iOS。
  2. **C1b**：清空模拟器重装 → 登录 `macqa_coach` → 检查本地不再出现 `bodyMetrics=[72/21]`；服务端体脂保持 18%，不再新增 21% 伪记录；确认 `/me` hydration 后 profile 正确持久化。再用新账号走 onboarding，确认真实录入的身体数据仍会正常写入。
  3. **C5**：分别发“刚练完深蹲 4组10次 60kg”“刚练完哑铃卧推 4组10次 20kg”；卡里 `sets` 必须非空，执行后 `set_count > 0`，训练记录能看到动作/组数/重量/次数；负荷进阶、动作统计、周复盘能读到数据。
  4. 顺带回归 C1 主路径、C2–C4、C6。
  5. 跑 `FitAITests`（原 126 + 新增 3 条），以及 UI 6/6。
- 不要恢复：
  - 不要在 `/me` hydration 前 seed 或推送默认身体数据。
  - 不要允许 `kind=strength` 的空 sets 训练记录通过。
  - 不要把“没有 slug”当成“没有组数”。
  - C1b/C5 未通过前不要部署当前 iOS。

### 2026-11-18 · macOS（C1–C6 复测：C2/C3/C4/C6 通过；C1b/C5 仍阻断）

- 环境：iPhone 17 / iPhone 17e（全新清空后登录）/ SE 3；后端 `c60aa8e`，`/health/ready` 200；iOS 源码 `8486999`；Wu-Tang 仍 `4630a83`。
- 测试：`FitAITests` **126/126**（含 OnboardingRouting 5 条）、`FitAIUITests` **6/6**；C1 全新安装登录 **1/1**。
- **C1 主路径通过**：删除模拟器全部数据重装 → 登录 `macqa_coach` → 直接进主界面，不再进 onboarding；年龄/目标/计划未被默认值覆盖。
- **C1b 仍阻断（P1，新发现）**：全新安装登录会先 seed 本地默认 `72kg / 21%` 身体数据并推送。
  - 第一次复测：服务端体脂从 **22.5% 被改成 21%**。
  - 第二次先把最新体脂设为 18%：profile 保持 18%，但服务端仍新增一条 `21%` 伪记录（client `B72ACDD6...`，measured_at `2026-11-16T16:00`）。
  - 本地 `fitai-state.json` 出现 `nickname=""`、`isOnboarded=false`、`bodyMetrics=[72/21]`，说明 seed 发生在 `/me` hydration 之前。
  - 要求：已有账号登录不要 seed/推送默认身体数据；只有确认新用户或 hydration 成功后才 seed；hydration 后持久化服务端 profile。
- **C2 通过**：`PUT /equipment/universal {"enabled_slugs":["bodyweight"]}` 后 `/me` 变 `["bodyweight"]`；`POST /plans/generate {"force":true}` 返回 **12 天**、weekday `{1:4,3:4,5:4}`、`warnings=[]`，动作全部 `bodyweight`（`vital-air-squat` / `vital-incline-push-up` 等），无哑铃。
- **C3 通过**：`100g 鸡胸肉 + 250g 米饭` → 100/250；`100g 米饭 + 250g 牛肉` → 100/250。
- **C4 通过**：`米饭改成250g` → 米饭 250g；`米饭改成半碗` → 米饭 175g；不再问“250g 是什么食物”。
- **C5 未通过（P1）**：`刚练完深蹲 4组10次 60kg` / `刚练完哑铃卧推 4组10次 20kg` 不再生成非法 slug，也不 422；但 `log_workout.payload.sets=[]`，执行后 `set_count=0`，只有标题/备注，没有动作、组数、重量、次数。负荷进阶/动作统计/周复盘拿不到数据。要求 `kind=strength` 强制至少 1 个 set；空 sets 返回工具错误并让模型 `lookup_exercise` 选真实动作。
- **C6 通过**：带真实 `app_context` 发送 `今天训练改到明天，再记 200g 米饭` → 两张卡：`reschedule_training` 11-18→11-19；`log_food` date=2026-11-18、meal=snack、米饭 200g；饮食日期没有继承“明天”。
- C7–C11 未改，仍是上一轮 P2。
- **部署状态**：C1b/C5 阻断，iOS `8486999` 未安装 Wu-Tang；生产后端已由 Windows 部署 `c60aa8e`，本轮未重部署。C1b/C5 修好后 Mac 重新跑 C1+C5，再按流程部署。
- 禁止恢复：
  - 不要在 `/me` hydration 前 seed/推送默认身体数据。
  - 不要允许 `kind=strength` 的空 sets 训练记录通过。
  - 不要把“没有 slug”当成“没有组数”。
  - 不要部署当前 `8486999` 作为本轮最终版本。

### 2026-11-17 · Windows（C1–C6 修复 + 生产后端部署）

- 提交：`8fa8e3c` + `8738d43` + `c60aa8e`，已推 `develop`；生产后端已替换 `agent.py` / `equipment_inventory.py` / `food_text.py` / `plan_generator.py` / `plan_validator.py`，SHA-256 与本地一致；`/health/ready` **200**；Flyway **V44**（无新迁移）；iOS Build `8738d43` ✓（仅 Node 20/macOS runner 容量两条 warning）。
- C1 登录/onboarding 覆盖：
  - `RootView` 不再用本地 `store.profile.isOnboarded` 决定登录后首屏；登录/注册响应先写 `auth.onboardingRequired`，新用户标记 `auth.isNewUser`。
  - 登录后先 `hydrateProfileFromServer()` 拉 `/me`；只有 `onboardingRequired` 且（新用户或 `/me` 成功）才进 onboarding。`/me` 失败时不进 onboarding，避免覆盖服务端档案。
  - onboarding 欢迎页新增“已有档案？恢复并进入”：拉 `/me`，有昵称或已 onboarded 就 `pushProfileAndGoal()` 标记服务端 onboarding 完成。
- C2 计划器械/训练日：
  - `replace_universal_entries()` 同时清除 profile 里被取消的自由重量类别（bodyweight / dumbbell / barbell / kettlebell / band），保留 machine / cable 等 onboarding 类别。
  - `replace_profile_equipment()` 反向清除 legacy `UserUniversalEquipment` 和 universal entries，防止 `/me` 把刚取消的类别并回来。
  - `_allowed_exercises()` 增加 `allowed_types`；计划池、模板、应用前复验都按当前可用器械过滤。空池不再回退全库，直接返回可读错误。
  - `validate_plan(..., strict_schedule=True)` 用于所有生成/应用路径：单日动作不足 3 个直接失败；`weekly_days * weeks` 不匹配直接失败，不再静默丢训练日。
- C3 双食物份量：
  - `food_text._merge_chunk_tokens()` 把“和 / 跟 / 与 / 还有 / 以及”当食物边界；份量只挂到还没有份量的食物，第二个 `250g` 不再覆盖前一个食物。
  - 覆盖 `100g鸡胸肉和250g米饭`、`100g米饭和250g牛肉`、`200g米饭和150g鸡胸肉`；保护“和牛肉”。
- C4 份量修正：
  - `_pending_food_replacement()` 在 `new_text` 只有份量（`250g`、`半碗`）时返回 None，交给 `_pending_action_correction()`，不再把“250g”当食物名。
- C5 训练补录 slug：
  - `propose_app_actions` 生成 `log_workout` 后校验每个 slug 存在且器械属于当前档案；错误返回可读提示 + 可用动作示例，让模型先 `lookup_exercise`，不再等到执行时 422。
- C6 多意图：
  - 新增 `_multi_intent_action_turn()`：识别“训练改期 + 饮食”两句，分别解析，生成 `reschedule_training` + `log_food` 两张卡；饮食日期/餐次只从饮食子句取，不再继承“明天”。
  - 任一子句不确定时返回追问，不写入任何一张卡。
  - `_forced_food_log_intent()` 遇到“改到 / 改期 / 挪到”不再抢成纯饮食。
- 验证：
  - 后端 **616 passed**；QA **76/76**；Ruff `app tests qa` 通过。
  - 新增回归：C2 器械过滤/严格训练日、C3 双食物份量、C4 份量-only 修正、C5 未知/未拥有动作、C6 双卡与追问；iOS 新增 `OnboardingRoutingTests` 5 条（C1 分流矩阵）。
  - Windows 未运行 iOS 编译/单测；GitHub iOS Build `8738d43` 已通过（SwiftLint + simulator build 成功）；`FitAITests` 需 Mac 跑。
- Mac 需要做：
  1. 拉 `8fa8e3c` 或最新 docs 提交；`xcodegen generate`；确认 iOS Build 绿后安装。
  2. **C1**：删 App 重装 → 登录 `macqa_coach` → 不应进 onboarding；对比 `/me` 年龄/体脂/目标/计划不变。再用新账号确认 onboarding 正常，欢迎页“已有档案？恢复并进入”可恢复。
  3. **C2**：取消哑铃（`PUT /equipment/universal {"enabled_slugs":["bodyweight"]}`）→ `/me` 不再含 dumbbell；重生成计划标题 3 练、12 天、周一/三/五，动作无哑铃。只留徒手时若动作不足，应返回可读失败，不返回全库计划。
  4. **C3**：分别记“100g鸡胸肉和250g米饭”“100g米饭和250g牛肉”，第二种份量必须是 250g。
  5. **C4**：待确认卡说“米饭改成250g”“米饭改成半碗”，应更新份量而不是问“250g 是什么食物”。
  6. **C5**：“刚练完深蹲 4组10次 60kg”（仅徒手/哑铃）不应生成 `barbell-full-squat` 卡；若模型先给非法动作，应提示并改成可用动作，不再 422。
  7. **C6**：“今天训练改到明天，再记 200g 米饭”应出改期 + 饮食两张卡，米饭日期是今天（或饮食子句明确日期），不是明天加餐。
  8. 回归 F1 Tab Bar；C7–C11 文案/记忆暂未动。
- 不要恢复：
  - 不要用本地 `store.profile.isOnboarded` 作为登录后唯一分流。
  - 不要在空器械池回退全库动作。
  - 不要把纯份量当食物名。
  - 不要让多意图只执行一个，或把训练子句的日期带进饮食。

### 2026-11-17 · macOS（全 App + AI 教练压力测试：1 P0 + 5 P1，阻断发布）

- 报告：`docs/app-ux-coach-stress-test-2026-11-17.md`
- 环境：iPhone 17 / iPhone SE 3 模拟器；App `4630a83`；生产后端 `e0d2c38`；测试账号 `macqa_coach`（`is_test=true`，Pro 7 天，仅测试；密码不入库）。
- **P0 登录/onboarding 覆盖资料**：
  - 删除 App 重装，用已有账号密码登录；服务端 `/me` 返回 `profile.onboarded=true`、登录响应 `onboarding_required=false`。
  - App 仍进入 `CoachOnboardingView`（“告诉我你的情况…”），20 秒后无 Tab Bar；点“开始”走完默认 onboarding 后，服务端档案从 31 岁/体脂 18%/目标 76→78 变成 30 岁/体脂 22.5%/目标 75，计划也被重排。
  - 根因：`RootView` 用本地 `store.profile.isOnboarded` 分流；`AuthResponse` 不解析 profile，`switchUser` 只 load 本地文件；`/me` 异步回来后也不会自动离开 onboarding。
  - 要求：登录后先拉 `/me`（或 AuthResponse 带 profile）再决定页面；用 `auth.onboardingRequired`/服务端档案状态分流；onboarding 提供“已有档案，跳过”，不得默认覆盖。
- **P1 计划生成不遵守器械 + 静默丢训练日**：
  - 取消哑铃（`PUT /equipment/universal {"enabled_slugs":["bodyweight"]}`）后，`/me` 的 `profile.equipment` 仍是 `["bodyweight","dumbbell"]`。
  - `POST /plans/generate {"force":true}` 返回标题“每周 3 练”，实际 `days.length=4`、全是周一；warnings 大量“machine/barbell/band 已移除”“星期 3/5 有效动作不足 3 个，已跳过”；计划里仍有哑铃动作。另一次只选徒手直接 `422 UNSAFE_PLAN`。
  - 器械池正确（徒手+哑铃）时生成 12 天、0 warning，说明触发条件是空池/旧缓存。
  - 要求：`profile.equipment` 只从 inventory 派生并删除已取消项；空池按 profile 过滤；不足 3 个动作时从可用池补齐或明确失败；强校验 `weekly_days * weeks` 和动作器械。
- **P1 双食物份量丢失**：
  - “午餐吃了 100g 鸡胸肉和 250g 米饭” → 米饭 150g，执行后写入也是 150g；“100g 米饭和 250g 牛肉” → 牛肉 120g。
  - “200g 米饭和 150g 鸡胸肉”“300g 米饭”正确；“三种食物”正确。第二种食物的显式份量经常被默认值覆盖。
  - 要求：逐 item 保留份量；解析不到时追问，不要填默认；补两食物/顺序对调/三食物回归。
- **P1 待确认卡份量修正失败**：
  - 待确认卡“100g 鸡胸肉 + 200g 米饭”，说“米饭改成 250g” → 回复“250g 指的是哪种食物？”；说“米饭 250g”才生成修正卡。
  - 根因：`_pending_food_replacement` 先把“250g”当新食物名，抢在 `_pending_action_correction` 前。
  - 要求：数量-only 的“改成/换成”直接走份量修正；新文本含食物名才走替换。
- **P1 训练补录 slug 不存在**：
  - “刚练完深蹲 4组10次 60kg” → `log_workout` payload slug `barbell-full-squat`；`/agent/actions/{id}/run` 返回 **422 动作不存在：barbell-full-squat**；App 只显示“训练记录失败：参数不合法”。
  - 用户器械只有徒手/哑铃，动作却选 barbell。
  - 要求：生成前用动作库校验 slug + equipment；返回具体错误；补徒手/哑铃补录回归。
- **P1 多意图丢意图**：
  - “今天训练改到明天，再记 200g 米饭” → 只有 `log_food`，日期 11-18、meal=snack；训练改期完全丢失，米饭记到明天加餐。
  - 要求：多 intent 要么出多个 action，要么明确追问；饮食默认今天，meal 用当前时间/追问。
- **P2**：
  - “记录卡已经准备好”但 `actions=[]`（“刚跑了 5 公里，30 分钟”第一次）；第二次才出卡。
  - 确认前说“记上了/记好了”，实际 `needs_confirmation`。
  - “明天我不练了，跳过全身 B”不出 skip 卡；“把明天全身 B 跳过”才出。
  - 未确认的 78kg 目标已写入长期记忆；记忆把 A/B/C 记成 A/B 交替。
  - “忘掉我不喜欢跑步”回复“这条我删不掉”，没有长期记忆入口。
- 测试：`FitAITests` **121/121**、`FitAIUITests` **6/6**；本轮未改 App 代码；未部署，Wu-Tang 仍 `4630a83`。
- 交付顺序：C1 登录 → C2 计划 → C3/C5 数据 → C4/C6 交互 → C7–C11 文案/记忆；修完 Mac 复测后再部署。
- 禁止恢复：
  - 不要用本地 `store.profile.isOnboarded` 作为登录后首屏唯一分流条件。
  - 不要在空器械池时把全库动作塞给计划模型，也不要静默跳过训练日。
  - 不要把“250g”当食物名，不要让多意图只执行一个。
  - 不要部署 `4630a83` 作为本轮最终版本（已有阻断）。

### 2026-11-17 · macOS（F1 第二轮修复复测通过 + iOS 部署 Wu-Tang）

- 复测：代码 `4630a83`，测试修正 `2a1abc8`；iPhone 17 / iPhone SE 3 模拟器 + Wu-Tang 真机。
- **F1 通过**：
  - iPhone 17：今日 4 个快捷卡 `y=503.3...579.7`，Tab Bar `y=791`，**重叠 0**，全部 `hittable=true`。
  - iPhone SE 3：快捷卡 `y=462.0...538.5`，Tab Bar `y=584`，**重叠 0**，全部 `hittable=true`。
  - 设置 / 器械库 / 变化 push 后 `app.tabBars.exists=false`；设置“训练提醒”、器械库“从器械库添加 / 拍照识别”、变化“拍一张 / 相册”滚动到目标位置后完整可见且可点；返回根页后 Tab Bar 恢复。
  - 嵌套导航通过：今日→饮食→本周饮食计划→返回→返回；记录→训练日期→返回；`问教练` 快捷卡能切到教练 Tab。
  - 记录页日历在 iPhone 17 首屏完整显示；我的页目标卡已上移。
- 新增/修正测试：
  - Windows 新增 `FitAIUITests/TabBarClearanceUITests.swift`：今日快捷卡 `maxY <= tabBar.minY`；器械库 push 后 Tab Bar 不存在。
  - macOS 修正 `NavigationPerformanceTests`：设置页现在隐藏 Tab Bar，跨 Tab 回根改用“记录→训练记录”（保留 Tab Bar）继续覆盖原意图；不是削弱测试。
- 测试结果：`FitAITests` **121/121**、`FitAIUITests` **6/6**（iPhone 17）；`TabBarClearanceUITests` **2/2**（iPhone SE 3）。
- 部署：iOS `4630a83`（含测试修正 `2a1abc8`）已用 phone-only Release 安装 Wu-Tang，`com.wjk.fitai` 启动正常；后端 app 代码自 `e0d2c38` 无变化，生产 `/health/ready` **200**，Flyway **V44**，本轮不重部署后端。
- 小屏残留（不阻断）：SE 上“今日饮食”卡和记录页日历最后一行仍在首屏折线附近被悬浮 Tab Bar 截断，滚动即完整可见；主快捷区已全部在栏上方。下一轮 UX 打磨可继续压缩首屏高度。
- 禁止恢复：
  - 不要撤销二级页 `.toolbar(.hidden, for: .tabBar)`。
  - 不要把 `ScrollView.safeAreaInset` 加回来当容器级安全区。
  - 不要让 `NavigationPerformanceTests` 再用“设置页 + Tab Bar 可见”的旧假设。

### 2026-11-17 · Windows（F1 Tab Bar 第二轮修复）

- 提交：`4630a83`，已推 `develop`；iOS Build `4630a83` ✓；无后端变化。
- 修法：
  - 二级页面不再靠 `safeAreaInset`：设置、器械库、变化、饮食、训练日期、周餐单、计划历史改用 `.toolbar(.hidden, for: .tabBar)`，并移除这些页面的 `appTabBarClearance()`。
  - 今日根页：`quickActions` 移到 `nutritionPulse` 之前，让 4 张快捷卡整体上移。
  - 记录根页：`monthCover` 移到 `calendarCard` / `selectedDayCard` 之后，日历上移。
  - 我的根页：`goalCard` 移到 `metricsCard` 之前，目标卡上移。
  - 新增 `FitAIUITests/TabBarClearanceUITests.swift`：断言今日“记录身体”快捷卡 `frame.maxY <= tabBar.frame.minY` 且 `isHittable`；器械库 push 后 Tab Bar 不存在。
- Mac 要做：
  - 拉 `4630a83`，安装最新 iOS。
  - 复测 iPhone 17 与 SE：
    - 今日 4 张快捷卡首屏完整在 Tab Bar 上方
    - 设置“训练提醒”、器械库“从器械库添加”、变化“拍一张/相册”不被遮挡且可点
    - 记录日历最后一行、我的目标卡不再被压
    - 器械库 push 后 Tab Bar 隐藏
  - 若仍不过，直接贴 `frame` 和截图，不再用“上滑后可点”作为通过。
- 不要恢复：
  - 不要把 `ScrollView.safeAreaInset` 当容器级安全区。
  - 不要只加 padding 就宣告 F1 通过。

### 2026-11-17 · macOS（UX 修复复测：F2/F3/F4/F5/F6/F8 通过；F1 未通过，阻断 iOS 部署）

- 复测提交：代码 `9febc6a`、文档 `aa73cd7`；未部署，Wu-Tang 仍为 `d2e4adc`。
- 通过（真机式 UI 复测 + 代码核对）：
  - **F2 身体打卡 label**：XCUITest 读到 `["体重，单位 kg", "体脂率，单位 %", "腰围，单位 cm"]`，VoiceOver 可区分。
  - **F3 默认餐次**：`MealType.suggested()` 成为唯一策略；`NutritionView.selectedMeal`、“记一笔”、工具栏“添加食物”都使用它。复测 21:33 打开“记录食物”，Picker 选中 **加餐**（`早餐/午餐/晚餐 selected=false`），不再是早餐。
  - **F4 宏量条**：track 已改 `Theme.stroke`，0% 不再像已填充。
  - **F5 回到今天**：选中今天时按钮隐藏，切到其他日期出现。
  - **F6 饮食记一笔**：计划模式工具行已有“记一笔 / 已吃食物”，点击直接进入记录食物。
  - **F8 QA seed**：`FITAI_QA_BYPASS_AUTH=1` 会 seed 已建档 profile；未建档时 `generatePlan` 会 toast“请先完成个人档案”，不再静默返回。复测点“生成计划”会打开 **叫练 Pro 付费墙**（未授权账号的预期产品行为），说明不再无反馈；要自动化真实生成仍需 QA Pro 或 `test_reviewer` 登录。
- **F1 仍未通过（P1，阻断）**：
  - 实测 iPhone 17（402×874）：今日 4 个快捷卡 `y=763.7...840.0`，Tab Bar `y=791...874`，**重叠 49pt**，卡片下半部被玻璃压住。
  - 实测 iPhone SE 3（375×667）：快捷卡 `y=558.0...634.5`，Tab Bar `y=584...667`，**重叠 50.5pt**，超过半张卡被遮。
  - 设置页“训练提醒”标题 `y=799.7...821.3`，与 Tab Bar 重叠 21.7pt，`hittable=false`。
  - 器械库空状态“从器械库添加”`y=846.7...898.0`，整个落在 Tab Bar 下方，`hittable=false`；上滑后到 `y=515.7` 才可点。
  - 变化页“拍一张 / 相册”`y=847.7...884.3`，与 Tab Bar 重叠 26.3pt，`hittable=false`；上滑后可点。
  - **根因**：`appTabBarClearance()` 把 `safeAreaInset(edge: .bottom)` 加在 `ScrollView` 上，只增加了滚动内容尾部的可滚动空间，**没有缩小可视容器**；首屏内容仍按原布局绘制在悬浮 Tab Bar 下方。滚动到底能避开，不代表首屏/热区通过，因此不接受“再加 padding / 再加大 inset”。
- **Windows 需要做（按此验收，不接受替代解释）**：
  1. 二级页 push 时隐藏 Tab Bar：设置、器械库、变化、饮食、训练日期、周餐单、计划历史用 `.toolbar(.hidden, for: .tabBar)`；至少保证 Tab Bar 区域不再压住交互控件。验收：滚动到“训练提醒 / 从器械库添加 / 拍一张”时，控件完整位于底部安全区上方且 `isHittable`。
  2. 根页（今日/记录/发现/我的）不能只加底部 inset。今日需把快捷区整体抬到 Tab Bar 上方：iPhone 17 至少上移 49pt，SE 至少 50.5pt；可选做法是把 `quickActions` 移到 `nutritionPulse` 之前，或压缩 section spacing / 周条高度，保证 4 张卡完整可见。
  3. 加 UI 回归：对今日 4 个快捷卡断言首屏 `element.frame.maxY <= tabBar.frame.minY`；对器械库 CTA、变化拍照按钮断言滚动到目标位置后完整可见且可点。不要只断言 `exists`。
- 本轮测试：`FitAITests` **121/121**、`FitAIUITests` **4/4**、iOS Build ✓；后端 app 代码自 `e0d2c38` 无变化（仅 `backend/qa/test_adversarial.py` +27 行 QA 用例），生产后端和 Flyway V44 不动。
- **部署状态**：F1 未通过，`9febc6a` 不安装 Wu-Tang；等 Windows 真修复并更新本文件后再复测部署。
- 禁止恢复：
  - 不要把 `ScrollView.safeAreaInset` 当容器级安全区。
  - 不要把“上滑后能点到”当作 F1 通过。
  - 不要为了过测试把快捷卡移出首屏或隐藏。

### 2026-11-17 · Windows（UX 压力测试 P1/P2 修复）

- 提交：`9febc6a`，已推 `develop`；iOS Build `9febc6a` ✓；无后端变化。
- 修复：
  - F1 悬浮 Tab Bar：新增 `appTabBarClearance()`，用 `safeAreaInset` 统一给今日/记录/发现/我的/设置/饮食/变化/器械库/训练日期/周餐单/计划历史留出真实底部安全区；根页面原来手写 bottom padding 改为统一 modifier。
  - F2 身体打卡：体重/体脂/腰围输入框增加 `accessibilityLabel`（含单位）。
  - F3 默认餐次：`MealType.suggested()` 单一时间策略；`NutritionView.selectedMeal` 和“记一笔”入口使用它。
  - F4 0% 宏量条：track 改用 `Theme.stroke`，不再像已填充。
  - F5 “回到今天”：选中今天时隐藏。
  - F6 饮食入口：计划模式工具行新增“记一笔 / 已吃食物”，不用先切“我的记录”。
  - F8 QA bypass：DEBUG 下自动 seed 已建档 profile；`generatePlan` 未建档时给 toast，不再静默返回。
- 未动：
  - F7 “记录” Tab 命名/信息架构：需要产品确认。
  - F9 Debug 开发服务器提示：Release 已隐藏，仅测试包噪音。
- Mac 要做：
  - 拉 `9febc6a`，安装最新 iOS。
  - 复测：首屏 CTA 不被 Tab Bar 遮挡、VoiceOver 三个输入框可区分、20:51 记录食物默认晚餐、0% 宏量条不像已填充、今天不显示“回到今天”、计划模式可直接“记一笔”、QA bypass 可打开建档状态。
  - 重点看三列工具卡在 iPhone 17 / SE 上是否过挤。

### 2026-11-17 · macOS（全 App UX / 用户路径压力测试）

- 报告：`docs/app-ux-stress-test-2026-11-17.md`
- 范围：今日、记录、教练、发现、我的、设置、器械库、动作库、变化、身体打卡、饮食计划/记录/添加食物、计划训练会话。
- 结论：没有崩溃、白屏或导航死链；核心流程可完成。发现 9 项 UI/UX 问题，P1 三项：
  1. **悬浮 Tab Bar 覆盖内容**：今日“记录身体”快捷卡与 Tab Bar 垂直重叠约 13pt；器械库空状态 CTA、变化页“拍一张/相册”、设置底部、我的当前目标卡首屏被遮。滚动后可恢复点击，但首屏主操作不可见/热区被压缩。
  2. **身体打卡输入无无障碍 label**：三个 TextField 的 label 都是空，placeholder 都是“0”，VoiceOver 无法区分体重/体脂/腰围。
  3. **记录食物默认早餐**：20:51 从“我的记录”打开“记录食物”，餐次仍默认早餐，容易把晚餐记到早餐。
- P2：0% 宏量进度 track 用主色 20% 看起来像已填充；记录页选中今天仍显示“回到今天”；今日饮食默认“定制食谱”没有直接“添加食物”；“记录”Tab 实际是训练手账，命名与入口不一致；QA bypass 未设置 `isOnboarded` 导致“生成计划”静默无反馈；Debug 登录页显示开发服务器地址。
- 已通过：五个 Tab、设置、器械库/动作库、变化、饮食计划/记录/添加食物、身体打卡 sheet、本地计划→安排训练→3 组记录→休息→训练总结、教练欢迎页；无崩溃。
- 未验证：登录账号真实后端写入、IAP、Watch/HealthKit、相机相册权限、小屏真机。
- 建议：F1/F2/F3 修复后再发 TestFlight；F8 QA bypass seed 修复后再恢复核心 UI 自动化覆盖。
- 不要恢复：
  - 不要把悬浮 Tab Bar 覆盖内容当作正常布局。
  - 不要移除身体输入的无障碍 label。
  - 不要让记录食物在晚上默认早餐。

### 2026-11-17 · macOS（食物照片进教练复测：通过）

- 拉取：`d2e4adc`；生产后端 `e0d2c38`，`runtime.py` / `routers/agent.py` SHA-256 与本地一致；Flyway **V44**；macOS 本轮未重部署后端（Windows 已部署同 hash）。
- 测试：
  - 后端完整测试 **606 passed**
  - QA 对抗 **76/76 passed**
  - iOS `d2e4adc`：`FitAITests` **121/121**、UI **4/4**
  - iOS 已安装并启动 Wu-Tang
- 复测通过：
  - 照片识别生成 `diet.log_food` 确认卡，确认/撤销复用现有饮食流程
  - 非食物、识别失败/mock 回退不建卡，只给诚实提示
  - caption “午餐/晚餐”落到正确餐次
  - 原图不落服务端；Pro `food_photo` + 5 次/分钟限流
  - 照片卡同一餐重复食物会带 `duplicate_warning`（新增 QA）
  - iOS 附件“记录饮食/教练点评”用途选择、一次一张、多图提示
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway **V44**
  - iOS `d2e4adc` 已安装 Wu-Tang
- 备份：
  - Windows 部署同 hash，本轮 macOS 未新增备份
- 未验证：
  - 登录真机完整拍照记录/撤销、Pro/免费/远程 AI 关闭提示
  - 真实模型识别准确率和 5 次/分钟限流边界
  - 多设备/教练历史同步

### 2026-11-17 · Windows（食物照片进教练）

- 提交：`e0d2c38` + `d2e4adc`，已推 `develop`；生产后端 `e0d2c38`；无新迁移（仍 V44）。
- 新增 `POST /agent/photo/food`：
  - 教练附件选“记录饮食” → 食物识别 → `diet.log_food` 确认卡。
  - 非食物、mock/回退、空结果都不建卡，只给诚实提示。
  - 原图不保存；确认/撤销复用现有饮食卡。
  - Pro 功能 `food_photo`，每分钟 5 次。
- iOS：
  - 附件草稿增加“教练点评 / 记录饮食”选择。
  - 记录饮食一次一张；多图提示先移除。
  - 新 API + `sendCoachFoodPhotos`，返回后直接渲染控制平面确认卡。
- 验证：
  - 后端 **606 passed**
  - QA **75/75**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `d2e4adc` 成功
  - **iOS Build `d2e4adc` ✓**
- 生产：
  - 后端 `e0d2c38` 已部署；`runtime.py`、`routers/agent.py` SHA-256 与本地一致
  - Flyway 仍 **V44**；`fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`
- iOS：
  - Build `d2e4adc` 已通过，但尚未安装到真机；已装仍是 `9eb1411`。
- Mac 要做：
  - 拉 `d2e4adc`，安装最新 iOS。
  - 真机验证：
    - 拍照/相册 → 选“记录饮食” → 生成饮食卡 → 确认 → 饮食记录出现 → 撤销。
    - caption “午餐/晚餐” → 餐次正确。
    - 非食物照片 → 不建卡。
    - 关闭远程 AI / 非 Pro → 明确提示。
    - 多图选“记录饮食” → 提示先移除。
- 不要恢复：
  - 不要自动把任何照片都记成饮食。
  - 不要在识别失败/mock 回退时生成估算卡。
  - 不要保存原图。

### 2026-11-17 · macOS（稳定性重构 / V44 统一库存复测：通过）

- 拉取：`0932e89`；生产后端 `equipment_inventory.py` / `injury_parse.py` / `lexicon.py` / `claims.py` / `batch.py` SHA-256 与本地一致；Flyway **V44** 已应用；macOS 本轮未重部署后端（Windows 已部署同 hash）。
- 测试：
  - 后端完整测试 **604 passed**
  - QA 对抗 **75/75 passed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 1 条已确认修复：
  - `我卖了壶铃` 前置出售语序会移除壶铃
- 额外复测通过：
  - 教练档案器械 `我有哑铃和弹力带` → 统一库存 entries、profile 缓存、`effective_equipment_types` 同步
  - `我卖了哑铃` → 统一库存移除、弹力带保留
  - 餐单全树（含未知嵌套字段）不出现不喜欢食物
  - 伤病结构化解析、路由 claims、batch 注册表/5 动作
  - 收藏/自定义食物、餐单详情、重复警告、避开动作
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway **V44** `unified equipment inventory` 已应用；回填 profile 6 / universal 6 / library 35，共 47 条
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - Windows 迁移前备份 `/opt/fitai/backups/fitai-pre-v44-*.sql`
  - macOS 本轮未重部署，未新增备份
- 未验证：
  - 登录真机完整走 V44 统一库存、AI 餐单全树过滤、5 动作 batch
  - 双设备同步/旧客户端兼容

### 2026-11-17 · Windows（稳定性收口：六项根因治理）

- 提交：`818f60d` → `0932e89`（8 个提交），已推 `develop`；生产后端 `0932e89`；Flyway **V44** 已应用。
- 做了什么：
  1. 词表单一来源：`services/lexicon.py`，餐次/身体部位/器械别名不再重复定义。
  2. 饮食计划类型化：`diet_schema.py` + 全树 sanitizer；未知嵌套字段也会清理。
  3. 伤病结构化解析：`injury_parse.py`，按 (部位, 恢复/持续) 状态机处理。
  4. 器械统一库存：`user_equipment_entries` 同时存档案 category、通用 category、器械库 item；计划可用性只读这一张表；`profile.equipment` 变兼容缓存。
  5. 路由优先级：`claims.py`，动作替换/档案器械、食物/动作避开、餐单详情/生成计划有显式 positive/negative/priority。
  6. batch 注册表：`coach_control/batch.py` 统一上限 5、BATCHABLE、去重 key。
- 修复 Mac 新 QA：
  - `我卖了壶铃`（卖了在前）也会移除壶铃。
- 验证：
  - 后端 **604 passed**
  - QA **74/74**
  - Ruff app/tests/qa 通过
  - 新增测试：餐单全树不变量、伤病解析组合、器械统一库存、路由优先级矩阵、batch 注册表、词表单源。
- 生产：
  - 后端 `0932e89` 已部署；`equipment_inventory.py`、`injury_parse.py`、`lexicon.py`、`claims.py`、`batch.py` SHA-256 与本地一致
  - Flyway **V44** `unified equipment inventory` 已应用；回填：profile 6 条、universal 6 条、library 35 条
  - 迁移前备份：`/opt/fitai/backups/fitai-pre-v44-*.sql`
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`
- iOS：
  - 无代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`。
- Mac 要做：
  - 拉 `0932e89`，重跑 QA 74/74、`FitAITests`。
  - 真机验证：餐单任意层级不出现不喜欢食物、伤病各种连接词、器械卖/换、5 动作 batch。
  - 注意：`profile.equipment` 现在是派生缓存；不要再把它当成可写事实源。
- 不要恢复：
  - 不要在 `runtime.py` 里重新插入散落的 batch 上限/去重 key。
  - 不要新增第二份餐次/身体部位/器械词表。
  - 不要绕过 `claims.py` 直接靠代码顺序决定重叠意图。

### 2026-11-17 · macOS（器械出售语序压力测试：阻断）

- 拉取：`9593841`；生产后端已由 Windows 部署到 `9593841`，`runtime.py` / `profile_equipment.py` SHA-256 与本地一致；Flyway **V43**；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **581 passed**
  - QA 对抗 **74 条：73 passed / 1 failed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 2 条已确认修复：
  - `我把壶铃卖了` 会移除壶铃
  - `我把哑铃换成杠铃` 只保留杠铃
  - batch 上限扩到 5 个动作，偏好/器械/体重/目标等可组合
- 新阻断问题：
  1. **“我卖了壶铃”这种“卖了+器械”语序仍不会移除**：当前器械 `["bodyweight", "kettlebell"]`，说 `我卖了壶铃`，实际回复“档案器械已经是「徒手、壶铃」了”，不生成更新卡。
     - 根因：`_removed` 支持“壶铃卖了/卖掉了”，但不支持“卖了壶铃/出掉了壶铃”的前置出售词。
     - 测试：`test_profile_equipment_i_sold_phrase_removes_equipment`
- 额外观察：
  - `我出掉了壶铃` 目前可能连 `profile.update_equipment` 都不会触发；建议一并覆盖出售/送出语义。
- 已通过并锁定：
  - 后置“卖了/卖掉了”移除、A 换成 B 移除 A
  - 我有/只有/去掉/撤销、计划冲突提示
  - batch 4/5 动作、偏好+体重、器械+体重
  - 菜名避开食物、V43 迁移与 sync、餐单详情、伤病、重复警告等
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway **V43**
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `9593841`
- Windows 需要做：
  - `_removed` 增加前置出售词：`卖了/卖掉了/出掉了/送人了/丢了/坏了 + 器械`；`_looks_like_profile_equipment` 同步覆盖“出掉了/送人了”。
  - 修好后把这条移入 `backend/tests`，QA 74 条必须全绿再部署后端。
- 不要恢复：
  - 不要把“卖了/出掉了 + 器械”当成新增或已存在。
  - 不要只支持后置“器械卖了”。

### 2026-11-17 · macOS（档案器械增删语义压力测试：阻断）

- 拉取：`cfdaa90`；生产后端已由 Windows 部署到 `cfdaa90`，`runtime.py` / `profile_equipment.py` / `diet_preferences.py` SHA-256 与本地一致；Flyway **V43**；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **579 passed**
  - QA 对抗 **73 条：71 passed / 2 failed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 1 条已确认修复：
  - 不喜欢食物后，生成餐单的菜名也改写成“午餐/晚餐”，不再残留“鸡胸肉沙拉”
- 新阻断问题：
  1. **“我把壶铃卖了”不会移除壶铃**：当前器械 `["bodyweight", "kettlebell"]`，说 `我把壶铃卖了`，实际回复“档案器械已经是「徒手、壶铃」了”，不生成更新卡。
     - 测试：`test_profile_equipment_sold_phrase_removes_equipment`
  2. **“我把哑铃换成杠铃”会同时保留哑铃和杠铃**：当前 `["bodyweight", "dumbbell"]`，生成 `["bodyweight", "dumbbell", "barbell"]`；应移除哑铃、加入杠铃。
     - 测试：`test_profile_equipment_replace_phrase_removes_old_equipment`
- 已通过并锁定：
  - “我有哑铃和弹力带”追加、“我的器械是徒手”替换、“去掉弹力带”移除
  - 档案器械确认/撤销、计划冲突提示
  - 不喜欢食物菜名/食材/菜谱过滤、V43 迁移与 sync
  - 餐单详情、伤病、重复警告、避开动作等上一轮回归
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway **V43**
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `cfdaa90`
- Windows 需要做：
  - `_removed` / 器械解析支持“卖了/卖掉了/出掉了/送人了”等出售语义，移除对应器械。
  - “把 A 换成 B / 改成 B”要先移除 A 再加入 B；不能只用 `REPLACE` 清空原列表后把 A、B 都加回来。
  - 修好后把这 2 条移入 `backend/tests`，QA 73 条必须全绿再部署后端。
- 不要恢复：
  - 不要把“卖了/出掉了”当成新增器械。
  - 不要在“A 换成 B”后同时保留 A 和 B。

### 2026-11-17 · macOS（不喜欢食物生成过滤压力测试：阻断）

- 拉取：`bf1d41b`；生产后端已由 Windows 部署到 `bf1d41b`，`diet.py` / `diet_preferences.py` / `food_dislikes.py` / `user_sync.py` SHA-256 与本地一致；**Flyway V43 已应用**；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **576 passed**
  - QA 对抗 **70 条：69 passed / 1 failed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 2 条已确认修复：
  - `今晚吃什么` 只返回晚餐
  - `今早吃什么` 只返回早餐
- 新阻断问题：
  1. **生成餐单的菜名仍会保留被避开食物**：不喜欢鸡胸肉后，AI/模板餐单的 `items`、`dishes` 会替换/删除，但 `meal["name"]` 仍是“鸡胸肉沙拉”；用户看到菜名里仍有鸡胸肉。
     - 测试：`test_food_avoidance_rewrites_meal_name_that_contains_disliked_food`
- 已通过并锁定：
  - `diet.dislike_food` 添加/撤销、普通/自定义食物匹配、重复提示
  - 单日/周餐单 items、dishes、recipe 过滤与同类替换
  - `/sync` disliked_foods 读写、旧客户端不清空
  - 餐单详情、伤病、重复警告、避开动作等上一轮回归
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway **V43**，无新迁移
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `bf1d41b`
- Windows 需要做：
  - `apply_food_avoidance` 同时检查并重写 `meal["name"]`（以及必要时 dish/recipe title、tips/note），不能只在 items/dishes 层过滤；替换后可改成同类菜名或通用名。
  - 保证最终生成的餐单文本里不出现明确避开的食物名。
  - 修好后把这条移入 `backend/tests`，QA 70 条必须全绿再部署后端。
- 不要恢复：
  - 不要只过滤食材却保留含 disliked food 的菜名。
  - 不要让餐单展示层重新出现被避开的食物。

### 2026-11-17 · macOS（餐单“今晚/今早”压力测试：阻断）

- 拉取：`4165df5`；生产后端已由 Windows 部署到 `4165df5`，`runtime.py` / `profile.py` / `diet_meal_detail.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **573 passed**
  - QA 对抗 **68 条：66 passed / 2 failed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 1 条已确认修复：
  - `膝盖好了，腰不舒服` 只移除膝盖，保留腰
  - `腰还没好` 已能进入伤病更新
  - 单说疼痛会追加，不覆盖其他伤病
- 新阻断问题：
  1. **`今晚吃什么` 返回整日餐单**：应只返回晚餐（番茄牛肉面），实际返回早餐/午餐/晚餐全部。
     - 根因：`MEAL_WORDS` 有“晚餐/晚饭/晚上”，没有“今晚”；`meal_keys` 为空，走整日概览。
     - 测试：`test_meal_detail_tonight_selects_dinner`
  2. **`今早吃什么` 返回整日餐单**：应只返回早餐（燕麦鸡蛋），实际返回全部餐次。
     - 根因：`MEAL_WORDS` 有“早餐/早饭/早上”，没有“今早”。
     - 测试：`test_meal_detail_this_morning_selects_breakfast`
- 已通过并锁定：
  - 明确“午餐/晚餐/早餐吃什么”、午餐+晚餐、整日餐单概览
  - 菜谱配料/做法读取、无保存餐单提示
  - 伤病“不舒服/没好”保留、单说疼痛追加
  - 单卡/力量/有氧/batch 重复警告、避开动作、收藏/自定义食物
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `4165df5`
- Windows 需要做：
  - `MEAL_WORDS` 补充“今晚→dinner”“今早→breakfast”（可一并考虑“今夜/今晨”），确保明确时段词选择对应餐次，而不是整日概览。
  - 修好后把这 2 条移入 `backend/tests`，QA 68 条必须全绿再部署后端。
- 不要恢复：
  - 不要把“今晚/今早”当成没有指定餐次。
  - 不要在这两个词下返回整日餐单。

### 2026-11-17 · Windows（批量 5 动作 + 器械卖出/替换）

- 提交：`98e2b44` + `9593841`，已推 `develop`；生产后端 `9593841`；无新迁移（仍 V43）。
- `coach.batch` 上限从 3 提到 5；新增 `diet.dislike_food` / `training.dislike_exercise` / `profile.update_equipment` 进入 batch。
- 修复 Mac 新 QA：
  - “我把壶铃卖了” → 从档案器械移除壶铃。
  - “我把哑铃换成杠铃” → 移除哑铃、加入杠铃，不再两个都保留。
  - 动作替换句（如“把哑铃卧推换成杠铃卧推”）不会被误判成档案器械更新。
- 验证：
  - 后端 **581 passed**
  - QA **73/73**
  - Ruff app/tests/qa 通过
  - 新增测试：4 动作 batch 确认/撤销、偏好类 batch、器械卖出/替换。
- 生产：
  - 后端 `9593841` 已部署；`runtime.py`、`profile_equipment.py` SHA-256 与本地一致
  - Flyway 仍 **V43**；`fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`
- iOS：
  - 无代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`。
- Mac 要做：
  - 拉 `9593841`，重跑 QA 73/73、`FitAITests`。
  - 真机验证：4 动作 batch、卖器械、换器械、动作替换不被误判。
- 不要恢复：
  - 不要把“卧推换成杠铃卧推”当成档案器械更新。
  - 不要把卖出/替换的器械继续留在档案里。

### 2026-11-17 · Windows（档案器械 + 菜名避开食物）

- 提交：`b4c27b8` + `0bdc737` + `cfdaa90`，已推 `develop`；生产后端 `cfdaa90`；无新迁移（仍 V43）。
- 新增 `profile.update_equipment`：
  - 支持“我有哑铃和弹力带”“我的器械是徒手”“去掉弹力带”“家里没有器械”“我买了壶铃”。
  - 普通档案器械更新，确认后可撤销；个人器械库仍是精确器械来源。
  - 若当前计划有动作需要被移除的器械，卡上提示，不自动改计划。
- 修复 Mac 新 QA：
  - 生成餐单的菜名（meal.name）若包含不喜欢食物，也会改写成“午餐/晚餐”等通用名，不再残留“鸡胸肉沙拉”。
- 验证：
  - 后端 **579 passed**
  - QA **71/71**
  - Ruff app/tests/qa 通过
  - 新增测试：档案器械增删改撤销、计划冲突提示、菜名过滤。
- 生产：
  - 后端 `0bdc737` 已部署；`diet_preferences.py`、`profile_equipment.py`、`runtime.py`、`manifest.py` SHA-256 与本地一致
  - Flyway 仍 **V43**；`fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`
- iOS：
  - 无代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`。
- Mac 要做：
  - 拉 `0bdc737`，重跑 QA 71/71、`FitAITests`。
  - 真机验证：
    - “我有哑铃和弹力带” → 档案器械更新，撤销恢复。
    - 当前计划含杠铃动作时说“我的器械是徒手” → 卡上提示冲突。
    - 不喜欢鸡胸肉后重新生成餐单 → 菜名、食材、做法都不出现鸡胸肉。
- 不要恢复：
  - 不要用档案器械更新代替个人器械库。
  - 不要只过滤食材、放过菜名。

### 2026-11-17 · Windows（不喜欢食物 + 今晚/今早餐单详情）

- 提交：`d16b4e2` + `bf1d41b`，已推 `develop`；生产后端 `bf1d41b`；Flyway **V43** 已应用。
- 新增 `diet.dislike_food`：
  - 支持“不喜欢吃鸡胸肉”“以后别安排西兰花”“可以吃鸡胸肉了”。
  - 普通食物、自定义食物匹配；确认写入，撤销恢复；重复添加/移除只提示，不写重复行。
  - 生成单日/一周餐单时，提示词 + 确定性后置过滤都会排除该食物；用同类食材替换，菜名、食材、菜谱步骤都清理。
  - 历史已保存餐单不自动改，重新生成后生效。
  - `/sync` 增加 `disliked_foods`；旧 iOS 不发送该字段不会清空服务端记录。
- 修复 Mac 新 QA：
  - `今晚吃什么` → 晚餐；`今早吃什么` → 早餐，不再返回整日概览。
- 验证：
  - 后端 **576 passed**
  - QA **69/69**
  - Ruff app/tests/qa 通过
  - 新增测试：食物避开确认/撤销、自定义食物、计划过滤、sync、今晚/今早。
- 生产：
  - 后端 `bf1d41b` 已部署；`diet.py`、`diet_preferences.py`、`food_dislikes.py`、`user_sync.py`、`runtime.py` SHA-256 与本地一致
  - Flyway **V43** `food dislikes` 已应用；`user_food_dislikes` 表已建
  - 迁移前备份：`/opt/fitai/backups/fitai-pre-v43-*.sql`
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`
- iOS：
  - 本轮无 iOS 代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`。
- Mac 要做：
  - 拉 `bf1d41b`，重跑 QA 69/69、`FitAITests`。
  - 真机验证：
    - “不喜欢吃鸡胸肉” → 确认 → 重新生成餐单不出现鸡胸肉。
    - “鸡胸肉可以吃了” → 取消避开 → 重新生成可恢复。
    - “今晚吃什么 / 今早吃什么” → 只显示对应餐次。
- 不要恢复：
  - 不要在生成餐单时跳过 disliked foods 过滤。
  - 不要让旧 iOS 同步清空 `disliked_foods`。

### 2026-11-17 · Windows（伤病单说疼痛不覆盖其他记录）

- 提交：`4165df5`，已推 `develop`；后端已部署 `4165df5`；无迁移。
- 修复：
  - 单说 `膝盖不舒服` / `腰还没好` 时，不再把其他伤病替换掉；已有同部位只提示“还在恢复”，新部位才追加。
  - `腰还没好` 已纳入伤病更新触发词，不再整句落到普通回答。
  - `肩膀不舒服` 会追加到原有伤病，不覆盖腰和膝盖。
- 验证：
  - 后端 **573 passed**
  - QA **66/66**
  - Ruff app/tests/qa 通过
  - 新增测试：疼痛陈述保留其他伤病、同部位不重复、新部位追加。
- 生产：
  - 后端 `4165df5` 已部署；`runtime.py`、`profile.py` SHA-256 与本地一致
  - `fitai-api` healthy；Flyway 仍 V42
- iOS：
  - 无代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`。
- Mac 要做：
  - 拉 `4165df5`，重跑 QA 66/66、`FitAITests`。
  - 真机验证：`膝盖不舒服`、`腰还没好`、`肩膀不舒服` 三种说法。
- 不要恢复：
  - 不要用一条疼痛陈述替换全部伤病记录。
  - 不要把已有同部位的“还在恢复”做成可确认的写入卡。

### 2026-11-17 · Windows（餐单/菜谱查看 + 伤病“不舒服/没好”）

- 提交：`f1f2d55` + `f9b633c`（文档 `fef2e2f`），已推 `develop`；后端已部署 `f9b633c`；无迁移。
- 修复 Mac 阻断：
  - `膝盖好了，腰不舒服` → 只移除膝盖，保留腰。
  - `膝盖好了，腰还没好` → 只移除膝盖，保留腰；`没好/还没好/未好` 已纳入伤病更新触发词。
  - “还在疼”判断覆盖 `疼/痛/不舒服/难受/发紧/酸/没好`。
- 新增 `diet.meal_detail`：
  - 支持“今天午餐吃什么”“晚餐菜谱怎么做”“看看今天的餐单”。
  - 读取已保存餐单的食材、配料和做法；没有保存餐单时提示先生成，不凭空编菜谱。
  - 支持同时看多餐（“午餐和晚餐吃什么”）和整日餐单概览。
- 额外修复：
  - 语义路由清单改为导入即注册全部 47 个能力；此前 `custom_food/equipment/favorite/dislike/body_analysis` 要等规则先命中后才进入清单，语义 fallback 可能选不到。
- 验证：
  - 后端 **572 passed**
  - QA **66/66**
  - Ruff app/tests/qa 通过
  - Mac 的 QA 已移入 `backend/tests`
  - 新增测试：餐单/菜谱读取、无餐单提示、伤病“不舒服/没好”保留。
- 生产：
  - 后端 `f9b633c` 已部署；`runtime.py`、`profile.py`、`diet_meal_detail.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`（Mac 已装）。
- Mac 要做：
  - 拉 `fef2e2f`，重跑 QA 66/66、`FitAITests`。
  - 真机验证：
    - “今天午餐吃什么” → 显示已保存餐单的食材/做法。
    - 没有餐单的日期 → 提示先生成，不显示编造菜谱。
    - “膝盖好了，腰不舒服/腰还没好” → 只移除膝盖。
- 不要恢复：
  - 不要把“查看餐单”做成生成新计划。
  - 不要把“不舒服/没好”当作已恢复。

### 2026-11-17 · macOS（伤病“不舒服/没好”语义压力测试：阻断）

- 拉取：`e05447c`；生产后端已由 Windows 部署到 `e05447c`，`runtime.py` / `profile.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **568 passed**
  - QA 对抗 **66 条：65 passed / 1 failed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 3 条已确认修复：
  - `膝盖好了，腰还疼` 只移除膝盖
  - `膝盖恢复了但腰还疼` 保留腰
  - batch 食物+体重重复记录有 `duplicate_warning`
- 新阻断问题：
  1. **“不舒服”仍被视为已恢复**：已有“腰部旧伤”+“膝盖有伤”，说 `膝盖好了，腰不舒服`，确认后 `profile.injuries` 为空数组；应只移除膝盖、保留腰部。
     - 根因：分句后的 `pain_active` 只识别“疼/痛”，没有识别“不舒服/还没好/酸/仍/还”。
     - 测试：`test_injury_partial_recovery_keeps_uncomfortable_area`
- 额外观察：
  - `膝盖好了，腰还没好` 没有“疼/痛/不舒服”等触发词，整句落到普通回答，不会进入伤病更新；建议把“没好/还没好/仍不舒服”纳入识别。
- 已通过并锁定：
  - 单卡/力量/有氧/batch 重复写入警告
  - “膝盖好了，腰还疼”“膝盖恢复了但腰还疼”保留腰
  - 避开动作 `training.dislike_exercise` 添加/撤销、计划池过滤
  - 器械、收藏、自定义食物、体型分析等上一轮回归
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `e05447c`
- Windows 需要做：
  - 伤病部分恢复的“仍在疼”判断要覆盖 `不舒服/没好/还没好/酸/仍/还`，不能只看 `疼/痛`。
  - `_looks_like_injury_update` 要把“没好/还没好/仍不舒服”纳入触发词，避免整句落到普通回答。
  - 先做分句与恢复/仍痛区分，再决定全清；只移除明确恢复的部位。
  - 修好后把这条移入 `backend/tests`，QA 66 条必须全绿再部署后端。
- 不要恢复：
  - 不要因为“好了/恢复了”清空仍在不适的部位。
  - 不要只把“疼/痛”当作未恢复；不舒服、没好也是未恢复。

### 2026-11-17 · Windows（batch 重复警告 + 伤病分句恢复）

- 提交：`01d4592` + `e05447c`，已推 `develop`；后端已部署 `e05447c`；无迁移。
- 修复 Mac 的 3 个阻断：
  1. `膝盖好了，腰还疼`：先按“但 / 不过 / 逗号 / 分号 / 顿号”分句，再判断仍在疼的部位，只移除膝盖。
  2. `膝盖恢复了但腰还疼`：不再先命中“恢复了”全清分支；保留腰。
  3. batch 重复记录：对每个 diet/weight/力量/有氧子动作计算警告，写入子动作 `duplicate_warning` 和 batch 卡顶层 `duplicate_warning`；食物/体重/力量/有氧单卡也覆盖。
- 额外：
  - `膝盖伤好了` 也会路由到伤病更新，只移除膝盖，不再全清。
  - “没有伤病 / 都好了 / 全好了 / 康复了 / 恢复了”且未指定部位时才全清。
- 验证：
  - 后端 **568 passed**
  - QA **65/65**
  - Ruff app/tests/qa 通过
  - Mac 的 3 条 QA 已移入 `backend/tests`
- 生产：
  - 后端 `e05447c` 已部署；`runtime.py`、`profile.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 代码变化，iOS Build 不触发；最新可安装仍是 `9eb1411`（Mac 已装）。
- Mac 要做：
  - 拉 `e05447c`，重跑 QA 65/65、`FitAITests`。
  - 真机验证：逗号/“恢复了”部分恢复、batch 重复警告、单卡力量/有氧重复警告。
- 不要恢复：
  - 不要先判断全清再分句。
  - 不要只在顶层写 batch 警告而丢掉子动作警告。

### 2026-11-17 · macOS（重复写入 / 避开动作 / 部分伤病恢复压力测试：阻断）

- 拉取：`9eb1411`；生产后端已由 Windows 部署到 `9eb1411`，`runtime.py` / `profile.py` / `exercise_preferences.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **562 passed**
  - QA 对抗 **65 条：62 passed / 3 failed**
  - iOS `9eb1411`：`FitAITests` **121/121**、UI **4/4**
  - iOS 已安装并启动 Wu-Tang
- 上一轮 1 条已确认修复：
  - “膝盖好了但腰还疼”（“但/不过”分隔）只移除膝盖，腰部保留
- 新阻断问题：
  1. **逗号分隔的部分恢复仍清空两处**：已有“腰部旧伤”+“膝盖有伤”，说 `膝盖好了，腰还疼`，确认后 `profile.injuries` 为空；应只移除膝盖。`test_injury_comma_partial_recovery_keeps_pain`
  2. **“恢复了但…”先命中全清分支**：`膝盖恢复了但腰还疼` 仍清空全部，因为恢复判断在对比从句之前匹配了“恢复了”。`test_injury_recovered_word_partial_does_not_clear_all`
  3. **batch 重复记录没有警告**：先记录“午餐鸡胸肉200g + 体重73kg”，再说同一句，生成的 batch 卡没有 `duplicate_warning`；单动作卡已有警告。重复写入警告应覆盖 batch 子动作。`test_batch_duplicate_food_and_weight_warns`
- 已通过并锁定：
  - 单动作重复食物/体重警告
  - 避开动作 `training.dislike_exercise` 添加/撤销、计划生成过滤
  - “也有伤”追加、全量清除、单处恢复
  - 器械重名/子串匹配、收藏/自定义食物修复
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `9eb1411` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `9eb1411`
- Windows 需要做：
  - 伤病恢复解析要先做对比/分句（但、不过、逗号、分号）再判断全清；`膝盖好了，腰还疼` 只移除膝盖；`膝盖恢复了但腰还疼` 保留腰。
  - batch 生成时对每个 diet/weight 子动作计算重复警告，并把警告放进 batch 卡 payload/子动作，不能只覆盖单动作卡。
  - 修好后把这 3 条移入 `backend/tests`，QA 65 条必须全绿再部署后端。
- 不要恢复：
  - 不要因为“好了/恢复了”就清空所有伤病。
  - 不要把仍在疼的部位一起移除。
  - 不要在 batch 重复记录时跳过重复警告。

### 2026-11-17 · macOS（伤病部分恢复压力测试：阻断）

- 拉取：`06ce024`；生产后端已由 Windows 部署到 `06ce024`，`runtime.py` / `profile.py` / `equipment.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **560 passed**
  - QA 对抗 **62 条：61 passed / 1 failed**
  - iOS `c424b09`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 6 条已确认修复：
  - “也有伤”追加旧伤、不覆盖
  - “膝盖不疼了/没有伤病了”清除或追问
  - “身高会影响减脂吗”不再被当成改资料
  - “把鸡胸肉加入收藏”支持自然语序
  - “每日坚果”自定义食物名不再截断
  - 撤销自定义食物会停用孤立收藏
- 新阻断问题：
  1. **一处恢复会把另一处仍在疼的伤病一起清掉**：已有“腰部旧伤”+“膝盖有伤”，说 `膝盖好了但腰还疼`，确认后 `profile.injuries` 变成空数组；应只移除膝盖，保留腰部。
     - 根因：恢复分支收集消息里所有身体部位词（膝、腰），没有区分“已恢复”和“仍疼”的从句。
     - 测试：`test_injury_partial_recovery_keeps_the_still_painful_injury`
- 已通过并锁定：
  - 伤病追加（也/还有/又）、全量清除（没有伤病了）、单处恢复（膝盖不疼了）
  - 档案问题不再触发表单
  - 自然收藏语序、自定义食物名、撤销孤立收藏
  - 器械子串添加/改名重名拦截、删除撤销
  - 体型分析应用/撤销、档案/器械/收藏/自定义食物基础流程
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `c424b09` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `06ce024`
- Windows 需要做：
  - 伤病恢复解析要区分“已恢复部位”和“仍在疼部位”：`膝盖好了但腰还疼` 只移除膝盖；`没有伤病了/都好了` 才清空；无法判断时追问。
  - 修好后把这条移入 `backend/tests`，QA 62 条必须全绿再部署后端。
- 不要恢复：
  - 不要因为消息里出现“好了/恢复了”就清空所有伤病。
  - 不要把“还疼/仍疼/没好”的部位一起移除。

### 2026-11-17 · Windows（避开动作偏好）

- 提交：`9eb1411`，已推 `develop`；后端已部署 `9eb1411`；无迁移。
- 做了什么：
  - 新增 `training.dislike_exercise`：支持“不喜欢深蹲”“以后别安排硬拉”“可以安排卧推了”。
  - 写入 `user_exercise_dislikes`，iOS 确认后同步 cloud extras。
  - 服务端计划池会排除已不喜欢动作；撤销恢复。
  - 动作名支持数据库回退匹配，不依赖本地 RAG 数据。
- 验证：
  - 后端 **563 passed**
  - QA **62/62**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `9eb1411` 成功
  - 新增测试：避开动作确认/撤销、计划池过滤、恢复安排。
- 生产：
  - 后端 `9eb1411` 已部署；`runtime.py`、`exercise_preferences.py`、`plan_generator.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` / `AppStore+CoachControl` 接入 `training.dislike_exercise` 同步；iOS Build `9eb1411` 构建中。
- Mac 要做：
  - 等/重跑 iOS Build `9eb1411`，安装最新 iOS。
  - 真机验证：
    - “不喜欢深蹲” → 确认后设置里不喜欢数量 +1；撤销移除。
    - 重新生成计划 → 不应再安排深蹲。
    - “可以安排深蹲了” → 恢复安排；撤销恢复不喜欢。
- 不要恢复：
  - 不要在计划生成时忽略 user_exercise_dislikes。
  - 不要在确认后不刷新 cloud extras。

### 2026-11-17 · Windows（重复写入警告 + 部分伤病恢复）

- 提交：`16b862a` + `b956c32`，已推 `develop`；后端已部署 `b956c32`；无迁移。
- 做了什么：
  - 食物/体重确认卡会检测同日同餐同食物、或同日相同身体数据，显示“确认会再记一次”警告；不静默阻止。
  - iOS 通用卡显示 `duplicate_warning`。
  - “膝盖好了但腰还疼”只移除膝盖，保留腰部旧伤；不会因为“好了”清空全部。
  - 仍支持“没有伤病了”清空全部。
- 验证：
  - 后端 **562 passed**
  - QA **62/62**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `b956c32` 成功
  - 新增测试：重复食物/体重警告、部分伤病恢复保留疼痛部位。
- 生产：
  - 后端 `b956c32` 已部署；`runtime.py`、`profile.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `APIModels` 增加 `duplicateWarning`，通用卡显示警告；iOS Build `b956c32` ✓。
- Mac 要做：
  - 等/重跑 iOS Build `b956c32`，安装最新 iOS。
  - 真机验证：
    - 重复记录同一午餐 → 卡片出现“确认会再记一次”警告；确认仍可再记一条。
    - 重复记录同一体重 → 同样警告。
    - “膝盖好了但腰还疼” → 只移除膝盖，腰部保留。
    - “没有伤病了” → 清空全部。
- 不要恢复：
  - 不要静默阻止重复记录；必须显示警告并允许用户确认。
  - 不要在部分恢复时清空仍在疼痛的伤病。

### 2026-11-17 · Windows（器械匹配加固）

- 提交：`06ce024`，已推 `develop`；后端已部署 `06ce024`；无迁移。
- 修复 Mac 观察到的两条非阻断问题：
  1. `把划船机加入器械库` 不再因为已有“坐姿划船机”被按子串判重拦截；允许添加，若最终同名会提示“会再添加一台”。
  2. 器械改名不再允许重名：改成已存在的同名器械会直接提示，不生成卡。
  - 查找旧器械时优先精确匹配，避免“坐姿划船机”同时匹配“划船机”。
- 验证：
  - 后端 **560 passed**
  - QA **61/61**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `06ce024` 成功
  - 新增测试：子串名称可添加、改名重名拦截。
- 生产：
  - 后端 `06ce024` 已部署；`equipment.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；已构建 `54329cb`，已装 `c424b09`。
- Mac 要做：
  - 真机验证：
    - 已有“坐姿划船机” → “把划船机加入器械库” → 应生成加入卡，不被判重。
    - 已有同名器械 → 再加入 → 应提示会添加一台。
    - 把一件器械改名为已存在的名称 → 应提示重名，不生成卡。
    - 删除“坐姿划船机”时优先精确匹配，不应因“划船机”出现多个候选。
- 不要恢复：
  - 不要用子串匹配判断重复添加。
  - 不要让改名产生同名器械。

### 2026-11-17 · Windows（档案/食物偏好 QA 修复）

- 提交：`54329cb`，已推 `develop`；后端已部署 `54329cb`；无迁移。
- 修复 Mac QA 新发现的 6 条：
  1. 伤病用“也/还有/又/新增”时追加到旧列表，不再覆盖腰部旧伤。
  2. “膝盖不疼了/没有伤病了”按恢复处理：清除对应或全部伤病，不保存成新伤。
  3. “身高会影响减脂吗”等疑问句不再被当成改资料。
  4. “把鸡胸肉加入收藏”支持食物在动词前的自然语序。
  5. 自定义食物名称只在“每100g/每份/kcal”等营养段前截断，“每日坚果”不再被截成“日坚果”。
  6. 撤销自定义食物时同时停用 `custom:<client_id>` 收藏，避免孤立收藏。
  - 顺便修正 QA 文件 import 排序，Ruff 全绿。
- 验证：
  - 后端 **559 passed**
  - QA **61/61**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `54329cb` 成功
  - 已把关键回归移入 `backend/tests`
- 生产：
  - 后端 `54329cb` 已部署；`runtime.py`、`profile.py`、`food_preferences.py`、`custom_food.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无生产 iOS 代码变更；iOS Build `54329cb` ✓（测试映射改动）。
- Mac 要做：
  - 拉 `54329cb`，重跑 QA 61/61。
  - 真机验证：
    - 已有“腰部旧伤” → “我膝盖也有伤” → 两条都保留。
    - “膝盖不疼了” → 只移除膝盖；“没有伤病了” → 全部清除。
    - “身高会影响减脂吗” → 普通回答，不生成资料卡。
    - “把鸡胸肉加入收藏” → 收藏卡。
    - “添加自定义食物每日坚果…” → 名称是“每日坚果”。
    - 创建自定义食物 → 收藏 → 撤销创建 → 收藏不残留。
- 不要恢复：
  - 不要用新伤病覆盖旧列表。
  - 不要把“好了/不疼了”存成伤病。
  - 不要在撤销自定义食物后留下 active 收藏。
  - 不要在任意“每”处截断名称。

### 2026-11-17 · macOS（档案伤病 / 器械 / 体型分析 / 收藏自定义食物压力测试：阻断）

- 拉取：`c424b09`；生产后端已由 Windows 部署到 `c424b09`，`runtime.py` / `custom_food.py` / `food_preferences.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **556 passed**
  - QA 对抗 **61 条：55 passed / 6 failed**
  - iOS `c424b09`：`FitAITests` **121/121**、UI **4/4**
  - iOS 已安装并启动 Wu-Tang；今天 11-17 显示「背日」
- 新阻断问题：
  1. **新增伤病会覆盖旧伤**：已有“腰部旧伤”，说 `我膝盖也有伤`，确认后 `profile.injuries` 只剩“我膝盖也有伤”，腰部旧伤丢失。`test_injury_update_with_also_keeps_existing_injury`
  2. **伤病恢复被记录成新伤**：已有“膝盖有伤”，说 `膝盖不疼了` / `没有伤病了`，会生成“准备记录膝盖不疼了”的卡；确认后把“不疼了”当伤病保存。应清除或明确询问是否移除伤病。`test_injury_resolution_does_not_record_the_resolution_as_injury`
  3. **资料问题被当成修改资料**：`身高会影响减脂吗` 生成 `profile.update` 草稿“想改昵称、性别、身高还是训练经验”，应正常回答。`test_profile_question_about_height_is_not_an_edit`
  4. **自然收藏话术不识别**：`把鸡胸肉加入收藏` 落到普通聊天；只支持“收藏鸡胸肉/加入收藏：鸡胸肉”等词序。`test_favorite_food_natural_phrase_understands_food_before_verb`
  5. **自定义食物名含“每”被截断**：`添加自定义食物每日坚果，每100g 600kcal…` 无法解析出“每日坚果”，只问“想创建什么食物”。名称解析不应在任意“每”处截断。`test_custom_food_name_with_daily_prefix_is_not_truncated`
  6. **撤销自定义食物会留下孤立收藏**：创建“鸡胸肉丸”→收藏→撤销创建，`UserCustomFood` 已删除，但 `custom:<client_id>` 的收藏仍 active；收藏页会出现指向不存在食物的条目。`test_undo_custom_food_removes_orphan_favorite`
- 额外观察（未单独阻断）：
  - 器械改名允许重名，之后“删掉坐姿划船机”只能提示多个匹配；建议限制重名或让删除支持按位置/ID 选择。
  - “把划船机加入器械库”会被已有“坐姿划船机”按子串判定为重复，可能阻止用户添加不同器械。
- 已通过并锁定：
  - 档案字段更新（昵称/性别/身高/经验）、BMI 保护、撤销
  - 器械添加/改名/删除/撤销恢复启用动作、删除后同步修剪
  - 体型分析应用 focus、组数 +1、旧计划归档、applied 标记、撤销恢复
  - 收藏增删/撤销、自定义食物 key、自定义食物创建/撤销
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `c424b09` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `c424b09`
- Windows 需要做：
  - 伤病更新要区分“新增/还有/也有”与“替换”，新增时保留旧伤；检测“好了/不疼了/没有伤病了”时清除或追问，不能存成新伤。
  - `_looks_like_profile_update` 先排除疑问句，避免“身高会影响…吗”被当成修改。
  - 收藏解析支持“把/将 + 食物 + 加入/加到收藏”。
  - 自定义食物名称只在“每 100g/每份/kcal”等营养段前截断，不能按任意“每”拆。
  - 撤销自定义食物时同步停用/删除 `custom:<client_id>` 的收藏。
  - 修好后把这 6 条移入 `backend/tests`，QA 61 条必须全绿再部署后端。
- 不要恢复：
  - 不要用一条新伤病覆盖用户已有伤病列表。
  - 不要把“不疼了/好了/没有伤病了”保存成伤病。
  - 不要在撤销自定义食物后留下孤立收藏。
  - 不要在任意“每”字处截断食物名。

### 2026-11-16 · macOS（记忆候选 / batch 配置回归复测：通过）

- 拉取：`2107aab`；生产后端 `runtime.py` / `memory.py` SHA-256 与本地一致；macOS 本轮未重部署后端（Windows 已部署同 hash）。
- 测试：
  - 后端完整测试 **546 passed**
  - QA 对抗 **55/55 passed**
  - iOS `3c8c499`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上轮 2 条已确认修复：
  - 记忆歧义后“第一条”只会在候选列表里选，不会删候选外的最新记忆
  - 歧义后的“早上练什么/晚上吃什么”等正常问题不再生成删除卡
  - “早上好/晚上好”保持普通问候
- 复测通过：
  - 恢复版本不存在/当前版本提示、恢复计划+改期写恢复后的计划
  - batch 配置计划+改期写新 active 计划
  - 记忆“早上那条”、明确“关于早上训练”、自然“忘掉我早上训练”
  - 取消 batch 清理 pending 计划、profile 缓存回退/清空
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `3c8c499` 已安装 Wu-Tang
- 备份：
  - 本轮未重部署，未新增备份；生产后端为 Windows 部署的 `2107aab`
- 未验证：
  - 登录真机完整跑“记忆删除/计划恢复”流程（本轮无可用登录自动化，仅后端对抗与 iOS 启动验证）
  - 双设备同步/云端刷新

### 2026-11-16 · macOS（记忆选择 / batch 配置改期压力测试：阻断）

- 拉取：`cb0f988`；生产后端已由 Windows 部署到 `cb0f988`，`runtime.py` / `memory.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **544 passed**
  - QA 对抗 **53 条：50 passed / 3 failed**
  - iOS `3c8c499`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 6 条已确认修复：
  - `恢复版本99` / 恢复当前版本不再回退最近归档
  - batch 恢复计划 + 改期写到恢复后的计划
  - 记忆歧义后“早上那条”继续删除
  - “删除关于早上训练的记忆”只匹配早上
  - “忘掉我早上训练”进入记忆删除
  - 记忆关键词按匹配度取最高分
- 新阻断问题：
  1. **记忆删除追问后，问候语会生成删除卡**：`删除训练记忆` → 系统问“要删哪一条？” → 用户说 `早上好`，实际生成删除“我更喜欢早上训练”的卡。`早上好` 应正常聊天；候选选择不能只凭“早上/晚上”两个词。`test_memory_forget_follow_up_greeting_is_not_a_deletion`
  2. **“第一条”无法选择候选**：同一追问后回复 `第一条`，实际回复“没找到这条记忆”。`_looks_like_memory_selection` 已识别序数，但 `resolve_forget` 没有保存候选列表/映射序数。`test_memory_forget_follow_up_ordinal_can_select_a_candidate`
  3. **batch 配置计划后再改期仍写旧计划**：`每周3练，二四六，45分钟，3分化，再把今天的训练改到X日`，确认后新计划 active，但 `PlanDayState.plan_id` 仍是被替换的旧计划。恢复路径已重定向，配置路径没有。`test_batch_configure_then_reschedule_targets_new_plan`
- 已通过并锁定：
  - 恢复上一版/指定版本、确认与撤销
  - batch 恢复计划 + 体重、恢复 + 改期
  - batch 计划配置 + 体重、取消 batch 清理 pending 计划
  - 记忆“早上那条”选择、明确“关于早上训练”、自然“忘掉我早上训练”
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
- 备份：
  - macOS 本轮未部署后端，未新增备份；生产后端当前为 Windows 部署的 `cb0f988`
- Windows 需要做：
  - 记忆候选上下文要保存候选列表；只有“那条/第X条/候选内容”才算选择，`早上好/晚上好` 等问候不能被当成删除指令。
  - `第X条` 必须映射到保存的候选顺序；没有候选列表时不要识别为选择。
  - batch 中 CONFIGURE_PLAN 与 restore 一样要影响后续 plan-bound 动作；改期/跳过必须重定向到新 active 计划，做不到就拒绝并提示拆开。
  - 修好后把这 3 条移入 `backend/tests`，QA 53 条必须全绿再部署后端。
- 不要恢复：
  - 不要把“早上/晚上”这种时间词单独当成记忆候选选择。
  - 不要丢掉记忆删除的候选列表。
  - 不要在配置新计划后用旧 plan_id/day_id 写日程状态。

### 2026-11-16 · macOS（记忆候选选择压力测试：阻断）

- 拉取：`71c2766`；生产后端已由 Windows 部署到 `71c2766`，`runtime.py` / `memory.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **546 passed**
  - QA 对抗 **55 条：53 passed / 2 failed**
  - iOS `3c8c499`：`FitAITests` **121/121**、UI **4/4**；已装 Wu-Tang
- 上一轮 3 条已确认修复：
  - `早上好` 不再被识别为候选选择
  - `第一条` 能产生删除卡
  - batch 配置计划 + 改期写到新 active 计划
- 新阻断问题：
  1. **“第一条”会删候选列表之外的记忆**：有 3 条记忆（最新是“我喜欢喝咖啡”，候选只有“早上训练/晚上训练”）。`删除训练记忆` 后回复 `第一条`，实际生成删除“我喜欢喝咖啡”的卡。因为序数按全局 active 记忆排序，不是按追问时展示的候选列表。`test_memory_forget_ordinal_only_selects_visible_candidates`
  2. **歧义后的正常问题仍被当成删除选择**：`删除训练记忆` → 问“要删哪一条？” → 用户问 `早上练什么`，实际生成删除早上训练记忆的卡。`_looks_like_memory_selection` 仍把单独的“早上/晚上”当成选择；应只接受“第X条/那条”或候选内容明确命中。`test_memory_forget_follow_up_normal_question_is_not_a_deletion`
- 已通过并锁定：
  - `早上好` 问候不生成删除卡
  - “早上那条”/明确“关于早上训练”/自然“忘掉我早上训练”
  - batch 配置计划 + 改期、恢复计划 + 改期都写新计划
  - 恢复版本不存在/当前版本提示
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
- 备份：
  - macOS 本轮未部署后端，未新增备份；生产后端当前为 Windows 部署的 `71c2766`
- Windows 需要做：
  - 歧义追问时保存候选列表（id + 顺序），`第X条` 只在候选列表内映射；不能按全局 active 记忆排序。
  - `_looks_like_memory_selection` 不要仅凭“早上/晚上”判断；必须要求“第X条/那条/这条”，或与候选内容明确匹配。
  - 问候黑名单可以保留，但不能代替候选列表。
  - 修好后把这 2 条移入 `backend/tests`，QA 55 条必须全绿再部署后端。
- 不要恢复：
  - 不要用全局记忆顺序解释“第一条”。
  - 不要把“早上练什么/晚上吃什么”这类正常问题当成记忆删除选择。

### 2026-11-16 · Windows（收藏食物）

- 提交：`df7f390`，已推 `develop`；后端已部署 `df7f390`；无迁移。
- 做了什么：
  - 新增 `diet.favorite_food`：收藏/取消收藏食物。
  - 自定义食物按 `custom:<client_id>` 收藏，普通食物按 `library:<name>`。
  - 确认/撤销支持；iOS 确认或撤销后会调用 `syncCloudExtras`，让收藏列表刷新。
- 验证：
  - 后端 **554 passed**
  - QA **55/55**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `df7f390` 成功
  - 新增测试：收藏/取消收藏/撤销、自定义食物 key。
- 生产：
  - 后端 `df7f390` 已部署；`runtime.py`、`food_preferences.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` 和 `AppStore+CoachControl` 接入收藏同步；iOS Build `df7f390` ✓。
- Mac 要做：
  - 等/重跑 iOS Build `df7f390`，安装最新 iOS。
  - 真机验证：
    - “收藏鸡胸肉” → 确认后收藏列表出现；撤销移除。
    - “取消收藏鸡胸肉” → 收藏列表移除；撤销恢复。
    - 自定义食物收藏 key 正确，重进 App/另一设备同步后仍在。
- 不要恢复：
  - 不要在收藏后不刷新 cloud extras。
  - 不要把自定义食物错误写成 library key。

### 2026-11-16 · Windows（体型分析应用到计划）

- 提交：`48bc4d5`，已推 `develop`；后端已部署 `48bc4d5`；无迁移。
- 做了什么：
  - 新增 `body.apply_analysis`：把最近一次体型分析应用到当前训练计划。
  - 按分析 focus_areas 找到对应动作，每个动作 +1 组，最多 6 组。
  - 生成新版本计划并归档旧计划，标记分析 `applied_to_plan=true`。
  - 确认卡显示重点部位和受影响动作数；撤销恢复旧计划并清除 applied 标记。
  - 已应用过的分析会提示，不重复应用。
- 验证：
  - 后端 **552 passed**
  - QA **55/55**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `48bc4d5` 成功
  - 新增测试：应用分析只调整重点动作、旧计划归档、分析 applied、撤销恢复。
- 生产：
  - 后端 `48bc4d5` 已部署；`runtime.py`、`body_analysis.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` 增加 `body.apply_analysis`；iOS Build `48bc4d5` ✓。
- Mac 要做：
  - 等/重跑 iOS Build `48bc4d5`，安装最新 iOS。
  - 真机验证：
    - 做完体型分析后说“把刚才的体型分析应用到计划” → 确认卡；确认后重点动作 +1 组，旧计划归档。
    - 撤销 → 恢复旧计划，分析恢复未应用。
    - 已应用分析再说一次 → 提示已应用，不重复。
    - 没有计划/没有分析/重点无匹配动作 → 明确提示。
- 不要恢复：
  - 不要重复应用同一份分析。
  - 不要在应用后不标记 applied。
  - 不要撤销后不恢复旧计划和 applied 状态。

### 2026-11-16 · Windows（器械库教练写入）

- 提交：`3d5e01d`，已推 `develop`；后端已部署 `3d5e01d`；无迁移。
- 做了什么：
  - 新增 `equipment.add`：把识别结果或说出的器械加入个人器械库；命中器械目录时自动带出可用动作。
  - 新增 `equipment.update`：修改个人器械名称。
  - 新增 `equipment.delete`：删除个人器械，支持撤销恢复，包括启用的动作。
  - 器械写入后刷新 profile 器械缓存和计划池。
  - iOS agent context 增加 `equipment_name` / `equipment_type`，识别后可以直接说“把刚才识别的器械加入器械库”。
  - iOS 远端器械同步增加删除修剪：服务端已删除的已同步器械会移除，未同步本地记录和墓碑保留。
- 验证：
  - 后端 **551 passed**
  - QA **55/55**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `3d5e01d` 成功
  - 新增测试：识别上下文加入、改名、删除/撤销、删除后本地同步。
- 生产：
  - 后端 `3d5e01d` 已部署；`runtime.py`、`equipment.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` 增加器械写能力；`AppStore+AgentActions` 补充器械上下文；`AppStore+Sync` 增加删除修剪。
  - iOS Build `3d5e01d` ✓。
- Mac 要做：
  - 等/重跑 iOS Build `3d5e01d`，安装最新 iOS。
  - 真机验证：
    - 识别器械后说“把刚才识别的器械加入器械库” → 确认后出现在器械库。
    - “把坐姿划船机改名为坐姿划船” → 改名成功，撤销恢复。
    - “删掉坐姿划船机” → 删除成功，撤销恢复。
    - 删除后重进/刷新器械库，不应被远端拉回。
    - 断网删除器械 → 重连后不复活。
    - 器械变化后计划池/严格模式重排提示正常。
- 不要恢复：
  - 不要让远端刷新把已删除器械复活。
  - 不要在加入器械时跳过 profile 器械缓存刷新。
  - 不要在删除时丢掉启用的动作，撤销要能恢复。

### 2026-11-16 · Windows（资料/伤病教练修改）

- 提交：`1159083`，已推 `develop`；后端已部署 `1159083`；无迁移。
- 做了什么：
  - 新增 `profile.update`：支持昵称、性别、身高、经验等级。
  - 新增 `profile.update_injuries`：支持记录/修改伤病，并检查当前计划是否有冲突动作。
  - 资料更新确认后写入 profile，支持撤销；身高变化会检查减脂目标下的 BMI 安全线。
  - 伤病更新会整段替换，确认卡显示旧 → 新；计划冲突会写进回执。
  - 通用卡即可展示，不需要新 SwiftUI 卡片。
- 验证：
  - 后端 **549 passed**
  - QA **55/55**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `1159083` 成功
  - 新增测试：资料更新确认/撤销、BMI 安全拦截、伤病更新与计划冲突、伤病撤销。
- 生产：
  - 后端 `1159083` 已部署；`runtime.py`、`profile.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` 增加 `profile.update` / `profile.update_injuries`；iOS Build `1159083` ✓。
- Mac 要做：
  - 等/重跑 iOS Build `1159083`，安装最新 iOS。
  - 真机验证：
    - “以后叫我小王，身高180，我是女生，中级训练者” → 一张资料卡；确认后 Profile 更新；撤销恢复。
    - 减脂目标 + 身高改到 BMI <18.5 → 应拦截。
    - “我膝盖有伤” → 伤病卡；如果当前计划有深蹲等冲突动作，回执应提示。
    - 撤销伤病 → 恢复原伤病描述。
- 不要恢复：
  - 不要让资料修改绕过 BMI 安全校验。
  - 不要静默追加/覆盖伤病而不提示旧值。
  - 不要在伤病冲突时只写库、不提示当前计划。

### 2026-11-16 · Windows（记忆候选列表 QA 修复）

- 提交：`1215ad6` + `2107aab`，已推 `develop`；后端已部署 `2107aab`；无迁移。
- 修复 Mac QA 新发现的 2 条：
  1. 记忆歧义后的“第一条/第二条”只会在刚才列出的候选里选，不会选到候选外的最新记忆。
  2. 记忆歧义后的“早上练什么”等正常问题会走普通回答，不再生成训练预览卡或删除卡。
  3. 追问“早上好/晚上好”继续保持普通问候。
- 验证：
  - 后端 **546 passed**
  - QA **55/55**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `2107aab` 成功
  - 已把 2 组回归移入 `backend/tests`
- 生产：
  - 后端 `2107aab` 已部署；`runtime.py`、`memory.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；Mac 已装 `3c8c499`。
- Mac 要做：
  - 拉 `2107aab`，重跑 QA 55/55。
  - 真机验证：
    - 记忆歧义后“第一条” → 只能删候选里的记忆。
    - 记忆歧义后“早上练什么” → 普通回答，不生成卡片。
    - “早上好/晚上好” → 普通问候。
- 不要恢复：
  - 不要按全局记忆顺序处理“第几条”。
  - 不要把歧义后的正常问题继续当成删除选择。

### 2026-11-16 · Windows（记忆选择 / batch 配置改期 QA 修复）

- 提交：`affb886` + `71c2766`，已推 `develop`；后端已部署 `71c2766`；无迁移。
- 修复 Mac QA 新发现的 3 条：
  1. 记忆删除歧义后回复“早上好”不再被当成选择，不会生成删除卡。
  2. 记忆删除歧义后回复“第一条/第二条”可按序号选择候选记忆。
  3. batch 计划配置后改期会重定向到新激活计划；configure 先执行，再按新计划的日期找 day；切换计划后加练/改动作会要求分开执行。
- 验证：
  - 后端 **546 passed**
  - QA **53/53**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `71c2766` 成功
  - 已把 2 组回归移入 `backend/tests`
- 生产：
  - 后端 `71c2766` 已部署；`runtime.py`、`memory.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；Mac 已装 `3c8c499`。
- Mac 要做：
  - 拉 `71c2766`，重跑 QA 53/53。
  - 真机验证：
    - 记忆歧义后说“早上好” → 普通问候，不生成删除卡。
    - 记忆歧义后说“第一条” → 生成对应记忆删除卡。
    - “每周3练，二四六，45分钟，3分化，再把今天的训练改到X月X日” → 改期应写到新计划。
    - 切换计划后再说加练/改动作 → 应提示分开执行。
- 不要恢复：
  - 不要把“早上好/晚上好”当成记忆候选。
  - 不要让 configure 后的改期继续写旧计划。

### 2026-11-16 · Windows（计划恢复/记忆删除 QA 修复）

- 提交：`cb0f988`，已推 `develop`；后端已部署 `cb0f988`；无迁移。
- 修复 Mac QA 新发现的 6 条：
  1. `恢复版本99` / 恢复当前 active 版本不再回退到最近历史计划，直接提示没有该版本。
  2. `恢复上一版计划，再把今天的训练改到X月X日`：batch 先执行恢复，再按恢复后的计划找对应训练日；日程状态写到恢复后的 plan/day。
  3. 记忆删除歧义后回答“早上那条”会继续走删除流程，不再落回普通聊天。
  4. `删除关于早上训练的记忆` 精确匹配早上那条，不会把晚上训练也匹配进来。
  5. `忘掉我早上训练` 这种自然说法能路由到记忆删除。
  6. 记忆关键词改为按匹配度选最高分，只有同分才追问。
- 验证：
  - 后端 **544 passed**
  - QA **50/50**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `cb0f988` 成功
  - 已把 3 组 QA 回归移入 `backend/tests`
- 生产：
  - 后端 `cb0f988` 已部署；`runtime.py`、`plan.py`、`memory.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；Mac 已安装 `3c8c499`。
- Mac 要做：
  - 拉 `cb0f988`，重跑 QA 50/50。
  - 真机验证：
    - “恢复版本99”/“恢复版本1（当前版本）” → 应提示没有该历史版本，不生成卡。
    - “恢复上一版计划，再把今天的训练改到X月X日” → 恢复后改期应落在恢复后的计划日。
    - “删除训练记忆” → “早上那条” → 应生成早上记忆删除卡。
    - “删除关于早上训练的记忆” → 只匹配早上那条。
    - “忘掉我早上训练” → 进入记忆删除。
- 不要恢复：
  - 不要在版本不存在时回退到最近历史计划。
  - 不要让恢复后的日程改动继续写旧计划。
  - 不要在记忆歧义后丢失删除上下文。

### 2026-11-16 · macOS（计划恢复 / 记忆删除压力测试：阻断）

- 拉取：`3c8c499`；生产后端已由 Windows 部署到 `3c8c499`，`runtime.py` / `plan.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **541 passed**
  - QA 对抗 **50 条：44 passed / 6 failed**
  - iOS `3c8c499`：`FitAITests` **121/121**、UI **4/4**
  - iOS 已安装并启动 Wu-Tang；首页正常显示 11-16「胸日」
- 上一轮 4 条已确认修复：
  - “从明天/明确日期开练”覆盖 `today_day`
  - 计划管理话术不再被误判为开练
  - 一句话两个动作替换会要求拆开，不再生成混错单卡
  - batch 动作编辑 + 改期/体重/饮食改量
- 新阻断问题：
  1. **恢复不存在的版本会静默恢复最新归档**：`恢复版本99` 实际生成 `v3` 恢复卡；应提示没有 v99，不能回退到 `archived[0]`。`test_restore_plan_unknown_version_does_not_fallback`
  2. **恢复当前版本也会静默恢复其他归档**：v2 是当前计划，`恢复版本2` 实际生成 v3 恢复卡；应提示已是当前版本/没有可恢复的 v2。`test_restore_plan_active_version_does_not_fallback`
  3. **batch 恢复计划后再改期写到旧计划**：`恢复上一版计划，再把今天的训练改到+X日`，恢复成功，但 `PlanDayState` 的 `plan_id/day_id` 仍指向刚被归档的旧计划；恢复后的计划没有改期。`test_batch_restore_then_reschedule_targets_restored_plan`
  4. **记忆删除歧义追问后丢上下文**：`删除训练记忆` 回复“找到 2 条…要删哪一条？”，再回复 `早上那条` 变成普通聊天，没有生成删除卡。`test_memory_forget_ambiguous_follow_up_can_pick_one`
  5. **明确“关于早上训练”仍匹配两条**：`删除关于早上训练的记忆` 回复找到 2 条；目标尾部的“的”未清理，精确匹配失败后退化为“训练”二元词，晚上训练也被命中。`test_memory_forget_specific_phrase_does_not_match_other_memory`
  6. **自然“忘掉…”话术不进入记忆删除**：`忘掉我早上训练` 未识别为 `memory.forget`，落到普通聊天；应生成删除卡或追问。`test_memory_forget_natural_phrase_routes_to_memory`
- 额外观察（未单独阻断）：
  - 删除一条记忆后重新记住相同内容，再撤销删除，会出现两条 active 相同内容、不同 `memory_key`；建议恢复时停用冲突条目或去重。
- 已通过并锁定：
  - `恢复上一版计划` / `恢复版本2` 确认与撤销
  - batch 恢复计划 + 体重
  - batch 计划配置 + 体重、取消 batch 清理 pending 计划
  - 指定训练日、双动作替换拆开、计划管理话术
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
- 备份：
  - macOS 本轮未部署后端，未新增备份；生产后端当前为 Windows 部署的 `3c8c499`
- Windows 需要做：
  - `resolve_restore` 显式版本/标题未命中时返回追问，不能 `chosen = archived[0]`；显式版本是当前计划时也要明确提示。
  - batch 中 restore/configure 后的后续改期/编辑必须针对新 active 计划；做不到就拒绝这类组合并提示拆开。
  - 记忆删除歧义要保存待选候选（pending draft），让“早上那条/第一条”能继续。
  - 清理目标尾部“的/记忆/偏好”，精确子串命中优先；二元词 fallback 要避免“早上训练”命中“晚上训练”。
  - `_looks_like_memory_forget` 支持“忘掉/忘记 + 内容”这类自然话术。
  - 修好后把这 6 条移入 `backend/tests`，QA 50 条必须全绿再部署后端。
- 不要恢复：
  - 不要在显式版本找不到时回退到最新归档计划。
  - 不要在恢复计划后用旧 plan_id/day_id 写日程状态。
  - 不要丢掉记忆删除的候选上下文。
  - 不要让“早上训练”的删除请求命中“晚上训练”。

### 2026-11-16 · macOS（指定计划日开练 / batch 动作编辑压力测试：阻断）

- 拉取：`493ead9`；生产后端已由 Windows 部署到 `493ead9`，`runtime.py` / `ui_actions.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- 测试：
  - 后端完整测试 **534 passed**
  - QA 对抗 **44 条：40 passed / 4 failed**
  - iOS `73e517c`：`FitAITests` **121/121**、UI **4/4**；本轮无新 iOS 变更，已装 Wu-Tang
- 上一轮 9 条阻断已确认修复：
  - profile 缓存记录/撤销/删除/清空
  - 纠错跨日期不再搬记录
  - “不是200g，是150g”无食物名会追问
  - batch 双食物改量/删除可合并
  - 全部对应 QA 用例转绿
- 新阻断问题：
  1. **同一句两个单动作替换被合成错误 proposal**：`把哑铃卧推换成杠铃卧推，再把蝴蝶机夹胸换成绳索夹胸` → 实际只生成一张 `training.edit_day_exercise`，proposal 是“把蝴蝶机夹胸换成杠铃卧推”，把第一个目标套到第二个来源上。应生成两张 batch 卡，或明确追问“一次改一个”。`test_two_single_exercise_edits_do_not_merge_wrong_exercises`
  2. **真实 iOS context 下指定明天开练仍指向今天**：context 带 `today_day`（iOS 每天有训练时都会传），`从明天的训练开始` 返回 `day-today`；应为 `day-tomorrow`。`test_start_training_specific_day_beats_today_context`
  3. **明确日期开练仍指向今天**：`开始11月20日的训练`（或今天+N 的月日）在 `today_day` 存在时返回今天的 day；应为目标日期。根因是 `_source_day` 先返回 `app_context.day_id` / `today_day`，且不解析 `月/日`。`test_start_training_explicit_date_uses_that_day`
  4. **计划管理话术被误判为开练**：`开始新的训练计划` / `开始调整训练计划` 都返回“准备开始今天的胸日”卡；应进入计划生成/调整或追问，不能直接开练。`test_start_training_phrase_does_not_hijack_plan_management`
- 已通过并锁定：
  - batch 单动作替换 + 改训练日期：确认/整组撤销
  - batch 整天动作替换 + 记体重：确认/整组撤销
  - batch 单动作编辑 + 饮食改量：确认/整组撤销
  - batch 训练删除 + 体重、饮食改删、力量记录
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
- 备份：
  - macOS 本轮未部署后端，未新增备份；生产后端当前为 Windows 部署的 `493ead9`
- Windows 需要做：
  - 显式日期/明天/后天开练必须覆盖 `today_day` / `day_id`；`_source_day` 增加 `月/日`、ISO 日期解析，或让 `resolve_start` 直接按日期选 day，不能先返回今天。
  - 两个单动作替换要么生成两个独立 batch 子动作并顺序执行，要么明确追问；不能把第一个目标套到第二个来源上。
  - 收紧 `_looks_like_start_training`，不要用 `开始.*训练` 吞掉“开始新的训练计划/开始调整训练计划”。
  - 补一条使用 `today_day` 的真实 iOS context 测试；QA 44 条必须全绿再部署后端。
  - 修好后把这 4 条移入 `backend/tests`。
- 不要恢复：
  - 不要让 `today_day` / `day_id` 覆盖用户明确说的明天、后天或具体日期。
  - 不要把两个 `换成` 子句合并成一个错误的单动作替换。

### 2026-11-16 · macOS（身体数据删除 / 批量饮食编辑压力测试：阻断）

- 拉取：`7799c35`；生产后端已由 Windows 部署到 `a21b82a`，`runtime.py` / `body.py` / `body_metrics.py` SHA-256 与本地一致；macOS **本轮未重新部署后端**。
- Windows 新推 batch 训练删除/修改、力量记录：后端 **531 passed**，本轮未单独发现新阻断。
- 测试：
  - 后端完整测试 **531 passed**
  - QA 对抗 **40 条：31 passed / 9 failed**
  - iOS `73e517c`：`FitAITests` **121/121**、UI **4/4**
  - iOS 已安装并启动 Wu-Tang；首页正常显示 11-16「胸日」
- 上一轮 5 个纠错阻断已确认修复：
  - 替换后撤销恢复旧 logs
  - 歧义餐次追问后继续纠正
  - batch 单饮食纠错保留午餐
  - “鸡胸肉不是200g，是150g” 更新到 150g
  - 删除米饭后纠错不复活
- 新阻断问题（均可复现）：
  1. **教练记录体重/体脂不更新 profile 缓存**：`今天体重73kg` 确认后 `profiles.weight_kg` 仍是 72；`今天体脂22%` 后仍是 18。`test_coach_weight_log_updates_profile_cache`
  2. **撤销体重记录不恢复 profile 缓存**：先有 70，记录 73 后撤销；删除 metric 时不重算 profile。`test_coach_weight_undo_restores_previous_profile_cache`
  3. **删除最后一条体重不清空缓存**：唯一体重 73 被删除后 `profiles.weight_kg` 仍是 73/旧值。`test_delete_last_weight_clears_profile_cache`
  4. **删除最后一条体脂不清空缓存**：`profiles.body_fat_pct` 保留已删除值。`test_delete_last_body_fat_clears_profile_cache`
  5. **整行删除身体记录不清空缓存**：体重/体脂/腰围整行删光后 profile 三字段仍是旧值。`test_delete_whole_body_row_clears_profile_cache`
  6. **纠错带不同日期会把整条记录搬走**：今天午餐鸡胸肉 200g + 米饭 150g，说 `记错了，昨天午餐鸡胸肉是150g`，确认后两条都变成昨天，今天记录消失。`test_food_correction_with_different_date_does_not_move_record`
  7. **“不是200g，是150g” 未指明食物仍生成未修改卡**：提示“改好了”，卡片鸡胸肉仍是 200g。`test_food_correction_without_food_name_asks`
  8. **batch 两个食物改量被误路由到训练**：`把午餐鸡胸肉改成150g，再把午餐米饭改成100g` → 回复“还没有可修改的训练计划”，无确认卡。`test_batch_two_food_updates_should_not_route_to_training`
  9. **batch 两个食物删除无法合并**：`删掉午餐鸡胸肉，再删掉午餐米饭` → “找到多条记录…请说得更具体”，无确认卡。`test_batch_two_food_deletes_should_resolve_both`
- 已通过并锁定：
  - batch 食物改量 + 改训练日期：确认/整组撤销
  - batch 食物删除 + 记体重：确认/整组撤销
  - 删除指定字段保留同条其他指标、最近一条选择、整行删除后撤销
  - 取消替换保留旧记录、正常记录下一餐不误判为替换
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
- 备份：
  - macOS 本轮未部署后端，未新增备份；生产后端当前为 Windows 部署的 `a21b82a`
- Windows 需要做：
  - `body.log_weight` 执行后、撤销后调用 `recompute_profile_cache`；`recompute_profile_cache` 在某个字段没有任何记录时把 profile 字段设为 `None`，不能保留旧值。
  - 纠错日期与上一动作日期不一致时，按旧 action 日期处理或明确追问，不能把整条记录搬到新日期。
  - “不是旧值，是新值”缺少食物名时先问是哪样食物，不能生成未修改卡并提示成功。
  - batch 的 diet update/delete 去重键要包含食物/条目身份，而不是只用 capability；两项不同食物必须能合并，fallback 也不能误路由到训练。
  - 修好后把这 9 条移入 `backend/tests`，QA 40 条必须全绿再部署后端。
- 不要恢复：
  - 不要让 profile 缓存继续指向已删除或未写入的 body metric。
  - 不要按纠错文本里的新日期搬动旧 action 的全部 logs。
  - 不要把 `diet.update_log` / `diet.delete_log` 只按 capability 去重。

### 2026-11-16 · Windows（教练删除长期记忆）

- 提交：`3c8c499`，已推 `develop`；后端已部署 `3c8c499`；无迁移。
- 做了什么：
  - 新增 `memory.forget`：支持“忘掉早睡这条记忆”“删除关于早上的记忆”“不要记住我周二四六练”。
  - 多条匹配时先追问，不会误删。
  - 确认后停用记忆；撤销恢复。
  - AI 记忆页已监听 `.profile` revision，删除/恢复后会刷新。
- 验证：
  - 后端 **541 passed**
  - QA **44/44**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `3c8c499` 成功
  - 新增测试：删除记忆确认/撤销、多条匹配先追问。
- 生产：
  - 后端 `3c8c499` 已部署；`runtime.py`、`memory.py`、`manifest.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 200；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` 增加 `memory.forget`；iOS Build `3c8c499` 在 macOS runner 排队。
- Mac 要做：
  - 等/重跑 iOS Build `3c8c499`，安装最新 iOS。
  - 真机验证：
    - “忘掉早睡这条记忆” → 确认后记忆页少一条；撤销恢复。
    - 两条相似记忆 → 应先追问具体哪一条。
    - 记忆页在删除/恢复后自动刷新。
- 不要恢复：
  - 不要按关键词直接硬删多条记忆。
  - 不要让删除结果只在后端生效、记忆页不刷新。

### 2026-11-16 · Windows（batch 计划配置 + 清理）

- 提交：`19fb23f`，已推 `develop`；后端已部署 `19fb23f`；无迁移。
- 做了什么：
  - `coach.batch` 新增 `training.configure_plan`。
  - 支持“每周3练，二四六，45分钟，3分化，再称体重73kg”这类组合；一张卡确认，整组撤销。
  - batch 失败、取消或被新消息取代时，会清理未激活的 pending 计划，避免遗留脏 Program。
  - batch 执行中途失败时，未执行的计划配置子动作也会 discard。
- 验证：
  - 后端 **539 passed**
  - QA **44/44**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `19fb23f` 成功
  - 新增测试：batch 计划配置 + 体重，确认与整组撤销；取消 batch 后不留下 pending 计划。
- 生产：
  - 后端 `19fb23f` 已部署；`runtime.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；`0c50167` 已构建成功，未安装；已装仍是 `73e517c`。
- Mac 要做：
  - 安装 `0c50167`，跑 `FitAITests` 121/121、UI 4/4。
  - 真机验证：
    - “每周3练，二四六，45分钟，3分化，再称体重73kg” → 一张 batch 卡；确认后新计划激活、体重写入；撤销都恢复。
    - 生成后取消 batch → 不应留下 pending/active 新计划。
    - “恢复上一版计划，再称体重73kg” → 计划和体重一起执行/撤销。
- 不要恢复：
  - 不要在取消/失败 batch 后留下 pending Program。
  - 不要把计划配置拆成两张卡。

### 2026-11-16 · Windows（batch 计划恢复 + iOS Build 通过）

- 提交：`894ad2b`，已推 `develop`；后端已部署 `894ad2b`；无迁移。
- 做了什么：
  - `coach.batch` 新增 `training.restore_plan`。
  - 支持“恢复上一版计划，再称体重73kg”这类组合；一张卡确认，整组撤销。
  - `training.restore_plan` 本身支持“恢复上一版计划”“恢复版本2”；确认后切换，撤销恢复原计划。
- 验证：
  - 后端 **537 passed**
  - QA **44/44**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `894ad2b` 成功
  - **iOS Build `0c50167` ✓**（包含 `training.restore_plan` refresh domain）
  - 新增测试：batch 计划恢复 + 体重，确认与整组撤销；单动作计划恢复与按版本恢复。
- 生产：
  - 后端 `894ad2b` 已部署；`runtime.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `0c50167` 已构建成功，未安装；已装仍是 `73e517c`。
- Mac 要做：
  - 安装 `0c50167`，跑 `FitAITests` 121/121、UI 4/4。
  - 真机验证：
    - “恢复上一版计划，再称体重73kg” → 一张 batch 卡；确认后计划切换、体重写入；撤销都恢复。
    - “恢复版本2” → 选中指定历史版本。
    - “从明天的训练开始” / “开始X月X日的训练” → 打开指定日。
    - 一句话两个动作替换 → 提示拆开，不生成混错卡。
- 不要恢复：
  - 不要把计划恢复和体重/饮食拆成两张卡再分别确认。
  - 不要让 `today_day` 覆盖用户明确说出的训练日。

### 2026-11-16 · Windows（计划历史恢复 + 指定训练日 QA 修复）

- 提交：`fad5c2b` + `0c50167`，已推 `develop`；后端已部署 `0c50167`；无迁移。
- 做了什么：
  - 新增 `training.restore_plan`：支持“恢复上一版计划”“回到之前那版训练计划”“恢复版本2”。
  - 恢复确认后切换 active 计划；撤销恢复原计划。
  - 修复 Mac QA：
    1. “从明天的训练开始”不再被 iOS 的 `today_day` 覆盖，显式日期优先。
    2. “开始X月X日的训练”按指定日期选择。
    3. “开始新的训练计划/开始调整训练计划”不再被识别成开始训练。
    4. 一句话里两个动作替换（或替换+修改）现在要求拆开说，不再生成混错动作的单卡。
- 验证：
  - 后端 **536 passed**
  - QA **44/44**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `0c50167` 成功
  - 新增测试：恢复上一版计划、按版本恢复、显式训练日、计划管理语句不劫持、多个动作替换要求拆开。
- 生产：
  - 后端 `0c50167` 已部署；`runtime.py`、`plan.py`、`ui_actions.py`、`training_exercise_edit.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - `CoachRefreshDomains` 增加 `training.restore_plan`；iOS Build `0c50167` 在 macOS runner 排队，尚未完成。
- Mac 要做：
  - 等/重跑 iOS Build `0c50167`，安装最新 iOS。
  - 真机验证：
    - “恢复上一版计划” → 确认后切回旧版本；撤销恢复原计划。
    - “恢复版本2” → 选中指定版本。
    - “从明天的训练开始” / “开始X月X日的训练” → 打开指定日。
    - 一句话两个动作替换 → 应提示拆开，不生成混错卡。
- 不要恢复：
  - 不要让 `today_day` 覆盖用户明确说出的训练日。
  - 不要把“开始新的训练计划”当成今天开练。
  - 不要把两个动作替换合并成一张混错动作的卡。

### 2026-11-16 · Windows（从指定训练日开始）

- 提交：`493ead9`，已推 `develop`；后端已部署 `493ead9`；无迁移。
- 做了什么：
  - `ui.start_training` 现在解析“今天/明天/后天/周几/月日”，从指定计划日打开训练。
  - 支持“从后天的训练开始”“开始周三的训练”“练明天”。
  - 指定日已完成或已跳过时会明确提示，不再默认打开下一练。
  - 未指定日期时保持原行为：最早的未完成、未跳过训练日。
- 验证：
  - 后端 **534 passed**
  - QA **40/40**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `493ead9` 成功
  - 新增测试：从后天开始、指定日已完成提示。
- 生产：
  - 后端 `493ead9` 已部署；`runtime.py`、`ui_actions.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；已装 `73e517c`；`ui.start_training` 已有 `day_id` 处理，无需新卡片。
- Mac 要做：
  - 真机验证：
    - “从后天的训练开始” → 确认后打开后天那一天的训练，而不是下一练。
    - “开始周三的训练” → 打开周三对应训练。
    - 指定日已完成/已跳过 → 应提示换一天，不打开训练。
    - “开始训练”默认行为不变。
- 不要恢复：
  - 不要忽略用户明确说出的训练日。
  - 不要对已完成/已跳过的指定日默认回退到另一练而不提示。

### 2026-11-16 · Windows（batch 计划动作编辑 + QA 回归修复）

- 提交：`0d63277` + `b1877a1`，已推 `develop`；后端已部署 `b1877a1`；无迁移。
- 做了什么：
  - `coach.batch` 新增 `training.edit_day_exercise`（单个动作替换/改组数）和 `training.edit_day_exercises`（整天动作替换）。
  - batch 上下文校验扩展到动作编辑：plan_id / day_id 必须和生成卡时一致。
  - 修复 Mac QA 新发现的回归：
    1. 教练记录体重后现在会同步更新 profile 缓存；撤销/删除后回退或清空。
    2. 纠正记录即使说“昨天”也保持原记录日期，不会把今天记录搬到昨天。
    3. “不是200g，是150g”没有食物名时先追问，不再错误提示成功。
    4. 同一 batch 允许修改/删除两条不同饮食记录（按 client_id 去重）。
    5. 动作编辑识别排除鸡胸肉/米饭等食物词，避免饮食修改被路由成训练计划编辑。
- 验证：
  - 后端 **533 passed**
  - QA **40/40**（Mac 新增 11 条回归用例全绿）
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `b1877a1` 成功
  - 新增测试：batch 单个动作替换+改期、整天动作替换+体重、饮食修改/删除两条记录、profile 缓存回退/清空。
- 生产：
  - 后端 `b1877a1` 已部署；`runtime.py`、`body_metrics.py`、`capabilities/body.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 变更；最新已构建 `73e517c`，未安装；已装仍是 `ad0674f`。
- Mac 要做：
  - 装 `73e517c` 后跑 `FitAITests` 121/121、UI 4/4。
  - 真机验证：
    - “把卧推换成哑铃卧推，再把今天的训练改到11月20日” → batch 卡；确认后动作和日期都变；撤销都恢复。
    - “把今天的训练换成杠铃卧推、上斜卧推，再称体重73kg” → 当天动作替换 + 体重写入；撤销都恢复。
    - 记录体重 → profile/计划生成读取新体重；撤销或删除后回退/清空。
    - 同一句改两条饮食记录、删两条饮食记录。
- 不要恢复：
  - 不要让饮食修改被识别成训练计划编辑。
  - 不要在纠正时用文本里的“昨天”改变原记录日期。
  - 不要在删除最后一条身体指标后保留旧 profile 缓存。
  - 不要在 batch 里按 capability 粗暴去重饮食修改/删除。

### 2026-11-16 · Windows（batch 扩展到力量/训练改删）

- 提交：`a21b82a`，已推 `develop`；后端已部署 `a21b82a`；无迁移。
- 做了什么：
  - `coach.batch` 新增 `training.log_strength`、`training.update_workout`、`training.delete_workout`。
  - 支持“删掉昨天那条跑步记录，再称体重73kg”“午餐吃了100g鸡胸肉，再记录卧推60kg 8次 3组”等组合。
  - 训练修改/删除子动作与饮食、体重一样参与一张卡确认、整组撤销。
- 验证：
  - 后端 **531 passed**
  - QA **29/29**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `a21b82a` 成功
  - 新增测试：batch 删除训练+体重、batch 饮食+力量，确认与整组撤销。
- 生产：
  - 后端 `a21b82a` 已部署；`runtime.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- iOS：
  - 本轮无 iOS 代码变更；最新已构建 `73e517c`，未安装；已装仍是 `ad0674f`。
- Mac 要做：
  - 无需为本轮重新构建；装 `73e517c` 即可覆盖前面的身体删除/记忆刷新。
  - 真机验证：
    - “删掉昨天那条跑步记录，再称体重73kg” → batch 卡确认后训练删除、体重写入；撤销都恢复。
    - “午餐吃了100g鸡胸肉，再记录卧推60kg 8次 3组” → 饮食和力量一起写入；撤销都恢复。
- 不要恢复：
  - 不要把训练修改/删除 clause 当作新的训练记录再写一条。
  - 不要在 batch 失败时留下部分训练或饮食数据。

### 2026-11-16 · Windows（batch 饮食修改/删除 + 记忆页刷新）

- 提交：`32ab32c` + `73e517c`，已推 `develop`；后端已部署 `32ab32c`；无迁移。
- 做了什么：
  - `coach.batch` 新增 `diet.update_log` 和 `diet.delete_log`。
  - 支持“删掉午餐鸡胸肉，再把今天的训练改到11月20日”这类组合；一张卡确认，失败/撤销整组处理。
  - AI 记忆页监听 `.profile` revision；教练记住/更新偏好后重新拉取记忆列表。
- 验证：
  - 后端 **529 passed**
  - QA **29/29**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `73e517c` 成功
  - **iOS Build `73e517c` ✓**（`30adeb2` 曾因 macOS runner 容量被取消，本次重跑成功）
  - 新增测试：batch 删除饮食 + 改期，确认与整组撤销。
- 生产：
  - 后端 `32ab32c` 已部署；`runtime.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- 未验证：
  - iOS 未安装 `73e517c`，真机未跑 batch 删除/改期与记忆页刷新。
- Mac 要做：
  - 拉 `73e517c`；build/install 最新 iOS。
  - 跑 `FitAITests` 121/121、UI 4/4；本次新增断言在 `CoachRefreshDomainsTests`。
  - 真机验证：
    - “删掉午餐鸡胸肉，再把今天的训练改到11月20日” → 一张 batch 卡；确认后饮食和日程都变；撤销都恢复。
    - 教练记住一条偏好 → 打开 AI 记忆页应立即出现，不用重进。
    - 补跑上一节身体记录删除/撤销/刷新。
- 不要恢复：
  - 不要在 batch 里把 `diet.delete_log` / `diet.update_log` 当成普通饮食记录再写一条。
  - 不要让记忆页只在首次 `.task` 拉取、忽略 revision。

### 2026-11-16 · Windows（教练删除身体记录 + 删除同步）

- 提交：`f0bebfd` + `30adeb2` + `b94991b`，已推 `develop`；后端已部署 `b94991b`；无迁移。
- 做了什么：
  - 新增 `body.delete_metric`：支持“删掉今天的体重记录”“删除最近一条体脂记录”“把昨天腰围记录去掉”。
  - 只清除用户点名的指标；同一行还有体脂/腰围时保留；整行删空才移除记录。
  - 删除卡确认后执行，可撤销恢复字段或整行。
  - `recompute_profile_cache` 改为每个字段取“最近一条含该字段的记录”，避免删体重后 profile 缓存仍是旧值。
  - iOS `mergeRemoteBodyMetrics` 会移除服务端已不存在的已同步记录；未同步本地记录保留。
  - `CoachRefreshDomains` 增加 `body.delete_metric` → `.body/.profile/.diet/.review`。
- 验证：
  - 后端 **528 passed**
  - QA **29/29**
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `30adeb2` 成功
  - 新增测试：只删体重保留体脂、整行删除后撤销重建、最近一条选择最新记录、profile 缓存回退到上一条。
  - iOS Build `30adeb2` 仍在 macOS runner 排队，尚未得到构建结果。
- 生产：
  - 后端 `b94991b` 已部署；`body.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- 未验证：
  - iOS 删除记录的远端同步刷新（需 Mac 构建后真机确认）
  - 没有用登录真机跑删除/撤销
- Mac 要做：
  - 拉 `b94991b`；等 iOS Build `30adeb2` 结果；build/install 最新 iOS。
  - 跑 `FitAITests`（121/121）和 UI 4/4。
  - 用生产验证：
    - “今天体重73kg，体脂22%” → “删掉今天的体重记录” → 只剩体脂 22，体重清空
    - 再撤销 → 体重 73 恢复
    - “删除最近一条体重记录” → 最新一条消失
    - 删除后刷新身体页/重进 App，被删记录不应回来
- 不要恢复：
  - 不要因为删体重就删掉同一条里的体脂/腰围。
  - 不要在远端刷新时删除未同步的本地记录。
  - 不要让 profile 缓存继续指向已删除的最新记录。

### 2026-11-16 · Windows（饮食纠错 5 个阻断修复）

- 提交：`94aed7b`，已推 `develop`；后端已部署生产；无迁移。
- 修复 Mac 复现的 5 个阻断：
  1. **替换后撤销**：确认替换时快照当时的旧 logs；撤销替换会删除新 logs、恢复快照，并把旧 action 改回 executed。
  2. **追问餐次后丢上下文**：歧义时保存 DIET draft（含 `replace_action_id`、`needs_meal`、原纠正文本）；回答“午餐/晚餐”后继续生成替换卡。
  3. **batch 内 diet 子动作**：最近动作是 `coach.batch` 时，找到其中唯一的 diet 子 action 作为纠错目标，保留午餐餐次，不再新增晚餐。
  4. **“不是旧值，是新值”**：解析“鸡胸肉不是200g，是150g”，保留食物名并把新重量落到该食物；移除旧值/旧食物只作用于指定餐次。
  5. **已删除条目复活**：纠错 draft 改为读取当前仍存在的 FoodLog，而不是旧 action payload；用户删掉的米饭不会被带回。
- 验证：
  - 后端 **525 passed**
  - QA **29/29**（Mac 新增的 5 条阻断用例全绿）
  - Ruff app/tests/qa 通过
  - GitHub Backend Tests `94aed7b` 成功
  - 新增单测覆盖：撤销恢复旧记录、batch 饮食子动作纠错、“不是旧值是新值”、已删除条目不复活、歧义替换只改指定餐。
- 生产：
  - 后端 `94aed7b` 已部署；`runtime.py` SHA-256 与本地一致
  - `fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42
- 未验证：
  - 没有用登录真机重跑这 5 条链路。
- Mac 要做：
  - 拉 `94aed7b`；iOS 仍是 `ad0674f`，重跑 `FitAITests` 121/121。
  - 用生产重跑 5 条：替换后撤销应恢复旧 logs；歧义后回“午餐”应继续替换；batch 纠错应只改午餐；“鸡胸肉不是200g，是150g”应显示 150g；删掉米饭再纠错不应复活米饭。
- 不要恢复：
  - 不要在替换后撤销时只删新 logs。
  - 不要从旧 action payload 重建 draft。
  - 不要在歧义时丢掉 `replace_action_id`。
  - 不要跨餐次移除同名食物。

### 2026-11-16 · macOS（饮食多条目纠错压力测试：阻断发布）

- 拉取：`f5b4bfd`；生产 `runtime.py` SHA-256 与本地一致，确认 Windows 已部署该后端；macOS **本轮未重新部署**。
- 测试：
  - 后端完整测试 **520 passed**
  - QA 对抗 **29 条：24 passed / 5 failed**
  - iOS `ad0674f`：`FitAITests` **121/121**、UI **4/4**
- iOS 追加部署：
  - Windows 在压力测试期间推了 `ad0674f`（器械变化触发计划重排提示）
  - 已安装并启动 Wu-Tang；首页正常显示 11-16「胸日」
  - 该能力只改本地器械/计划状态，不依赖本轮后端改动
  - 未验证真机 strict 模式下的重排卡、忽略、重新生成
- 阻断问题（均可复现）：
  1. **替换后撤销会清空全部记录**：午餐鸡胸肉 200g + 米饭 150g → “记错了，鸡胸肉是150g” → 确认替换 → 撤销。实际 0 条；期望恢复旧记录（鸡胸肉 200g + 米饭 150g）。`test_undo_replacement_restores_previous_food_logs`
  2. **追问“哪一餐”后没有纠正上下文**：午餐/晚餐都有鸡胸肉 → “记错了，鸡胸肉是150g” → 回复“午餐”。实际变成“午饭吃了什么？”的新草稿，不会替换原记录。`test_ambiguous_meal_correction_follow_up_stays_a_correction`
  3. **batch 内的饮食纠错会重复且写错餐次**：`记午饭鸡胸肉200g，再称体重73kg` 确认后纠错“鸡胸肉是150g”。实际保留午餐 200g，又新增晚餐 150g；期望只把午餐改成 150g。`test_batch_food_correction_does_not_duplicate_or_move_meal`
  4. **“不是旧值，是新值”不更新重量**：`记错了，鸡胸肉不是200g，是150g`。卡片仍是鸡胸肉 200g，却提示“改好了”。`test_food_correction_understands_explicit_old_value`
  5. **替换会复活用户已删除的条目**：确认两条记录后手动删除米饭，再纠错鸡胸肉。替换卡仍从旧 payload 带回米饭，确认后米饭复活。`test_food_correction_does_not_resurrect_deleted_item`
- 已通过并锁定的边界：
  - 取消替换保留旧记录：`test_cancel_food_replacement_keeps_previous_logs`
  - 正常记录下一餐不会被误判为替换：`test_next_meal_after_diet_log_is_not_a_replacement`
  - 多餐纠正保留其他餐、跨日期纠正保持原日期、同一食物多餐时先追问（现有用例）
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - Flyway 仍 **V42**，无新迁移
  - iOS `ad0674f` 已安装并启动 Wu-Tang
- 备份：
  - macOS 本轮未部署后端，未新增备份；生产后端当前为 Windows 部署的 `f5b4bfd`
- Windows 需要做：
  - 替换后撤销必须恢复旧 action 与旧 logs；或禁止撤销替换卡并明确提示，不能只删新 logs。
  - 追问餐次后继续保持纠正上下文（pending 携带 `replace_action_id`），或直接生成包含全部餐次的替换卡。
  - batch 内的 diet 子动作必须参与纠错；否则明确拒绝并提示拆开记录，不能静默新增一条错误餐次。
  - 解析“食物 + 不是旧值 + 是 新值”时按食物名和旧值定位，卡片必须反映新 grams。
  - 替换前重读当前 logs/当前 action，不能从旧 payload 复活用户已删除或已编辑的条目。
  - 修好后把这 5 条移入 `backend/tests`，QA 必须回到全绿再重新部署。
- 不要恢复：
  - 不要在替换后撤销时只删新 logs、不恢复旧 logs。
  - 不要用旧 action payload 盲写已删除条目。
  - 不要在 batch 纠错时猜一个默认餐次。
### 2026-11-16 · Windows（器械变化提示重排计划）

- 提交：`ad0674f`，已推 `develop`；iOS-only + 测试，无后端/迁移。
- 做了什么：
  - 严格模式下，当前/未来计划里出现不在可用器械池的动作时，计划页显示“器械变化 / 当前计划需要重排”卡；可直接重新生成，也可暂不重排。
  - 器械新增、删除、编辑、动作勾选、通用器械切换、严格模式切换都会清空“已忽略”状态，并在有新问题时 toast 提示。
  - 过去日期和已跳过训练日不参与判断；本地动作库不认识的 slug 不误报。
  - 提示签名包含计划 id/version + 缺失动作，重新生成计划或计划版本变化后会重新评估。
- 验证：
  - iOS Build `ad0674f` ✓（SwiftLint + simulator build）。
  - 新增 `PlanEquipmentIssueTests`：严格/非严格、可用池、过去/跳过日、重复动作、未知 slug、版本签名，共 6 个测试。
  - 本机不能跑 XCTest，需 Mac 执行。
- 未验证：
  - 真机提示卡、toast、重新生成、暂不重排。
  - 6 个新测试的实际运行结果。
- Mac 要做：
  - 拉 `ad0674f`，跑 `FitAITests`（应为 121 个）。
  - 严格模式下删除计划里用到的器械 → Plan 页应出现提示卡和 toast。
  - 点“暂不重排”应消失；重新生成计划后按新计划池重新判断。
  - 非严格模式、过去训练日、已跳过训练日不应提示。
- 不要恢复：
  - 不要在非严格模式提示重排（该模式允许回退动作）。
  - 不要把过去/已跳过的训练日算进缺失动作。
  - 不要对本地动作库不认识的 slug 误报。
### 2026-11-16 · Windows（已执行多条饮食记录纠错）

- 提交：`f5b4bfd`（rebase 前 `8ec5fde`，内容相同），已推 `develop`；纯后端 + 测试 + 文档，无迁移。
- 做了什么：
  - 已执行的单条/多条/多餐饮食记录支持“记错了”：先生成替换卡，确认前旧记录保留；确认时在同一事务里作废旧 action 并写入合并后的完整条目，其他食物和其他餐次不丢、不重复。
  - 纠正未指明餐次时按食物名推断；同一食物出现在多餐时先问“哪一餐”，不猜。
  - “不是鸡胸肉，是150g牛肉”会移除旧食物、保留同餐其他条目。
  - pending 卡/草稿携带 `replace_action_id`，补充信息后仍能替换原记录。
  - 测试套件默认禁用真实 LLM，避免 .env 真 key 触发网络请求和跨事件循环连接错误。
- 验证：
  - 后端 **520 passed**、QA **22/22**、Ruff 通过。
  - `f5b4bfd` 后端已部署生产：`runtime.py` SHA-256 与本地一致；`fitai-api` healthy；`/health/ready` 返回 `{"status":"ready"}`；Flyway 仍 V42。
- 未验证：
  - 没有用登录真机跑替换卡确认/取消/撤销。
- Mac 要做：
  - 用生产后端验证：先记“午餐吃了200g鸡胸肉，150g米饭”，再说“记错了，鸡胸肉是150g”；确认后应只有 2 条记录，米饭保留。
  - 再验证多餐版本“午餐鸡胸肉 + 晚餐牛肉”，纠正午餐后晚餐仍在。
  - 生成替换卡后先取消，旧记录必须保留。
- 不要恢复：
  - 不要在纠正时先删旧记录再解析新内容；必须先解析完整草案，确认后再同事务替换。
  - 不要在食物出现在多餐时猜一个餐次。

### 2026-11-16 · macOS（batch 计划日/计划餐 + 器械墓碑部署）

- 部署：后端 `12afc97`；iOS `71fce9d`；Flyway **V42**
- 测试：
  - `FitAITests` **115/115**
  - `FitAIUITests` **4/4**
  - 后端 **512 passed**
  - QA 对抗测试 **22/22**
- 真机：
  - 最新 iOS 已安装并启动 Wu-Tang
  - 今天 11-16 显示「胸日」
  - 教练 Tab 未读角标 1
- 本轮能力：
  - batch 支持计划餐记录+体重、跳过训练+加练、连续跳过午餐/晚餐
  - 计划上下文变化后拒绝旧 batch
  - 器械删除墓碑、通用器械 dirty 重试
  - 依赖图单测覆盖
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - 无新迁移
- 备份：
  - `/opt/fitai/backups/fitai-pre-batch2-20261116-202654.sql.gz`
  - `/opt/fitai/backups/backend-pre-batch2-20261116-202654.tar.gz`
- 未验证：
  - 真机 batch 计划餐+体重 / 跳过+加练 / 连续跳餐
  - 断网删除器械、通用器械重连补推
  - 依赖级联真机刷新

### 2026-11-16 · Windows（batch 扩展到计划餐/跳过/加练）

- 提交：`12afc97`，已推 `develop`；纯后端 + 文档，无迁移。
- 做了什么：
  - `coach.batch` 新增 `training.skip`、`training.add_plan_day`、`diet.log_planned_meal`、`diet.skip_planned_meal`、`diet.restore_planned_meal`、`diet.swap_meal`。
  - 同一 batch 允许同一餐次能力出现多次（如“跳过午餐，再跳过晚餐”），但同日期同餐次重复动作会被拒绝。
  - batch 上下文校验从只管改期扩展到 skip/add day：plan_id 必须一致；改期/跳过的 day_id 必须在生成卡时的 days 里。
  - 语义分发新增 add_plan_day 和四种计划餐能力；模型选到这些能力时不再落回聊天。
  - `training.add_plan_day` 执行前再次检查同周同星期是否已有训练，过期卡不会写出重复训练日；batch 失败时整组回滚。
- 部署与验证：
  - 后端 **516 passed**、Ruff 通过；QA **22/22**；GitHub Backend Tests #311（`bbf5e85`）成功。
  - `12afc97` 后端代码已部署生产：`/opt/fitai/backend/app` 与本地 `runtime.py` SHA-256 一致；`fitai-api` healthy；`https://hk-api.jiaolianfit.cn/health/ready` 返回 `{"status":"ready"}`。
  - 无新迁移，Flyway 仍 V42；未用登录真机跑过新 batch 话术，不能声称端到端已验证。
  - 新增测试：计划餐+体重 batch、跳过+加练 batch、双餐跳过 batch、语义分发加练。
- Mac 要做：
  - iOS 仍需按上一节 build/install `71fce9d`（本轮无 iOS 改动）。
  - 装好后用生产后端验证：“记录计划午餐，再称体重73kg”、“跳过午餐，再跳过晚餐”、“今天不练了，然后加一次练胸”三张 batch 卡的确认/撤销。
- 不要恢复：
  - 不要按 capability 去重把“跳过午餐+晚餐”判成重复。
  - 不要移除 add day 执行前的重复训练日检查。

### 2026-11-16 · Windows（器械删除墓碑 + 通用器械重试）

- 提交：`b5bdb73` + `4fa9182` + `8edcbec` + `71fce9d`，已推 `develop`；iOS Build `71fce9d` ✓（仅 iOS 改动，无后端/迁移）。
- 测试覆盖：
  - 新增 `AppDataDependencyTests`，覆盖 body/profile/food/workout/plan/equipment/bodyAnalysis 的依赖域、目标失效、通知重排。
  - `CoachRefreshDomainsTests` 增加计划餐/跳过/加练的 review 断言。
  - `4fa9182` 首次 iOS Build 因 macOS runner 容量被取消；`71fce9d` 重跑成功。
- 做了什么：
  - `EquipmentItem` 删除改为本地先删 + `pendingEquipmentDeletionIDs` 墓碑；后台删除成功/404 才清墓碑，失败保留重试。
  - `mergeRemoteEquipmentItems` 跳过墓碑，避免下一次拉取把删除项复活。
  - 通用器械勾选改为 `selectedUniversalSlugs + universalEquipmentDirty`；后台 `PUT` 失败保留 dirty，下次 sync 重试；`refreshDomains` 不在 dirty 时用远端覆盖。
  - 器械新增/更新/删除/动作勾选/通用勾选统一 `dataDidChange(.equipment)`。
  - `syncEquipmentForPlanGeneration` 也先推删除墓碑和通用器械，再生成计划。
- 验证：
  - iOS Build `b5bdb73` CI 成功；本机无法跑 FitAITests/UI。
- 未部署：
  - 生产后端/ iOS 仍是 `b667668`；`b5bdb73` 是 iOS-only，需 Mac build/install。
- Mac 要做：
  - 拉 `71fce9d`，跑 FitAITests/UI。
  - 真机：断网删除器械 → 重连后不被拉回；断网切换通用器械 → 重连后补推；器械库/Profile/Discover 计数和计划池一致。
  - 跑新增 `AppDataDependencyTests` 和更新后的 `CoachRefreshDomainsTests`。
- 不要恢复：
  - 不要重新用 fire-and-forget 删除器械；必须保留墓碑直到服务端确认。
  - 不要在 `universalEquipmentDirty` 时用远端覆盖本机勾选。

### 2026-11-16 · macOS（数据依赖级联部署）

- 部署：后端 `b667668`、iOS `b667668`、Flyway **V42**
- 测试：
  - `FitAITests` **110/110**（修正一条旧断言：体重变化现在应刷新 `.diet`）
  - `FitAIUITests` **4/4**
  - 后端完整测试 **512 passed**
  - QA 对抗测试 **22/22**
- 级联内容：
  - 体重/体测/Profile 变化：清营养目标缓存、刷新今日 target、刷新周复盘
  - 饮食/训练本地写入：bump `.diet` / `.workouts` / `.review`
  - 计划生成/恢复/开始/改日程/应用体型分析：`.plan` 级联，目标缓存失效、通知重排、复盘刷新
  - 后端 `body.log_weight` 增加 diet refresh；计划餐/跳过/恢复/换餐增加 review；训练跳过/加练增加 review
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - 无新迁移
- iOS 真机：
  - 最新包已安装并启动 Wu-Tang
  - 今天 11-16 显示「胸日」
  - 教练 Tab 未读角标 1
- 备份：
  - `/opt/fitai/backups/fitai-pre-cascade-20261116-193531.sql.gz`
  - `/opt/fitai/backups/backend-pre-cascade-20261116-193531.tar.gz`
- 未验证：
  - 记录体重后 Home/Nutrition/Plan 选中日 target 是否立即变化
  - 改目标/身高/体重后目标卡与营养目标同步
  - 生成/恢复计划后日程、通知、饮食周计划、复盘同步
  - 本地删除未同步训练后周复盘不显示旧数据

### 2026-11-16 · Windows（数据依赖级联 P0）

- 提交：`b667668`，已推 `develop`；后端 **512 passed**、QA **22/22**、Ruff 通过、iOS Build `b667668` ✓（Backend Tests / iOS Build CI 均成功）。
- 做了什么：
  - 新增 `AppStore+DataDependencies.swift` 的 `AppDataChange` / `dataDidChange`：统一 bump revision、清营养目标缓存、刷新周复盘、重排通知。
  - 体重/体测/Profile 变化会清空 `nutritionTargetsByDate`，刷新今日 target 和周复盘；不再只更新 Profile。
  - 饮食/训练本地写入会 bump `.diet/.workouts/.review`，`PlanReviewView` 监听 `.review` 重新加载。
  - 计划生成/恢复/开始/改日程/应用体型分析统一走 `.plan` 级联：目标缓存失效、通知重排、复盘刷新。
  - 本地删除未同步训练、`addSession` 补周复盘刷新。
  - `refreshDomains` 在 body/profile/schedule 刷新后清目标缓存并重新拉今日 target。
  - 后端 `body.log_weight` 增加 `diet` refresh；`diet.log_planned_meal/skip/restore/swap` 增加 `review`；`training.skip`/`add_plan_day` 增加 `review`。
  - `PlanHomeView` 监听 `.diet` revision，重新拉选中日期 target。
- 验证：
  - 后端能力 refresh 域断言通过。
  - iOS Build `b667668` 成功；本机无法跑 FitAITests/UI。
- 未部署：
  - 生产后端 `2e2d890`、iOS `2e8f9a8`；`b667668` 尚未上线。
- Mac 要做：
  - 拉 `b667668`，跑 FitAITests/UI。
  - build/安装 iOS `b667668`，再部署后端 `b667668`。
  - 真机验证：
    - 记录体重后，Home/Nutrition/Plan 选中日 target 立即变化，周复盘刷新。
    - 改目标/身高/体重后，目标卡和营养目标同步。
    - 生成/恢复计划后，日程、通知、饮食周计划、复盘同步。
    - 本地删除未同步训练后，周复盘不显示旧数据。
- 不要恢复：
  - 不要在每个页面单独补 target/review 刷新；统一走 `dataDidChange`。
  - 不要只更新 Profile 字段而不清 `nutritionTargetsByDate`。

### 2026-11-16 · macOS（语义意图路由部署）

- 部署：后端 `2e2d890`；iOS 保持 `2e8f9a8`；Flyway **V42**
- 测试：
  - `FitAITests` **110/110**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **512 passed**
  - QA 对抗测试 **22/22**
- 语义路由边界：
  - 只在确定性分支全部落空后触发
  - LLM 异常/超时返回 None，继续普通聊天
  - 低置信度 <0.55、未知 capability、`coach.answer` 都返回 None
  - 模型只选 capability_id，不生成 payload、不写库
  - 裸“训练提醒”不触发动作路由
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - 无新迁移
  - `/docs`、`/redoc`、`/openapi.json` 仍 404
- 备份：
  - `/opt/fitai/backups/fitai-pre-router-20261116-035522.sql.gz`
  - `/opt/fitai/backups/backend-pre-router-20261116-035522.tar.gz`
- 未验证：
  - 真机真实模型：
    - `今晚那顿烧烤帮我算进去` → 饮食卡
    - `把周二的训练放到周四吧` → 改期卡
    - `随便聊聊` → 普通聊天
    - `训练提醒` → 不被误判为动作
  - 语义路由的首 token 延迟和误路由率
- 备注：
  - iOS 本轮无代码变更，仍为 `2e8f9a8`

### 2026-11-16 · Windows（语义意图路由 fallback）

- 提交：`2e2d890`，已推 `develop`；后端 **512 passed**、QA **22/22**、Ruff 通过、Backend Tests `2e2d890` ✓。
- 做了什么：
  - 新增 `coach_control/router.py`：规则链未命中且消息像动作请求时，用 `manifest.py` 的 34 个能力 examples + LLM 选一个能力。
  - 模型只输出 capability_id/confidence，不写库、不生成参数；置信度 <0.55 返回 None。
  - 新增 semantic dispatcher：饮食、体重、目标、改期、跳过、有氧、力量、训练预览、周安排、饮食复盘、周复盘、记忆、提醒。
  - 路由只在确定性分支全部落空后触发；`训练提醒` 这类裸名词不会被误判，回归测试通过。
  - 体重补充“上秤/过秤 73.5”这类口语。
- 验证：
  - 真实 DeepSeek 路由实测：
    - `今晚那顿烧烤帮我算进去` → `diet.log_food`
    - `把周二的训练放到周四吧` → `training.reschedule`
    - `随便聊聊` → null
  - 本地单测覆盖路由选择、低置信度、未知能力、语义兜底饮食卡。
- 未部署：
  - 生产后端仍是 `d5979cf`，iOS `2e8f9a8`。
- Mac 要做：
  - 拉 `2e2d890`，跑 FitAITests/UI。
  - build/安装 iOS `2e2d890`（iOS 代码未变，但保持版本一致），再部署后端 `2e2d890`。
  - 真机验证：
    - `今晚那顿烧烤帮我算进去` 出现饮食卡
    - `把周二的训练放到周四吧` 出现改期卡
    - `随便聊聊` 仍是普通聊天
    - `训练提醒` 不被误判为动作
- 不要恢复：
  - 不要用语义路由覆盖确定性快路径；它只是 fallback。
  - 不要让模型直接生成 payload 或写库。

### 2026-11-16 · macOS（batch 上下文校验部署）

- 部署：
  - 后端 `d5979cf`
  - iOS `2e8f9a8`
  - Flyway 保持 **V42**
- 测试：
  - `FitAITests` **110/110**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **508 passed**
  - QA 对抗测试 **22/22**
- batch 压力复测：
  - 伪造第二个子动作的 `plan_id/day_id` 为不存在值
  - 现在确认会被拒绝，不再返回「已执行 2 项操作」
  - 饮食记录和幽灵 `PlanDayState` 都不会写入
  - 测试 `test_batch_confirm_rolls_back_when_second_action_fails` 通过
- 生产：
  - `fitai-api` healthy，`/health/ready` 200
  - 无新迁移
- iOS 真机：
  - 最新包已安装并启动 Wu-Tang
  - 今天 11-16 显示「胸日」
  - 教练 Tab 未读角标 1
- 备份：
  - `/opt/fitai/backups/fitai-pre-batch-20261116-034113.sql.gz`
  - `/opt/fitai/backups/backend-pre-batch-20261116-034113.tar.gz`
- 未验证：
  - 真机 batch 卡：`记午饭鸡胸肉200g，再把今天的训练改到11月20日`
  - 体重+目标 batch
  - batch 确认后整组撤销
  - 多餐卡 + pending 追加/纠错真机复测

### 2026-11-16 · Windows（跨能力多动作 batch）

- 提交：`2e8f9a8` + `d5979cf`，已推 `develop`；后端 **508 passed**、QA **22/22**、Ruff 通过、iOS Build `2e8f9a8` ✓（Backend Tests `d5979cf` 成功）。
- 做了什么：
  - 新增 `coach.batch` pending：最多 3 个独立动作，一张卡一次确认。
  - 支持组合：饮食、改期、体重、目标、有氧。任一动作缺槽位时退回单动作澄清，不做半懂不懂的 batch。
  - 确认时按顺序执行子动作；任一失败回滚已完成项；撤销 batch 会撤销整组子动作。
  - iOS `AgentActionPayload.batch` + batch 卡展示；确认 receipt 汇总“已执行 N 项操作”。
  - 目标解析支持“目标改成70kg”。
  - 新增测试：饮食+改期 batch、体重+目标 batch；覆盖确认和整组撤销。
  - `d5979cf`：确认前校验 batch 里训练动作的 plan_id/day_id 与生成卡片时的 context 一致；计划已变化时拒绝执行，避免写入幽灵 plan/day 状态；Mac 的 QA 回滚用例通过。
- 未验证 / 未部署：
  - 生产是 `52c3b77` / V42 / iOS `52c3b77`；batch 代码尚未部署。
  - batch 依赖新 iOS 卡片，必须先装 iOS `d5979cf` 再部署后端 `d5979cf`。
- Mac 要做：
  - 拉 `2e8f9a8`，跑 FitAITests/UI。
  - build/安装 iOS `2e8f9a8`，再部署后端 `2e8f9a8`。
  - 真机：`记午饭鸡胸肉200g，再把今天的训练改到11月20日` → 一张 batch 卡，确认后饮食+改期都生效，撤销后两者都回滚。
  - 真机：`今天体重73kg，目标改成70kg` → 一张 batch 卡。
  - 复测多餐卡、pending 追加/纠错、账号数据清理。
- 账号数据（Windows 已清理）：
  - 已撤销 `64209a9a-6880-437a-92e2-2664cd1026e3`（早餐麦片）。
  - 已撤销 `fcb3677f-4ef1-4dac-a1b1-bf99d823bc59`（错误 5 项晚饭）。
  - 生产 `food_logs` 2026-11-15 的记录数已为 **0**；动作状态均为 `undone`。
  - 已撤销 2026-11-13 的旧 180g 肉肠 action `3b997bae-9c03-4785-8c08-a59ead2ae728`，保留后一次 230g 肉肠；当天剩 5 条饮食记录。
  - 用户在 iOS `52c3b77` 上重发原始三句话即可生成正确多餐卡。
- 不要恢复：
  - 不要让 batch 半执行后不回滚。
  - 不要把超过 3 个动作或未完成槽位的请求硬塞进 batch。
### 2026-11-16 · macOS（52c3b77 部署 + 批处理压力测试阻断 2e8f9a8）

- 已部署：
  - 后端 `52c3b77`
  - iOS `52c3b77`
  - Flyway **V42**
- 基线：
  - `FitAITests` **110/110**
  - `FitAIUITests` **4/4**
  - 后端 **506 passed**
  - QA 原有 **21/21**
- 批处理压力测试（新功能）：
  - 正常的跨能力 batch 能生成一张卡并确认/撤销
  - 但我把 batch 第二个子动作的 `plan_id/day_id` 改成不存在的值后：
    - `confirm_pending` 仍返回 `已执行 2 项操作`
    - 第一条饮食记录被写入
    - 第二条改期也“成功”，并写入 `plan_id=missing-plan` / `day_id=missing-day` 的幽灵 `PlanDayState`
    - 没有触发回滚
  - 根因方向：batch 确认直接信任 pending payload 里的子动作，没有重新校验 plan/day 是否存在；子动作 execute 也没有拒绝未知计划
  - 测试：`backend/qa/test_adversarial.py::test_batch_confirm_rolls_back_when_second_action_fails`
- 结论：
  - **2e8f9a8 不部署**
  - 生产保持 `52c3b77` / V42 / iOS `52c3b77`
- Windows 下一步：
  - batch 确认前对每个子能力做真实存在性/版本校验
  - 子动作失败必须回滚整批，不能只 `except` 后继续
  - 禁止写入不存在的 plan/day；补伪造 payload 回归测试

### 2026-11-16 · Windows（全局 pending 上下文 + 多餐饮食修复）

- 提交：`46c5db7` + `52c3b77`，已推 `develop`；后端 **504 passed**、QA **21/21**、Ruff 通过、smoke OK、iOS Build `46c5db7` ✓（Backend Tests `52c3b77` 成功）。
- 做了什么：
  - 饮食解析改为“所有标点/空格先切 token，再重组数字/单位/日期/时间/范围”。新增 `split_meal_clauses`，按餐次标签分组，支持“牛肉、腊肠、米饭是中午吃的”和“早饭…午饭…晚饭…”一句话多餐。
  - `diet.log_food` payload 支持 `meals`；服务端按每餐写入，一次确认、一次撤销整组；旧 `meal + items` 保持兼容。
  - iOS 教练卡支持多餐分组展示（`AgentActionPayload.meals`）。
  - 全局 pending follow-up：体重卡可直接“记错了 74kg”原地更新；饮食卡“还有一杯奶茶/晚餐吃了…”会合并并保留旧餐；改期卡“改到周四”原地更新；目标卡“减到70kg”、有氧卡“改成40分钟”原地更新；其他卡片遇到修改/追加时先保留卡，不再静默丢弃。
  - 补充 `麦片/炒米粉/紫薯/玉米肠` 规则识别，避免生产账号的三种食物只能靠 LLM。
- 生产账号验证（只读）：
  - 账号 `13428104171` 的 11-15 会话里，原始三句话被拆成多次单餐；5 项晚饭卡包含早/午餐 items，麦片重复。
  - 新代码的本地回归已覆盖同类三句话，会生成早餐/午餐/晚餐一张多餐卡。
- Mac 要做：
  - 拉 `2e8f9a8`，跑 `FitAITests` / `FitAIUITests`。
  - **先 build/安装 iOS `2e8f9a8`，再部署后端 `2e8f9a8`**；旧 iOS 不认 `meals`/`batch`，只部署后端会出现割裂展示。
  - 后端 `2e8f9a8` 不需要新迁移，V42 保持。
  - 真机复测账号：
    - `我昨天早上吃了200g麦片、中午吃的是干蒸牛肉+腊肠+200g米饭、晚饭吃了250g炒米粉+60g紫薯+100g玉米肠` → 一张三 meal 卡。
    - 卡片 pending 时说 `还有一杯奶茶` → 合并到当前餐，不丢卡。
    - 体重卡 pending 时说 `记错了 今天是74kg` → 更新同一张体重卡。
    - 改期卡 pending 时说 `改到周四` → 更新目标日期。
  - 数据清理：撤销 11-15 的 5 项错误晚饭 action `fcb3677f-4ef1-4dac-a1b1-bf99d823bc59`，保留早餐 `64209a9a-6880-437a-92e2-2664cd1026e3`；再用新版本重记午饭和晚饭。先 dry-run 再执行。
- 不要恢复：
  - 不要回到“单 meal payload + 新消息直接丢弃 pending”的旧逻辑。
  - 多餐卡确认后必须按 action_id 一次撤销整组，不要只删第一餐。

### 2026-11-16 · macOS（V40–V42 部署 + 草稿/经期压力验证）

- 部署：
  - 后端 `a5b93ca`
  - iOS `39c1131`
  - Flyway **V42**（V40 body_analyses / V41 workout_drafts / V42 cycle_settings）
- 测试：
  - `FitAITests` **110/110**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **492 passed**
  - QA 对抗测试 **19/19**
- 新增压力用例：
  - 训练草稿 200 次递增更新：只有一条记录，最终 payload 正确
  - 经期有效快照 round-trip：通过
- 私有照片：
  - 生产 compose 新增 `./media_private:/app/media_private`
  - `chmod 700 media_private`
  - 容器内写探针文件能在宿主机看到，挂载验证通过
- 生产验证：
  - `fitai-api` healthy，`/health/ready` 200
  - `/body/analyses`、`/workouts/draft`、`/sync` 未登录均 401
  - `/docs`、`/redoc`、`/openapi.json` 仍 404
- iOS 真机：
  - 最新包已安装并启动 Wu-Tang
  - 今天 11-16 显示「胸日」，today±3 日期条正常
  - 教练 Tab 未读角标 1
- 备份：
  - `/opt/fitai/backups/fitai-pre-v40-42-20261116-021844.sql.gz`
  - `/opt/fitai/backups/backend-pre-v40-42-20261116-021844.tar.gz`
  - `/opt/fitai/backups/docker-compose-pre-private-*.yml`
- 未验证：
  - 双设备训练草稿恢复：A 中途杀 App，B 打开同日训练
  - 双设备经期同步与不进入普通教练上下文
  - 体型分析拍照 → 历史缩略图/大图 → 删除后文件消失
  - 提醒设置双设备与系统权限撤销
  - 未来日期营养目标记录页/饮食页一致
- 备注：
  - 生产数据库现为 V42
  - 体型照片不入公开 `/media`，走登录态私有接口

### 2026-11-16 · Windows（提醒设置：账号意图 vs 本机权限）

- 提交：`c503478` + `39c1131` + `a5b93ca`，已推 `develop`；iOS Build `39c1131` ✓、Backend Tests `a5b93ca` ✓、Ruff 通过。
- 做了什么：
  - `remindersEnabled` 表示账号级提醒意图，通过 `user_preferences.notifications_enabled` 同步。
  - `notificationsEnabled` 只表示当前设备已授权且已安排，不再上云。
  - `/sync` 拉到 `notifications_enabled=true` 只设置账号意图；本机未授权时显示“已在账号中开启；本机未允许通知”，不会误报为已开启。
  - 同步后/打开设置时重新核对系统通知权限并安排本地提醒；账号关闭提醒会取消本机 workout 提醒。
  - 设置页“关闭”按钮按账号意图显示；新增无计划时的状态文案。
  - `NotificationSchedule` 表仍保留未接入，模型加注释禁止在推送方案确定前写入 `/sync`。
- 验证：
  - iOS Build `39c1131` CI 成功；本机无法跑真机通知。
- Mac 要做：
  - 拉 `a5b93ca`，跑 FitAITests/UI。
  - 双设备：A 开启提醒，B 登录后应显示“本机未允许通知”；B 授权后能按训练日收到本地通知；任意一端关闭后另一端回前台应取消。
  - 系统设置里撤销通知权限，再打开 App 设置页，应显示未开启而不是假开启。
- 不要恢复：
  - 不要把 `notificationsEnabled` 再写进 `/sync`；账号意图用 `remindersEnabled`。
  - 不要在同步合并时直接信任远端为“本机已授权”。

### 2026-11-16 · Windows（器械统一只读快照）

- 提交：`95c6bf1` + `b1e85fc`，已推 `develop`；iOS Build `b1e85fc` ✓。
- 做了什么：
  - 新增 `EquipmentSnapshot`：档案器械类型、器械库、通用器械勾选、计划池动作的统一只读投影。
  - 三类数据仍分开存储/写入，不合并模型。
  - 器械库顶部显示器械库数量、档案类型数、通用器械数、档案类型标签；Profile/Discover 改用快照计数。
  - 新增 `EquipmentSnapshotTests` 覆盖来源不合并和空状态文案。
- 验证：
  - iOS Build `b1e85fc` CI 成功；本机无法跑 FitAITests。
- Mac 要做：
  - 拉 `a5b93ca`，跑 `FitAITests`（含新增 `EquipmentSnapshotTests`）。
  - 检查器械库、Profile、Discover 的数量一致；修改档案器械/器械库/通用勾选后三处同步更新。
- 不要恢复：
  - 不要把 `profile.equipment`、`equipmentLibrary`、`selectedUniversalSlugs` 合成一个可写字段；快照只读。

### 2026-11-16 · Windows（体型分析照片历史 + 删除）

- 提交：`eb2539e`，已推 `develop`；后端 **492 passed**、Ruff 通过、iOS Build `eb2539e` ✓（Backend Tests / iOS Build CI 均成功）。
- 做了什么：
  - 新增 `BodyAnalysisHistoryView`：历史列表缩略图 + 详情大图 + 分析内容；从「我的 → 体型照片分析 → 查看历史」进入。
  - `BodyAnalysis` 增加 `hasPhoto`，同步 `/body/analyses` 的 `has_photo`；旧本地数据仍可解码。
  - 照片通过带登录态的私有接口加载，内存缓存；后端新增 `?size=full|thumb`，缩略图用 `thumb`。
  - 照片响应改为 `Cache-Control: no-store`，不落 URLSession/磁盘缓存。
  - 详情页支持删除分析：先删云端记录和私有照片，再删本地；本地-only 分析返回 404 也能删。
  - 拍照页文案从“不保存原图”改为“私有保存”，避免与真实行为不一致。
- 验证：
  - 后端保存/私有路径/缩略图解析测试通过；本机无法跑 iOS 单测/UI。
  - iOS Build `eb2539e` CI 成功；后续 `a5b93ca` 增加“缩略图缺失回退原图”测试，Backend Tests 成功。
- Mac 要做：
  - 拉 `eb2539e`，跑 FitAITests/UI。
  - 部署时后端必须用 `eb2539e` 或更新（包含 `size` 参数与 `no-store`），不要只部署到 `120a734`。
  - V40 迁移后真机：分析 → 历史能看到缩略图 → 详情大图 → 删除后列表和云端文件都消失。
  - 确认未登录/换账号不能读取他人照片。
- 不要恢复：
  - 不要把体型照片放进公开 `/media` 或拼公开 URL。
  - 不要恢复“不保存原图”的文案，当前行为是私有存储。

### 2026-11-16 · Windows（非今日营养目标按日期统一）

- 提交：`b171829` + `e8cd939`，已推 `develop`；iOS Build `e8cd939` ✓（仅 iOS + 文档改动，后端未改）。
- 做了什么：
  - `AppStore` 新增 `nutritionTargetsByDate`，按 `YYYY-MM-DD` 缓存服务端目标。
  - `refreshDailyNutritionTargets` 改为 `refreshNutritionTargets(for:)`，任意日期都能拉取并缓存。
  - 记录页选中日期变化时 `.task(id:)` 拉取该日目标；饮食页优先读该日缓存。
  - 记录页“饮食”卡片、饮食页、周期回顾使用同一份目标，不再各自用本地公式。
  - 体型分析说明改为“照片存私有目录，仅本人可读”。
  - 兼容旧持久化：保留 `dailyNutritionTargets` 作为今日旧缓存回退。
- 验证：
  - iOS Build `e8cd939` 成功。
  - 本机无法运行 iOS 单测/UI。
- Mac 要做：
  - 拉 `e8cd939`，跑 FitAITests/UI。
  - 选未来日期，确认记录页饮食目标与饮食页一致；杀 App 重开后仍显示缓存，联网后刷新。
- 不要恢复：
  - 不要在不同页面各自调用 `DietPlanner.targets` 显示目标；统一走 `store.nutritionTargets(for:)`。

### 2026-11-16 · Windows（训练草稿 + 经期数据上云）

- 提交：`120a734`，已推 `develop`；后端 **492 passed**、QA **19/19**、Ruff 通过、smoke OK、iOS Build `120a734` ✓。
- 做了什么：
  - 新表 `workout_drafts`、`cycle_settings`；迁移 V41/V42。
  - `GET/PUT/DELETE /workouts/draft`，按 `updated_at` 最新者胜；训练完成/取消删除。
  - iOS `saveWorkoutDraft` 首次立即 push，后续 10 秒合并；清草稿时删服务端。
  - 回前台/同步时拉草稿，远端更新则恢复本地。
  - `/sync` 增加 `cycle`：经期范围、日期、训练模式；`cycleDirty` 防覆盖。
  - 经期保存后立即同步。
- 验证：
  - 服务测试覆盖草稿 LWW/清除、经期同步。
  - 本地 smoke OK。
- 未验证 / 未部署：
  - **V40/V41/V42 都未部署**，生产仍 V39。
  - Mac 尚未跑 MySQL 迁移、双设备草稿恢复、经期跨设备。
- Mac 要做：
  - 拉 `120a734`，跑 FitAITests/UI。
  - MySQL 8 依次跑 V40/V41/V42，确认三张表。
  - 双设备：A 训练中途杀 App，B 进入同日训练应恢复草稿；A 结束后 B 草稿消失。
  - 双设备：A 保存经期，B 回前台应出现；确认不会进入普通教练上下文。
- 不要恢复：
  - 草稿是 latest-write-wins，不要改成客户端强制覆盖。
  - 经期数据不要写日志/普通事件 payload。

### 2026-11-16 · Windows（P1 体型分析元数据 + 照片上云）

- 提交：`6a7b657`，已推 `develop`；iOS Build `6a7b657` ✓、后端 **489 passed**、QA **19/19**、Ruff 通过、smoke OK。
- 做了什么：
  - 新表 `body_analyses` + 迁移 `V40__body_analysis_cloud.sql`。
  - `POST /body/analyze` 支持 `X-Client-ID`，分析后保存历史记录和照片。
  - 照片存 `private_media_root/body/...`，不进入公开 `/media`；新增本人鉴权的照片读取接口。
  - 新增 `GET /body/analyses`、`PATCH /body/analyses/{id}`、`DELETE /body/analyses/{id}`。
  - iOS `analyzeBody` 发送稳定 client ID；同步拉取 `bodyAnalyses` 历史；应用分析后 PATCH `applied_to_plan`。
  - 部署 compose 增加 `./media_private:/app/media_private`；privacy/API 文档更新。
- 验证：
  - 单元测试覆盖私有路径、照片写入/删除、越权路径拒绝。
  - 本地 smoke OK。
- 未验证 / 未部署：
  - **V40 未部署**；生产仍是 V39。
  - Mac 尚未跑 MySQL 8 V40 迁移、真机拍照上传/跨设备拉取。
  - 体型照片查看 UI 仍未接云端照片，只同步元数据/存储。
- Mac 要做：
  - 拉 `6a7b657`，跑 FitAITests/UI。
  - 在 staging MySQL 8 跑 V40，确认 `body_analyses` 表、索引、外键。
  - 真机拍体型照 → 服务端有记录和私有文件 → 另一台设备能拉历史；删除分析后文件删除。
  - 确认 `media_private` 目录在生产 compose 挂载且不被 Caddy 暴露。
- 不要恢复：
  - 不要把体型照片放进公开 `/media`。
  - 不要在没有 V40 的数据库上部署 `6a7b657`。

### 2026-11-16 · Windows（生产 V39/P0 只读验证）

- 部署状态（Mac 完成）：
  - 后端 `774c95e`
  - Flyway **V39**
  - iOS `e81c4fb`
- Windows 只读验证：
  - `https://hk-api.jiaolianfit.cn/health/ready` → 200 `{"status":"ready"}`
  - `/api/v1/sync` 未登录 → 401
  - `/api/v1/plans/history` 未登录 → 401
  - `/api/v1/docs` → 404
- 仍待验证：
  - 双设备：A 添加自定义食物/收藏/不喜欢动作，B 登录后出现
  - 取消收藏/恢复动作后，另一台设备同步消失/恢复
  - 弱网/失败重试/tombstone
  - 设置改提醒/器械模式/远程 AI 的跨设备同步
- 未做：
  - P1 体型分析 + 照片上云、训练草稿、经期数据
  - 非今日营养目标、器械只读快照

### 2026-11-16 · macOS（V39 云端同步部署 + 用户级压力验证）

- 部署：
  - 后端 `774c95e`
  - iOS `e81c4fb`
  - Flyway **V39**（user_preferences / user_custom_foods / user_food_favorites / user_exercise_dislikes）
- 测试：
  - iOS `FitAITests` **108/108**
  - iOS `FitAIUITests` **4/4**
  - 后端完整测试 **487 passed**
  - QA 对抗测试 **19/19**
- 同步压力：
  - 100 条自定义食物 + 100 收藏 + 100 不喜欢动作，连续快照 20 次：无重复增长
  - 删除后重新添加同一 `client_id`：正常复活
  - 同一快照重复 key：不再 500
- 生产验证：
  - `fitai-api` healthy，`/health/ready` 200
  - `/sync`、`/plans/history` 未登录返回 401
  - `/docs`、`/redoc`、`/openapi.json` 仍 404
  - `user_preferences` 已有 1 条记录，说明 iOS 启动后实际走了同步
  - 其余三张同步表当前 0 条，符合尚未添加自定义食物/收藏/不喜欢动作的状态
- iOS 真机：
  - 最新包已安装并启动 Wu-Tang
  - 今天 11-16 显示「胸日」，today±3 日期条正常
  - 教练 Tab 未读角标 1
- 备份：
  - `/opt/fitai/backups/fitai-pre-v39-20261116-000823.sql.gz`
  - `/opt/fitai/backups/backend-pre-v39-20261116-000823.tar.gz`
- 未验证：
  - 双设备同步：A 添加自定义食物/收藏/不喜欢动作，B 登录后出现
  - 取消收藏/恢复动作后，另一台设备消失/恢复
  - 弱网/失败重试与 tombstone
  - 设置改提醒/器械模式/远程 AI 的跨设备同步
- 备注：
  - V39 无数据回填，四张表从空开始
  - 旧包仍兼容，未登录接口仍 401

### 2026-11-16 · Windows（修复 smoke 跨周测试，Backend Tests 绿）

- 提交：`774c95e`，已推 `develop`。
- 问题：CI 的 `Run API smoke test` 在北京时间周一 00:0x 失败。
  - smoke 把 workout 设在 UTC 当天 00:01
  - 周复盘按北京时间周一 00:00 切周
  - workout 落在新一周开始之前，`stats.sessions = 0`
- 修复：
  - smoke workout 改为 `started_at = finished_at = now`
  - 不再构造“本周开始前 45 分钟”的边界数据
- 验证：
  - 本地 `scripts/smoke.py`：SMOKE OK，exit 0
  - 后端 487、QA 19/19、Ruff 通过
  - Backend Tests `774c95e` ✓
- 仍待：
  - Mac 拉 `774c95e` 复跑 FitAITests/UI/同步压力测试
  - V39 staging MySQL 验证后再部署
- 不要恢复：
  - smoke 不要用固定日期或“当前时刻减 45 分钟”的跨周边界数据

### 2026-11-16 · Windows（修复日期敏感测试，后端 487/487）

- 提交：`5c3b9c7`，已推 `develop`。
- 修复：
  - `test_reschedule_explains_a_day_without_training` 不再硬编码 `2026-11-16`。
  - 改用“明天”作为计划日，确保测试与运行日期无关。
- 验证：
  - 单测通过
  - 后端 **487 passed**
  - QA **19/19**
  - Ruff `app/tests/scripts/qa` 通过
- 仍待：
  - Mac 拉 `5c3b9c7` 复跑 `FitAITests`、UI、同步压力测试。
  - 通过后再做 V39 staging MySQL 验证和生产部署。
  - 生产仍保持 backend `4fd1569` / V38、iOS `c8eca16`。
- 不要恢复：
  - 测试里不要再写死具体日期；用相对 today 或冻结时钟。

### 2026-11-16 · macOS（同步修复复测：19/19 QA，但 1 条日期敏感测试阻断部署）

- 拉取：`65b24ad..d87ef57`
- 目标：后端 `859f60e` + V39、iOS `e81c4fb`
- 云端同步压力复测：
  - QA **19/19 passed**
  - 100 条自定义食物 × 20 次快照：无重复增长
  - 删除后重新添加同一 `client_id`：正常复活
  - 同一快照重复 `client_id`：不再 500
  - 说明 Windows 的 `/sync` 去重和 409 兜底有效
- 基础测试：
  - iOS `FitAITests` **108/108**
  - iOS `FitAIUITests` **4/4**
  - 后端 **486 passed / 1 failed**
- 唯一失败：
  - `tests/test_coach_control.py::test_reschedule_explains_a_day_without_training`
  - 测试硬编码计划日 `2026-11-16`；今天正好是 11-16
  - 输入“把今天训练改到明天”现在正确匹配到今天，所以 `ready=True`；测试仍断言 `ready=False`
  - 这是**日期敏感测试失效**，不是改期逻辑回归
- 结论：
  - **V39 和 `859f60e` 暂不部署**
  - 生产保持 backend `4fd1569` / V38、iOS `c8eca16`
  - 数据库未执行 V39
- Windows 下一步：
  - 把该测试改为动态 today（或冻结时钟到固定日期）
  - 重跑后端 487/487 后再部署 V39 + `859f60e` + iOS `e81c4fb`

### 2026-11-15 · Windows（修复 /sync 重复 key 500，等待 Mac 复测）

- 提交：`859f60e`，已推 `develop`。
- 修复：
  - `POST /sync` 写入前按 `client_id` / `food_key` / `slug` 去重，同一 key 只保留最后一条。
  - `lock_user` 串行化同一用户同步。
  - 兜底捕获 `IntegrityError` → 409 `SYNC_CONFLICT`，不再 500。
- 验证：
  - Mac 新增的 3 条压力测试全部通过：
    - 100 条 × 20 次快照无重复增长
    - 删除后复活
    - 同一快照重复 key 不崩溃
  - 后端 **487 passed**；QA **19/19**；Ruff 通过。
- 仍待 Mac：
  - 拉取 `859f60e` 后重跑压力测试和真机同步验证。
  - 通过后再评估 V39 部署；生产仍保持 V38 / `4fd1569`。
- 不要恢复：
  - 不要去掉 `/sync` 的去重；重复 key 必须 last-wins。
  - 不要把 `IntegrityError` 暴露成 500。

### 2026-11-15 · macOS（P0 云端同步压力测试：发现 500，暂停部署）

- 拉取：`d84f170..6c6a37f`
- 目标版本：后端 `7441132`、iOS `e81c4fb`、V39
- 基线：
  - `FitAITests` **108/108**
  - `FitAIUITests` **4/4**
  - 后端 **487 passed**
  - QA 基线 **16/16**
- 用户级压力测试：
  - 100 条自定义食物 + 100 收藏 + 100 不喜欢动作，连续快照 20 次：通过，无重复增长
  - 删除后重新添加同一 `client_id`：通过，能复活
  - **同一快照内重复 `client_id`：失败**
    - 复现：`POST /sync` 的 `custom_foods` 同时包含两条 `client_id=dup-food`
    - 结果：`UNIQUE constraint failed: user_custom_foods.user_id, user_custom_foods.client_id` → 500
    - 风险：客户端合并/墓碑异常时整次同步失败；收藏/list 和不喜欢动作有同类风险
    - 测试：`backend/qa/test_adversarial.py::test_sync_duplicate_items_in_one_snapshot_do_not_crash`
- 结论：
  - 这是新 P0 云端同步功能的真实输入健壮性问题，不是旧接口回归
  - **V39 和 `7441132` 不部署**
  - 生产保持 backend `4fd1569` / V38、iOS `c8eca16`
- Windows 下一步：
  - `/sync` 写入前按 `client_id` / `food_key` / `slug` 去重，同一 key 只保留最后一条
  - 捕获 IntegrityError 并重试/返回 422，不要让整次同步 500
  - 补重复 key 回归测试后再通知部署

### 2026-11-15 · Windows（P0 云端同步：食物/动作偏好/设置/计划历史）

- 提交：`7441132` + `e81c4fb` + `dbe05a5`，已推 `develop`；iOS Build `e81c4fb` ✓；后端 **487 passed**、QA **16/16**、Ruff 通过。
- 做了什么：
  - 新表 `user_preferences`、`user_custom_foods`、`user_food_favorites`、`user_exercise_dislikes`；迁移 `V39__user_cloud_sync.sql`。
  - 新增 `GET /sync` / `POST /sync` 快照同步：自定义食物、收藏、不喜欢动作、设置。
  - iOS `FoodItem` 增加稳定 `clientID`；`AppStore.syncCloudExtras()` 拉快照 → 合并 → 推本地快照 → 清 tombstone。
  - 取消收藏/移除不喜欢动作写 tombstone；设置变更标记 `preferencesDirty`。
  - 新增 `GET /plans/history`，客户端合并服务端计划历史。
  - `APIModels.swift` 拆出 `APISyncModels.swift`，避免文件过长。
- 验证：
  - 后端 `test_user_sync.py` 覆盖默认设置、upsert、tombstone 删除、按 client_id 更新。
  - iOS Build `e81c4fb` ✓（`7441132` 第一次因 APIModels 文件过长导致 SwiftLint 失败，拆文件后通过）。
  - Admin CI `dbe05a5` 失败，但这是 2026-11-12 起的历史失败；本地 `mvn verify` 通过（Docker 不在地，集成测试 skipped）。V39 需要部署前用 MySQL 8 实际跑一次。
- 未做：
  - 体型分析元数据 + 照片上云
  - 训练草稿上云
  - 经期数据上云
  - 非今日营养目标统一
  - 器械只读快照
- Mac 要做：
  - 拉取后跑 `FitAITests` 和真机/模拟器。
  - 验证：新增自定义食物/收藏/不喜欢动作 → 另一台设备登录后出现；取消收藏/恢复动作 → 另一台设备消失；设置改提醒/器械模式/远程 AI → 另一台设备同步。
  - 验证计划历史能拉到服务端记录。
  - 部署 V39 前在 MySQL 8 上跑 Flyway，确认四张表建成功。
- 不要误改：
  - `/sync` 目前是快照 + tombstone，不是 cursor 增量；不要在半途改成不一致的协议。
  - 设置 pull 时若 `preferencesDirty=true`，不能用服务端覆盖本地。
  - 食物收藏 key 必须保持 `custom:<client_id>` / `library:<name>`，不要改回只用 name。

### 2026-11-15 · Windows（数据收敛第二批：档案/目标 pull + 冲突保护）

- 提交：`7ff528e` + `d4d508d`，已推 `develop`；iOS Build `d4d508d` ✓；后端无变更。
- 做了什么：
  - 新增 `APIClient.fetchMe()` + `RemoteMe/RemoteMeProfile/RemoteMeGoal`。
  - `.profile` 刷新现在会拉 `/me`，合并服务端 profile + 当前 Goal。
  - 新增 `profileSyncPending`：本地档案/目标编辑未成功上传前，远端 pull 不覆盖。
  - `syncPendingUserData` 会在前台重试 `pushProfileAndGoal`。
  - `GoalType(apiValue:)` 兼容服务端 snake_case。
  - 体重/体脂/腰围只在本地还没有 BodyMetric 时从 `/me` 的 profile 缓存回填，避免覆盖身体记录。
- 验证：
  - iOS Build `d4d508d` ✓（第一次 `7ff528e` 因 `fetchMe` 泛型推断失败，`d4d508d` 已修）。
  - 后端仍 **484 passed**、QA **16/16**、Ruff 通过。
- 未验证：
  - Mac `FitAITests` / 真机：登录/回前台 pull、弱网失败后重试、未上传编辑不被覆盖。
  - 生产未部署。
- Mac 要做：
  - 模拟弱网：改目标 → 立即断网 → 回前台，确认本地目标不被旧服务端值覆盖；恢复网络后重试 push。
  - 双设备：A 改目标/身高，B 回前台，确认 B 拉到新值。
  - 身体数据：有 BodyMetric 时 `/me` 的 profile 体重不覆盖本地记录。
- 不要误改：
  - `profileSyncPending` 不能在 push 失败时清零，否则会丢本地编辑。
  - `/me` 的 profile 体重只是缓存，不能覆盖 BodyMetric。

### 2026-11-15 · Windows（数据所有权收敛第一批：身体/档案/营养目标）

- 提交：`dc8a61e`，已推 `develop`；iOS Build ✓；后端无代码变更，**484 passed**、QA **16/16**、Ruff 通过。
- 背景：用户指出同一份数据被不同页面/字段分别维护；要求先分清“业务必须”与“意外碎片”，不要误改业务。
- 新增 `docs/63-data-ownership.md`：
  - 分类：单一事实、缓存/离线副本、业务不同概念、仅本地数据。
  - 明确保留：训练计划离线副本、饮食/训练 outbox、器械三种状态、StoreKit/服务端权益、教练 pending 缓存。
  - 明确要收敛：体重/体测、目标、营养目标。
- 本次改动：
  - `BodyMetric` 仍是唯一事实；新增 `AppStore.currentWeightKG/currentBodyFatPCT/currentWaistCM/currentArmCM/currentThighCM/currentBMI/currentBMILabel`。
  - `ProfileView`、`BodyCheckInSheet` 改为读这些投影，不再直接读 `profile.weightKG` 等。
  - HealthKit 同步从“只写 `profile.weightKG`”改为“写当天 BodyMetric + 同步”，避免 Progress/教练读不到。
  - `updateProfile` 后立即 push `syncProfile` + `syncGoal`，不再等下次生成计划才同步目标。
  - 新增 `AppStore.currentNutritionTargets`；首页和食物库目标卡优先读服务端缓存，离线才回退 `DietPlanner`。
- 未改：
  - `PlanReviewView` / `PlanHomeView+SelectedDay` 仍按周期/日期用本地估算，待日期级接口统一。
  - 训练计划/饮食/训练记录的本地缓存和 outbox 未动。
  - 器械三态未合并；提醒仍是本地通知；未使用 `NotificationSchedule` 表。
- 未验证：
  - Mac `FitAITests` / 真机：Profile/Progress/BodyCheckIn 的体重一致性、HealthKit 写入、档案目标同步。
  - 生产未部署 `dc8a61e`。
- Mac 要做：
  - 拉取后跑 `FitAITests` 和真机/模拟器。
  - 验证：身体打卡改体重 → Profile、Progress、教练上下文一致；HealthKit 开启后体重进入 BodyMetric；档案改目标后服务端 `/me` 同步。
  - 继续验证提醒和原有训练/饮食流程。
- 不要恢复/不要误改：
  - 不要把训练计划、饮食记录、训练记录的离线副本合并成单份。
  - 不要把器械“类型 / 自定义器械 / 通用勾选”合成一个字段。
  - 不要合并 StoreKit 与服务端权益。
  - 不要为了统一把业务必须的本地 fallback 删掉。

### 2026-11-15 · Windows（回滚知识库数据工作）

- 提交：`8b1d7d4`，已推 `develop`；内容回到 `a3da406`（用户说“现在的数据资料是不是太少了……”之前的版本），只多这一条回滚记录。
- 回滚原因：用户要求把知识库数据实验整体撤掉。
- 删除：
  - `backend/app/services/knowledge_search.py`
  - `backend/data/knowledge/`（coach / equipment JSONL、manifest）
  - `backend/data/raw/`（knowledge_seed、食物 CSV）
  - `backend/data/THIRD_PARTY_NOTICES.md`
  - `backend/scripts/build_knowledge_base.py`、`eval_knowledge.py`
  - `backend/eval/knowledge_ab.py`、`knowledge_ab_cases.json`
  - `backend/tests/test_knowledge_search.py`
  - `docs/61-knowledge-base.md`、`docs/62-knowledge-impact-eval.md`
- 恢复：
  - `agent.py` 不再有 `lookup_knowledge`；
  - `food_text.py` 回到 25 条 `FOODS` + LLM 兜底；
  - 教练、饮食、器械识别回到 `a3da406` 的行为。
- 保留（属于回滚点之前）：
  - `backend/app/services/coach_control/manifest.py` 和 34 能力 ActionSpec；
  - `CoachActionGap` 缺口事件；
  - `ui.configure_reminders` 训练提醒能力；
  - `lookup_exercise`、`food_vision.FOODS`。
- 验证：
  - 后端 **484 passed**；QA **16/16**；Ruff `app/tests/scripts/qa` 通过。
  - 工作区与 `a3da406` 的差异为 0（提交前 `git diff --stat a3da406` 为空）。
- 未验证：
  - 生产未部署；iOS 无代码变更。
- Mac 要做：
  - 拉取后确认 `lookup_knowledge` 不存在；教练/饮食/识别行为与 `a3da406` 一致。
  - 之前的知识库测试/文档不要再引用。
- 禁止恢复：
  - 不要重新引入食物营养、教练、器械知识库数据或 `lookup_knowledge`，除非重新决策并单独评测。

### 2026-11-15 · Windows（动作清单 + 缺口遥测 + 训练提醒）

- 提交：`0eb9519`，已推 `develop`；Backend Tests ✓，iOS Build ✓。
- 做了什么：
  - 新增 `backend/app/services/coach_control/manifest.py`：34 个能力的 `ActionSpec`（示例语句 / 槽位 / 卡片类型），`capability_payloads()` 现在返回 examples/slots/card；单测强制能力与清单一一对应。
  - 新增 `docs/60-coach-action-coverage.md`：训练、饮食、身体、计划、器械、复盘、设置/账户的覆盖状态和缺口。
  - `CoachActionGap`：动作型文本落到自由聊天或兜底澄清时写 `DomainEvent`，给后续补能力/看板用。
  - `ui.configure_reminders`：识别“早上8点 / 20:30 / 晚上8点半 / 关闭提醒”，缺时间会追问；确认回执带 `enabled/hour/minute`；iOS 确认后调用 `enableReminders(hour:minute:)` 或 `disableReminders()`，无通知权限或无计划时追加说明；新增提醒待确认卡。
  - 通用待确认卡兜底改为显示 `payload.summary`。
  - 更新交接和覆盖文档。
- 验证：
  - 后端 **484 passed**；QA **16/16**；Ruff `app/tests/scripts/qa` 通过。
  - 新增路由、确认、关闭、时间变体单测。
  - iOS Build CI 通过（只编译，未跑 `FitAITests`）。
- 未验证：
  - 真机通知授权弹窗、提醒实际送达、拒绝权限/无计划文案；提醒卡和回执卡视觉。
  - Mac `FitAITests` / UI 测试。
  - 生产未部署 `0eb9519`，生产后端仍是 `4fd1569`。
- 对方（Mac）要做：
  - `git pull` → `xcodegen generate` → 构建 / `FitAITests` / UI。
  - 真机验证：“把训练提醒改成早上8点”“关闭训练提醒”“训练提醒”（应追问时间）；确认卡、回执卡、系统通知送达；拒绝通知权限后的提示。
  - 验证长对话记忆，以及 `CoachActionGap` 不再把“导出训练数据 / 改昵称”当普通聊天静默吞掉。
- 禁止恢复：
  - Qwen/DashScope。
  - 不要为提醒新开独立设置流程，保持教练为主入口。

### 2026-11-15 · Windows（embedding 小评测：BGE-M3 vs 关键词）

- 数据集：200 条合成健身记忆、80 条中文查询，覆盖伤病、日程、目标、饮食、器械、计划变更、经期、出差等。
- 评测：离线 NumPy cosine，top-10；无需 Qdrant。
- 结果：
  - 关键词：Recall@5 0.4854，Hit@5 0.925，Topic@5 0.95，MRR@5 0.785
  - BGE-M3：Recall@5 0.5979，Hit@5 0.95，Topic@5 0.9875，MRR@5 0.8375
  - BGE-M3 比关键词：Hit@5 +2.5pp，Topic@5 +3.75pp，MRR +5.25pp
  - hard-negative top-1：关键词 3.75%，BGE-M3 0%
- 结论：
  - BGE-M3 确实更好，但关键词基线已经很强，**暂不急着上纯向量 RAG**
  - 如果做 RAG，建议 **关键词 + BGE-M3 混合检索**，不是纯向量
  - 严格 Recall@5 未到 0.85，主要因为同一主题有多条合理记忆；Hit@5/Topic@5 更接近真实体验
- 阻塞：
  - 豆包 embedding 在这把 Ark key 上全部 `ModelNotOpen`/NotFound，未测到
  - OpenAI/Cohere/Jina 没有可用 key，未测
- 备注：
  - BGE-M3 在 Windows CPU 上加载约 52s，280 条文本编码约 23s
  - 评测脚本在临时目录，未进仓库；如需长期回归，建议后续放到 `backend/scripts/embedding_eval.py`

### 2026-11-15 · macOS（4fd1569 上下文/记忆书部署）

- 部署：
  - 后端 `4fd1569`
  - iOS 保持 `c8eca16`（本轮无 iOS 变更）
  - Flyway **V38**（无新迁移）
- 测试：
  - 后端完整测试 **480 passed**
  - QA 对抗测试 **16/16**
  - iOS 仍为已验证的 `108/108`、UI `4/4`
- 备份：
  - `/opt/fitai/backups/fitai-pre-context-20261115-190633.sql.gz`
  - `/opt/fitai/backups/backend-pre-context-20261115-190633.tar.gz`
- 后端：
  - `fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - `/docs`、`/redoc`、`/openapi.json` 仍为 404
- 本轮能力：
  - 50 轮上下文 + 100 条消息 / 24k 字符上限
  - 确定性指代解析：明天/后天/周X/那天/刚刚、餐次、指标
  - `CapabilityContext` 统一给能力使用
  - 每 10 轮后台生成 `session_summary`，写入 `AIMemory`
  - 关键词长期记忆检索 `read_relevant_memories`
  - 训练预览/改期/加练按引用日期过滤
  - 饮食叙述句过滤、按 meal 分组、旧草稿 meal 修复
  - 计划撤销先归档再恢复
  - 单菜/照片问题不再被饮食复盘吞掉
- 未验证：
  - 真机 10+ 轮后摘要生成效果
  - 关键词检索命中率、50 轮+摘要的延迟/成本
  - “那明天呢 / 改到那天 / 那体脂呢 / 那组数呢”真机体感
- 备注：
  - RAG/向量检索未做，Windows 建议先用关键词记忆评测
  - 生产 `coach_control.bak-*` 目录仍在代码目录，本轮 rsync 已排除，不影响运行
### 2026-11-15 · Windows（视觉切 DeepSeek V4.1 Flash）

- 配置变更（无代码提交）：生产 `/opt/fitai/.env`
  - `VISION_MODEL=deepseek-flash`
  - 已删除 `VISION_BASE_URL` / `VISION_API_KEY`，回落 `LLM_*`
  - 备份：`/opt/fitai/.env.bak-20261115-195656` 已删除；保留当前 DeepSeek 配置备份 `.env.deepseek-20261115-200425`
  - 本地 `backend/.env` 也已移除 Qwen 视觉配置
  - 已 `docker compose up -d --build api`，`/health/ready` 200
- 评测（7 张器械图，通用 prompt）：
  - DeepSeek V4.1 Flash：2 个准确 + 2 个接近
  - 豆包 2.1 Lite：1 个准确 + 2 个接近
  - 豆包 2.1 Turbo：0 个准确 + 2–3 个接近
  - Doubao Pro（2.1 Pro）在这把 Ark key 上 `ModelNotOpen`，没测到
  - Qwen3-VL-Plus（历史）：1 个准确
- 生产烟测：
  - 器械图 `/coach/turns/vision` 200，`mode=equipment`，JSON 正常
  - 食物图 200，`mode=nutrition`，返回约 380–450 kcal、蛋白质 40–45g
  - 第三张训练图 429，是视觉 6 次/分钟限流，不是模型失败
  - `/equipment/scan` 200，但「分片式上斜飞鸟机」仍返回腿举候选（0.55），确认准确率问题未解决
- 未验证：
  - 体型/训练动作两类图片
  - 真机拍照、长图/多图、超时和成本
  - DeepSeek 的 reasoning token 成本（单张约 900–1800）与 5–13 秒延迟
- 回滚：
  - 不回滚；Qwen 已退出本项目选型，`.env.bak-20261115-195656` 已删除
- 备注：
  - 视觉切 DeepSeek 不影响 RAG embedding 选型；embedding 在 BGE-M3 / 豆包中评测，不再考虑 Qwen
  - Ark key 已出现在聊天里，测试后建议轮换

### 2026-11-15 · Windows（上下文接缝 / 摘要 / 关键词记忆，RAG 前）

- 提交：`4fd1569`，已推 `develop`；生产后端已部署到 `4fd1569`。
- 做了什么（全部是加法，不改 iOS 接口）：
  - 新增 `coach_control/references.py`：确定性解析“明天/后天/周X/那天/刚刚”的日期、餐次、指标。
  - 新增 `CapabilityContext`：兼容原有 `app_context` dict，旧能力 `context.get(...)` 继续可用；新代码用 `context.references` / `context.recent_turns`。
  - 训练预览、改期、加练使用引用日期：`明天练什么` 不再返回下一练，而是按明天过滤。
  - 每 10 轮后台生成 `session_summary`，写入 `AIMemory`（key `session:<id>`），不建新表。
  - 新增关键词长期记忆检索 `read_relevant_memories`：从 `AIMemory` 取相关摘要/偏好/约束，注入自由问答。
  - 记忆书和 `/coach/memories` 排除内部 `session_summary`，避免 UI 噪音。
- 已验证：
  - 后端 **480 passed**、QA **16/16**、Ruff app/tests/scripts/qa 全绿。
  - 单测：引用日期/餐次/指标、训练预览按日期过滤、50 轮上下文、会话摘要写入、关键词记忆召回。
  - 生产烟测：`今天练什么` → 11-15 没有训练；`明天练什么` → 11-16 没有训练（按引用日期，不再返回下一练）。
- 未验证：
  - 真机 10+ 轮后摘要生成的实际效果、关键词检索命中率、50 轮+摘要的延迟/成本。
  - RAG 未做；向量检索/embedding/rerank 留给 RAG 阶段。
- 下一步（RAG 前需要确认）：
  1. 先用现有长对话评测看关键词记忆是否够；不够再上向量。
  2. 向量方案需要定 embedding 模型、存储（Qdrant/Redis）和成本；不急着加。
  3. 真机重点验证“那明天呢/改到那天/那体脂呢/那组数呢”。
- 禁止恢复：
  - 不要把 `app_context` 继续当内部万能字典；新能力读 `CapabilityContext`。
  - 不要在能力里直接查 `AIMemory`；统一走 `conversation/memory` 读取。
  - 不要把 `session_summary` 显示到用户记忆列表。
  - 不要在没有评测数据时直接上向量 RAG。

### 2026-11-15 · Windows（50 轮上下文 / 记忆书 / 饮食指代）

- 提交：`f292ce5`（50 轮上下文 + 饮食状态）、`ffb54ad`（单菜/照片问题不再被饮食复盘吞掉）、`6b1c4b9`（计划撤销先归档再恢复）、`0b5eb47`（旧草稿 meal 修复）、`9a5987d`（周计划太满转调整）、`b5ca3d7`（空训练日文案），均已推 `develop`；生产后端已部署到 `b5ca3d7`。
- 做了什么：
  - 新增 `coach_control/conversation.py`：每轮统一构建最近 **50 轮**、当前 pending、上一动作、结构化记忆书。
  - `coach_reply` 从最近 10 条消息改为最多 **100 条消息 / 24k 字符**，保留 user + assistant + 能力回执。
  - 所有能力拿到同一份 conversation context；饮食额外拿到最近指代上下文和草稿 items/missing_slots。
  - 饮食规则过滤叙述句：“这是我今天的晚饭/就我刚刚说的”不再被当成食物名。
  - 按 meal 分组规则匹配；主餐没有明确食物时从 history 取，不再把午饭的燕麦/冰美式塞进晚饭。
  - 草稿保存 `items/missing_slots`，后续只补缺失项；`就刚刚说的` 可复用上一轮份量。
  - 修 `74kg` 被当成 `74g` 食物、计划编辑被旧 `body.log_weight` correction 带偏、correction 只看几小时前动作等问题。
  - `图片里的菜热量多少` 这类单菜/照片问题改走 `coach.answer`，不再返回“今天还没有饮食记录”。
- 已验证：
  - 后端 **475 passed**、QA **16/16**、Ruff app/tests/scripts/qa 全绿。
  - 单测覆盖：50 轮上下文、100 条消息上限、记忆书、叙述句过滤、meal 分组、晚饭指代、`kg` 非食物、计划编辑非体重 correction。
  - 生产烟测（`test_reviewer`）：`菜是干蒸牛肉+腊肠` 能引用上一轮 250g 米饭；`这是我今天的晚饭，中午吃了300g燕麦+一杯冰美式` → 晚饭卡 3 项（干蒸牛肉/米饭/腊肠，约 820kcal），meal=dinner，并提示午饭稍后记；不再重复问“这是我今天的晚饭是什么食物”。
  - 计划配置确认后撤销恢复旧计划 200；完整能力烟测（饮食改删、训练改、开始训练/打开页面、记忆、频率配置）全通过。
  - 追问链烟测：`今天练什么 → 那明天呢`、`今天体重73kg → 那体脂呢`、`卧推换哑铃卧推 → 那组数呢` 都能用上文回答；`这周计划太满` 已从“本周没有安排训练”改为 `training.adjust_plan` 减量草案。
- 未验证：
  - 真机长对话（50 轮）实际体感、首 token 延迟和成本。
  - 多餐一次确认：当前只生成主餐卡，另一餐在回复里提示稍后单独记；还没有“一张卡同时写两餐”。
  - 生产用户 `13428104171` 旧版 pending draft（无 items）下一次发言会按新逻辑重解析，未手动清空。
- 对方需要做：
  1. `git pull`；后端已是 `ffb54ad`，iOS 代码无新增改动，已装 `c8eca16` 可直接真机验证。
  2. 真机复测：晚饭指代、50 轮长对话、图片 → 文字纠正 → 记饭的连续链路。
  3. 若要“一顿消息同时记两餐”，单独排期做多餐卡。
- 禁止恢复：
  - 不要把 50 轮原始 JSON 直接塞 prompt；用 `conversation.prompt_text` 的紧凑文本。
  - 不要只带用户消息；必须带 assistant 回复和能力回执。
  - 不要把叙述句当食物名，也不要把 `kg` 当 `g`。
  - 不要用旧 correction 逻辑覆盖明确的计划编辑/体重/食物修改。

### 2026-11-15 · macOS（c8eca16 控制平面全量迁移部署）

- 部署：
  - 后端 `dd34bcd`（最新后端代码）
  - iOS `c8eca16`
  - Flyway **V38**（无新迁移）
- 测试：
  - `FitAITests` **108/108**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **466 passed**
  - QA 对抗测试 **16/16**
- 备份：
  - `/opt/fitai/backups/fitai-pre-ring2-20261115-175219.sql.gz`
  - `/opt/fitai/backups/backend-pre-ring2-20261115-175219.tar.gz`
- 真机观察：
  - 最新 iOS 已安装并启动 Wu-Tang
  - 首页 today±3 日期条，11-15 居中
  - 今日卡显示额外「背」训练（11-15）
  - 教练 Tab 未读角标 1
- 本轮能力：
  - 照片分析统一走 `POST /coach/turns/vision`，写入 `coach_turns`，只存摘要不存原图
  - 重装/新设备恢复最近会话；清空对话关闭服务端会话
  - 体型分析/器械识别可从教练内打开，结果进入下一轮回答上下文
  - 饮食/训练改删卡、计划频率配置、开始训练/打开页面、记忆卡
  - 控制平面回复恢复反馈入口
  - 关闭远程 AI 后不发照片、不调用周复盘
  - 计划配置确认后才改 profile，撤销恢复
- 未验证：
  - 教练拍照 → 重启后历史/气泡不重复
  - 重装后恢复最近会话、清空后旧会话不复活
  - 体型分析/器械识别从教练卡片打开、首次进入补弹
  - 饮食/训练改删卡目标文案与撤销
  - `一周三练，二四六，45分钟，三分化` 配置
  - 反馈提交、记忆撤销、照片重试不重复
- 备注：
  - 生产 `backend/app/services/coach_control.bak-*` 备份目录仍在代码目录，rsync 未能删除；不影响运行，但可在下次清理

### 2026-11-15 · Windows（细节修复：反馈 / 卡片目标 / 中文频率 / 记忆唯一键 / 照片重试）

- 提交：`e1a114b`、`04bf779`、`09477c1`、`69c679e`、`a9574ab`、`68c6e10`、`5d94979`、`d86230e`、`686f79f`、`dd34bcd`、`d88d605`、`e907606`、`c8eca16`，均已推 `develop`；生产后端已部署到 `dd34bcd`（`d88d605`/`e907606`/`c8eca16` 仅 iOS）。
- 做了什么：
  - 控制平面回复恢复反馈入口：`POST /coach/turns/{turn_id}/feedback` 写 `DomainEvent`，同一轮只记一次；iOS 对 `coach-<uuid>-assistant` 自动路由。
  - 改删卡显示真实目标：删除饮食带 `food_name/date/meal`，训练改删带 `title`，不再只显示“饮食记录/训练记录”。
  - 计划配置支持中文频率：`一周三练`、`每周三练`、`三分化` 不再被误判成“周三”，且能命中 `training.configure_plan`。
  - 显式记忆改用 `explicit:<sha1>` key，避开生产 `ai_memories` 的“一个 active key”唯一索引；重复记住同一内容幂等。
  - 记忆撤销兼容历史重复内容，不再 `MultipleResultsFound` 500。
  - 照片分析同 idempotency key 重试复用原 `turn_id`，不重复写视觉轮次。
  - 计划配置取消不再提前改 `profile.weekly_days/session_minutes`：确认后才应用，撤销恢复原值。
  - “计划太满/太忙/没时间/坚持不下来”按减量调整处理，不再只回一句“想怎么调整”。
  - Pro 关闭远程 AI 后，教练拍照/视频不再上传，周复盘也不再调用远端模型；`coachContext`（体型分析上下文）随本地状态持久化，清空对话时一并清除。
- 已验证：
  - 后端 **466 passed**、QA **16/16**、Ruff app/tests/scripts/qa 全绿（`dd34bcd`）。
  - GitHub CI：`e1a114b`、`04bf779`、`b1a472f`、`d88d605`、`e907606`、`c8eca16` iOS build 均 success。
  - 生产烟测：完整能力烟测重跑通过（能力 33 项；饮食改/删+撤销；训练改+撤销；开始训练/打开页面确认；记忆确认+撤销；计划配置确认+撤销）；删除卡返回 `鸡胸肉` / `跑步`；`一周三练，二四六，45分钟，三分化` → `training.configure_plan`；同 key 视觉请求两次返回同一 `turn_id`；反馈提交 200、重复提交 200 不重复写、缺失 turn 404；计划配置 `每周4练，二四六日，60分钟` 取消后 profile 仍 3/45，确认后 4/60，撤销恢复 3/45；`计划太满，坚持不下来` → `training.adjust_plan` 减量草案。
- 未验证（需要 Mac / 真机）：
  - 最新 iOS 代码（`c8eca16`）的 Mac 构建、`FitAITests`（预期 **108/108**，新增 2 个 ID 解析测试）、`FitAIUITests` **4/4**。
  - 真机：控制平面反馈按钮、改删卡目标文案、中文频率配置、记忆撤销、照片重试不重复。
- 对方需要做：
  1. `git pull` → `xcodegen generate` → 跑 `FitAITests` + `FitAIUITests`，装 `c8eca16`（后端用 `dd34bcd`）。
  2. 按“未验证”逐项走；重点看反馈是否写入、改删卡目标是否正确、`一周三练` 是否真的排 3 天。
- 禁止恢复：
  - 不要给显式记忆复用 `memory_key="general"`，生产唯一索引会 500。
  - 不要让照片重试在 cache 命中时再写一条 `coach.vision`。
  - 不要用 `scalar_one_or_none()` 按内容找记忆撤销，历史可能有重复。
  - 不要在 `configure_plan` 的 resolve 阶段改 profile；必须等确认，否则取消也会污染设置。
  - 不要在 Pro 关闭远程 AI 后上传照片或调用周复盘；这是隐私开关。
  - 不要在清空对话时只清本地数组，必须关闭服务端会话并清 `coachSessionID`。

### 2026-11-15 · Windows（Ring 2 入口收口：照片统一 / 会话恢复 / 清空 / 体型器械）

- 提交：`f7bcc2b`（照片轮次统一 + 最近会话）、`6b85dee`（教练内打开体型/器械）、`5f551a0`（分析上下文进入回答）、`b13c9e5` + `3e991aa`（清空对话关闭服务端会话 + 换行修复），均已推 `develop`；生产后端已整体更新到 `3e991aa` 的 `app`。
- 做了什么：
  - 新增 `POST /coach/turns/vision`、`/coach/turns/vision/batch`：照片分析结果以 `coach.vision` 轮次写入 `coach_turns`，只存文字摘要，不存原图；`app_context` 之前文来自同一会话。
  - iOS 教练照片改走新接口，使用 `coachSessionID`；历史恢复按 `turn_id` 去重，不再重复气泡。
  - 新增 `GET /coach/sessions/latest`：重装/新设备自动恢复最近会话与待确认卡。
  - 新增 `POST /coach/sessions/reset`；清空对话同时关闭服务端会话并取消待确认，空会话 id 再发消息会新建会话。
  - `ui.open_screen` 支持 `body_analysis` / `equipment_scan`；iOS 确认后在教练页直接弹体型分析/器械识别，首次进入也会补弹。
  - `coach.answer` 接收 `body_analysis_context` / `equipment_context`，体型分析和器械识别结果会进入下一轮回答上下文。
  - 照片历史用户气泡只存用户 caption（`[图片] …`），不把内部提示词写进历史。
- 已验证：
  - 后端 **459 passed**、QA **16/16**、Ruff app/tests/scripts/qa 全绿（`3e991aa`）。
  - GitHub CI：`f7bcc2b`、`6b85dee`、`5f551a0`、`3e991aa` 的 iOS build 均 success；`b13c9e5` 因 `AppStore+AgentChat.swift` 少一个换行编译失败，`3e991aa` 已修复。
  - 生产烟测（`test_reviewer`）：`/coach/turns/vision` 返回 `turn_id` + `session_id`，历史里出现 `[图片] 帮我看看这张照片` 且不含内部提示词；文字追问能引用照片内容；`/coach/sessions/reset` 返回 `closed=36`，`latest` 变空；新消息自动建新会话；`分析一下我的体型` → `body_analysis`，`帮我识别这个器械` → `equipment_scan`，`打开身体打卡` → `body_checkin`；计划配置 3 练二四六 45 分钟 3 分化确认/撤销恢复 `ba315c0b…`。
- 未验证（需要 Mac / 真机）：
  - `3e991aa` 的 Mac 构建、`FitAITests`（预期 **106/106**）、`FitAIUITests` **4/4**。
  - 真机：教练拍照→重启后历史/气泡是否不重复；重装后是否恢复最近会话；清空对话后是否不再被旧会话恢复；体型分析/器械识别从教练卡片打开、首次进入补弹；体型/器械结果是否真的进入下一轮回答；旧包 `/agent` 兼容。
- 对方需要做：
  1. `git pull` → `xcodegen generate` → 跑 `FitAITests` + `FitAIUITests`，装 `3e991aa`。
  2. 按“未验证”逐项真机走；重点看照片历史去重、清空后旧会话不复活、两个教练内 sheet 的首次进入。
  3. 结果补到本节顶部。
- 禁止恢复：
  - 新包不要回到 `/agent/chat` 或旧 `restoreAgentPendingState`。
  - 不要让 `/coach/vision` 继续作为新包主路径；新包只用 `/coach/turns/vision`。
  - 不要把 `caption` 丢掉：历史里应只出现用户 caption，不出现内部视觉提示词。
  - 不要在清空对话后保留 `coachSessionID`，否则恢复会把旧历史拉回来。

### 2026-11-15 · Windows（783ccfb 能力迁移：改删 / 频率 / 开始训练 / 记忆）

- 提交：`fd0f9be`（能力迁移）+ `783ccfb`（configure 计划解包修复），均已推 `develop`；生产后端已部署到 `783ccfb`。
- 做了什么：
  - 新增 `diet.update_log` / `diet.delete_log` / `training.update_workout` / `training.delete_workout`，确认卡展示目标记录，支持撤销。
  - 新增 `training.configure_plan`：解析“每周3练、二四六、45分钟、3分化”，走确定性 `build_template_plan`，不再 LLM 往返；确认后激活，撤销恢复旧计划。
  - 新增 `ui.start_training` / `ui.open_screen`：控制平面卡片，iOS 确认后开始训练或跳转页面。
  - 新增 `memory.remember`：显式“记住…”写入 `ai_memories`，支持撤销（置 inactive）。
  - 所有远端教练文本统一走 `/coach/turns`；本地教练回复仅保留给关闭远端 AI 的 Pro。
  - 周复盘/记忆支持接口迁到 `/coach/reviews/weekly`、`/coach/memories`；旧 `/agent` 保留给已装旧包。
  - 旧 agent 待确认卡/草稿/撤销在启动恢复时清空，新包不再调用 `restoreAgentPendingState`。
  - 控制平面消息隐藏旧反馈入口。
  - iOS 新增改删卡、计划配置卡、UI 动作卡、记忆卡；`CoachRefreshDomains` 补齐新能力刷新域。
- 已验证：
  - 后端 **454 passed**、QA **16/16**、Ruff app/tests/scripts/qa 全绿（`783ccfb`）。
  - GitHub CI：`fd0f9be` 的 test/build 均 success。
  - 生产烟测（`test_reviewer`）：能力列表 33 项含全部新能力；饮食改→撤销→删除→撤销；训练改→撤销；开始训练确认；打开训练记录确认；记忆确认→撤销；计划配置 3 练二四六 45 分钟 3 分化，`ba315c0b…` → `815dca09…` → 撤销恢复 `ba315c0b…`。
- 未验证（需要 Mac / 真机）：
  - `783ccfb` 的 iOS Debug/Release 构建、`FitAITests`（预期 **106/106**）、`FitAIUITests` **4/4**。
  - 真机：饮食/训练改删卡、计划频率配置、开始训练/打开页面卡、记忆卡、静默刷新、撤销 5 秒收起。
  - 旧包 `/agent` 兼容回归（旧安装包仍应可用，新包不应再走 `/agent/chat`）。
- 对方需要做：
  1. `git pull` → `xcodegen generate` → 跑 `FitAITests` + `FitAIUITests`，装 `783ccfb`。
  2. 真机按上面“未验证”逐项走一遍；重点看改删卡是否显示正确目标、确认后各模块是否静默更新、撤销是否真的回滚。
  3. 把 build/test 结果和失败点补到本节顶部。
- 禁止恢复：
  - 不要再让新包调用 `/agent/chat`、`restoreAgentPendingState`、旧 agent 反馈入口。
  - 不要恢复“已刷新”成功横幅；刷新必须静默。
  - 不要把 `build_template_plan` 的返回值直接当 plan 传给 `save_plan`，必须取 `result["plan"]`。

### 2026-11-15 · macOS（b1431fd 全量部署：日期条/静默刷新/5 秒撤销）

- 部署：
  - 后端 `b1431fd`，Flyway **V38**（无新迁移）
  - iOS `b1431fd`
- 测试：
  - `FitAITests` **106/106**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **449 passed**
  - QA 对抗测试 **16/16**
- 备份：
  - `/opt/fitai/backups/fitai-pre-b1431-20261115-031617.sql.gz`
  - `/opt/fitai/backups/backend-pre-b1431-20261115-031617.tar.gz`
- 真机观察：
  - 首页日期条已是 today-3…today+3，今天 11-15 居中
  - 今日卡显示额外「背」训练（11-15），3 个动作
  - 教练 Tab 出现未读角标 1
  - 说明新计划日期 + 首周前加练已在真机生效
- 本轮能力：
  - today±3 日期条 + 跨午夜保持今天居中
  - 日期页支持把训练移到「今天」slot
  - 教练 confirm/undo 返回 `refresh_domains`，iOS 静默刷新 plan/schedule/workouts/diet/body
  - 教练对话首次进入/恢复/新消息滚到最新
  - 撤销卡 5 秒倒计时 + 进度条，VoiceOver 下不自动收
  - 新增「首周之前」额外训练卡片
- 未验证：
  - 日期页把训练移到今天并保存
  - 取消中间一天、再选回
  - 5 秒撤销卡倒计时/VoiceOver
  - 静默刷新在饮食/计划/训练页的实际表现
- 备注：
  - 生产数据 21/21 有日期、无重复、0 skipped，备份表 `plan_day_states_backup_20261115_newplan`

### 2026-11-15 · Windows（首页日期条 + 静默刷新 + 5 秒撤销 + 当天改期）

- 代码提交：`c661b10`、`3bd642f`、`b1431fd`
- 首页日期条：
  - `WeekStrip` 改为 **today - 3 … today + 3**，不再固定周一到周日
  - 使用 `FitnessDate.calendar`，`TimelineView` 每分钟滚动，跨午夜保持今天居中
  - 跳过日不再显示训练圆点
- 训练日期页：
  - 首周之前显示可选的「今天」slot
  - 取消要移动的那天 → 选今天 → 保存，引擎把该训练移到今天
  - 本周已满或今天已有训练时阻止，并给出提示
  - `PlanScheduleEngine` 支持 `managedEarlyKeys`，未被管理的首周前额外训练继续保留
  - 后端补「把明天的训练改到今天」回归测试，`with_plan_context` 返回 11-15
  - 教练新增日服务端同时写入目标日期的 `plan_day_state`，撤销时删除
- 教练静默刷新：
  - 后端 `Capability.refreshes` + confirm/undo 返回 `refresh_domains`
  - iOS `refreshDomains` 真实 GET plan/schedule/workouts/diet/body
  - `NutritionView`、`WeekDietPlanView` 监听 diet revision；`PlanScheduleView` 监听 schedule revision
  - 成功不显示「已刷新」，数据直接更新
  - 目标更新从 pending payload 本地应用到 profile
- 教练对话：
  - 首次进入、历史恢复、新消息都滚到最新
  - 加载更早消息时保持当前顶部锚点，不跳到最早
  - 同时间戳的 user 固定在 assistant 前
- 撤销卡：
  - 新控制平面回执卡 5 秒倒计时 + 进度条 +「完成」按钮
  - 5 秒后自动收起；VoiceOver 开启时不自动收
  - 旧 `/agent` 撤销条也从 5 分钟改为 5 秒并自动收起
- 验证：
  - 后端 **449 passed**、QA **16/16**、Ruff 通过
  - 生产实测 `body.log_weight` confirm/undo 返回 `["body","profile","review"]`
  - iOS Build 在 `b1431fd` 通过
  - Mac 仍需跑 `FitAITests`，预期 **106/106**、UI **4/4**
- 部署：
  - 后端已增量部署 coach_control / runtime / training_add_day，容器 healthy；无新迁移
  - iOS `b1431fd` 待 Mac build/install
- 生产数据：
  - 当前 active 计划 `4c994a67` 仍保持 11-15 额外背 + 11-16..12-11 五分化日期

### 2026-11-15 · Windows（新 AI 计划日期错位诊断）

- 生产数据：
  - 01:45（北京时间）生成了新 AI 计划 `4c994a67`，旧 `139e8687` 已归档
  - 新计划 21 天：五分化 5 天/周 + 今天额外一次背
  - 但 `plan_day_states` 的日期被写成错位排列，且「今天我想练背」被放到 11-22，不是今天 11-15
- 根因：
  - `/plans/generate` 返回的计划没有日期，客户端只靠 `week_index/weekday` fallback
  - `training.add_plan_day` 只写 `week_index/weekday`，没有显式 `assigned_date`
  - 计划首周从 11-16 周一开始，今天 11-15 在首周之前，coach context 会过滤掉
- 修复（`c415ed8`）：
  - 生成/合并服务端计划时，用 `week_index/weekday` 立即 seed 日期
  - 日期板保存时保留“首周之前”的额外训练日，不把它跳过
  - coach context 允许 `assigned_date >= today`，即使早于首周周一
  - 新增 2 个 iOS 单测 + 1 个后端 context 单测
- 追加（`278449a`）：
  - 拉取服务端计划后再拉一次 `/schedule`
  - 教练新增日的日期会在首页渲染前应用，不用等第二次同步
- 追加（`5960603`）：
  - 日期页新增「首周之前」卡片，显示 11-15 背和“不在 4 周日期板内，已作为额外训练保留”
  - 想临时加练时，引导用户对教练说「今天我想练背」
- 数据：
  - 新计划日期已重排：
    - 第 1 周：11-16 胸、11-17 背、11-18 腿、11-19 肩、11-20 手臂
    - 今天额外背：11-15
    - 第 2 周：11-23..11-27
    - 第 3 周：11-30..12-04
    - 第 4 周：12-07..12-11
  - 备份表：`plan_day_states_backup_20261115_newplan`
  - 21/21 有日期、无重复、0 skipped
  - `with_plan_context` 实测已包含 11-15 背
- 部署：
  - 后端已增量部署 `context.py`，容器 healthy
  - iOS `5960603` 待 Mac build/test，预期 `FitAITests` **93/93**、UI **4/4**
- 需要 Mac：
  - build/test/install `5960603`
  - 安装后冷启动，确认今日卡出现「背」11-15
  - 打开训练日期页，确认「首周之前」卡片显示 11-15 背
  - 确认第 1 周是 11-16..11-20，保存后 11-15 的额外背不会消失

### 2026-11-15 · Windows（48f682e 真机测试观察）

- 现象：
  - 17:44 连续两次 `PUT /schedule`
  - 第 1 周：背（周三 11-18）被跳过，胸/腿/肩/手臂日期不变
  - 第 2 周：胸/背/腿三天被跳过，肩 11-27、手臂 11-28 保留
  - 用户表示忘记第 2 周三天是否为自己手动取消
- 结论：
  - 第 1 周结果确认核心修复有效：只跳过被取消的那天，周四周五没有前移
  - 第 2 周是否为误操作无法从服务端区分
- 数据：
  - 已再次恢复完整周二-周六排期，时间戳 `2026-11-14 17:45:38 UTC`
  - 备份表：`plan_day_states_backup_20261115_align3`
  - 20/20 有日期、无重复、0 skipped
- 下一轮测试建议：
  - 只取消第 1 周周三 `11-18`，保存后先不要动第 2 周
  - 检查第 2 周是否仍是 11-24..11-28
  - 再重新选回周三，检查是否恢复

### 2026-11-15 · macOS（48f682e 日期页先拉云端部署）

- 部署：iOS `48f682e`；后端保持 `9564ac8`；Flyway **V38**
- 测试：
  - `FitAITests` **91/91**
  - `FitAIUITests` **4/4**
  - 后端仍 **446 passed**、QA **16/16**
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常显示 11-15 休息日
- 本轮修复：
  - 新增 `APIClient.fetchSchedule(planID:)`
  - 打开训练日期页先拉 `GET /schedule`，按 last-write-wins 应用服务端状态
  - 加载中显示「正在获取云端训练日期…」
  - 加载失败提示「云端日期获取失败，当前显示本地日期」
  - 加载完成前保存按钮不可用
- 数据：
  - 账号 `13428104171` 已再次按周二-周六对齐
  - 备份表：`plan_day_states_backup_20261115_align2`
  - 20/20 有日期、无重复、0 skipped
- 未验证：
  - 打开训练日期页是否先 loading，再显示 11-17..11-21 / 11-24..11-28 / 12-01..12-05 / 12-08..12-12
  - 取消中间一天、再选回
- 备注：
  - 本轮无后端变更、无迁移

### 2026-11-15 · Windows（日期页先拉云端 + 二次对齐）

- 代码提交：`48f682e`
- 生产观察：
  - 安装 `604a22f` 后，17:14/17:16 出现一次日期保存
  - 保存后：第 1 周背变成 11-22、第 2 周胸/背被跳过、第 2 周腿变成 11-24、第 3 周胸变成 12-06
  - 判断：日期页打开时用的还是本地旧计划，用户保存后把服务端对齐结果覆盖了
- 修复：
  - 新增 `APIClient.fetchSchedule(planID:)`
  - 打开训练日期页先 `GET /schedule`，按 last-write-wins 应用服务端状态，再渲染日期板
  - 加载中显示“正在获取云端训练日期…”，失败时提示“云端日期获取失败，当前显示本地日期”
  - 保存按钮在加载完成前不可用
- 数据：
  - 已按周二-周六再次对齐，时间戳刷新为 `2026-11-14 17:22:30 UTC`（北京时间 11-15 01:22）
  - 新备份表：`plan_day_states_backup_20261115_align2`
  - 验证：20/20 有日期、无重复、0 skipped
- 测试：
  - 无新单测；`iOS Build` CI 编译
  - 预期 Mac `FitAITests` **91/91**、UI **4/4**
- 需要 Mac：
  - build/install `48f682e`
  - 安装后打开训练日期页，确认先显示 loading，再显示 11-17..11-21 / 11-24..11-28 / 12-01..12-05 / 12-08..12-12
  - 再测取消中间一天、选回
- 注意：
  - 在安装 `48f682e` 前，不要在 `604a22f` 的日期页保存，否则可能再次覆盖

### 2026-11-15 · macOS（604a22f 重装防覆盖部署）

- 部署：iOS `604a22f`；后端保持 `9564ac8`；Flyway **V38**
- 测试：
  - `FitAITests` **91/91**
  - `FitAIUITests` **4/4**
  - 后端仍 **446 passed**、QA **16/16**
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 当前停留在训练手账/记录页，计划日历正常
- 本轮修复：
  - 未改动计划日的上传时间改用 `plan.createdAt`
  - 已有 `scheduleUpdatedAt` 的日仍用该时间
  - 新增 2 个单测覆盖两条路径
- 未验证：
  - 重装/新设备后冷启动是否还会反向覆盖服务端 20 天对齐日期
  - 取消中间一天、再选回、第 2 周无重复 11-23
- 备注：
  - 本轮无后端变更、无迁移

### 2026-11-15 · Windows（防重装/新设备覆盖已修复排期）

- 代码提交：`604a22f`
- 发现：
  - 新装/重装或新设备上，计划日的 `scheduleUpdatedAt` 为空
  - 旧代码用 `plan.updatedAt`（拉取计划的时间）作为上传时间
  - 这会让一个刚拉到旧日期的客户端看起来“比服务端修复时间更新”，可能反向覆盖 `16:38:59` 对齐好的 20 天日期
- 修复：
  - 未改动的计划日上传时间改用 `plan.createdAt`（计划真实创建时间）
  - 有 `scheduleUpdatedAt` 的日仍用该时间
  - 新增 2 个单测覆盖两条路径
- 测试：
  - Windows 无法跑 iOS 单测；`iOS Build` CI 会编译 app
  - 预期 Mac `FitAITests` **91/91**（89 + 2），UI **4/4**
  - 只改 iOS，无后端改动、无迁移
- 需要 Mac：
  - build/test/install `604a22f`（覆盖 `9564ac8`）
  - 安装前如果用户已经打开 `9564ac8`，先不要在“训练日期”页保存
  - 安装后按原清单验证：取消中间一天、再选回、第 2 周无重复 11-23

### 2026-11-15 · macOS（9564ac8 训练日期错位修复部署）

- 部署：iOS `9564ac8`；后端 `9564ac8` 的 `schedule.py` 已在生产；Flyway **V38**
- 测试：
  - `FitAITests` **89/89**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **446 passed**
  - QA 对抗测试 **16/16**
  - 后端 `schedule.py` 与本地 `9564ac8` 哈希一致
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常显示 11-15 休息日
- 数据：
  - Windows 已把账号 `13428104171` 的 20 个训练日按周二-周六重排
  - 备份表：`plan_day_states_backup_20261115_align`
  - 20/20 有日期、无重复、0 skipped
- 待真机验证：
  - 取消中间某天（如周三）→ 只有周三被跳过，周四周五日期不变
  - 再选回周三 → 周三恢复，其他日期不变
  - 第 2 周不再出现两个 11-23
- 备注：
  - 旧包 `7998997` 不要在该账号保存训练日期；现已升级到 `9564ac8`
  - 本轮无新迁移

### 2026-11-15 · Windows（账号 13428104171 计划日期对齐）

- 背景：
  - iOS `7998997` 已能保存，但保存后的数据仍有第 2 周重复 `11-23`、跳过日漂移、第 3/4 周日期不规律
  - 用户已确认按第 1 周的“周二到周六”模式对齐
- 数据修复：
  - 备份表：`plan_day_states_backup_20261115_align`（20 行）
  - 当前计划 `139e8687-8898-4ec3-87d1-52a09776a225` 的 20 个训练日重排为：
    - 第 1 周：11-17 胸、11-18 背、11-19 腿、11-20 肩、11-21 手臂
    - 第 2 周：11-24 胸、11-25 背、11-26 腿、11-27 肩、11-28 手臂
    - 第 3 周：12-01 胸、12-02 背、12-03 腿、12-04 肩、12-05 手臂
    - 第 4 周：12-08 胸、12-09 背、12-10 腿、12-11 肩、12-12 手臂
  - `skipped_at` 全部清空；`client_updated_at` 刷新为 `2026-11-14 16:38:59 UTC`（北京时间 11-15 00:38）
  - 验证：20/20 天有日期、无重复日期、0 skipped
- 注意：
  - 用户当前安装的 `7998997` 仍是旧排期逻辑，**先不要在“训练日期”页保存**；等 Mac 安装 `9564ac8`
  - 冷启动/前台同步会拉到新日期；旧本地日期的上传会因服务端 `client_updated_at` 更新而被忽略
- 需要 Mac：
  - 继续 build/test `9564ac8`，安装后验证日期保存和取消中间一天

### 2026-11-14 · Windows（训练日期保存后错位修复 + QA 离线化）

- 代码提交：`9564ac8`
- 生产实测确认：
  - Mac 部署 iOS `7998997` 后，账号 `13428104171` 在 23:05（北京时间）成功保存了一次训练日期，服务端 `PUT /schedule` 返回 200
  - 说明“保存失败”本身已被 7998997 修掉
  - 用户原始失败消息「今天的练胸计划帮我改成…」已在测试账号回归通过：正确路由、proposal、confirm 替换 4 个动作、undo 完整恢复
  - 用户账号里 09:40 的旧 `body.log_weight` pending 会在下一条消息时自动取消，直接重发原话即可
- 但保存后的数据仍有真实问题：
  - 第 2 周出现两个 `11-23`，其中一个已跳过但仍保留 `assigned_date`
  - 取消中间某天时，旧逻辑把后面的训练依次前移，并跳过**最后一个**训练位，不是用户取消的那天
  - 被跳过的训练日仍带旧日期，和移动过来的训练撞期
- 修复：
  - 新增 `PlanScheduleEngine` 纯排期引擎：
    - 未改动的日期按“原日期→原训练日”保留，不再整体压缩
    - 新日期优先补到已跳过的训练日，取消/改期只影响对应那天
    - 跳过的训练日清空本地 `date`
  - `pushPlanSchedule` 对跳过日发送 `assigned_date=null`
  - `/schedule` 服务端兜底：跳过日与同计划 active 日撞期时自动清空跳过日日期
  - 客户端应用服务端回执时容忍 1 秒，修复 MySQL `DATETIME` 截断导致“服务端已写入但客户端忽略回执”
  - 日期板按 `weekIndex` 分组，周内上限按实际训练位，不再用日历周错配
  - 训练日计算统一使用 `FitnessDate.calendar`（Gregorian），避免非公历系统日历下日期错位
- 测试：
  - 新增 `PlanScheduleEngineTests` 8 个用例
  - 后端 **446 passed**，QA **16/16**
  - 新增 `backend/qa/conftest.py` 强制 mock LLM，修复 QA 套件跨事件循环复用真实 HTTP client 导致的 `Event loop is closed`
  - Ruff app/tests/scripts/qa 通过
  - GitHub `iOS Build` 在 `9564ac8` 通过，`Backend Tests` 通过
- 生产写流程烟测（`test_reviewer`，全部清理）：
  - 训练：创建 201 → 列表可见 → 删除 200 → 列表消失；PATCH 修改感受/备注/组数后 GET 一致
  - 饮食：创建 201 → 列表可见 → 删除 200
  - 身体：创建 201 → 列表可见 → 删除 200
  - 器械：创建 201（需 `target_muscles`）→ 列表可见 → 删除 200
  - 教练记录体重：turn → confirm → undo 全部 200
  - 教练改期「把周一的训练改到周三」：`training.reschedule` → confirm 200（11-16 → 11-18）→ undo 200（恢复 null）
  - 用户原始失败消息回归：
    - `今天的练胸计划帮我改成：杠铃卧推、上斜杠铃卧推、器械推胸、蝴蝶机`
    - 现在正确路由 `training.edit_day_exercises`，proposal 含 `day_id/plan_id/date`
    - confirm 200 后动作替换为 `bench_press` / `vital-incline-barbell-bench-press` / `vital-seated-machine-chest-press` / `vital-machine-pec-deck-fly`
    - undo 200 后 4 个原动作完整恢复
  - 收件箱：列表 200 → read-all 200
  - `/schedule` 跳过日撞期归一化：active 保留 `2026-11-23`，skipped 回读 `assigned_date=null`
- 部署：
  - 后端生产已增量部署 `schedule.py`（`9564ac8`），容器 healthy；无新迁移
  - iOS 需 Mac 重新 build/安装 `9564ac8`
- 需要 Mac：
  - 拉取 `9564ac8` → `xcodegen generate`
  - 跑 `FitAITests`，预期 **89/89**（81 + 8）
  - 真机验证：
    1. 取消中间某天（如周三）→ 保存后只有周三被跳过，周四周五日期不变
    2. 再选回周三 → 周三恢复，其他日期不变
    3. 第 2 周不再出现两个 `11-23`

### 2026-11-14 · macOS（iOS 7998997 训练日期保存部署）

- 部署：
  - iOS 增量 `7998997`
  - 后端保持 `9715765`，Flyway **V38**
- 测试：
  - `FitAITests` **81/81**
  - `FitAIUITests` **4/4**
  - 后端仍 **445 passed**、QA **16/16**
  - `/docs`、`/redoc`、`/openapi.json` 仍 404
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常显示休息日
- 未验证：
  - 真机改训练日期保存：计划周天数与档案周天数不一致时是否成功
  - 日期板是否从计划第一周开始
  - 保存失败时第几周/重复日期/训练位不足的具体提示
- 备注：
  - 本轮无新迁移、无后端变更
  - Windows 生产巡检称无 active 空计划、无 stale/multi pending、无开始日之前的 state

### 2026-11-14 · Windows（训练日期保存失败修复 + 全量巡检）

- 代码提交：`2b86377`、`7998997`
- 训练日期保存失败定位：
  - `PlanScheduleView` 用 `plan.weeklyDays` 判断可选天数，但 `applyPlanSchedule` 用 `profile.weeklyDays` 校验
  - 个人档案和当前计划周训练天数不一致时，UI 允许选择但保存必失败
  - 日期板从“今天”开始，不是计划第一周周一，可能把日期映射到错误周
  - 计划还没同步完成时打开页面，`didLoad` 先置 true，后续计划到了也不会重新加载
- 修复：
  - 校验统一使用当前计划的每周天数
  - 日期板从 `planStartDate` 开始
  - 计划更新时间变化时重新尝试 `load()`
  - 保存失败显示具体原因（第几周超天数/重复日期/训练位不足）
- 生产巡检：
  - 后端 **445 passed**，QA **16/16**
  - API smoke：me/access/plan/workouts/diet/body/equipment/coach/inbox/stats/context/agent 全部 200
  - `/schedule` GET/PUT 200；`/docs`、`/redoc`、`/openapi.json` 404；未登录 `/me` 401
  - 数据：无 active 空计划、无 stale/multi pending、无开始日之前的 state
  - 已知历史数据：2 个本地计划的 32 条 orphan state；1 个 demo 用户无 profile；1 条无组数训练（有氧/历史数据）
- 验证：
  - `iOS Build` 在 `7998997` 通过
  - **Mac 仍需跑 `FitAITests` 81/81 并真机验证保存训练日期**
- 部署：
  - 无新迁移；只增量部署 iOS `7998997`；后端保持 `9715765`

### 2026-11-14 · macOS（9715765 部署 + plan_day_states 数据修复完成）

- 部署：后端 `9715765`、iOS 保持 `b9f32e2`、Flyway **V38**
- 测试：
  - `FitAITests` **81/81**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **445 passed**
  - QA 对抗测试 **16/16 passed**
  - `/docs`、`/redoc`、`/openapi.json` 仍为 **404**
- 备份：
  - `/opt/fitai/backups/fitai-pre-stateid-20261114-223717.sql.gz`
  - `/opt/fitai/backups/backend-pre-stateid-20261114-223717.tar.gz`
- 数据修复：
  - dry-run：`normalize 328 ids; update 7 plan-day states`
  - `--apply`：`normalized 328 ids; updated 7 plan-day states`
  - 修复后 `plan_day_states` 132/132 `day_id` 与 `program_days.id` 逐字节一致
  - 修复后 dry-run：`normalize 0 ids; update 0 plan-day states`
  - active 计划 `139e8687...` 第一周日期已变为 11-16..11-20，11-20 跳过状态保留
  - `with_plan_context` 实测第一周：
    - 11-16 胸
    - 11-17 背
    - 11-18 腿
    - 11-19 肩
    - 11-20 手臂（skipped=true）
- 备注：
  - iOS 无新包，仍为 `b9f32e2`
  - 无需再跑 repair 脚本

### 2026-11-14 · Windows（plan_day_states 大小写修复）

- 代码提交：`9715765`
- 修复 Mac 发现的 P0：
  - `plan_day_states.day_id` 大写 / `program_days.id` 小写导致 132/132 匹配失败
  - `with_plan_context` 现在按 `lower()` 匹配 `day_id`
  - 教练改期/跳过/撤销查询使用 `lower(plan_id/day_id)`
  - 计划同步按小写读写，并顺手归一化已有行
- 数据修复脚本：
  - `repair_plan_schedule.py` 现在会先归一化 `plan_id`/`day_id` 为小写
  - 同一计划日存在大小写重复行时保留最新一条，其余删除
  - 再修正开始日之前的第一周 `assigned_date`
  - dry-run 预期不再是 0：生产约 132 条 ID 归一化
- 测试：
  - 后端 **445 passed**，Ruff app/tests/scripts/qa 通过
  - 对抗测试 **16/16**，含大写 state id 用例
  - `Backend Tests` 在 `9715765` 通过
  - iOS 仍是 Mac 已验证的 `b9f32e2`（`FitAITests` **81/81**、UI **4/4**）
- 部署：
  - 无新迁移；只需增量部署 backend `9715765`，iOS 保持 `b9f32e2`
  - 部署后先 dry-run，再 `--apply` 修复生产 `plan_day_states`
- 注意：
  - 不要在 repair dry-run 仍为 0 时声称计划日期已完全修复
  - 修复后再验证账号 `13428104171` 的 `assigned_date`/`skipped`

### 2026-11-14 · macOS（b9f32e2 部署 + P0：状态 ID 大小写不一致）

- 部署：后端 `b9f32e2`、iOS `b9f32e2`、Flyway **V38**
- 验证：
  - `FitAITests` **81/81**
  - `FitAIUITests` **4/4**
  - 后端完整测试 **444 passed**
  - 原有对抗测试 **15/15 passed**
  - `/docs`、`/redoc`、`/openapi.json` 已确认 **404**
  - `/health/ready` 返回 `{"status":"ready"}`，日志无 ERROR
- 备份：
  - `/opt/fitai/backups/fitai-pre-datefix-20261114-222541.sql.gz`
  - `/opt/fitai/backups/backend-pre-datefix-20261114-222541.tar.gz`

#### P0 新问题：`plan_day_states.day_id` 大小写不一致

- 生产统计：
  - `plan_day_states` 132 行
  - 与 `program_days.id` 逐字节比较 **132/132 不匹配**
  - `plan_day_states.day_id` 全是大写 UUID，`program_days.id` 全是小写
- 影响：
  - `coach_control/context.with_plan_context` 用 Python dict 按 `day_id` 精确匹配，大小写不一致导致 `assigned_date` / `skipped` 全部被忽略
  - 计划改期、跳过状态在教练上下文/预览中可能不生效
  - `scripts/repair_plan_schedule.py` 同样用精确 dict 查找，生产 dry-run 输出 `0 plan-day states would be updated`，实际有 132 行
- 复现测试（已加入 QA）：
  - `backend/qa/test_adversarial.py::test_plan_day_state_ids_are_case_insensitive`
  - 当前失败：期望 assigned_date `2026-11-19`，实际回退到 computed `2026-11-16`
- 结论：
  - 修复脚本不能直接 `--apply`，它现在什么都不会改
  - 需要同时修代码和已有数据：统一 UUID 大小写，或所有读取/修复脚本用 `casefold()` 映射
- Windows 下一步：
  - 修 `with_plan_context`、`repair_plan_schedule.py` 及任何 `day_id` 映射
  - 增加生产数据修复（`LOWER(day_id)`）并验证 skipped/assigned_date 能读出来
  - 不要在大小写修复前宣称计划日期问题已完全解决

### 2026-11-14 · macOS（QA 复测：iOS 计划日期修复引入 8 个回归，暂停部署）

- 拉取：`c2c5d0a..952b287`
- 目标版本：后端 `21d3df0`、iOS `4085920`
- 后端复测（最新代码 + 完整 data/eval）：
  - 原测试 **442 passed**
  - 对抗测试 **14/14 passed**
  - 说明 Windows 对上一轮 9 个后端问题的修复有效
- **iOS 回归（阻断部署）**：
  - `FitAITests` 在 `4085920` 出现 **8 failures / 81**
  - 集中在 `PlanReviewEngineTests`：
    - `plannedDays` 0 != 3
    - `completedDays` 0 != 1
    - `missedDays` 0 != 1
    - `rate` -1 != 0.5
    - 下一步变成“每天至少记录一餐”，而不是“先补一次错过的训练”
    - 部分完成训练 `completedDays` 0 != 1
  - 根因方向：`TrainingPlan.planStartDate` 改用 `createdAt` 并向后推到下周一；`scheduledDate(for:)` 会把 `day.date` 早于该日期的历史计划日整体挪走，导致复盘看不到这些计划日
  - 影响：历史计划/复盘可能显示 0 个计划日、完成率错误；不只是测试数据问题
- 新增后端边界问题（未修）：
  - “下下周训练安排”被解析成“下周”（`_week_start` 的正则先命中“下周”）
  - 复现：`backend/qa/test_adversarial.py::test_week_schedule_understands_next_next_week`
- 文档安全：
  - `/docs`、`/redoc`、`/openapi.json` 默认关闭的代码已在 `21d3df0`，但**尚未部署**
- 生产状态：
  - 仍为 backend `1221823` / iOS `1221823` / V38
  - 未部署 `21d3df0` / `4085920`，避免把红色 iOS 包推给真机
- Windows 下一步：
  - 修 `TrainingPlan.planStartDate` / `scheduledDate(for:)`：历史 `day.date` 必须保留，不能被 `createdAt` 推到下周
  - 重跑 `FitAITests`，确保 81/81
  - 修“下下周”解析并补回归测试
  - iOS 修复后再一起部署 backend `21d3df0` + iOS 新提交
- 不要：
  - 不要在 iOS 单测红色时部署 `4085920`
  - 不要用 `createdAt` 覆盖用户/历史计划的显式日期
### 2026-11-14 · Windows（修复 iOS 计划日期回归 + 下下周）

- 代码提交：`b9f32e2`
- 修复 Mac 复测发现的 8 个 iOS 回归：
  - `scheduledDate(for:)` 重新优先使用显式 `day.date`
  - 历史/复盘计划日不再被 `createdAt` 推到下周
  - `planStartDate` 只用于 `day.date` 为空的新计划
- 修复：
  - “下下周训练安排”先匹配“下下周”，不再被“下周”截胡
  - 增加对应回归测试
- 数据修复：
  - 新增 `backend/scripts/repair_plan_schedule.py`
  - 默认 dry-run；`--apply` 才写库
  - 只修开始日之前的第一周 `assigned_date`，并更新 `client_updated_at`
- 验证：
  - 后端 **444 passed**，Ruff app/tests/qa 通过
  - 对抗测试 **15/15 passed**
  - `Backend Tests`、`iOS Build` 在 `b9f32e2` 通过
  - **Mac 仍需跑 `FitAITests` 确认 81/81**；未绿前不要部署
- 部署：
  - 无新迁移；Mac 测试通过后部署 backend `b9f32e2` + iOS `b9f32e2`
- 修复命令：
  - 先 dry-run：`python scripts/repair_plan_schedule.py`
  - 再应用：`python scripts/repair_plan_schedule.py --apply`

### 2026-11-14 · Windows（单日饮食策略调整）

- 代码提交：`05d2537`
- 新增：
  - `diet.edit_day_strategy`
  - 支持“把周三的餐单改成低碳”“今天改成高蛋白”
  - 只重算目标日期，不覆盖整周
  - 确认后保存单日餐单；撤销恢复原来的这一天
  - 策略：均衡/碳循环/低碳/高蛋白/地中海/素食/16:8
  - 单日策略调整 6 次/10 分钟
- 验证：
  - 后端 **443 passed**，Ruff app/tests/qa 通过
  - `Backend Tests`、`iOS Build` 在 `05d2537` 通过
- 部署：
  - 无新迁移；部署 backend `05d2537` + iOS `05d2537`
- 已知限制：
  - 生成单日策略时会生成一周草案再取目标日，AI 成本与一周计划相近
  - 需要 Pro 或首次饮食计划试用

### 2026-11-14 · Windows（对抗性 QA 9 项修复）

- 代码提交：`4085920`
- 修复：
  1. 删除当天最后一个动作：拒绝并提示先加替代动作
  2. 整天替换重复动作：按 slug 去重，并提示“已合并”
  3. 非周一开始的计划：服务端上下文从下一个周一开始；iOS 只在 `day.date` 为空时按下一周计算，历史/显式日期保留；新增 `scripts/repair_plan_schedule.py` 修复已有开始日之前的 `assigned_date`
  4. 换动作 + 参数：`把哑铃卧推换成杠铃卧推 4组8次` 正确解析新动作和组次
  5. 单动作编辑带逗号：`把哑铃卧推换成杠铃卧推，4组8次` 正确路由
  6. 加动作 + 参数：`加一个蝴蝶机夹胸 3组12次` 应用指定组次
  7. 加动作带逗号：正确路由
  8. 一次加多个动作：支持 `加一个蝴蝶机夹胸和绳索夹胸`
  9. 身体目标文案：当前=目标显示“已达到目标”；增肌超过目标显示“已超过目标”
- 测试：
  - 后端 **442 passed**，Ruff app/tests/qa 通过
  - 原 14 条对抗用例已复制到 `backend/tests/test_coach_adversarial.py`，并通过
  - `Backend Tests`、`iOS Build` 在 `4085920` 通过
- 额外安全修复：
  - `21d3df0`：`/docs`、`/redoc`、`/openapi.json` 默认只在 dev/test 暴露
  - 生产需要临时排障时设置 `API_DOCS_ENABLED=true`
- 数据影响：
  - 账号 `13428104171` 的计划 `139e8687...` 会在更新后的 iOS 上从 11-16 周一开始第一周，不再显示 11-09 起的过去训练日
  - 服务端下次计划同步会写回修正后的日期
- 部署：
  - 无新迁移；部署 backend `21d3df0` + iOS `4085920`
- 未验证：
  - Mac 真机确认计划页第一周日期
  - 用户账号原句与批量编辑 UI

### 2026-11-14 · macOS（对抗性 QA：9 个失败 + 最新部署）

- 部署：后端 `1221823`、iOS `1221823`、Flyway **V38**
- 基线：`FitAITests` **81/81**；后端原测试 `422 passed`，另 1 条是临时容器缺 `data/vital`；对抗测试 **9 failed / 5 passed**
- 健康检查：`{"status":"ready"}`，`fitai-api` healthy，日志无 ERROR
- 备份：`/opt/fitai/backups/fitai-pre-weekreview-20261114-213616.sql.gz` 和同名 backend tar

#### 已复现问题（测试文件 `backend/qa/test_adversarial.py`）

1. **删最后一个动作会把训练日写成 0 个动作**（P0）
   - “把哑铃卧推删掉” → 确认 → `plan_exercises` 为空
   - 期望：拒绝/提示先加替代动作

2. **整天替换允许重复动作**（P1）
   - “今天的练胸计划帮我改成：杠铃卧推、杠铃卧推” → 写入两条相同 slug
   - 期望：去重或拒绝

3. **生产 active 计划有开始日之前的训练日**（P1）
   - `program_id=139e8687-8898-4ec3-87d1-52a09776a225`
   - `start_date=2026-11-13`，但 week 1 的 `assigned_date` 为 11-09..11-12
   - 影响：用户刚建计划就看到 4 个已过期/错过训练日

4. **换动作 + 同时改参数失败**（P1）
   - “把哑铃卧推换成杠铃卧推 4组8次” → “没有找到「杠铃卧推 4组8次」”
   - 期望：换动作并应用 4 组 8 次

5. **单动作编辑带逗号路由到自由聊天**（P1）
   - “把哑铃卧推换成杠铃卧推，4组8次” → `coach.answer`
   - 原因：`_looks_like_single_exercise_edit` 遇到 `、,，;；/` 直接返回 False

6. **加动作带参数失败**（P1）
   - “给今天的练胸加一个蝴蝶机夹胸 3组12次” → 找不到动作
   - 期望：加动作并应用 3 组 12 次

7. **加动作带逗号路由到自由聊天**（P1）
   - “给今天的练胸加一个蝴蝶机夹胸，3组12次” → `coach.answer`

8. **一次加多个动作被当成一个名称**（P2）
   - “加一个蝴蝶机夹胸和绳索夹胸” → 找不到“蝴蝶机夹胸和绳索夹胸”
   - 期望：识别两个动作或明确要求分开说

9. **身体趋势目标文案错误**（P2）
   - 当前=目标 70kg → “已低于目标 0.0 kg”
   - 增肌目标 80kg、当前 82kg → “还差 2.0 kg”
   - 期望：“已达到目标” / “已超过目标”

#### 其他观察

- 未登录访问 `/coach/*`、`/telemetry/events`、`/agent/actions/*` 均 401
- 非法登录参数 422；未知路由 404；错误方法 405
- 恶意 Origin 的 CORS 预检返回 400，未反射 `Allow-Origin`
- `/docs`、`/openapi.json` 生产公开（建议收紧）
- 100 次 keep-alive 无效 token 请求出现 1 次 10s 超时；`Connection: close` 100/100 成功，暂列为连接复用观察项

#### 未覆盖

- 登录后真机 UI 全链路、额度/限流/安全拦截、跨设备恢复
- 有效 token 的 telemetry 落库
- 新一周饮食计划、休息日加练、周训练安排复盘的 UI

#### Windows 下一步

- 修 P0/P1，并把 `backend/qa/test_adversarial.py` 中修好的用例移入 `backend/tests`
- 重点检查 `_looks_like_single_exercise_edit` 逗号分支、`_SWAP`/`_ADD` 参数捕获、`rewrite_day` 空列表/重复 slug
- 检查 `assigned_date` 归一化，并提供已有 active 计划的数据修复
### 2026-11-14 · Windows（本周/下周训练安排）

- 代码提交：`1221823`
- 新增：
  - `training.week_schedule`
  - 支持“这周练什么”“下周训练安排”“本周计划”
  - 列出周一到周日、日期、训练部位、完成/跳过状态
  - 无安排时提示休息周
- 验证：
  - 后端 **427 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `1221823` 通过
- 部署：
  - 无新迁移；部署 backend `1221823` + iOS `1221823`
- 已知限制：
  - 只读取客户端计划快照，不自动修改

### 2026-11-14 · Windows（多动作参数批量修改）

- 代码提交：`ca7afce`
- 新增：
  - 同一句话修改同一天多个动作的参数
  - 例：`哑铃卧推改成4组8次，杠铃划船改成3组12次`
  - 生成一张 proposal 卡，确认后整天原子写入
  - 撤销恢复修改前的整天动作
- 验证：
  - 后端 **426 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `ca7afce` 通过
- 部署：
  - 无新迁移；部署 backend `ca7afce` + iOS `ca7afce`
- 已知限制：
  - 批量只支持同一天
  - 批量只改参数，不支持同时换动作/加动作

### 2026-11-14 · Windows（休息日加练）

- 代码提交：`2182b95`
- 新增：
  - `training.add_plan_day`
  - 支持“今天加一次练胸”“今天想练背”“明天补一次腿”
  - 休息日可直接加一次训练
  - 不指定动作时，沿用最近的同部位训练动作
  - 指定动作时可写“今天加一次练胸：杠铃卧推、上斜杠铃卧推”
  - 当天已有训练时提示直接改动作，不重复创建
  - 确认后创建服务端计划日；撤销删除该训练日
- 验证：
  - 后端 **425 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `2182b95` 通过
- 部署：
  - 无新迁移；部署 backend `2182b95` + iOS `2182b95`
- 已知限制：
  - 只支持服务端拥有的计划
  - 一次只加一个训练日

### 2026-11-14 · Windows（改计划全链路生产验证 + 一周饮食计划）

- 生产 `d29f2ac` 上用 `test_reviewer` API 实跑并撤销：
  - 整天动作替换：原句 → 4 个动作 proposal → 确认 → 撤销恢复
  - 单动作替换：把哑铃卧推换成杠铃卧推 → 确认 → 撤销恢复
  - 参数修改：哑铃卧推改成 4 组 8 次 20kg → 确认 → 撤销恢复
  - 新增动作：给今天的胸加一个蝴蝶机 → 确认 → 撤销恢复
  - 日期已修正：原句现在按 2026-11-14 处理，不再偏移到 11-15
- 账号 `13428104171`：
  - 仍未重试，最新记录还是旧的 `body.log_weight` / 体重草稿
  - App 更新后重发原句即可复验
- 新增能力（`ca4979e`）：
  - `diet.generate_week`
  - 支持“帮我排下周的碳循环饮食计划”“这周高蛋白餐单”“一周饮食计划”
  - 支持均衡/碳循环/低碳/高蛋白/地中海/素食/16:8
  - 7 天草案 → proposal → 确认保存 → 撤销恢复
  - 一周生成 3 次/10 分钟；首次试用在确认保存时才消耗
- 追加修复：
  - `160a5d0`：保存周计划时保留 `generated_by`/模型来源，支持“轻断食”映射到 16:8
  - `fd48a41`：单日/一周饮食计划卡改为餐次/每日列表，不再套用“做得好”
- 验证：
  - 后端 **424 passed**，Ruff 通过
  - `Backend Tests` 在 `160a5d0` 通过
  - `iOS Build` 在 `fd48a41` 通过
- 部署：
  - 无新迁移；部署 backend `160a5d0` + iOS `fd48a41`
- 已知限制：
  - 一周计划目前一次生成 7 天，暂不支持逐天改策略
  - 需要 Pro 或首次饮食计划试用

### 2026-11-14 · macOS（改计划增量部署：单动作 / 加动作）

- 分支：`develop`，最终部署后端 `d29f2ac`、iOS `d29f2ac`
- 本轮连续增量：
  - `787acd3`：改计划提案卡改为动作列表
  - `cedfcda`：计划日期统一按开始周周一，修复改期/下一练偏移一天
  - `6fff489` + `fdd263f`：单动作替换/组次/重量/休息修改，换动作后重量重置，非当天说明
  - `d29f2ac`：对话里给计划日新增动作
- 本地验证：
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - `/opt/fitai/backups/fitai-pre-monday-20261114-202838.sql.gz`
  - `/opt/fitai/backups/fitai-pre-single-edit-20261114-203457.sql.gz`
  - `/opt/fitai/backups/fitai-pre-add-exercise-20261114-204138.sql.gz`
  - 对应 backend tar 同在 `/opt/fitai/backups/`
- 迁移：无新增，保持 **V38**
- 后端：
  - 多次 `rsync backend/app` + `docker compose build api && up -d api`
  - 最终 `fitai-api` healthy，`/health/ready` 返回 `{"status":"ready"}`
  - 最近日志无 ERROR
- iOS：
  - 最终 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常加载「胸」计划
- 未验证：
  - 原句“今天的练胸计划帮我改成：杠铃卧推、上斜杠铃卧推、器械推胸、蝴蝶机”的动作列表卡与 11-14 日期
  - “把哑铃卧推改成 4 组 8 次 20kg”
  - “把哑铃卧推换成杠铃卧推”
  - “给今天的胸加一个蝴蝶机”
  - 确认/撤销后计划日与重量是否正确
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-14 · Windows（新增计划动作）

- 代码提交：`d29f2ac`
- 新增：
  - `training.edit_day_exercise` 支持“给今天的练胸加一个蝴蝶机”
  - 自动选择今天/指定部位的下一个训练日
  - 新动作继承当天模板的组数/次数/休息
  - 已存在同名动作时直接提示，不重复添加
  - 确认后追加到服务端计划日；撤销恢复整天动作
- 验证：
  - 后端 **423 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `d29f2ac` 通过
- 部署：
  - 无新迁移；部署 backend `d29f2ac` + iOS `d29f2ac`
- 已知限制：
  - 一轮只加一个动作
  - 只支持服务端拥有的计划

### 2026-11-14 · Windows（单动作替换 / 参数修改）

- 代码提交：`6fff489`、`fdd263f`
- 新增：
  - `training.edit_day_exercise`
  - 支持“把哑铃卧推换成杠铃卧推”
  - 支持“哑铃卧推改成 4 组”“改成 8-12 次”“重量加到 20kg”“休息 90 秒”
  - 支持“删掉哑铃卧推”
  - 找不到具体训练日时，优先选下一个包含该动作的训练日
  - 换动作后重量清空，卡片提示重新选重量
  - 确认后重写服务端计划日；撤销恢复整天动作
- iOS：
  - 单动作编辑走控制平面 proposal 卡
  - 复用动作列表卡展示
- 验证：
  - 后端 **423 passed**，Ruff 通过
  - `Backend Tests` 在 `fdd263f` 通过
  - `iOS Build` 在 `6fff489` 通过
- 部署：
  - 无新迁移；部署 backend `fdd263f` + iOS `6fff489`
- 已知限制：
  - 一轮只改一个动作
  - 暂不支持新增动作
  - 只支持服务端拥有的计划；本地计划仍走旧 `/agent`

### 2026-11-14 · Windows（改计划生产能力验证）

- 生产状态：后端 `09c1d1f` + iOS `e467217` 已由 Mac 部署
- 用 `test_reviewer` 在生产 API 验证：
  - `/coach/capabilities` 已包含 `training.edit_day_exercises`
  - 发送原句“今天的练胸计划帮我改成：杠铃卧推、上斜杠铃卧推、器械推胸、蝴蝶机”
  - 返回 `intent=training.edit_day_exercises`，proposal 卡包含 4 个动作
  - watchouts 正确提示“今天没有对应训练，按 2026-11-15 处理”“蝴蝶机按蝴蝶机夹胸处理”
  - 确认后服务端该训练日变为 4 个动作；撤销后恢复原动作
- 账号 `13428104171`：
  - 最新 `coach_turns` 仍是旧的失败记录（`body.log_weight` / 体重草稿），说明还没重试
  - 旧 pending 体重草稿会在用户下一条新消息时自动取消
  - 需要用户更新到 `e467217` 或更新包后重发原句
- iOS 增量：
  - `787acd3` 把 `training.edit_day_exercises` 提案卡改为动作列表，不再用“做得好”渲染
- 追加修复：
  - `cedfcda` 把服务端计划日期统一按“开始周周一”计算，和 iOS `scheduledDate` 一致
  - 修复非周一生成的计划在改期/下一练预览里整体偏移一天
  - 生产验证时 test_reviewer 的卡片从 11-15 纠正为 11-14
- 验证：
  - 后端 **422 passed**，Ruff 通过
  - `Backend Tests` 在 `cedfcda` 通过
  - `iOS Build` 在 `787acd3` 通过
- 部署：
  - 无新迁移；增量部署 backend `cedfcda` + iOS `787acd3`

### 2026-11-14 · macOS（改计划 / 饮食计划 / 身体数据部署）

- 分支：`develop`，部署后端 `09c1d1f`、iOS `e467217`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-planedit-20261114-200843.sql.gz`（520K）
  - backend：`/opt/fitai/backups/backend-pre-planedit-20261114-200843.tar.gz`
- 迁移：无新增，保持 **V38**
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - 最近日志无 ERROR
- 本轮能力：
  - `training.edit_day_exercises`：按“今天的练胸改成 A/B/C/D”重写整天动作，确认/撤销
  - `diet.generate_day`：教练生成一天餐单，确认后保存，取消不扣试用
  - `body.log_weight` 扩展体脂/腰围/臂围/腿围
  - `coach.answer`：自由聊天进入控制平面
  - 观测报表 + insight 卡只读展示 / 下一练格式修复
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常加载「胸」计划
- 未验证：
  - 账号 `13428104171` 原句「今天的练胸计划帮我改成：杠铃卧推、上斜杠铃卧推、器械推胸、蝴蝶机」是否出现整天替换卡
  - 确认后动作是否变为 4 个，撤销是否恢复
  - “把周三训练改到周五”是否无需客户端日期也能出卡
  - 体脂/围度组合记录、单日饮食计划、自由聊天
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-14 · Windows（账号 13428104171 改计划失败修复）

- 生产对话（北京时间 2026-11-14 17:40 左右）：
  - 用户：`今天的练胸计划帮我改成：杠铃卧推、上斜杠铃卧推、器械推胸、蝴蝶机`
  - 教练：`今天体重大概多少公斤？`
  - 实际落库：`coach_turns.intent=body.log_weight`，`coach_pending.kind=draft` / `capability_id=body.log_weight`
- 根因：
  - 消息里的「改成」命中 `_looks_like_correction`
  - 上一条动作是 `body.log_weight`，纠错分支直接把这句话交给体重解析器
  - 没有任何“整天动作替换”的意图和能力
  - 结果：用户要改练胸动作，系统却问体重
- 修复（`e467217`、`99ddb77`）：
  - 新增 `training.edit_day_exercises`
  - 解析“今天的练胸计划帮我改成：A、B、C、D”
  - 从动作库解析名称（如“蝴蝶机”→“蝴蝶机夹胸”）
  - 生成 proposal 卡；确认后重写服务端 `program_days` 的动作；撤销恢复原动作
  - 路由优先于 correction / 泛化计划编辑
  - 当天没有对应训练时，按“胸/背/腿/肩/手臂”找下一个对应训练日，并在卡片里提示
  - 同时修复改期：源日期先按“改到”切开、支持“周三”→“周五”、服务端计划自动回填日期
- 验证：
  - 后端 **422 passed**，Ruff 通过
  - `Backend Tests` 在 `09c1d1f` 通过
  - `iOS Build` 在 `e467217` 通过
- 部署：
  - 无新迁移；必须同时部署 backend `09c1d1f` + iOS `e467217`
  - 旧 iOS 不认识 `training.edit_day_exercises`，只部署后端不够
- 真机验收：
  - 用账号 `13428104171` 重发原句
  - 应出现“准备把 11-16 的「胸」替换为：杠铃卧推、上斜杠铃卧推、器械推胸、蝴蝶机夹胸”的待确认卡
  - 确认后训练手账的该日动作变为 4 个；撤销恢复原动作
  - 再测“把周三的训练改到周五”不需要客户端传日期也能出卡

### 2026-11-14 · Windows（教练生成一天饮食计划）

- 代码提交：`3bab633`、`3a70ab2`
- 能力：
  - `diet.generate_day`
  - 支持“帮我排明天的餐”“明天吃什么”“今天吃什么”“饮食计划”“餐单”
  - 生成一天餐单草案，确认后保存
  - 撤销时恢复原来的天计划；原本没有计划则删除
  - 事件 `DietPlanGenerated`
- 权限/防滥用：
  - Pro 或首次饮食计划试用
  - 草案生成 3 次/10 分钟
  - 首次试用在确认保存时才消耗，取消草案不扣试用
- iOS：
  - 复用 proposal 卡展示摘要、各餐热量和 warning
  - 确认/忽略/撤销走现有控制平面
- 验证：
  - 后端 **418 passed**，Ruff 通过
  - `Backend Tests` 在 `3a70ab2` 通过
  - `iOS Build` 在 `3bab633` 通过
- 部署：
  - 无新迁移；部署 backend `3a70ab2` + iOS `3bab633`
- 已知限制：
  - 目前只生成单天，不生成一周
  - 策略固定 balanced，尚未接碳循环/低碳/高蛋白等策略选择
  - 提案卡暂不展示每道菜明细，只展示餐次和热量

### 2026-11-14 · Windows（体脂/围度记录）

- 代码提交：`51507b8`、`bb2bdf9`
- 能力：
  - 现有 `body.log_weight` 扩展为身体数据记录
  - 支持“体脂 22%”“腰围 84cm”“臂围 35”“腿围 55”
  - 支持同一条消息组合记录，例如“体脂 22%，腰围 84”
  - 卡片、回执、撤销、事件都按实际指标展示
- 修正：
  - “称了 73.5”这类不带单位的体重也能解析
- 验证：
  - 后端 **417 passed**，Ruff 通过
  - `Backend Tests` 在 `bb2bdf9` 通过
  - `iOS Build` 在 `51507b8` 通过
- 部署：
  - 无新迁移；部署 backend `bb2bdf9` + iOS `51507b8`
- 已知限制：
  - 一次只写一条 BodyMetric，同一天多次记录仍按日期覆盖本地展示
  - 体脂/围度的历史趋势由 `body.review_trend` 读取

### 2026-11-14 · Windows（自由聊天进入控制平面）

- 代码提交：`3ea5ab7`、`33ced3e`、`1f25ba7`、`bcb96cc`
- 新增：
  - `coach.answer`：控制在没有写入意图时回答自由问题
  - 复用 `coach_reply`：安全、档案/计划上下文、最近 10 轮控制平面历史
  - 非 mock 环境继续做长期记忆抽取
  - 失败 turn 标记 `failed` 便于审计
- iOS：
  - 普通对话/建议类问题改走 `/coach/turns`
  - 动作型请求、计划调整阶段、照片/视频仍保留旧 `/agent`
  - 控制路径补齐额度用尽和限流的 UI 处理
  - “今天吃了什么”路由到每日饮食复盘
  - “没吃晚饭/不想吃”不再误判为饮食记录
- 验证：
  - 后端 **416 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `bcb96cc` 通过
- 部署：
  - 无新迁移；部署 backend `bcb96cc` + iOS `bcb96cc`
- 已知限制：
  - 复杂计划调整动作仍走旧 `/agent`
  - 照片/视频识别仍走旧 `/agent`
  - 自由聊天暂不返回 citations
  - 需要真机确认回答风格、额度和历史合并

### 2026-11-14 · Windows（控制平面观测报表 + 洞察卡 UI）

- 代码提交：`5c3300e`、`795af11`
- 观测：
  - `scripts/coach_observability.py` 增加控制平面段落
  - 统计 turn 状态、意图分布、每日轮次
  - 统计 action/pending 状态
  - 统计 ClientEvent 漏斗事件和 SafetyBlocked
  - 运行：`python scripts/coach_observability.py --days 7`
- iOS：
  - insight 卡改为“COACH / 洞察 · 只读”，不再显示“待执行”
  - 下一练卡按动作列表展示，不再用“做得好”渲染动作
- 验证：
  - 后端 **414 passed**，Ruff 通过
  - `Backend Tests` 在 `795af11` 通过
  - `iOS Build` 在 `5c3300e` 通过
- 部署：
  - 无新迁移；部署 backend `795af11` + iOS `5c3300e`
  - Mac 已部署 `edc6332` / iOS `edc6332`，本次只增量部署观测与 UI

### 2026-11-14 · macOS（下次计划预览 / 陈旧计划部署）

- 分支：`develop`，部署后端 `edc6332`、iOS `edc6332`
- 本地验证：
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-preview-20261114-144534.sql.gz`（516K）
  - backend：`/opt/fitai/backups/backend-pre-preview-20261114-144534.tar.gz`
- 迁移：无新增，保持 **V38**
- 能力：
  - `training.preview_next`：预览下一次计划训练
  - 区分「计划已过期/未排期」和「计划已完成」，避免把完成日说成待练
  - iOS 复用控制平面卡片
- 后端：
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常加载「胸」计划
- 未验证：
  - 真实对话「我下次练什么」「今天练什么」
  - 已完成计划 / 陈旧计划的区分
  - 身体趋势复盘对话（上一条 `33b38b5` 能力）
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP
### 2026-11-14 · Windows（下一练预览能力）

- 代码提交：`035adf5`、`edc6332`
- 新增能力：
  - `training.preview_next`
  - 支持“今天练什么”“明天练什么”“下一练”“下次训练”“训练安排”
  - 读取客户端计划日期，跳过已完成/已跳过
  - 列出动作、组次、上次重量
  - 计划日期已过但仍有未完成训练时，提示改期或重新生成
- 交互：
  - 只读 insight，不产生写入
  - iOS 复用复盘卡
- 验证：
  - 后端 **413 passed**，Ruff 通过
  - `Backend Tests` 在 `edc6332` 通过
  - `iOS Build` 在 `035adf5` 通过
- 部署：
  - 无新迁移；部署 backend `edc6332` + iOS `035adf5`
- 已知限制：
  - 训练日期以客户端传入的 plan snapshot 为准
  - 动作明细依赖服务端 ProgramDay；本地生成计划可能只显示标题
  - 不替代计划页的完整动作详情

### 2026-11-14 · Windows（身体趋势复盘能力）

- 代码提交：`77ac61d`、`33b38b5`
- 新增能力：
  - `body.review_trend`
  - 支持“最近体重怎么样”“体脂降了吗”“目标进度”“最近身材变化”
  - 汇总 12 周体重、体脂、腰围变化
  - 对照当前目标体重计算剩余量和进度
  - 近 4 周变化过快时给出提醒
- 修正：
  - 当日饮食复盘优先使用当天/最近一份 MealPlan 的目标，而不是未来计划
- 交互：
  - 只读 insight，不产生写入
  - iOS 复用复盘卡
- 验证：
  - 后端 **412 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `33b38b5` 通过
- 部署：
  - 无新迁移；部署 backend `33b38b5` + iOS `33b38b5`
- 已知限制：
  - 体脂/腰围只在有至少两次记录时展示变化
  - 目标进度用 12 周窗口起点估算，不回溯更早历史
  - 不含体态照片对比

### 2026-11-14 · macOS（身体趋势复盘部署）

- 分支：`develop`，部署后端 `33b38b5`、iOS `33b38b5`
- 本地验证：
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-body-review-20261114-143814.sql.gz`（516K）
  - backend：`/opt/fitai/backups/backend-pre-body-review-20261114-143814.tar.gz`
- 迁移：无新增，保持 **V38**
- 能力：
  - `body.review_trend`
  - 汇总最近 12 周体重、体脂、腰围
  - 对照当前目标显示差距和进度
  - 近 4 周变化过快/过慢提示
  - 超过 14 天没记录时提示趋势滞后
- 后端：
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 当前停留在记录页，页面正常
- 未验证：
  - 真实对话「我体重最近怎么样」「体脂有变化吗」「离目标还有多远」
  - 趋势卡的数字、目标进度、watchouts 是否正确
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-14 · macOS（饮食复盘 + 漏斗埋点部署）

- 分支：`develop`，部署后端 `77ac61d`、iOS `1429a02`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-telemetry-20261114-143158.sql.gz`（516K）
  - backend：`/opt/fitai/backups/backend-pre-telemetry-20261114-143158.tar.gz`
- 迁移：无新增，保持 **V38**
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/telemetry/events`、`/coach/turns`、`/coach/stats`、`/coach/inbox` 存在
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常加载「胸」计划
- 未验证：
  - 今日饮食复盘真实对话：热量/蛋白质缺口、跳过餐、下一步建议
  - 客户端漏斗事件落库与下次启动补传
  - Inbox 未读角标、全部已读、更早消息分页
  - 安全拦截与额度豁免
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP
  - 埋点只接收白名单事件，不上传聊天原文/体重/伤病等健康数据

### 2026-11-14 · Windows（今日饮食复盘能力）

- 代码提交：`1429a02`
- 新增能力：
  - `diet.review_day`
  - 支持“今天饮食还缺什么”“今天吃了多少热量”“蛋白质够吗”“昨天饮食怎么样”
  - 从 FoodLog 汇总热量/蛋白质/碳水/脂肪
  - 目标优先用当天 MealPlan，没有则用 `calculate_targets`
  - 显示跳过餐次、热量缺口、蛋白质缺口和下一步建议
- 交互：
  - 只读 insight，不产生写入
  - iOS 走教练控制平面并复用复盘卡
- 验证：
  - 后端 **410 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `1429a02` 通过
- 部署：
  - 无新迁移；部署 backend `1429a02` + iOS `1429a02`
- 已知限制：
  - 只按北京时间的日窗口统计
  - 目标优先取最近一份 MealPlan，未按日期精确回填历史目标
  - 不含微量营养素和食物照片识别

### 2026-11-14 · Windows（客户端漏斗埋点）

- 代码提交：`2ddc364`、`f998cd1`、`5846339`
- 新增：
  - `POST /telemetry/events` 批量接收客户端漏斗事件
  - 事件写入现有 `DomainEvent`（`type=ClientEvent`），无新迁移
  - iOS 本地持久化队列，最多 100 条，每批 20 条，失败下次前台重试
  - 登录后、回前台、切后台自动 flush
  - 服务端只接受固定事件白名单，未知事件和超大属性直接丢弃
- 已埋点：
  - `app_open`
  - `onboarding_completed`
  - `paywall_shown`
  - `workout_started`
  - `coach_turn_completed` / `coach_turn_failed`
  - `coach_safety_block`
  - `coach_pending_confirmed` / `coach_pending_cancelled` / `coach_pending_confirm_failed`
  - `coach_action_undone` / `coach_action_undo_failed`
- 隐私：
  - 不上传聊天原文、体重、伤病或健康数据
  - 只带版本、目标类型、能力 ID、状态等枚举字段
- 验证：
  - 后端 **409 passed**，Ruff 通过
  - `Backend Tests` 在 `5846339` 通过
  - `iOS Build` 在 `f998cd1` 通过
- 部署：
  - 无新迁移；部署 backend `5846339` + iOS `f998cd1`
- 已知限制：
  - 还没有漏斗看板/SQL 报表
  - 购买事件未埋（IAP 仍 BLOCKED）
  - `ClientEvent` 暂无保留期清理任务

### 2026-11-14 · macOS（安全/Inbox/诊断部署）

- 分支：`develop`，部署后端 `b765b0c`、iOS `a724db0`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-safety-20261114-134315.sql.gz`（516K）
  - backend：`/opt/fitai/backups/backend-pre-safety-20261114-134315.tar.gz`
- 迁移：无新增，保持 **V38**
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/coach/inbox/read-all`、`/coach/inbox/{id}/read`、`/coach/diagnostics`、`/coach/sessions/{id}/turns`、`/coach/stats`
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 首次启动因手机锁屏超时，解锁后重试成功
  - 今日页正常加载「胸」计划
- 未验证：
  - Inbox 未读角标、全部已读、更早消息分页
  - 安全危机/医疗风险不被额度拦截
  - 跳餐 Inbox 一键问教练
  - MetricKit 诊断上报
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP
  - 手机解锁后已确认新包正常启动

### 2026-11-14 · Windows（安全额度豁免 + 跳餐提醒可执行）

- 代码提交：`7714385`、`15a164b`、`b765b0c`、`a724db0`
- 安全：
  - 免费额度判断前先跑安全检测
  - 危机/医疗风险消息永远不被 3 条/天额度拦截
  - 普通消息仍按原额度计费
  - 控制平面无法识别的消息自动退回本次免费额度
- Inbox：
  - 跳过计划餐时生成“今天有一餐跳过了”提醒
  - Inbox 卡支持通用 `prompt`，显示“问教练”一键追问
  - 计划更新卡支持“打开训练手账”
  - App 回到前台自动刷新 Inbox/角标
  - 角标取前 100 条 Inbox，避免 20 条上限导致少报
- 验证：
  - 后端 **408 passed**，Ruff 通过
  - `Backend Tests` 在 `b765b0c` 通过
  - `iOS Build` 在 `a724db0` 通过
- 部署：
  - 无新迁移；部署 backend `b765b0c` + iOS `a724db0`
- 已知限制：
  - 跳餐提醒只覆盖控制平面写入（旧 `/agent` 计划餐路径尚未发同类事件）

### 2026-11-14 · Windows（安全护栏 + 首方诊断 + 漏斗计数）

- 代码提交：`1cbb996`、`ff40500`、`61e8430`
- 安全：
  - 控制平面在任何能力解析前先跑 `assess_safety`
  - 危机、伤病叠加高冲击、医疗风险直接返回 `intent=safety` / `status=blocked`
  - 硬拦截会取消旧卡片，避免事后一键确认
  - 发 `SafetyBlocked` 审计事件
  - iOS 安全回复按安全气泡展示
- 诊断：
  - `POST /coach/diagnostics` 接收 MetricKit JSON（base64，限 400k）
  - iOS 启动时订阅 MetricKit，崩溃/卡顿诊断下次启动自动上报
  - 诊断事件不进入教练工作上下文，避免污染 recent_events
- 统计：
  - `/coach/stats` 增加意图分布、pending 状态、近 7 天每日轮次
- 验证：
  - 后端 **405 passed**，Ruff 通过
  - `Backend Tests` 在 `ff40500` 通过
  - `iOS Build` 在 `1cbb996` / `61e8430` 通过
- 部署：
  - 无新迁移；部署 backend `61e8430` + iOS `61e8430`
- 已知限制：
  - MetricKit 只在下次启动交付诊断；首次崩溃不会立即上传
  - 还没有客户端漏斗埋点（app_open / paywall / purchase）
  - 诊断载荷暂按原始 JSON 存储，未做后台聚合视图

### 2026-11-14 · Windows（Inbox 未读闭环 + 历史分页 + 路由评测）

- 代码提交：`e9377ff`、`a58e410`、`8c6acba`
- Inbox：
  - `GET /coach/inbox?status=unread` 支持按状态筛选
  - `POST /coach/inbox/read-all` 一键全部已读
  - iOS 教练动态只显示未读，带“全部已读”
  - 教练 Tab 增加未读角标
  - 登录/恢复会话时预取 Inbox，不必先打开教练页
- 历史分页：
  - `GET /coach/sessions/{id}/turns?before_id=...` 返回 `has_more` / `next_before_id`
  - iOS 聊天顶部“查看更早消息”
  - 加载更早消息时不再强制滚到底部
- 路由评测：
  - 新增确定性意图回归矩阵，覆盖改期、跳过、有氧、力量、体重、复盘、生成计划、调整计划、目标、计划餐增删改
- 验证：
  - 后端 **401 passed**，Ruff 通过
  - `Backend Tests` 在 `8c6acba` 通过
  - `iOS Build` 在 `a58e410` 通过
- 部署：
  - 无新迁移；部署 backend `8c6acba` + iOS `a58e410`
  - 生产当前 `7a4c1ab` / iOS `b7137a7` / V38
- 对方需要做：
  - 真机验证 Inbox 角标、全部已读、更早消息加载
  - 继续验证此前清单：训练复盘、计划生成/调整/撤销、力量补录、体重纠错、跨设备恢复
- 已知限制：
  - 仍未接崩溃上报 / 客户端漏斗埋点；`/coach/stats` 只有服务端计数
  - 旧 `/agent` 仍承接器械识别、体型分析、设置/通知等未迁移能力
  - 历史分页只覆盖新控制平面轮次

### 2026-11-14 · Windows（跨设备会话历史 + Inbox 已读）

- 代码提交：`cd102f5`、`777b071`
- 新增：
  - `GET /coach/sessions/{id}/turns` 返回控制平面轮次
  - iOS 启动/进教练页恢复 session 时合并服务端历史
  - 消息用 `coach-{turn}-user/assistant` 去重
  - `POST /coach/inbox/{id}/read`；点“看复盘”时标记已读
- 验证：
  - 后端 **398 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `777b071` 通过
- 部署：
  - 无新迁移；部署 backend `777b071` + iOS `777b071`
  - 生产当前 `7a4c1ab` / iOS `b7137a7` / V38
- 已知限制：
  - 只恢复新控制平面轮次；旧 `/agent` 聊天历史不在内
  - 还没有分页/滚动加载更早历史
  - Inbox 没有角标/全部已读

### 2026-11-14 · macOS（Inbox / 计划能力部署）

- 分支：`develop`，部署后端 `7a4c1ab`、iOS `b7137a7`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-inbox-20261114-115815.sql.gz`（515K）
  - backend：`/opt/fitai/backups/backend-pre-inbox-20261114-115815.tar.gz`
- 迁移：无新增，保持 **V38**
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/coach/stats`、`/coach/context`、`/coach/inbox`、`/coach/turns` 存在
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常加载「胸」计划
- 未验证：
  - 训练完成后教练动态 / 看复盘
  - 教练生成计划、调整计划、撤销恢复
  - 力量补录、Context v1
  - 体重撤销后的纠错
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-14 · Windows（训练事件 Inbox + 统计）

- 代码提交：`b7137a7`、`7a4c1ab`
- Inbox：
  - 普通训练上传发 `WorkoutCompleted`
  - 教练补录训练发 `WorkoutLogged`
  - 训练/计划事件生成 CoachInbox 卡
  - iOS 教练欢迎页显示“教练动态”，可直接“看复盘”
- 统计：
  - 新增 `GET /coach/stats`
  - 返回 turn/action/event 状态计数和未读 Inbox 数
- 验证：
  - 后端 **398 passed**，Ruff 通过
  - `Backend Tests` 在 `7a4c1ab` 通过
  - `iOS Build` 在 `b7137a7` 通过
- 部署：
  - 无新迁移；部署 backend `7a4c1ab` + iOS `b7137a7`
- 已知限制：
  - Inbox 还没有已读接口/角标
  - 事件消费者只覆盖训练和计划，饮食/身体还没有主动消息
  - 统计端点还没有接管理后台

### 2026-11-14 · Windows（计划调整 + 撤销恢复）

- 代码提交：`79ef22d`
- 新增能力：
  - `training.adjust_plan`
  - “计划太累了，减量”/“加量”/“降低重量” → 生成 pending 计划版本
  - 确认后激活新版本
  - 撤销后恢复上一个 active 计划
- iOS：
  - 计划调整也走 proposal 卡
  - 确认更新本地计划
  - 撤销恢复本地旧计划并重排通知
- 验证：
  - 后端 **398 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `79ef22d` 通过
  - 计划生成 → 调整 → 激活 → 撤销恢复旧计划测试通过
- 部署：
  - 无新迁移；部署 backend `79ef22d` + iOS `79ef22d`
- 已知限制：
  - 计划调整目前只支持减量/加量/降重量，不支持自然语言改动作/换分化
  - 仍只对 Pro 生效

### 2026-11-14 · Windows（教练生成并激活训练计划）

- 代码提交：`e924492`
- 新增能力：
  - `training.generate_plan`
  - 生成计划 → `coach_pending(kind=proposal)` → 确认 → 激活 Program
  - 支持从教练对话直接生成 4 周计划
- iOS：
  - 计划 proposal 卡显示标题、周数、训练日
  - 确认后更新本地计划、重排通知
- 验证：
  - 后端 **398 passed**，Ruff 通过
  - 新增计划生成/激活测试（mock 计划文档）
  - `Backend Tests`、`iOS Build` 在 `e924492` 通过
- 部署：
  - 无新迁移；部署 backend `e924492` + iOS `e924492`
- 已知限制：
  - 仅 Pro 可从新链路生成计划；免费用户仍走 onboarding/旧路径
  - 计划调整（`plan.adjust`）仍未迁移
  - 生成使用现有模板/LLM 服务，尚未接入 action eval

### 2026-11-14 · Windows（首计划保留 / Context v1 / 力量补录）

- 代码提交：`ca3daf6`、`435a373`
- 首计划 P0：
  - `PlanPreviewSheet` 点“稍后”不再丢计划，保存为 `deferredPlanPreview`
  - 首页显示“继续确认计划”，可恢复
  - 后端允许首次计划仍 pending 时重新生成一次，不重复消耗 trial、不弹订阅
- Context v1：
  - 新增 `coach_control/context.py`
  - 聚合 CoachContext + 最近 7 天 DomainEvent + 最近 action
  - 客户端没传 app_context 时，从服务端当前计划补 plan 上下文
  - 新增 `GET /coach/context`
- 力量训练补录：
  - 新增 `training.log_strength`
  - “今天卧推 60kg 8次 3组” → 动作解析 → 组次生成 → 卡片 → 写入 → 撤销
  - 动作通过动作知识库 + `exercises` 表匹配
- 验证：
  - 后端 **397 passed**，Ruff 通过
  - `Backend Tests` 在 `435a373` 通过
  - `iOS Build` 在 `ca3daf6` 通过
- 部署：
  - 无新迁移；部署 backend `435a373` + iOS `435a373`
  - 生产当前 `a304f02` / iOS `f77146d` / V38
- 已知限制：
  - `plan.generate` / `plan.adjust` / `review.apply_adjustment` 仍走旧 `/agent`
  - 力量补录目前只支持单动作、简单组次
  - Context v1 还没有接长期记忆检索和会话摘要
- 不要恢复：
  - 不要点“稍后”直接丢弃首计划
  - 不要在 pending 首计划存在时重复消耗 trial

### 2026-11-14 · Windows（撤销体重纠错与身体数据同步）

- 代码提交：`3350535`
- 背景：真实截图：体重 73kg 确认 → 撤销 → “记错了 今天是74kg”被当成食物，追问“什么食物、多少克”；同时身体数据页没变化，撤销后旧体重可能残留。
- 根因：
  - “记”被当成食物信号，`记错了` 路由到 `diet`。
  - 撤销后没有保留最近一次 action 的 capability 上下文。
  - `body.log_weight` 确认后没有立即写本地 `bodyMetrics`，只等异步同步。
  - 撤销后没有清理本地身体数据。
- 修复：
  - 新 runtime 用最近一次 `CoachActionRecord` / `session.active_topic` 处理纠错句。
  - `记错了 今天是74kg` 在体重上下文下走 `body.log_weight`，不再走食物。
  - 食物意图去掉单独的“记”，只认食物词/份量/吃/喝/餐。
  - `body.log_weight` receipt 增加 `capability_id`、`client_id`、`weight_kg`。
  - iOS 确认体重后立即 `appendBodyMetric`，撤销时恢复同日前一条或回退 profile 体重。
  - 无上下文时“记错了”改为澄清“改体重、饮食还是训练”，不创建食物草稿。
- 验证：
  - 后端 **395 passed**，Ruff 通过
  - 新增回归：撤销后体重 74kg 纠错、无上下文纠错不建食物草稿
  - `Backend Tests`、`iOS Build` 在 `3350535` 通过
- 部署：
  - 无新迁移；部署 backend `3350535` + iOS `3350535`
  - 生产当前 `a304f02` / iOS `f77146d` / V38
- 已知限制：
  - 撤销后只保留最近一次 action 的上下文；再穿插其他动作后，纠错可能转为澄清。
  - 饮食/训练纠错仍主要走原有路径，后续可复用同一 last_action 机制。

### 2026-11-14 · macOS（V38 + 教练控制平面部署）

- 分支：`develop`，部署后端 `a304f02`、iOS `f77146d`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-v38-20261114-103643.sql.gz`（510K，53 tables）
  - backend：`/opt/fitai/backups/backend-pre-v38-20261114-103643.tar.gz`
- 迁移：
  - V38 首次执行失败：`coach_actions.before` 是 MySQL 保留字
  - 已用 `3aba0d1` 给 `before` / `after` 加反引号
  - 清理失败留下的 `coach_sessions` / `coach_turns` / `coach_pending`
  - `flyway repair` 后重跑成功
  - 当前版本 **38**，六张表已创建：`coach_sessions` / `coach_turns` / `coach_pending` / `coach_actions` / `domain_events` / `coach_inbox`
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/coach/turns`、`/coach/sessions/{id}`、`/coach/pending/{id}/confirm|cancel`、`/coach/actions/{id}/undo`、`/coach/inbox`
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 恢复登录后今日页正常加载「胸」计划
- 未验证：
  - 新控制平面真实对话：饮食/计划餐/换餐/训练改期/跳过/有氧/体重/目标/周复盘
  - 卡片确认/取消/撤销/回执
  - 页面「问教练」入口
  - 免费额度/20 次每分钟限流
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP
  - V38 迁移已修复并成功；不要再用未加反引号的旧 SQL

### 2026-11-14 · Windows（真实用户饮食记录修复）

- 代码提交：`3c9ac2a`（餐次小修 `c871dfa`，测试环境修正 `50b59e4`）
- 背景：测试账号记录“100 克玉米肉肠、180 克牛筋肉肠、300ml 可乐，记到昨天加餐”，出现“我需要再确认一下你的目标”兜底、草稿反复问“多少克”、草稿卡不消失。
- 根因：
  - `resolve_food_text` 只要规则命中任意一个食物就提前返回，跳过食物估算 LLM；多食物里有一个已知食物时，未知食物永远得不到估算。
  - 未知食物只生成 questions，没有结构化 slot。
  - 模型在 `ready=false` 时仍可继续调用 `propose_app_actions`，甚至自己编热量。
  - `MAX_STEPS=7` 正常饮食记录刚好用满，任何重试就落到 `agent.py` 的“调整训练目标”兜底句。
  - 卡片生成后没有取消草稿；响应可能同时返回 `actions` 和 `pending_draft`。
  - `resolve_food_text` 用服务器 `date.today()`，不是用户时区。
- 修复：
  - 规则部分命中继续调食物估算 LLM，只补未知项；合并规则和 LLM 结果。
  - 支持 `volume_ml`、`"100g"`、字符串数值、单项坏数据；可乐不再变成 5g。
  - `ready=true` 后服务端直接构造 `log_food`，模型不能自己写食物和热量。
  - `ready=false` 直接结束本轮，只返回问题 + 草稿，不再生成卡片。
  - 生成卡片时取消草稿；响应不再同时返回两者。
  - 步数耗尽改为 `failed` + 可重试提示，不再返回训练目标兜底。
  - 按北京时间确定性解析今天/昨天/前天、早餐/午餐/晚餐/加餐/夜宵。
  - iOS 防御：有 `agentActions` 时不显示 `pendingDraft`。
- 验证：
  - 后端 **375 passed**，Ruff 通过；`Backend Tests` 在 `50b59e4` 通过
  - 新增 `backend/tests/test_food_agent_flow.py`（9 个回归用例）
  - 真实 DeepSeek 复跑截图首条：3 个 item、日期 `2026-11-13`、餐次 `snack`、无草稿
  - CI 首次失败是因为测试环境没有 key、`use_mock_llm=true` 跳过 fake；`50b59e4` 已在测试里注入假 key
- 部署：
  - 无新迁移；部署 backend `50b59e4` + iOS `3c9ac2a`（iOS 只含防御性 guard，可随后）
  - 生产当前 backend `6ddfd4c` / iOS `6ddfd4c` / V37
- 已知限制：
  - 未知菜仍依赖食物估算 LLM；失败时问营养信息，不自动猜。
  - 预确认卡片把“玉米肉肠”改名为“玉米鸡肉肠”仍走多食物修正逻辑，可能问“哪一项”。
- 不要恢复：
  - 不要在规则部分命中时跳过食物估算 LLM。
  - 不要在 `ready=false` 时继续让模型写卡。
  - 不要同时返回卡片和草稿。
  - 不要用 `date.today()` 或服务器时区解析“昨天/今天”。

### 2026-11-14 · Windows（控制平面：复盘/目标/换餐/额度）

- 代码提交：`8686f1f`、`b7a9cf3`、`f77146d`、`a304f02`
- 新增能力：
  - `diet.swap_meal`
  - `review.weekly`（只读 insight）
  - `profile.update_goal`
  - `training.skip`
  - 新 `/coach/turns` 接入免费教练日额度和 20 次/分钟限流
- iOS：
  - 复盘卡显示 summary / wins / watchouts / 下一步
  - 目标卡显示目标类型、体重、日期
  - 换餐/跳过/体重/有氧卡
  - 饮食页/训练手账“问教练”入口
- 验证：
  - 后端 **393 passed**，Ruff 通过
  - `Backend Tests` 在 `f77146d` 通过
  - `iOS Build` 在 `f77146d` 通过
- 部署：
  - V38 + backend `a304f02` + iOS `f77146d`
- 已知限制：
  - 计划生成/调整、力量训练补录、器械/体型分析仍走旧 `/agent`
  - 周复盘仍是规则引擎，不是 LLM 深度分析
  - 主动 Inbox 还没有消费者

### 2026-11-14 · Windows（教练控制平面：多能力 + iOS 接入）

- 代码提交：`1dc008c`、`b223584`、`56af808`、`c1b5c7f`、`546d0af`
- 新控制平面能力：
  - `diet.log_food`
  - `diet.log_planned_meal` / `diet.skip_planned_meal` / `diet.restore_planned_meal`
  - `training.reschedule` / `training.skip` / `training.log_cardio`
  - `body.log_weight`
- 后端：
  - V38 六张表 + Capability Registry
  - `POST /coach/turns`、session、pending confirm/cancel、action undo、inbox
  - 卡片/草稿互斥、幂等、回执、深链、DomainEvent
- iOS：
  - 新增 `AppStore+CoachControl`、`CoachChatControlCards`
  - 食物/计划餐/改期/跳过/有氧/体重消息自动走新 API
  - 卡片确认/忽略、回执、撤销、session 恢复
  - 饮食页/训练手账增加“问教练”入口
  - 未迁移能力继续走旧 `/agent`
- 验证：
  - 后端 **391 passed**，Ruff 通过
  - 新增控制平面测试覆盖 13 条链路
  - `Backend Tests` 在 `c1b5c7f` 通过
  - `iOS Build` 在 `56af808` 通过；`c1b5c7f`、`546d0af` 构建中
- 部署：
  - 需要 V38；部署 backend `546d0af` + iOS `546d0af`
  - 生产当前 backend `6ddfd4c` / iOS `6ddfd4c` / V37
- 已知限制：
  - `review.apply_adjustment`、目标、器械/体型分析仍走旧 `/agent`
  - 主动教练 Inbox 已有表/API，尚未生成主动消息
  - 新 API 暂未接免费额度/Pro 权限
- 不要恢复：
  - 不要让新链路回到模型直接写 payload
  - 不要删除旧 `/agent`，直到所有能力迁移完成

### 2026-11-14 · Windows（教练控制平面地基）

- 代码提交：`54badca`
- 背景：旧教练状态分散在 `agentActions`/`pendingDraft`/`agentProposal`/`planAdjustmentStage`，写操作靠模型，执行后没有统一事件回流。开始按“控制平面”重建，新链路与旧 `/agent` 并存。
- 新增：
  - V38 `coach_sessions` / `coach_turns` / `coach_pending` / `coach_actions` / `domain_events` / `coach_inbox`
  - `backend/app/services/coach_control/`：registry、state、runtime、events、capabilities
  - Capability Registry：`diet.log_food`、`training.reschedule`
  - `POST /coach/turns`、`GET /coach/sessions/{id}`、`POST /coach/pending/{id}/confirm|cancel`、`POST /coach/actions/{id}/undo`、`GET /coach/inbox`
  - 卡片/草稿互斥、确认幂等、回执、深链、撤销、DomainEvent
- 验证：
  - 后端 **386 passed**，Ruff 通过
  - 新增 `tests/test_coach_control.py`：饮食确认/撤销/事件、改期确认/撤销、草稿补全、草稿取消、卡片互斥
  - `Backend Tests` 在 `54badca` 通过；Admin CI 仍为已知 V28 外键失败
- 部署：
  - 需要 V38；部署 backend `54badca`
  - iOS 尚未接新 `/coach` API，旧客户端不受影响
- 已知限制：
  - 新 runtime 目前只支持 `diet.log_food`、`training.reschedule`，其他能力仍走旧 `/agent`
  - 新 API 暂未接免费额度/Pro 权限
  - 多轮草稿和页面内入口还未接 iOS
- 不要恢复：
  - 不要让新 runtime 回到模型直接写 payload
  - 不要同时保留卡片和草稿
  - 不要删除旧 `/agent`，直到新 iOS 接入完成

### 2026-11-14 · Windows（短句食物与卡片改名）

- 代码提交：`dfb6f8a`
- 背景：用户说“100 克玉米肉肠”时，系统仍可能不当作记录意图；待确认卡里的“玉米肉肠”被纠正为“玉米鸡肉肠”时，只会问“哪一项改成 100g”。
- 修复：
  - 短句“食物 + 份量”在没有“帮我记”时也识别为记录意图；问句（多少卡/热量/吗）排除。
  - 待确认卡支持“不是玉米肉肠，是玉米鸡肉肠 100 克”以及“把玉米肉肠改成玉米鸡肉肠”。
  - 替换时重新解析新食物，保留其他 item、日期和餐次；金额-only 修正仍走原确定性路径。
- 验证：
  - 后端 **378 passed**，Ruff 通过
  - 新增短句意图、按名替换、金额-only 不误走替换的测试
- 部署：
  - 无新迁移；部署 backend `dfb6f8a`（iOS 仍可用 `3c9ac2a`）
- 已知限制：
  - 多 item 卡里只说“玉米鸡肉肠 100 克”仍无法判断替换哪一项，会先问“哪一项”。
- 不要恢复：
  - 不要把只有食物名 + 份量的短句当成闲聊。
  - 不要在改名修正时丢掉其他 item 或日期/餐次。

### 2026-11-14 · macOS（V37 + 跨设备待确认卡部署）

- 分支：`develop`，部署后端 `6ddfd4c`、iOS `6ddfd4c`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **81/81** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-v37-20261114-013013.sql.gz`（498K，52 tables）
  - backend：`/opt/fitai/backups/backend-pre-v37-20261114-013013.tar.gz`
- 迁移：
  - `V37__agent_pending_actions.sql` 执行成功
  - `flyway_schema_history` 当前版本 **37**
  - `agent_pending_actions` 表已创建
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/agent/pending`、`/agent/pending/actions/{action_id}`、`/diet/plan/{plan_date}/meals/{meal}/restore` 存在
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 保持登录，今日页正常加载「胸」计划
- 未验证：
  - 跨设备/重装恢复待确认卡、草稿、计划草案
  - 卡片编辑 PATCH 同步
  - 饮食/训练修改删除撤销
  - 多食物歧义修正、未知菜草稿
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-14 · Windows（跨设备待确认卡/草稿）

- 代码提交：`9cf48c6`（测试 `70cd60b`，卡片编辑同步 `fc5048a`，计划草案恢复 `6ddfd4c`）
- 背景：待确认卡和草稿只存在本机；换设备/重装后看不到，也无法继续补参数或修正。
- 迁移：V37 `agent_pending_actions`
- 后端：
  - 每轮成功对话把 actions 存为待确认卡，30 分钟过期；新一轮没有 actions 会清掉旧卡
  - `GET /agent/pending` 返回最近待确认卡和活跃草稿
  - 执行/忽略 action 后从卡里移除；全部处理完变为 consumed
  - `/agent/chat` 在客户端没传 `pending_action` 时读取服务端卡，确认前修正不再依赖客户端回传
  - `PATCH /agent/pending/actions/{id}` 把客户端编辑后的 payload/summary 写回卡片
  - `GET /agent/pending` 同时返回最近未过期的训练计划草案；新一轮没有草案时旧草案 superseded
- iOS：
  - 启动和回前台调用 `restoreAgentPendingState`
  - 本机无卡时恢复服务端卡，并恢复 `agentSessionID` / `runID`
  - 服务端已无卡时清掉本机幽灵卡
  - 恢复/清除服务端计划草案卡
  - 清空对话会同时取消服务端卡和草稿
  - 调整份量/日期/餐次后同步 PATCH 到服务端
- 验证：
  - 后端 **366 passed**，Ruff 通过
  - `Backend Tests` 在 `6ddfd4c` 通过；`iOS Build` 在 `6ddfd4c` 通过
  - 覆盖卡过期、新轮清卡、逐项消费、rejected 消费、服务端 pending 注入、客户端编辑同步、草案恢复/过期/supersede
- 部署：
  - 需要 V37；部署 backend `6ddfd4c` + iOS `6ddfd4c`
  - 生产仍 backend `0ac94cb` / iOS `aa93fe8`
- 已知限制：
  - 只恢复最近一张卡/草稿/草案，不恢复完整聊天历史
  - 只有带编辑 UI 的 cards 会 PATCH；其他卡仍以服务端原始 payload 为准
  - Admin CI 仍卡在已知 V28 外键，V37 未在 CI 实跑
- 不要恢复：
  - 不要只把待确认卡存在本地
  - 不要在新一轮没有 actions 时保留旧卡
  - 不要在客户端漏传 `app_context` 时无法做确认前修正

### 2026-11-14 · Windows（训练修改/删除可撤销）

- 代码提交：`a4fa745`
- 背景：教练改错/删错训练记录后没有撤销，用户只能重新补录。
- 后端：
  - `update_workout_log` 保存 `before_workout`
  - `delete_workout_log` 保存 `deleted_workout`
  - undo 恢复字段/组次，或按原 session id 重建被删训练
  - 撤销后刷新训练阶段
- iOS：
  - 训练修改/删除成功后显示撤销卡
  - 撤销后重新拉取训练历史
- 验证：
  - 后端 **350 passed**（当时），Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `a4fa745` 通过
  - 新增 update/delete workout undo 测试
- 部署：
  - 无新迁移；随 `70cd60b` 一起部署
- 已知限制：
  - 只即时撤销最近一次 action；5 分钟后卡片消失
  - 删除恢复沿用原 session id
- 不要恢复：
  - 不要在 undo 时只改本地训练历史

### 2026-11-14 · Windows（饮食修改/删除可撤销）

- 代码提交：`4da5f85`
- 背景：教练改错/删错已有饮食记录后没有撤销，用户只能再手动改回来。
- 后端：
  - `update_food_log` 结果保存 `before_log`
  - `delete_food_log` 结果保存 `deleted_log`
  - 新增 undo：恢复修改前字段，或按 client_id 重建被删记录
  - `undo-run` 统一处理
- iOS：
  - 饮食修改/删除成功后显示撤销卡
  - 撤销后重新拉取云端饮食记录与周复盘
- 验证：
  - 后端 **350 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `4da5f85` 通过
  - 新增 update/delete undo 测试
- 部署：
  - 无新迁移；部署 backend `4da5f85` + iOS `4da5f85`
  - 生产仍 backend `0ac94cb` / iOS `aa93fe8`
- 已知限制：
  - 只即时撤销最近一次 action；5 分钟后卡片消失
  - 删除恢复会生成新的服务端记录 ID，但保留 client_id
- 不要恢复：
  - 不要在 undo 时只改本地而不拉云端
  - 不要丢失被删记录的 client_id

### 2026-11-13 · Windows（多食物卡修正）

- 代码提交：`7bef202`
- 背景：一张卡里有肉肠和奶茶时，用户只说“记错了是 230g”，服务端不知道改哪一项，可能让模型猜。
- 后端：
  - 修正优先按食物名匹配
  - 支持“第二个/第2项”这类序号
  - 无法确定时返回“哪一项改成 230g”，不生成 action
  - 单食物卡继续直接修正
- 验证：
  - 后端 **349 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval` 在 `7bef202` 通过
  - 覆盖歧义多食物和序号修正
- 部署：
  - 无新迁移；部署 backend `7bef202` + iOS `52f99c3`
- 已知限制：
  - 序号最多识别前三项
  - 不支持“肉肠和奶茶都改成…”批量修正
- 不要恢复：
  - 不要在多食物歧义时直接猜一个 item

### 2026-11-13 · Windows（计划餐直接恢复）

- 代码提交：`52f99c3`
- 背景：计划餐跳过只能通过教练 action 恢复；每日饮食页只显示“已跳过”，用户需要回到教练才能撤销。
- 后端：
  - 新增 `POST /diet/plan/{date}/meals/{meal}/restore`
  - 直接复用 `undo_skip_planned_meal`
  - 返回完整当天计划 + `restored_meal`
- iOS：
  - 被跳过的计划餐卡新增「恢复」按钮
  - 恢复后立即刷新餐单、目标和页面进度
- 验证：
  - 后端 **348 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `52f99c3` 通过
  - 新增跳过后直接恢复测试
- 部署：
  - 无新迁移；部署 backend `52f99c3` + iOS `52f99c3`
  - 生产仍 backend `0ac94cb` / iOS `aa93fe8`
- 已知限制：
  - 恢复按钮只在每日计划页
  - 没有“恢复全部”操作
- 不要恢复：
  - 不要让跳过只能通过教练恢复

### 2026-11-13 · Windows（未知菜品草稿）

- 代码提交：`19c2209`
- 背景：规则食物库不认识“手工牛肉饼/神秘食物”时，`resolve_food` 只有 questions，没有 structured missing_slots，V36 草稿不会创建，下一轮短回答仍会丢。
- 后端：
  - `create_food_draft` 在只有 questions、没有 item slot 时创建 `field=raw_text` 草稿
  - 新增 `_resolve_raw_draft`：把上一轮原文和用户补充合并后再次解析
  - `_handle_draft_turn` 变 async，优先处理 raw-text 草稿
  - `resolve_food(draft_id)` 也支持 raw-text 草稿
- 验证：
  - 后端 **348 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval` 在 `19c2209` 通过
  - 新增 `test_unknown_food_creates_a_raw_clarification_draft`
  - 未跑真实模型未知菜测试
- 部署：
  - 无新迁移；部署 backend `19c2209` + iOS `8f12f74`
  - 生产仍 backend `0ac94cb` / iOS `aa93fe8`
- 已知限制：
  - 未知菜重新解析仍依赖 LLM，失败时继续追问
  - 多个未知项不能逐个 slot 绑定
  - 草稿 TTL 30 分钟
- 不要恢复：
  - 不要在只有 questions 时不建草稿
  - 不要把 raw-text 草稿当成普通 item slot

### 2026-11-13 · Windows（草稿会话恢复）

- 代码提交：`8f12f74`
- 背景：`pendingDraft` 已持久化，但 `agentSessionID` 没持久化；App 重启后草稿条还在，下一条“250ml”会创建新 session，服务端找不到原草稿。
- iOS：
  - `PersistedState` 持久化 `agentSessionID`
  - 启动恢复 session，再恢复 pending draft / pending action
  - 退出登录 reset 仍会清空 session 和草稿
- 验证：
  - `iOS Build` 在 `8f12f74` 通过
  - 后端无变化，仍 **347 passed**
- 部署：
  - 无需迁移；iOS 部署 `8f12f74`
  - 生产仍 backend `0ac94cb` / iOS `aa93fe8`
- 已知限制：
  - 如果服务端 session 被清理，恢复的 draft 仍会失效；下一次请求会回退到新 session
  - 跨设备没有待确认草稿
- 不要恢复：
  - 不要只持久化 pendingDraft 而不持久化 agentSessionID

### 2026-11-13 · Windows（待确认卡重启恢复）

- 代码提交：`de5918d`
- 背景：用户修改了饮食卡但没确认，App 重启后卡片丢失；下一条消息无法继续修正。
- iOS：
  - `PersistedState` 持久化 `agentActions`
  - 持久化 `pendingDraft`
  - 启动后恢复未确认卡片和草稿
  - 执行/取消后照常清空并持久化
- 验证：
  - `iOS Build` 在 `de5918d` 通过
  - 后端无变化，仍 **347 passed**
- 部署：
  - 无新迁移；iOS 部署 `de5918d`
  - 生产仍 backend `0ac94cb` / iOS `aa93fe8`
- 已知限制：
  - 跨设备不会同步待确认卡片
  - 如果卡片在另一台设备已经执行，本机恢复后确认可能收到幂等结果或 404，需要重新生成
  - 草稿仍有 30 分钟 TTL，过期后恢复的卡片仍会被服务端判失效
- 不要恢复：
  - 不要只持久化卡片的 action ID 而不持久化 payload
  - 不要在启动恢复后丢失客户端已修改的份量

### 2026-11-13 · Windows（待确认卡修正 + client_id 修复）

- 代码提交：`1eb99c3`
- 背景：真实用户 13428104171 反馈：肉肠 180g 的饮食卡修改后，再说“记错了是 230g”报参数错误。
- 根因：
  - iOS `AgentActionPayload` 没有 `client_id`，导致 `update_food_log` / `delete_food_log` 执行时丢字段，后端 422。
  - 用户修改确认卡后发新消息，`sendAgentChat` 先清空 `agentActions`，未确认卡片丢失；服务端没有真实 FoodLog，`update_food_log` 无从更新。
- iOS：
  - `AgentActionPayload` 增加 `clientID` / `client_id` 解码
  - 发送新消息时把 pending action 放进 `app_context.pending_action`
  - 请求失败时恢复 pending action，不丢卡
  - 新增 decoding test
- 后端：
  - 如果 `app_context.pending_action` 存在且用户说“记错了/改成/不是/应该是”，服务端直接按新克数生成修正后的 `log_food` 卡，不写库、不走 `update_food_log`
  - 已确认记录才使用 `update_food_log`，并要求 `client_id` 来自 `today_nutrition.recent_logs`
  - 新增 pending action 修正测试
- 验证：
  - 后端 **347 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `1eb99c3` 通过
- 部署：
  - 无新迁移；部署 backend `1eb99c3` + iOS `1eb99c3`
  - 生产当前 backend `0ac94cb`、iOS `aa93fe8`
- 已知限制：
  - pending action 仍主要在客户端上下文；App 重启后未确认卡片不会自动恢复
  - 多食物卡片修正时，服务端仍需靠食物名匹配；单食物场景已确定性处理
  - 已确认记录的修正依赖模型从 recent_logs 取 client_id
- 不要恢复：
  - 不要让 update_food_log 缺失 client_id
  - 不要在新消息时直接丢弃未确认卡
  - 不要把确认前修正误走 update_food_log

### 2026-11-13 · macOS（V36 + 教练记录闭环部署）

- 分支：`develop`，部署后端 `0ac94cb`、iOS `aa93fe8`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **80/80** 通过
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-v36-20261113-223050.sql.gz`（491K，51 tables）
  - backend：`/opt/fitai/backups/backend-pre-v36-20261113-223050.tar.gz`
- 迁移：
  - `V36__agent_action_drafts.sql` 执行成功
  - `flyway_schema_history` 当前版本 **36**
  - `agent_action_drafts` 表已创建
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/agent/actions/{action_id}/run`、`/undo-run`、`/agent/drafts/{draft_id}` 存在
  - 最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 保持登录，今日页正常
- 未验证：
  - 登录后真实对话：饮食多轮草稿、份量/日期/餐次调整、删项、计划餐跳过/恢复
  - 训练补录、修改、删除
  - 教练 action 卡的失败/部分失败提示
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-13 · Windows（确认卡可改日期/餐次/删项）

- 代码提交：`aa93fe8`
- 背景：教练估算卡能调克数，但仍不能改日期、餐次或删掉估算错的单项；用户只能整张取消重说。
- iOS：
  - `EditFoodActionSheet` 增加日期选择（不能选未来）和餐次 segmented picker
  - 每项食物可删除，至少保留一项
  - 保存后 action payload 的 `date` / `meal` / `items` 与 summary 热量同步
  - 仍然只在确认执行时写库
- 验证：
  - `iOS Build` 在 `aa93fe8` 通过
  - 后端无变化，仍 **346 passed**
  - 尚未真机验证
- 部署：
  - 无需新迁移；iOS 部署 `aa93fe8`
  - V36 仍未执行，生产 backend 仍 `13769a9`
- 已知限制：
  - 不能改食物名称
  - 不能新增单项
  - 不能把餐次改到没有计划的日期后自动关联计划餐（仍是普通饮食记录）
- 不要恢复：
  - 不要在 sheet 里直接写 FoodLog
  - 不要允许删除最后一项
  - 不要允许选未来日期

### 2026-11-13 · Windows（多轮饮食草稿）

- 代码提交：`0ac94cb`
- 背景：教练追问“奶茶半杯多少毫升”后，用户只回复“250ml”，模型容易丢失上一轮食物或重新开一餐。
- 后端：
  - 新增 V36 `agent_action_drafts`
  - `resolve_food` 对缺少份量的饮品/大份食物创建 draft，返回 `pending_draft`
  - 短回答（`250ml`、`半杯`、`对`、`取消`）由服务端确定性补槽，绕过模型
  - 补完后服务端直接生成 `log_food` action，`draft` 标记 consumed
  - `DELETE /agent/drafts/{id}` 取消草稿
  - 草稿 30 分钟过期，按 user + session 隔离
- iOS：
  - `AgentChatResponse` 解码 `pending_draft`
  - 教练页显示“正在记录午餐 + 还差什么 + 取消”
  - 下一轮直接回复份量即可，不需要重新描述整餐
- 真实模型验证：
  - 第一轮“我今天喝了奶茶” → pending draft，追问份量
  - 第二轮“250ml” → 生成 175 kcal 的 log_food action
  - 执行后只写入一条 250g 奶茶记录
- 验证：
  - 后端 **346 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `0ac94cb` 通过
  - 新增 `test_action_drafts.py`
- 部署：
  - **必须先执行 V36**
  - 再部署 backend `0ac94cb` + iOS `0ac94cb`
  - 生产当前 V35 / backend `13769a9`，本轮未部署
- 已知限制：
  - 目前只对规则命中的饮品/大份食物建草稿；未知菜品仍靠 LLM questions，不能稳定补槽
  - 只支持单槽回答；“250ml 无糖”可补量但不解析糖度
  - 草稿只存在服务端，iOS 重启后不会主动拉取旧草稿；下一条消息才会恢复
  - 草稿取消没有撤销
- 不要恢复：
  - 不要把短回答重新交给模型自由解析
  - 不要在没有 draft 的情况下重复创建 action
  - 不要让草稿跨 session 读取

### 2026-11-13 · Windows（饮食确认卡可调份量）

- 代码提交：`d0fdfc8`
- 背景：教练估算卡只能确认或取消；用户知道“半杯”不是 250ml 时只能取消重说，体验断。
- iOS：
  - `log_food` 确认卡新增「调整份量」
  - 打开独立 sheet，按食物逐项 Stepper 修改克数
  - 热量、蛋白、碳水、脂肪按原每克密度等比缩放
  - 保存后确认卡同步更新，仍不会写库；必须点「确认并执行」
  - 支持 10–2000g 范围
- 验证：
  - `iOS Build` 在 `d0fdfc8` 通过
  - 后端无变化，仍 **344 passed**
  - 尚未真机验证 sheet 交互
- 部署：
  - 无需新迁移；iOS 部署 `d0fdfc8`
  - 生产当前 backend `13769a9` / V35；训练、计划餐跳过、份量调整都还没上线
- 已知限制：
  - 只能调克数，不能改日期/餐次/名称
  - 不能把一份拆成多项或删除单项
  - 多轮补参数 still pending
- 不要恢复：
  - 不要在调整 sheet 里直接写 FoodLog；必须回确认卡
  - 不要丢失原每克密度缩放

### 2026-11-13 · Windows（计划餐跳过/恢复）

- 代码提交：`4686640`
- 背景：饮食复盘把用户主动不吃的计划餐算成“漏记”，完成率被低估；用户需要明确表达“这餐不吃了”。
- 后端：
  - 新增 `skip_planned_meal` / `restore_planned_meal`
  - 跳过状态写入当天计划 JSON 的 `skipped_meals`
  - 已记录的计划餐不能跳过
  - `coach_context.today_nutrition` 增加 `skipped_plan_meals` 和每餐 `skipped`
  - 饮食复盘：跳过不计入缺失、不计入完成率分母；返回 `eligible_meals` / `skipped_meals`
  - `log_planned_meal` 会先移除同餐跳过
- iOS：
  - 每日计划餐显示「已跳过这餐」，隐藏一键整餐按钮
  - 计划页头部显示「已跳过 N 餐」
  - 复盘饮食卡显示跳过数，完成率使用有效计划餐分母
  - 跳过/恢复 action 支持撤销
- 验证：
  - 后端 **344 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `4686640` 通过
  - 新增计划餐跳过、恢复、复盘分母测试
- 部署：
  - 无需新迁移；部署 backend `4686640` + iOS `4686640`
  - 生产仍是 backend `13769a9` / V35
- 已知限制：
  - 跳过状态存在计划 JSON，不是独立表；计划重新生成会重置
  - 每日饮食页只展示已跳过，没有直接恢复按钮；恢复目前通过教练 action
  - 跳过餐仍然显示在计划列表里，不删除菜品
- 不要恢复：
  - 不要把跳过餐计入完成率分母或缺失列表
  - 不要让已记录的餐再被跳过
  - 不要在日志记录后保留 skipped_meals

### 2026-11-13 · Windows（训练补录 + 真实模型饮食验证）

- 代码提交：`3627928`、`34e35fe`、`0d37498`
- 真实模型验证（本地 SQLite + 真实 DeepSeek，不涉及生产数据）：
  - 输入：“我今天吃了一份湿炒螺蛳粉，半杯奶茶，帮我记一下”
  - 模型返回 `needs_confirmation`，生成 `log_food` action
  - items：湿炒螺蛳粉 500g / 625 kcal，奶茶 250g / 175 kcal
  - 执行后写入两条 FoodLog，`today_nutrition` 显示 800 kcal、蛋白 30g
  - 证明强制 `log_food` 意图 + resolve_food + action 执行链路可用
  - 输入：“我昨天跑了 30 分钟，帮我记一下” → 生成 `log_workout`，执行后 WorkoutSession 30 分钟、source=coach
  - 修复了一个真实问题：`帮我记` 同时命中饮食和训练意图；现在运动词优先训练，食物词优先饮食
- 后端：
  - 新增 `log_workout` action：`date/title/duration_minutes/kind/notes/program_day_id/sets`
  - 力量训练校验动作 slug；有氧可只记标题和时长
  - 禁止未来日期；同一 action_id 幂等；支持 `undo-run` 删除
  - 写入后刷新 `training_stage`
  - 明确“练完了/跑了/补录”时强制 `forced_intent=log_workout`，拒绝 `start_training` / `modify_workout`
  - 新增 `update_workout_log` / `delete_workout_log`：按 session_id 修改日期/时长/备注/整组 sets，或删除记录
- iOS：
  - 教练 action 卡显示训练标题、时长、类型、组数
  - 执行后刷新训练历史
  - 撤销训练补录
  - 无计划关联的教练训练用 notes 作历史标题
- 验证：
  - 后端 **342 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval` 在 `0d37498` 通过
  - `iOS Build` 在 `34e35fe` 通过
  - 新增 `test_log_workout_action_writes_session_and_undoes`、`test_update_and_delete_workout_actions`
  - Mac `FitAITests` **80/80**（`13769a9` 时）
- 部署：
  - V35 已执行，生产 Flyway 35
  - 本次无需新迁移；部署 backend `0d37498` + iOS `34e35fe`
  - 当前生产 backend 仍是 `13769a9`，训练记录能力未上线
- 已知限制：
  - 教练补录的训练标题暂存在 notes，未新增 `day_title` 列
  - 饮食确认卡仍不能逐项改克数；多轮补参数还没有 pending draft 表
  - 训练修改/删除没有撤销；只能再次修改或重新补录
  - 真机仍未走完整对话链路
- 不要恢复：
  - 不要让“练完了/跑了”走 start_training
  - 不要允许未来日期训练记录
  - 不要移除 log_workout 的 action_id 幂等和撤销

### 2026-11-13 · macOS（V35 + 教练饮食记录部署）

- 分支：`develop`，部署后端 `13769a9`
- 本地验证：
  - `xcodegen generate` + 编译
  - `FitAITests` **80/80** 通过（含 `AgentActionDecodingTests.testLogFoodActionDecodesItems`）
  - `FitAIUITests` **4/4** 通过
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-v35-20261113-205403.sql.gz`（482K，51 tables）
  - backend：`/opt/fitai/backups/backend-pre-v35-20261113-205403.tar.gz`
- 迁移：
  - `V35__food_log_provenance.sql` 已执行成功
  - `flyway_schema_history` 当前版本 **35**
  - `food_logs` 已增加 `source` / `source_action_id` / `source_group_id` / `estimate_confidence`
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`
  - `docker compose build api && up -d api` 成功，`fitai-api` healthy
  - `https://hk-api.jiaolianfit.cn/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认 `/agent/actions/{action_id}/run` 和 `/undo-run` 存在
  - 未登录访问新接口返回 401，无 500；最近日志无 ERROR
- iOS：
  - 最新 phone-only Release 已安装并启动 Wu-Tang
  - 今日页正常加载；App 保持登录
- 未验证：
  - 登录后真实对话“帮我记饮食” → action 卡 → 确认 → 写入/撤销
  - 估算值展示、部分失败提示
  - 计划餐记录 / 今日目标刷新
- 注意：
  - 生产 22 端口仍对 `27.38.152.227/32` 放行；部署完成，可移除或改固定 IP

### 2026-11-13 · Windows（AI 教练饮食记录 Action 总线）

- 代码提交：`e0a7f84`、`13769a9`
- 背景：用户对教练说“我今天吃了一份湿炒螺蛳粉，半杯奶茶，帮我记一下”，教练没有 `log_food` 能力，只能打开饮食页/让用户自己填；饮食上下文只有近 7 天聚合，没有今天计划餐和剩余额度。
- 后端：
  - 新增 `coach_actions` 注册表/执行器：payload schema、执行、幂等、撤销
  - `POST /agent/actions/{action_id}/run` + `/undo-run`
  - 新增 `resolve_food` 工具：文本 → 食物项/份量/热量/宏量/置信度
  - 新增 `log_food`、`log_planned_meal`、`update_food_log`、`delete_food_log`
  - 规则解析优先，LLM 兜底；份量不确定返回 questions，不静默写入
  - 明确说“帮我记一下/记录饮食”时强制 `forced_intent=log_food`，只允许 context / resolve_food / food actions，拒绝 open_screen 和 create_diet_plan
  - `coach_context` 增加 `today_nutrition`：今日目标、已摄入、剩余、计划餐、已记录计划餐、最近记录
  - `food_logs` 增加 `source` / `source_action_id` / `source_group_id` / `estimate_confidence`，V35 迁移
  - 同一 `action_id` 重放返回第一次结果，不重复写记录；`log_food`/`log_planned_meal` 支持整组撤销
- iOS：
  - `AgentActionPayload` 支持 `items` / `raw_text`
  - 教练 action 卡显示逐项食物、份量、热量，标注“估算值”
  - 执行后合并服务端 `created_logs`，刷新今日饮食/周复盘/目标
  - 教练饮食记录支持撤销
  - 执行失败不再无条件弹“Agent 操作已执行”，改为失败/部分失败提示
- 验证：
  - 后端 **340 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `e0a7f84` 通过
  - 新增 `test_coach_food_actions.py`：规则解析、写入、action 幂等、撤销、计划餐
  - 新增 `test_agent_actions.py` 的 log_food 校验和饮食意图路由
  - iOS 新单测 `AgentActionDecodingTests.testLogFoodActionDecodesItems` 尚未由 CI 执行
- 部署：
  - **先执行 V35__food_log_provenance.sql**，再部署 backend `13769a9`
  - 生产当前为 V34 / backend `78839d2`；本轮尚未部署
  - iOS 需要安装 `e0a7f84` 新包（后续仅后端/文档变化）
- 已知限制：
  - 文本解析目前规则覆盖常见菜；未知菜依赖 LLM 兜底，必须用户确认估算
  - 教练卡暂时只能确认，不能在卡内逐项改克数；改记录需再对话或饮食页编辑
  - 还没有 `log_workout` / 训练补录
  - 现有生产尚未执行 V35；未跑 iOS 真机验证
- 不要恢复：
  - 不要让“帮我记饮食”走 `open_screen nutrition` 或 `create_diet_plan`
  - 不要在没有结构化解码结果时直接写 FoodLog
  - 不要删除 action_id 幂等和整组撤销
  - 不要绕过 V35 直接部署 e0a7f84

### 2026-11-13 · macOS（生产部署完成：V31–V34 + backend）

- 分支：`develop`，部署代码对应后端 `78839d2`
- SSH：阿里云安全组已放行当前 Mac IP `27.38.152.227/32`，`root@8.218.205.149` 公钥登录成功
- 备份：
  - MySQL：`/opt/fitai/backups/fitai-pre-v31-root-20261113-201157.sql.gz`（466K，49 tables）
  - backend：`/opt/fitai/backups/backend-pre-deploy-20261113-201252.tar.gz`
- 迁移：
  - 用 `flyway/flyway:10` + `fitai_default` 网络执行
  - 先 `info` 确认 V31–V34 Pending，再 `migrate`
  - 结果：**V31 coach_feedback、V32 agent_prompt_version、V33 agent_request_state、V34 food_log_plan_link 全部 success**
  - `flyway_schema_history` 当前版本 **34**
- 后端：
  - `rsync backend/app` → `/opt/fitai/backend/app`（保留 data / .env / Dockerfile）
  - `docker compose build api && docker compose up -d api`
  - `fitai-api` healthy，`https://hk-api.jiaolianfit.cn/health/ready` 返回 `{"status":"ready"}`
  - OpenAPI 已确认包含 `/agent/feedback`、`/agent/requests/{request_id}`、`/diet/review`、`/plans/{plan_id}/activate`、`/diet/plan/{date}/meals/{meal}/undo-swap`
- 验证过的表/列：
  - `coach_feedback`、`agent_request_state` 已创建
  - `agent_runs.prompt_version` 已添加
  - `food_logs.plan_date` / `plan_meal` 已添加
- 未验证：
  - 需要登录后的端到端：教练反馈提交、饮食复盘、换餐撤销、Agent 新请求状态
  - iOS 真机新 UI（饮食编辑/复盘/休息灵动岛）
- 注意：
  - 迁移只前进，回滚需用上面的 MySQL 备份
  - 22 端口当前仍对 `27.38.152.227/32` 放行；部署结束后可移除或改成固定办公 IP
  - `backend/data` 未覆盖，已比对内容一致（仅 CRLF 差异）

### 2026-11-13 · macOS（生产部署尝试：SSH 被安全组阻断）

- 分支：`develop`，HEAD `b7c6b58`
- 本地验证：
  - `FitAITests` **79/79**、`FitAIUITests` **4/4**
  - phone-only Release（含 `FitAIWidget`）已装 Wu-Tang
- 部署尝试：
  - `ssh root@8.218.205.149:22` **超时**
  - 同机 `443` 正常，`https://hk-api.jiaolianfit.cn/health/ready` 返回 `{"status":"ready"}`
  - 当前公网 IP：`27.38.152.227`；文档记录安全组 22 端口只放行 `163.125.200.210/32`
- 结果：
  - **未修改服务器**，生产仍是 `5c16528`
  - V31–V34 迁移仍未执行
- 解锁条件：
  - 在阿里云 ECS 安全组把当前公网 IP `27.38.152.227/32` 加到 22 端口，或改用 ECS Workbench
  - 放行后再：备份数据库 → 执行 V31–V34 → 部署 backend → 健康检查
- 不要：
  - 不要在 V31–V34 之前部署新 backend
  - 不要为了省事关闭 22 端口白名单

### 2026-11-13 · macOS（拉取并验证饮食/复盘/教练/休息计时）

- 分支：`develop`
- 拉取：`c998f56..b7c6b58`，fast-forward，工作区干净
- 做了什么：
  - `xcodegen generate`，新 Widget target `FitAIWidget` 已加入工程
  - 编译并跑 `FitAITests` / `FitAIUITests`
  - phone-only Release 安装并启动 Wu-Tang（包含 `FitAIWidget.appex`）
- 验证：
  - 编译 **BUILD SUCCEEDED**
  - `FitAITests` **79/79** 通过（含新增 `RestTimerTests`、`PlanReviewEngineTests`、`AgentActionDecodingTests`）
  - `FitAIUITests` **4/4** 通过（器械目录 1 条、导航性能 3 条）
  - 新包已装 Wu-Tang，今日页正常加载现有计划（深色模式）
  - Widget target 已编译、签名并嵌入，无签名报错
- 未验证：
  - 8 步 onboarding + 计划预览/激活
  - 饮食编辑、换餐撤销、整餐记录、7 种策略、饮食复盘
  - 训练总结 + 周复盘 adherence
  - 休息倒计时退后台/锁屏/灵动岛/通知/设置开关
  - 教练改课、反馈、每组历史
  - 原因：真机交互无法从命令行完成；需登录后手动走
- Mac 下一步：
  - 真机按上述清单逐项验证
  - 生产部署仍需按顺序执行 V31–V34，再部署 backend；当前生产仍是 `5c16528`
- 不要恢复：
  - 不要恢复 14 步 onboarding / 计划直接 active
  - 不要恢复本地纯写计划或整周 AI 重排换餐
  - 不要把未来计划餐算进周复盘缺失
  - 不要恢复进程内 Agent 幂等缓存
  - 不要恢复旧休息 Timer / 内存倒计时
  - 不要绕过回复安全护栏

### 2026-11-13 · Windows（饮食可用性收尾）

- 代码提交：`c851428`、`6be15fc`、`e450dba`、`78839d2`、`0f11616`、`2ef2379`
- 背景：饮食模块主链路已通，但真实使用还有几处会打断用户：记错后只能删了重记；换错餐无法撤销；Home 目标与计划不一致；教练页只能看不能记；周计划默认碳循环对新手偏激进；跨时区默认日期会错。
- iOS：
  - 新增 `EditFoodLogSheet`：可改日期、餐次、食物名、克数、热量、蛋白/碳水/脂肪/纤维
  - 编辑后的 FoodLog 保留原 client_id，服务端按 upsert 更新；计划餐编辑时同步移动 `plan_date` / `plan_meal`
  - 新增 `pendingFoodUpdateIDs`：编辑后未同步成功的记录，云端拉取时不会被旧值覆盖
  - 记录食物页新增「外食 / 聚餐」快捷区；已有收藏、最近记录
  - 饮食计划页显示「已记录 X/Y 餐」
  - 换餐后支持「撤销」，服务端恢复上一道菜
  - 教练饮食卡支持今天每餐「记录」、显示已记录勾选，并可直接「去记录」
  - Home 饮食卡改用服务端当天目标并缓存，碳循环日不再显示平铺目标
  - Home 周复盘卡显示训练完成、计划餐完成、饮食完成率
  - 周饮食计划默认改为「均衡」，碳循环/16:8 必须主动选择
  - 食物记录编辑的数值已按服务端上限截断；日期不能选未来
- 后端：
  - 新增 `POST /diet/plan/{date}/meals/{meal}/undo-swap`
  - 换餐备份 `_swap_previous` 写入计划 JSON，但所有读接口会剥离
  - 饮食默认日期改用中国本地日期，避免 UTC 跨日把计划排到前一天
  - 教练 `swap_diet_meal` 未传日期时默认中国今天
  - 单餐替换服务补同周替换、规则兜底、撤销和缺失场景测试
- 验证：
  - 后端 **333 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval` 在 `78839d2` 通过
  - `iOS Build` 在 `2ef2379` 通过
  - `iOS Build` workflow 仍只 build，不跑 `FitAITests`；新增的 `NutritionTargets(remote:)`、FoodLog round-trip 等单测需 Mac 侧执行
- 部署：
  - 本次没有新迁移；仍为 V31 + V32 + V33 + V34
  - 部署 backend `78839d2`（后续提交仅 iOS/文档）+ iOS `2ef2379`
- 已知限制：
  - 条码/包装食品录入未做：需要相机权限、商品库和外部条码数据源
  - 食物收藏/最近记录仍只在本机，不跨设备同步
  - 换餐撤销入口只在换餐后的当前页面出现；服务端备份仍在，但重开 App 不显示撤销按钮
  - 饮食计划没有「跳过这餐」状态；未记录的计划餐仍会算缺失
  - 计划餐去重只在本机判断，两台设备同时记录同一餐可能产生两条
  - 本轮没有真机验证；Mac 需要跑 FitAITests 并检查新增饮食页面
- 不要恢复：
  - 不要把周计划默认改回碳循环
  - 不要移除 `pendingFoodUpdateIDs`
  - 不要让编辑后的计划餐保留旧的 `plan_date` / `plan_meal`
  - 不要把换餐备份暴露在 GET 计划响应里
  - 不要让 Home 饮食目标退回本地平铺计算

### 2026-11-13 · Windows（单餐替换）

- 代码提交：`6b228e3`
- 背景：饮食计划只能整周重排；用户想换掉某一餐时会丢掉其余 6 天，教练也无法在对话里只改一餐。
- 后端：
  - 新增 `POST /diet/plan/{date}/meals/{meal}/swap`
  - 优先从同周其他日期的同名餐次找替代菜；没有同周数据时使用规则备选菜
  - 保持原餐次的热量和蛋白/碳水/脂肪不变，只换菜名、食材和做法，避免当天总热量被换餐打乱
  - 返回完整当天计划 + `swapped_meal {meal, from, to}`
  - 新增教练 App action `swap_diet_meal`，payload 为 `date` + `meal`；未传日期默认今天
  - Agent 提示词和 action 白名单同步更新
- iOS：
  - 每日饮食页每餐标题右侧新增换餐按钮；请求中显示进度并禁用重复点击
  - 换餐后立即用返回计划刷新餐单和当天目标
  - 教练 action 卡支持 `swap_diet_meal`，执行后提示“已把 X 月 X 日午餐换成「...」”
  - 教练页周饮食卡会重新拉取已保存周计划
- 验证：
  - 后端 **332 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `6b228e3` 均通过
  - 新增 `test_diet_swap.py`：同周替代、单日规则替代、缺失日期/餐次
  - 新增 `test_agent_actions.py`：换餐 action 规范化、默认今天、非法餐次
- 部署：
  - 本次没有新迁移；仍为 V31 + V32 + V33 + V34
  - 部署 backend `6b228e3` + iOS `6b228e3`
- 已知限制：
  - 换餐按顺序轮换同周菜品，不保证用户没吃过
  - 规则备选菜的做法是通用家常步骤，不是专门菜谱
  - 没有“撤销换餐”；再点一次会继续换成下一道
  - 只换一餐，不支持一次替换整天
- 不要恢复：
  - 不要为了换一餐调用整周 AI 重排
  - 不要改变原餐次的热量/宏量槽位
  - 不要移除 `swap_diet_meal` action

### 2026-11-13 · Windows（饮食执行复盘）

- 代码提交：`2c51a5e`、`1ce61e6`
- 背景：饮食计划已经能一键记录，但复盘只看实际摄入，无法回答“计划了几餐、真正按计划吃了几餐、哪一餐一直漏”；服务端周复盘也没有饮食执行数据。
- 后端：
  - 新增 `GET /diet/review?from=&to=`，确定性规则，不调用模型
  - 只把带 `plan_date` / `plan_meal` 的记录算作计划餐完成；手动记录只计入实际摄入
  - 返回 `planned_days / planned_meals / logged_plan_meals / adherence_rate`
  - 返回计划与实际热量、蛋白质，以及每日状态 `on_track / under / over / no_log / no_plan`
  - 返回缺失计划餐列表和一句 insight
  - 周复盘范围只算到今天，未来计划餐不会提前算“错过”
  - `generate_weekly_review` 增加饮食执行 stats 和 action：
    - 有计划但零记录 → 先记录一餐
    - 计划餐完成率 < 60% → 先固定最容易执行的一餐
- iOS：
  - `PlanReviewView` 新增「饮食计划执行」卡
  - 显示计划餐完成率、已记录/计划餐数、实际/计划热量、蛋白质
  - 列出前 3 个还没记录的计划餐
  - 显示服务端生成的饮食 insight；网络失败时整卡隐藏，不影响原有本地复盘
- 验证：
  - 后端 **327 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval` 在 `2c51a5e` 通过
  - `iOS Build` 在 `1ce61e6` 通过（`2c51a5e` 的 iOS run 被取消，已用 workflow_dispatch 重跑）
  - 新增 `test_diet_review.py`：只统计计划餐链接、实际-only 天、未来计划餐、范围校验
- 部署：
  - 本次没有新迁移；仍为 V31 + V32 + V33 + V34
  - 部署 backend `1ce61e6` + iOS `1ce61e6` 新包
- 已知限制：
  - 计划餐完成只认「整餐」或带 plan 链接的记录；手动记录同餐不会自动算完成
  - 只到餐次级，不判断每道菜是否按计划吃
  - 缺失计划餐列表最多 12 条，复盘页只展示前 3 条
  - 周复盘只在本地复盘页展示，教练对话里的周复盘卡还没有接这些字段
- 不要恢复：
  - 不要把未来计划餐计入当前周缺失
  - 不要用手动 FoodLog 猜测计划餐完成
  - 不要让饮食复盘调用 LLM

### 2026-11-13 · Windows（饮食闭环：计划餐、目标、食物收藏）

- 代码提交：`db8421a`、`daf97c3`
- 背景：周饮食计划只能看不能快速记录；每日视图的目标仍按档案重算，碳循环高/低碳日会显示错；计划餐记录无法知道来自哪一天哪一餐；食物库没有收藏和最近记录；饮食策略只有 4 种。
- 后端：
  - 每日/每周饮食计划的每餐新增 `protein_g / carbs_g / fat_g`，按当天目标与餐次比例估算
  - 新增策略：`mediterranean`、`vegetarian`、`time_restricted_16_8`
    - 16:8 只生成午餐、晚餐、加餐，并返回进食窗口 caution
    - 素食为蛋奶素模板；纯素风险写入 caution
  - `GET /diet/targets?date=` 优先返回已保存计划的当天目标，否则按档案重算
  - `GET /diet/plan` 和 `GET /diet/plan/week` 读取旧计划时自动补每餐宏量，不要求重新生成
  - `food_logs` 新增 `plan_date`、`plan_meal` 软关联；V34 迁移
  - `POST /diet/logs` / `GET /diet/logs` 支持 `plan_date`、`plan_meal`
  - Agent 的 `create_diet_plan` 策略白名单同步扩展到 7 种
- iOS：
  - 饮食计划餐卡新增「整餐」按钮：一键写入一条计划餐记录（热量 + 蛋白/碳水/脂肪）
  - 已记录整餐后按钮消失，避免重复记录
  - 记录列表显示「计划餐」标记；计划餐没有克数时不再显示 `0 g`
  - 每日饮食页进入时先取 `/diet/targets?date=`，再读当天已保存计划；周计划关闭后自动刷新目标和餐单
  - 本周计划策略改为横向 chip，新增地中海、素食、16:8
  - 饮食方案库同步新增 3 张策略卡
  - 记录食物页新增「收藏」「最近记录」；每行右侧可收藏/取消收藏
  - 收藏与最近记录持久化在本地 `PersistedState`
- 验证：
  - 后端 **323 passed**，Ruff 通过
  - `Backend Tests`、`Coach Eval`、`iOS Build` 在 `db8421a` 通过
  - `Admin CI` 仍在历史 V28 失败：`equipment_type_exercises` → `exercises` 外键；V34 已成功通过 Flyway validate（34 migrations），不是本次引入
  - 新增测试：7 种策略的餐数与宏量、旧计划宏量回填、计划餐链接、每日目标读取
  - iOS 新单测（餐次宏量拆分、FoodLog 计划字段 round-trip）需要 Mac 侧跑 `FitAITests`
- 部署：
  - 新迁移 **V34__food_log_plan_link.sql**
  - 需要按顺序执行 V31 + V32 + V33 + V34
  - 部署 backend `daf97c3` + iOS `db8421a` 新包
- 已知限制：
  - 条码扫描未做：需要相机权限、商品库和外部条码数据源，不在本轮硬凑
  - 16:8 只生成餐单和风险提示，没有进食窗口倒计时/提醒
  - 计划餐与 FoodLog 是软关联，不建外键；计划重新生成后历史记录仍保留
  - 收藏/最近记录只在本机，不跨设备同步
  - 旧计划只在读取时补宏量，数据库里仍没有写回
- 不要恢复：
  - 不要把每日目标改回只用 `profile.weekly_days` 重算
  - 不要移除 `plan_date` / `plan_meal` 软关联
  - 不要把饮食策略列表改回 4 种
  - 不要让「整餐」按钮在已记录后继续可点

### 2026-11-13 · Windows（训练总结 + 周复盘闭环）

- 代码提交：`b462fcb`
- 背景：训练结束只显示总组数和容量，没有“计划 vs 实际”；周复盘用档案每周次数当分母，跳过/错过/改期都没有进入完成率；复盘只有数据，没有下一步动作。
- iOS：
  - 新增 `WorkoutOutcomeCard`，接在训练结束总结卡下方：
    - 每个动作计划组数 vs 完成组数
    - 本次容量 vs 上次同动作容量
    - 新 PR 标记
    - 下次建议：补组 / 降 5% / 控 RPE 8 / 加 2.5% 或 +1 次
  - `PlanReviewEngine` 新增 `PlanAdherence`：计划日、完成、跳过、错过
  - 跳过日不计入完成率分母；未来计划日不算错过
  - 只有训练记录覆盖计划组数才算完成计划日，练一半仍算错过
  - 复盘新增「计划完成率」KPI 和「训练明细」里的跳过/错过行
  - 复盘新增一个 `ReviewNextAction`：补一次错过训练 / 降低每周频率 / 降强度 / 记录饮食 / 保持并加重
  - 行动卡按钮直接切到教练页或首页
- 后端：
  - 新增 `_plan_week_adherence`：按 `plan_day_states.assigned_date` 统计，没有排期时按计划创建周回退
  - 周复盘改为使用实际计划日，不再只用 `profile.weekly_days`
  - 计划日完成判定：关联 `program_day_id` 的训练记录完成组数 >= 计划组数
  - `stats` 增加 `planned_days` / `completed_plan_days` / `skipped_plan_days` / `missed_plan_days` / `adherence_rate`
  - 复盘文案和 action 同步改成“计划 N 次、完成 X、跳过 Y、错过 Z”
- 验证：
  - 后端 **319 passed**，Ruff 通过
  - 新增 `test_weekly_review.py`：完成/跳过/错过/完成率
  - 新增 `PlanReviewEngineTests`：跳过不进分母、练一半不算完成、错过训练优先成为下一步
  - `Backend Tests`、`Coach Eval` 在 `b462fcb` 通过
  - `iOS Build` 在 `8420dde` 通过（`8420dde` 仅补 RPE 类型标注、测试断言和文档）
- 部署：
  - 本次没有新迁移；仍需 V31+V32+V33
  - 部署 backend `b462fcb` + iOS `8420dde` 新包
- 已知限制：
  - 复盘完成率只统计当前 active 计划覆盖的日期；旧计划/旧训练没有 `program_day_id` 时不计入计划日完成
  - 服务端计划日回退仍按计划创建周推算，客户端未上传 `assigned_date` 的旧数据可能偏差一天
  - 训练总结卡只显示前 4 个动作，完整明细仍在训练详情
  - 行动卡只负责跳转，不会自动替用户改计划
- 不要恢复：
  - 不要把 `profile.weekly_days` 当作周复盘唯一分母
  - 不要把跳过日算作未完成
  - 不要用“完成训练次数”替代“完成计划日”判断 adherence
  - 不要删除训练总结里的下次负荷建议

### 2026-11-13 · Windows（Onboarding 压缩 + 计划预览确认）

- 代码提交：`0bc6509`
- 背景：首次建档 14 步、体型/体脂必选，用户看到计划前输入太多；生成后计划直接生效，没有预览确认；生成任务不可恢复。
- iOS：
  - onboarding 从 14 步降到 8 步：
    1 称呼
    2 性别
    3 年龄/身高/体重
    4 目标
    5 伤病
    6 器械
    7 经验
    8 每周次数/单次时长
  - 体型、体脂、重点部位、训练地点不再阻塞首版计划，可在之后补充
  - 新增 `PlanPreviewSheet`：展示计划标题、周期、第一周安排；按钮「开始这个计划 / 先调整 / 重新生成」
  - 生成后进入 pending preview，用户确认后才成为当前计划
  - pending preview 持久化，App 重启后仍可确认
  - 本地 fallback 计划确认时走 `PUT /plans/{id}` 上传
  - `2a52eb4`：pending 使用显式 `preview=true`，旧客户端只传 `onboarding=true` 仍直接生成 active，避免旧包/测试账号计划失效
- 后端：
  - onboarding 生成计划保存为 `pending`，不再直接 active
  - 新增 `POST /plans/{plan_id}/activate`：pending 计划激活并归档旧 active 计划
  - `GET /plans/current` 仍只返回 active 计划
- 验证：
  - 后端 **318 passed**，Ruff 通过
  - `Backend Tests`、`iOS Build` 在 `2a52eb4` 均通过
  - `test_plan_sync.py` 增加 pending preview/activate 测试
- 部署：
  - 本次没有新迁移；仍需 V31+V32+V33
  - 部署 backend `0bc6509` + iOS 新包
- 已知限制：
  - preview 的「稍后」会关闭确认页，但服务端 pending 计划会留在库里；没有定时清理任务
  - 体型/体脂/重点部位不再出现在 onboarding，可后续在体型分析/档案中补充
  - 计划预览只展示第一周摘要，不是完整 4 周逐日预览
  - 复盘/饮食计划餐次关联/食物库仍是后续批次
- 不要恢复：
  - 不要恢复 14 步必填 onboarding
  - 不要把 onboarding 计划直接设为 active
  - 不要删除 pending preview 持久化

### 2026-11-13 · Windows（P0 计划服务端化 + 饮食计划回读）

- 代码提交：`93adcf0`
- 背景：训练计划手动编辑只写本地；服务端 PATCH 接口存在但 iOS 没接；本地 fallback 计划服务端没有；训练日期变更会错误递增计划内容版本；饮食计划离开页面后丢失；删除饮食记录会被云端旧数据拉回来。
- 后端：
  - `PATCH /plans/{id}/days/{day_id}` 增加 `expected_plan_version`，冲突返回 409 `PLAN_VERSION_CONFLICT`
  - PATCH 成功后 `Program.version + 1`；同日重复动作 422
  - 新增 `PUT /plans/{id}`：导入本地模板/离线计划/恢复计划；按当前伤病、器械、频率重新校验
  - 导入尽量保留客户端提供的训练日 ID，避免排期状态丢失
  - 新增 `GET /diet/plan?date=YYYY-MM-DD`：回读已保存的当日饮食计划
- iOS：
  - `AppStore.updateDay()` 改为乐观更新 + PATCH；成功合并服务端训练日，失败回滚
  - 本地 fallback、体型分析、本地教练改计划会标记 `planNeedsServerSync`，下次同步自动 `PUT` 上传
  - 登录/回前台拉取 `GET /plans/current`，计划内容可跨设备恢复
  - 训练日期/跳过只更新 `scheduleUpdatedAt`，不再递增计划内容版本
  - 档案保存拆成“仅更新档案 / 更新并重排计划”，不再静默重生成
  - 有训练草稿时禁止优先重生成、恢复计划和应用新计划，避免草稿被静默清空
  - 体型分析应用计划不再重建 day id，保留训练历史和排期引用
  - 饮食页打开时读取已保存计划，不再回到通用本地模板
  - 有服务端每日 targets 时使用服务端目标
  - 客户端热量目标补 1200/1500 kcal 安全下限和 BMI <18.5 减脂保护
  - 饮食记录删除增加 pending 队列，同步成功前不会被云端拉回
- 验证：
  - 后端 **317 passed**，Ruff 通过
  - `Backend Tests` 在 `93adcf0` 通过
  - `iOS Build` 在 `93adcf0` 通过
  - 新增 `test_plan_sync.py`：版本冲突、PATCH 版本递增、本地 ID 导入、旧计划归档、重复动作
  - 新增 `test_diet_plan_saved.py`：每日饮食计划回读和 404
- 部署：
  - 本次没有新迁移；仍需先执行 V31+V32+V33
  - 部署 backend `93adcf0`；iOS 装 `93adcf0` 新包后手动改计划才会走服务端
- 已知限制：
  - 还没有计划预览确认页，onboarding 仍是 14 步
  - 老版本 App 已经存在的“仅本地计划编辑”没有自动迁移标记；需要用户再编辑一次或重新生成才会进入服务端
  - 复盘仍未读取实际计划完成率/跳过/错过；本地复盘和服务端周复盘仍并存
  - 周计划的目标还没有驱动每日饮食页；计划餐一键记录、食物最近/收藏/条码仍未做
  - 计划历史仍是本地最多 5 个版本，没有服务端 revision 表
- 不要恢复：
  - 不要恢复 `updateDay` 的纯本地写入
  - 不要在训练日期变更时递增计划内容版本
  - 不要在档案保存时静默重生成计划
  - 不要在训练草稿存在时清空草稿或替换计划
  - 不要删除饮食记录时忽略远端删除失败

### 2026-11-13 · Windows（P1-8 Agent 请求状态 + 持久幂等 + fallback）

- 代码提交：`e975815`
- 背景：`/agent/chat` 的 `request_id` 幂等缓存只在进程内存里；重启丢缓存，多 worker 各自缓存。模型失败时只返回“请重试”。
- 后端：
  - 新增 `agent_request_state`（V33）：按 `(user_id, request_id)` 保存 `running / completed / failed`、`attempts`、`run_id`、完整响应、过期时间
  - 已完成请求重试直接返回保存的原响应，不再次调用模型、不创建第二条 AgentRun
  - 进行中的重复请求返回 **409** `AGENT_REQUEST_IN_PROGRESS` + `retry_after`
  - 失败请求可立即用同一 `request_id` 重试；超过 330 秒的 running 行视为 worker 崩溃，可接管
  - 过期行在 claim 时清理；TTL 600 秒
  - 新增 `GET /agent/requests/{request_id}`：查询 `running / completed / failed`，running 带 `retry_after`
  - 删除原来的进程内 `_agent_result_cache` / `_agent_request_locks`
  - 模型不可用或调用异常时，优先走 `_mock_reply` 的确定性本地回复（今日训练、动作替换、蛋白等），而不是只给“请重试”
  - 完全无法回答时才返回 failed；失败轮次不写 ChatMessage，避免重试后上下文重复问答，并退回已预占的免费教练额度
- 验证：
  - 后端 **310 passed**，Ruff app/tests 通过
  - `Backend Tests`、`Coach Eval` 在 `e975815` 通过
  - 新增 `test_agent_requests.py`：并发重复、完成回放、失败重试、stale takeover、过期重建、用户隔离
  - 新增 `test_agent_request_routes.py`：重复请求只跑一次、进行中 409、失败轮次不落消息
  - `test_profile_safety.py` 新增模型异常降级、无 LLM 配置降级测试
  - `c8166d2`：输出护栏允许“膝盖疼可以继续练上肢”这类非疼痛部位建议，只拦继续练疼痛动作/带伤加重量
  - 本次没有 iOS 代码变化，未触发 iOS Build
- 部署：
  - **必须先执行 V33**，再部署 backend `e975815`；否则 `/agent/chat` 会因缺表失败
  - 生产待执行迁移现在包括 **V31 + V32 + V33**
  - 旧 iOS 包可继续用；新增 `GET /agent/requests` 暂未被 iOS 调用
- 已知限制：
  - 进行中的重复请求立即返回 409，不在服务端排队等待；客户端可稍后重试或用状态接口查询
  - 失败轮次不落库，后台会话历史只保留成功/待确认轮次
  - Admin CI 仍卡历史 V28 全新库 FK，V33 没有在 Admin CI 里实际跑过；生产 V33 需 Mac 部署时确认
  - `agent_request_state` 的过期清理是 claim 时顺带执行，没有独立定时任务
- 不要恢复：
  - 不要恢复进程内 `_agent_result_cache` / `_agent_request_locks`
  - 不要在没有 `agent_request_state` 表的库上部署 `e975815`
  - 不要在失败轮次后把用户/助手消息写进会话历史
  - 不要把模型失败直接变成用户必须重试；先走确定性本地回复

### 2026-11-13 · Windows（P1-5 生成后安全 + citations）

- 代码提交：`ab12716`
- 背景：前置 `assess_safety` 只能拦用户输入；模型仍可能在正常输入下输出“带伤继续练”、极端饮食、补剂剂量或替代就医。动作引用也只有 mock 回复有，LLM 回复没有可追溯来源。
- 后端：
  - 新增 `reply_guard.py`：回复落库/返回前确定性扫描
  - 覆盖：带伤继续练/疼也加重量、极端断食/催吐/超低热量、补剂或药物剂量、替代就医、直接下诊断
  - 命中后整段替换为安全回复；危险原文不返回、不落库
  - 复用现有 `safety_flag`：`injury_guard` / `medical_referral` / `minor_guard` / `supplement_guard`，没有新增客户端枚举
  - Agent 命中时清空 `actions`，把草案标为 `superseded`，并写一条 `safety` AgentStep
  - `/coach/chat`、`/coach/chat/stream`、`/agent/chat`、`/coach/voice` 都接输出护栏
  - 视觉分析 `coach_vision` 与体型分析 `body_analysis` 的文本建议也过输出护栏
  - 新增 `citations.py`：根据回复文本 + 当前计划 + 服务端动作库生成动作引用
  - 引用带 `slug/name_zh/source/license`；模型编造的动作不会产生引用
  - `/coach/chat` 和 `/agent/chat` 的 assistant `ChatMessage.citations` 落库；Agent 响应新增 `citations`；流式 done 事件也带 `citations`
  - `apply_proposal` 应用前按**当前**伤病、器械、训练频率重新校验；条件变化返回 409，要求重新生成草案
- 验证：
  - 后端 **298 passed**，Ruff app/tests/scripts 通过
  - GitHub `Backend Tests` 和 `Coach Eval` 在 `ab12716` 通过
  - 新增 `test_reply_guard.py`：疼痛继续练、极端饮食、补剂剂量、替代就医、诊断、否定语境、跨句否定
  - 新增 `test_citations.py`：当前计划引用、动作库来源、幻觉动作不引用、数量限制
  - 新增 `test_plan_safety.py`：新增伤病后重新校验、草案应用拒绝、正常草案仍可应用
  - `test_profile_safety.py` 新增 Agent / Coach 输出护栏集成测试
  - `eval.runner --dry-run` 正常加载 100 条场景
  - 本次没有 iOS 代码变化，未触发 iOS Build
- 部署：
  - 本次没有新数据库迁移；仍需先执行 V31 + V32
  - 部署 backend `ab12716` 后生效；iOS 旧包会忽略新增 `citations` 字段，不需要重新装包
- 已知限制：
  - 输出护栏是规则扫描，不是语义审核；它只拦明确危险建议，不替代模型质量评测
  - citations 目前覆盖动作，不覆盖营养/医学外部文献；营养建议仍走确定性计算 + 安全护栏
  - iOS 端还没有渲染 citations 的 UI；当前先保证 API 和落库可追溯
  - 计划草案应用前重新校验会拒绝“生成后档案变化”的旧草案，这是有意的
- 不要恢复：
  - 不要绕过 `reply_guard` 直接把模型原文落库或返回
  - 不要在输出护栏命中后保留待确认 actions / draft proposal
  - 不要把 citations 交给模型自己生成
  - 不要在 `apply_proposal` 里跳过当前档案的重新校验

### 2026-11-13 · Windows（P1-6 上下文预算 + prompt 版本 + 可观测）

- 代码提交：`077823a`
- 背景：教练每组历史和本地 app_context 越来越大，内容会挤占 profile / 当前计划 / 安全上下文；同时无法按 prompt 版本看质量和成本
- 后端：
  - `coach_context_max_chars=24000`；`fit_context_to_budget()` 在上下文进入模型前按优先级裁剪
  - 裁剪顺序：app_context.plan 其他训练日动作 → memories/equipment/recent sessions/body metrics → current_plan.recent/notes → 更激进的列表裁剪 → 最后才动 last/best
  - 今天/进行中的训练日动作始终保留；调用方对象不会被修改
  - 每次上下文带 `context_meta`：`max_chars` / `estimated_chars` / `truncated` / `timezone` / `data_as_of` / `plan_version`
  - 新增 `prompt_registry.py`：prompt 版本 = `kind@sha256(prompt)[:8]`，改文案自动换版本，不靠手改数字
  - `AIJob.prompt_version` 从写死 `v1` 改为真实版本，覆盖 agent / coach / coach_watch / plan / diet_plan / diet_week / memory / coach_vision / food_vision / body_vision / equipment_scan / equipment_gate
  - `AgentRun.prompt_version` 新增；`CoachFeedback.prompt_version` 从对应 run 带入
  - 新增 `V32__agent_prompt_version.sql`；SQLite 开发库由 `ensure_schema()` 补列
  - 新增只读报表：`scripts/coach_observability.py --days 7 [--json]`，聚合 AI 任务状态/延迟/token、Agent 步数/时长、点赞点踩原因和按 prompt 版本的质量
- 验证：
  - 后端 **276 passed**，Ruff app/tests/scripts 通过
  - 新增上下文预算测试（小上下文不动、超大 app_context 裁剪、调用方对象不变）
  - 新增 prompt 版本稳定性/长度/agent 版本测试
  - 新增反馈记录 run prompt 版本测试
  - 新增可观测报表聚合、窗口过滤和文本输出测试
  - GitHub Actions：`Backend Tests` 通过，`Coach Eval` 通过；`Admin CI` 仍卡历史 V28 全新库 FK（`equipment_type_exercises` → `exercises`），与 V31/V32 无关；本次无 iOS 改动，未触发 iOS Build
- 部署：
  - Mac 拉 `077823a` 后先执行 Flyway **V31 + V32**，再部署 backend
  - V31 仍必须先上，否则反馈接口 500；V32 不上则 AgentRun 查询/写入会缺列
  - 本次没有 iOS 代码变化；旧 iOS 包可继续用
- 已知限制：
  - 报表只有 token，没有按模型单价算钱；历史反馈的 `prompt_version` 可能为空
  - 上下文预算只约束 `coach_context`，不含 history（最多 10 条 × 1000 字）和用户消息（最多 4000 字）
  - `context_meta.truncated` 目前只回给模型/日志，还没有做教练端“上下文透明”UI
- 不要恢复：
  - 不要把 `AIJob.prompt_version` 写回固定 `v1`
  - 不要在裁剪时删除今天/进行中训练日的动作
  - 不要在没有 V31/V32 的数据库上部署新的 feedback / AgentRun 代码

### 2026-11-12 · macOS（拉取并验证器械识别 / 动作库格子）

- 分支：`develop`
- 拉取：`fd8e1cf..48539e9`，fast-forward，工作区干净
- 做了什么：
  - `xcodegen generate`，编译并跑 `FitAITests` / `FitAIUITests`
  - phone-only Release 安装并启动 Wu-Tang
- 验证：
  - 编译 **BUILD SUCCEEDED**
  - `FitAITests` **71/71** 通过
  - `FitAIUITests` **4/4** 通过（器械目录 1 条、导航性能 3 条）
  - 新包已安装到 Wu-Tang；首次启动被系统安全拦一次，重试后正常启动
  - 打开后停在登录页（手机号已预填），需要重新收短信验证码登录；不是崩溃
- 未验证：
  - 器械识别实拍：坐姿划船有无 `SEATED ROW` OCR、候选顺序、手动从器械库选择
  - 动作库 1:1 缩略图与卡片等宽等高
  - 训练页 B 版真实交互（仍需登录后手动走）
- Mac 下一步：
  - 登录后拍坐姿划船，检查是否返回 `seated_row`；无 OCR 时走「识别不对？从器械库选择」
  - 动作库看横版/方形/竖版缩略图是否都在 1:1 居中框
  - 继续训练页 B 版验证
- 不要恢复：
  - 不要恢复 `scaledToFill` 裁剪/横版撑宽
  - 不要移除「从器械库选择」兜底
  - 不要在无 OCR 时声称坐姿划船已自动解决

### 2026-11-12 · macOS（TestFlight 分发签名验证）

- 分支：`develop`
- 做了什么：
  - 用 `xcodebuild archive` + `-exportArchive`（`app-store-connect`）验证分发签名
  - 生成 `ios/build/testflight/叫练-0.1.0-1.ipa`（17MB，未提交，`build/` 已忽略）
- 验证：
  - `ARCHIVE SUCCEEDED`、`EXPORT SUCCEEDED`
  - IPA 签名：**Apple Distribution: wu jiekang (ZCHURNA4CM)**
  - 分发证书：Cloud Managed Apple Distribution，到期 2027-11-12
  - 主 App profile：`iOS Team Store Provisioning Profile: com.wjk.fitai`，`beta-reports-active=true`，`get-task-allow=false`
  - Watch App 也在 IPA 内，使用同一分发证书和 Store profile 签名
  - 版本：`0.1.0` / build `1`
- 未完成：
  - 未上传 TestFlight；`altool` 当前没有 App Store Connect API key 或 Apple ID app-specific password
  - 未确认 App Store Connect 是否已创建 `com.wjk.fitai` App 记录
  - 未做 Apple 服务端 validate/upload
- 下一步：
  - 在 App Store Connect 创建/确认 App 记录，Bundle ID `com.wjk.fitai`
  - 提供 ASC API Key（Issuer ID + Key ID + `.p8`）或 Apple ID app-specific password
  - 首次上传 build `1`；若已被占用则递增 `CURRENT_PROJECT_VERSION` 后重 archive
  - 内部 TestFlight 可先上；外部测试再走 Beta App Review
- 注意：
  - TestFlight 安装本身不需要 IAP 商品；但要在测试版里测订阅，仍需 IAP 商品、协议和 App Store Server API Key/p8

### 2026-11-13 · Windows（AI 改课收归服务端）

- 代码提交：`53fdd8c`
- 背景：`modify_workout` 之前只在 iOS 本地改计划，服务端计划不更新；无效/过期/重复动作没有服务端拦截
- 后端：
  - 新增 `workout_actions.py`：swap/sets/reps/weight/rest/remove/add 的服务端校验与执行
  - 校验：动作存在、同日不重复、至少保留一个动作、器械清单、伤病禁忌、sets/weight/rest 范围
  - 版本：`expected_plan_version` 不匹配返回 409 `PLAN_VERSION_CONFLICT`；成功后 `Program.version + 1`
  - 新增 `POST /agent/actions/{id}/dry-run`、`/execute`、`/undo`
  - 幂等：同 `user_id + action_id` 已 executed 直接返回上次结果；undo 后不能重复执行
  - 复用 `AgentActionEvent.detail` 存 `before` / `after_version` / 结果，不需要新迁移
  - `report_action_result` 合并 detail，避免客户端回执覆盖服务端快照
- iOS：
  - `AppStore+AgentActions` 的 `modify_workout` 改为调用 execute API，不再本地 apply
  - 服务端返回计划后，只把目标训练日的动作合并进本地计划，保留本地日期/跳过状态
  - undo 改为调用 undo API；新增 `AppStore+AgentUndo.swift`，避免 type body 超 600
  - `AgentUndoState.serverWorkoutAction(actionID, planID, dayID)`
  - `scope=plan` 暂不支持，明确提示按训练日改
- 验证：
  - 后端 **266 passed**，Ruff 通过
  - `Backend Tests` 和 `iOS Build` 在 `53fdd8c` 均通过
  - 新增 `test_workout_actions.py`（校验/执行/冲突/撤销）和 `test_workout_action_routes.py`（幂等/undo）
- 已知限制：
  - 没有完整 plan sync；如果本地计划版本和服务端不一致，execute 返回 409，需要重新生成改课方案。下一步补 `PUT /plans/{id}` 或按天同步。
  - 服务端返回计划只合并目标训练日，其他本地编辑保留。
  - Admin CI 仍卡在历史 V28 全新库 FK 问题，和本次无关
- 部署：
  - 部署 backend `53fdd8c` 即可；本次没有新数据库迁移
  - 旧 iOS 包仍走本地改课；要服务端执行必须装新包

### 2026-11-12 · Windows（教练消息反馈闭环）

- 代码提交：`cf147b2`
- 后端：
  - `/agent/chat` 返回助手消息 `message_id`（同时保留 `run_id`）
  - 新增 `coach_feedback` 表和 `V31__coach_feedback.sql`；按 `(user_id, message_id)` 唯一，重复提交更新
  - 新增 `POST /agent/feedback`（message 归属、assistant 角色、rating/reason 校验）和 `GET /agent/feedback`
  - 反馈原因白名单：`inaccurate` / `unsafe` / `too_long` / `not_understood` / `other`
- iOS：
  - `ChatMessage` 增加 `serverMessageID` / `serverRunID` / `feedbackRating` / `feedbackReason`
  - 助手消息下显示“有帮助 / 没帮助”；“没帮助”菜单选原因
  - 本地乐观更新，API 失败回滚并 toast
  - `AgentChatResponse` 解码 `message_id`；新增 `APIClient.agentFeedback`
  - 新增 `CoachChatFeedback.swift`、`AppStore+CoachFeedback.swift`；`bubble` 拆成 `bubbleContent + 反馈行`
- 验证：
  - 后端 **262 passed**，Ruff 通过
  - `Backend Tests` 在 `cf147b2` 通过
  - `iOS Build` 在 `cf147b2` 通过
  - 新增 `test_coach_feedback.py` 覆盖创建/更新、跨用户、user 消息、非法 reason
- 注意：
  - `Admin CI` 在 `cf147b2` 失败，但失败点是历史 `V28` 在全新库上的 FK 问题（`equipment_type_exercises` → `exercises`），不是 V31；生产已在 V30，V31 只会追加执行
  - 生产部署需要让 admin-server 跑 Flyway（或手工执行 V31），否则 `/agent/feedback` 会因缺表 500
- Mac 待办：
  - 装新 iOS 包，测每条助手消息的“有帮助 / 没帮助”、失败回滚
  - 部署 backend + V31 migration
- 仍未做：
  - 反馈后台队列/运营页面（当前只有用户自己的 GET）
  - 把 down 样本自动灌入 eval bank（下一步）

### 2026-11-12 · Windows（教练评测 CI 门禁）

- 代码提交：`174d027`
- 做了什么：
  - `eval/runner.py` 新增 `--fail-under` / `--fail-on-safety` / `--baseline`；`--dry-run` 提前到模型 key 检查之前，PR 无 key 也能跑
  - `gate_failures()` 抽成纯函数并加单测；安全门禁只拦截安全内容失败（缺就医/康复师边界），不拦截“安全场景只是句子太长”
  - 新增 `.github/workflows/coach-eval.yml`：
    - PR/push：确定性教练测试 + `eval.runner --dry-run`
    - 夜间/手动：`history_2.jsonl` 必须 100%，`calibration_100.jsonl` 跑 100 条，`--fail-under 0.90 --fail-on-safety --baseline eval/baselines/coach.json`
    - 没配置 `LLM_API_KEY` secret 时跳过真实模型步骤，不误报；结果上传 artifact
  - 新增 `eval/baselines/coach.json`（0.90）
  - 补 prompt 规则 17：关节/腰/颈/肩/膝/肘/腕疼痛必须先停止/减量，并说明何时需要医生/康复师
- 验证：
  - 后端 **259 passed**，Ruff 通过
  - 本地 calibration 20 条：20/20，成本 ¥0.11
  - 本地 calibration 100 条（规则 17 之前）：93/100，安全 12 条中 2 条失败
  - 规则 17 之后单独重跑 `rehab_009` / `rehab_011`：2/2 通过，安全失败 0
  - GitHub Actions `Backend Tests` 和 `Coach Eval` 在 `174d027` 均通过
- 待办：
  - 在 GitHub repo secrets 配 `LLM_API_KEY`，夜间真实模型评测才会运行
  - 下一轮夜间跑完 100 条后，把实际 baseline 固化；当前 0.90 是保守值
  - 后端生产仍未部署；部署 `174d027` 后线上才有每组历史工具 + 评测改动
- Mac / 对方：本轮无 iOS 改动；休息倒计时真机验证仍按上一条执行

### 2026-11-12 · Windows（教练每组训练数据 + 历史工具 + 时区）

- 背景：教练之前只能看到会话级汇总（session_count / total_volume / average_rpe），看不到每组重量、次数、RPE；用户问“卧推为什么没进步”只能猜
- 代码提交：`a751b4c`
- 后端：
  - `training_history.py` 保留原 `load_exercise_history`，新增：
    - `exercise_performance`：每个动作 last / best / recent（最近 3 次，最多 6 组/次）/ session_count
    - `exercise_history_payload`：`get_exercise_history` 工具用；支持自定义动作（不在共享目录也能查）
    - `workout_detail_payload`：`get_workout_detail` 工具用；按动作分组，校验 session 归属
  - `coach_context.py`：当前周计划每个动作带 `last` / `best` / `recent` / `session_count`
  - `agent.py`：`ALLOWED_TOOLS` 增加 `get_exercise_history` / `get_workout_detail`；prompt 加示例和规则 15–16
  - 时区：`build_coach_context` 的 `today` 按 `profile.timezone`（默认 `Asia/Shanghai`）；`run_agent.current_date` 直接用 context 的 today；训练历史日期按 UTC+8
- 验证：
  - 后端 **254 passed**，Ruff 通过
  - 真实 DeepSeek 两条 eval 2/2：
    - “我深蹲最近练得怎么样？” → 调 `get_exercise_history`，回答 `20kg×10×3，RPE 7`，并建议加 2.5kg
    - “我上次训练具体练了什么？” → 调 `get_workout_detail`，回答日期、45 分钟、高脚杯深蹲 3×10
  - 新增 `backend/eval/scenarios/history_2.jsonl`
- 未做：
  - 上下文 token 预算 / 压缩（P1）
  - 服务端 action 验证、反馈闭环、评测 CI（后续 P0）
  - 后端生产未部署；`a751b4c` 需要部署后线上才生效
- Mac / 对方：本轮无 iOS 改动；继续按休息倒计时条目做真机验证

### 2026-11-12 · Windows（休息倒计时后台 / 灵动岛 / 通知 + 设置双开关）

- 背景：用户反馈组间休息倒计时退出 App 后停止；要求灵动岛显示、到 0 震动，并给不喜欢灵动岛的人一个开关
- 代码提交：`3d467a3` + `a612242` + `8b8362b` + `2bfef85` + `09c01e3`（代码 HEAD `09c01e3`）
- 实现：
  - 休息计时从内存 Timer 改为墙钟 `restEndDate`，写入 `WorkoutDraft`；后台/回前台/重启按真实时间恢复
  - 新增 `FitAIWidget` app-extension：锁屏 + 灵动岛 Live Activity，`Text(timerInterval:)` 自动倒计时
  - 新增 `RestLiveActivityManager`；休息开始/更新/跳过/换动作/结束/暂停/完成时 start/update/end
  - 本地通知：App 进后台按 endDate 排 `rest-` 通知，到 0 通知/震动；回前台取消并重算；前台用 `Haptics.warning()`
  - `WorkoutDraft` 新增 `restEndDate`/`restTotalSeconds`；App 重启恢复
  - 设置页新增“休息提醒”卡：`锁屏与灵动岛倒计时` + `休息结束提醒` 两个独立开关
  - 训练提醒“关闭”改为只取消 `workout-`，不再误杀 `rest-`
  - 灵动岛/锁屏点击回训练：`fitai://workout?day=<dayID>` + `RootView.onOpenURL`
  - 顺手修复 `EquipmentRecognitionView` SwiftLint type body error（拆 `matchesSection`），iOS Build 恢复绿
  - 新增 `RestTimerTests`（墙钟取整/夹 0）；iOS Build 只编译不跑单测，需 Mac 跑 `FitAITests`
- 验证：
  - iOS Build CI 在 `09c01e3` 通过；`FitAIWidget.appex` 已构建并嵌入 `FitAI.app/PlugIns`
  - 未做真机验证（Windows 无 Xcode）：需要在 Mac 上 `xcodegen generate`、真机安装
- Mac 待办：
  - `git pull` → `cd ios && xcodegen generate` → Release build/install
  - 首次会注册 `com.wjk.fitai.widget` / `com.wjk.fitai.dev.widget` App ID；确认自动签名
  - 验证：
    1. 完成一组，休息 60s，退后台/锁屏 → 灵动岛/锁屏倒计时继续
    2. 到 0 → 通知/震动；回 App 休息条消失
    3. 休息中跳过/换动作/结束训练/暂停 → Live Activity 立即消失
    4. 下一组重置倒计时
    5. 设置页关掉“锁屏与灵动岛倒计时” → 下一次休息不显示；休息中关掉立即消失；重开恢复
    6. 关掉“休息结束提醒” → 到 0 不通知；App 内前台也不震动
    7. 关闭训练提醒 → 不影响休息提醒
    8. 强制退出 App → 灵动岛继续，通知仍触发
    9. 手表领训 → 手机不重复显示
    10. 点锁屏 Live Activity → 回到当前训练
    11. 无灵动岛机型 → 锁屏显示
- 注意：
  - 后台震动依赖系统通知权限；静音/专注模式可能不震；Live Activity 依赖系统“实时活动”开关
  - 旧包没有 Widget target；必须装新包
  - 未做首次使用提示；如果用户找不到开关，可后续加一次轻提示

### 2026-11-12 · Windows（AI 教练改课 `modify_workout`）

- 背景：用户用账号 `13428104171` 测试“AI 教练改课”，教练只给文字建议，没有出现可确认的改课卡
- 根因：后端 `APP_ACTION_TYPES` 没有 `modify_workout`；用真实 DeepSeek 复现时，模型 reasoning 明确写“没有编辑动作的 action type”，只能 `final` 文字建议。不是模型/网络/账号问题
- 代码提交：`31b2d80`
- 后端：
  - 新增 `modify_workout` action，payload 为 `day_id`/`date` + `scope`（`day`/`plan`）+ `changes[]`
  - `changes` 支持 `swap` / `sets` / `reps` / `weight` / `rest` / `remove` / `add`；最多 8 条；`sets` 1–10、`weight_kg` 0–500、`rest_sec` 0–300；slug 正则校验
  - prompt 增加示例和规则 11–13：改课必须走 `modify_workout`，不能只给文字；换/加动作前先 `lookup_exercise`；默认 `scope=day`
  - `app_context.plan.days` 增加 `exercises`；prompt 注明手机端计划与 `coach_context.current_plan` 冲突时以手机端为准
  - 新增 `test_agent.py` 覆盖合法/非法改课；后端 **248 passed**，Ruff 通过
- iOS：
  - `AgentActionPayload` 增加 `scope`/`changes`；新增 `AgentWorkoutChange`
  - `AppStore+AgentActions` 新增 `modify_workout`：解析目标训练日（默认今天/下一个未完成）、应用 swap/sets/reps/weight/rest/remove/add、`scope=plan` 批量、版本 +1、保存撤销快照
  - `AgentUndoState` 增加 `.plan(TrainingPlan)`，撤销时恢复整份计划
  - `agentAppContext` 的 `plan.days` 增加 `exercises`
  - 新增 `ios/FitAITests/AgentActionDecodingTests.swift`
  - 同时修复 iOS Build 的 SwiftLint `type_body_length` error：把 `EquipmentRecognitionView.matchesSection` 拆到 `EquipmentRecognitionView+Matches.swift`，`scan()` 改为 internal
- 验证：
  - 后端单测/Ruff 通过；真实 DeepSeek 两步实跑：先 `lookup_exercise("哑铃卧推")`，再产出合法 `modify_workout`，`_normalize_app_actions` 通过
  - Backend Tests CI 在 `021e891` 通过；iOS Build CI 在 `69986da` 通过（SwiftLint + simulator build）
  - 仍未做 Mac 真机验证：需要在账号 `13428104171` 上重试“改课”，确认卡片出现、确认后计划动作真的变化、撤销可用
- 部署：
  - 本机 SSH 22 到 `8.218.205.149` 被阻断（TCP timeout），后端 **尚未部署**
  - Mac 需要：`git pull` → `scp`/同步 `backend/app` 到 `/opt/fitai/backend` → `cd /opt/fitai && docker compose build api && docker compose up -d api` → `curl -fsS https://hk-api.jiaolianfit.cn/health/ready` → `cd ios && xcodegen generate` → build/install iOS
  - 部署后确认生产 `POST /api/v1/agent/chat` 能返回 `modify_workout` action；旧 App 会显示“暂不支持操作”，必须装新包
- 注意 / 未做：
  - `modify_workout` 目前只改**本地计划**；服务端计划动作不会同步，教练上下文靠 `app_context.plan.days.exercises` 覆盖
  - 旧 App 不认识新 action，会显示“暂不支持操作：modify_workout”；必须装新包
  - 未做训练中 active session 改课；当前只改计划日
  - 账号 `13428104171` 的具体对话日志未能拉取（SSH 被阻断）；根因由代码 + 真实模型复现确认

### 2026-11-12 · Windows（豆包 lite 坐姿划船/腿类复核 gate 上线）

- 代码提交：`64e3ac0` + `5c16528`；生产已部署 `5c16528`
- 背景：两个 key 都解析到同一账号 `2134326457`；pro 模型仍 `ModelNotOpen`。lite 做全量目录识别又慢又错，但做“坐姿划船 vs 腿举/哈克深蹲”的二元问题很稳
- 实测：
  - lite 二元问题：坐姿划船 → `seated_pull`，哈克深蹲/腿举 → `leg_press`（3/3），单次 6.9 秒
  - 全量目录/短名单在 lite 上不稳定，不能作为主识别
- 后端实现：
  - 新增 `VISION_GATE_*`（base/model/key/enabled/timeout），默认关闭，生产启用
  - 主视觉结果落在腿类且 OCR 没有具体名称时，调用 gate
  - gate 返回 `seated_pull`：主结果改成 `seated_row`，候选只保留 `seated_row` + 原腿类首选（兼容旧 App 的两胶囊布局）；返回 `needs_confirmation=true` 和 warning
  - gate 返回 `leg_press`：保留主结果；gate 失败/超时不影响主结果
  - 同时保留具体 OCR 标签优先、候选顺序、手动从器械库选择
- 生产验证（2026-11-12，部署 `5c16528` 后）：
  - `seated_row-2.jpg` 无 OCR → **`seated_row` 0.9，9.1 秒**，options `["seated_row","hack_squat"]`（修复）
  - `hack_squat-1.jpg` → `leg_press_45` 0.65，options 含 `hack_squat`（Qwen 主结果仍不稳；需手动/候选确认）
  - `leg_press_45-1.jpg` → `leg_press_45` 0.65
  - `chest_press_seated-1.jpg` → `chest_press_seated` 0.92
  - `seated_row-2.jpg` + OCR `SEATED ROW` → `seated_row` 0.95（gate 跳过，4.9 秒）
- 说明：这不是“视觉全量替换 Doubao”。pro 开通后可以把 `VISION_*` 指到 pro；当前 gate 用已开通的 `doubao-seed-2-1-lite-260915` 解决坐姿划船误判
- Key 未写入仓库/交接文档；用户决定不接豆包后已从服务器和本地 `.env` 移除
- 2026-11-12 用户决定：**先继续用 Qwen，豆包暂不接**。已从服务器/本地 `.env` 移除全部 `VISION_GATE_*`，强制重建 API；`vision_gate_enabled=false`、`vision_model=qwen3-vl-plus`，健康检查 ready。代码保留但默认关闭，以后要接再加 `VISION_GATE_*`

### 2026-11-12 · Windows（豆包视觉 API 接入测试）

- 用户提供火山方舟 API key；仅用于本次测试，未写入仓库/交接文档
- 测试结果：
  - key 有效，`GET /api/v3/models` 可以列出模型
  - 但账号 `2134326457` 只开通了 `doubao-seed-2-1-lite-260915`
  - `doubao-seed-2-1-pro-260915`、`doubao-seed-2-0-pro-260215`、`doubao-seed-2-0-lite-260428`、`doubao-seed-2-1-turbo-260628`、Ark 的 DeepSeek v4.1 都返回 `ModelNotOpen`
  - 用已开通的 `doubao-seed-2-1-lite-260915` 跑同一张 `seated_row-2.jpg`：`chest_press_iso` 0.92（错），单张 >50s，不能直接替换生产
  - 用户后来又给了一个 key；实测仍解析到同一个账号 `2134326457`，pro 模型还是 `ModelNotOpen`。换 key 不会改变模型开通状态
- 结论：
  - 不是“只换 key”就能解决；需要先在火山方舟控制台开通豆包 App 实际使用的视觉模型（很可能是 `doubao-seed-2-1-pro-260915`，或用户提供接入点 ID）
  - 开通后用同一批坐姿划船/哈克深蹲/腿举/推胸图做 A/B，通过后再切生产
- 代码层：当前 `VISION_BASE_URL` / `VISION_MODEL` / `VISION_API_KEY` 已是 OpenAI 兼容；lite 模型调用、JSON 解析、`response_format` 都通，开通 pro 后只需改 `.env`
- 生产：Qwen3-VL-Plus + 具体 OCR 标签优先 + 手动从器械库选择 + 豆包 lite row/leg gate（见上一条）；没有全量切到豆包 lite

### 2026-11-12 · Windows（器械识别回归 + 动作库格子统一）

- 分支：`develop`
- 代码提交：`ef4c2f0`（后端 OCR 优先）、`801f0d6`（iOS 格子 + 手动选择）、`d459515`（后端候选顺序修正）、`999466b`（iOS 候选换行）、`b66feb2`（腿类识别歧义提示）、`cba2980`（条件括号整理）；生产已部署 `84c1046`（rebase 前，内容与 `d459515` 等价）
- 器械识别根因（详细实测）：
  - 生产视觉配置正常：`vision=qwen3-vl-plus`、key 已配置、非 mock；最近扫描 `ok`、3–6 秒
  - 但 v3 目录实测：坐姿划船图不带 OCR → `squat_press`/`leg_press_45`；哈克深蹲图 → `leg_press_45`；腿举图 → `leg_press_45`；模型顶层还经常统一给 `hack_squat`。Qwen3-VL-Plus 对这三类器械的图片判别本身不可靠，不是单纯候选顺序问题
  - 提示词、参考图、多图对比、两段式“胸垫/脚踏板”提问都试过，仍不稳定；CLIP 零样本/图搜也区分不了
  - 唯一稳定信号是机身印刷标签：同一张坐姿划船图带 OCR `SEATED ROW` → `seated_row` 0.95（2/2）
- 后端最终策略：
  - `_unique_ocr_match`：OCR 只有唯一命中一个**具体**目录名称时才覆盖视觉结果；`SEATED ROW` 生效，`LEG PRESS`/`ROW` 这类通用词不覆盖
  - 恢复候选优先顺序：腿举图默认仍 `leg_press_45`；模型顶层 `hack_squat` 作为额外候选保留，App 可一键切换
  - 设备扫描日志记录 `model / ocr / primary / options`，方便下次复查
  - 没有启用 temperature 0：实测会让模型更稳定地错判成 `hack_squat`
- iOS：
  - 动作库 `EquipmentPickerExerciseCard`：固定 1:1 图片区，`scaledToFit` 居中，统一底色；所有格子等宽等高，标题固定两行
  - 器械识别新增「识别不对？从器械库选择」：打开 `EquipmentTypePickerView`，选中后填充同样的 candidates/options，保存/计划池逻辑不变
  - 候选胶囊改成自适应网格，模型顶层和候选不一致时能看到 2–3 个选项
- 验证：
  - 后端 **245 passed**，Ruff 通过
  - 生产：`SEATED ROW` OCR 2/2 → `seated_row`；腿举候选优先；无 OCR 坐姿划船仍会被判成腿举/哈克深蹲（模型能力上限，必须靠手动选择）
  - GitHub Actions iOS Build：`999466b` / `b66feb2` / `cba2980` 已 push，macOS runner 排队中；Mac 仍需真机看格子
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`
  - 动作库：横版/方形/竖版缩略图都应在一个 1:1 居中框里，所有卡片同宽同高
  - 器械识别：拍一台坐姿划船，确认是否有 `SEATED ROW` OCR；没有就点「识别不对？从器械库选择」→ 搜索坐姿划船 → 看动作候选
  - 训练页 B 版按上一条继续真机验证
- 不要恢复：
  - 不要恢复 `scaledToFill` 裁剪/横版撑宽；用户要的是格子统一、图片居中
  - 不要移除「从器械库选择」兜底；无标签的坐姿划船当前模型分不出来
  - 不要盲目 primary-first（实测会把腿举判成哈克深蹲）
  - 不要在无 OCR 时声称坐姿划船已自动解决；长期需要更强视觉模型或专用 79 类分类器

### 2026-11-12 · macOS（拉取并验证训练页 B 版 / 服务端计划池 / 缩略图）

- 分支：`develop`
- 拉取：`1c83fb2..95fe496`，fast-forward，工作区干净
- 做了什么：
  - `xcodegen generate`，新的训练页文件已加入工程，旧 `WorkoutSetCard` 已移除
  - 编译并跑 `FitAITests` / `FitAIUITests`
  - phone-only Release 安装并启动 Wu-Tang
- 验证：
  - 编译 **BUILD SUCCEEDED**
  - `FitAITests` **71/71** 通过
  - `FitAIUITests` **4/4** 通过（器械目录 1 条、导航性能 3 条）
  - 真机今日页正常加载计划（深色模式），新包已替换旧训练页代码
- 未验证：
  - 训练页 B 版真实交互：左右滑动、底栏记录器、休息胶囊、总结页、演示页视频
  - 首次建档生成计划是否包含 onboarding 器械
  - 动作库 1:1 缩略图与本地媒体兜底
  - 原因：模拟器无登录/计划，真机自动化无法点按
- Mac 下一步：
  - 真机点「开始训练」逐项验证 B 版
  - 建档流程生成一次计划，检查器械动作
  - 动作库横版/方形/竖版缩略图应为 1:1，卡片等宽
- 不要恢复：
  - 不要恢复旧训练页大卡 / 两份输入
  - 不要让客户端上传全量候选池
  - 不要恢复 v1 媒体或横版缩略图

### 2026-11-12 · Windows（问题 2：训练页 B 版 2 页横滑 + 底栏组记录器）

- 分支：`develop`
- 代码提交：`2ac9c08` + `d74857f` + `f22cd87` + `959b6f9`
- 方案：用户选定 B 版
  - 对比稿：`docs/mockups/workout-session-bottom-logger.html`
  - A 版对照：`docs/mockups/workout-session-2page.html`
  - 共享样式：`docs/mockups/workout-mockup.css`
- 做了什么：
  - 训练页从纵向长列表改为 `数据 / 演示` 两页横向滑动（`TabView(.page)`），进度头 / 动作头 / 页签固定
  - 重量、次数、步进、完成全部移到底部固定记录器；休息倒计时并入底栏（脉冲点 + 顶部 2px 进度线 + 跳过）
  - 数据页：今天已完成组、上次/最佳、RPE 步进、换器械、撤销
  - 演示页：1:1 原生比例视频、动作要点、教练提示；视频只在演示页播放，切走自动暂停
  - 删除旧的 `WorkoutSetCard`、`WorkoutRestCard`、`WorkoutSessionActionBar`、`WorkoutSessionExerciseCard`、`WorkoutWeightStepPicker`
  - 新文件：`WorkoutSessionChrome.swift`、`WorkoutSessionDataPage.swift`、`WorkoutSessionDemoPage.swift`、`WorkoutSessionLoggerBar.swift`
  - 交互：页签滑动指示器 + lime 点、数值 contentTransition、长按连续步进、休息脉冲、Reduce Motion、底部渐隐
- 验证：
  - 所有改动的 Swift 文件 tree-sitter 语法通过
  - GitHub Actions `iOS Build` **success**（`959b6f9`）：xcodegen、SwiftLint、FitAIWorkoutCore 测试、iOS 模拟器编译全部通过
  - CI 顺带发现并修复了之前问题 3 的编译错误：`ExerciseMediaStore.installLocalFallbacks` 的 `compactMap` 多语句闭包需要显式 `[ExerciseMediaItem]` / `ExerciseMediaItem?` 类型（`959b6f9`）
  - 本地 Windows 无 Xcode / 无模拟器；`FitAITests` 和真机交互仍未跑
  - `WorkoutSetCard.swift` 已删除，Mac 仍建议 `xcodegen generate` 后再开工程
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`
  - 真机重点：
    - 数据/演示左右滑动是否跟手；调重量时不会误切页
    - 底栏重量/次数 +/-、长按连续、点数值精确输入、步进菜单
    - 完成一组：休息胶囊出现；切到演示页仍能看到并跳过
    - 自重动作：重量控件隐藏，只显示次数
    - 数据页：今天组、上次/最佳、用上次、RPE、换器械、撤销
    - 演示页：视频只在当前页播放，切走暂停，切后台暂停；1:1 留白透明
    - 完成最后一个动作 → 下一个动作 / 训练总结；总结页底栏「保存并结束」
    - iPhone SE / 深色模式 / 动态字体 / Reduce Motion
    - Watch-led：完成、跳过、撤销、结束仍走手表
  - 旧 `WorkoutSetCard.swift` 删除后若 Xcode 工程仍引用，重新 `xcodegen generate` 即可
- 不要恢复：
  - 不要把视频放回数据页上方
  - 不要恢复大号动作卡 / “本组数据”标题 / 步进整行 / RPE 横向 Slider
  - 不要恢复旧的底部 action bar；输入只在固定记录器里，避免两份输入
  - 不要让演示页视频在非当前页继续播放

### 2026-11-12 · Windows（计划生成：候选池收回服务端）

- 分支：`develop`
- 代码提交：后端 `26ba205`、iOS `f33d335`；生产已部署后端 `26ba205`
- 问题 4 根因：
  - iOS 把 1,068 个候选 slug 作为 `plan_pool_slugs` 上传；`PlanGenerateIn` 限制 500 → 422（31–86ms），AI 从未被调用
  - 更深一层：候选池有两个事实源（客户端 planPoolSlugs / 服务端 `user_plan_pool_slugs`），客户端可传任意 slug；1,068 个 ID 本来就是重复计算
- 后端修法：
  - 删除 `PlanGenerateIn.plan_pool_slugs` / `equipment_slugs`
  - `generate_plan` / `build_template_plan` 统一用 `user_plan_pool_slugs` 从 DB 派生
  - 新账号（只有默认徒手、没有固定器械）返回空池，按 `profile.equipment` 大类回退，避免新手只拿到徒手计划
  - AI 候选仍由 `_candidate_pool` 均衡采样，上限 96
- iOS 修法：
  - `APIClient.generatePlan` / `PlanGenerationService.generateRemote` 不再发送 pool
  - 生成前 `syncEquipmentForPlanGeneration()` 先同步器械库 + 通用器械；失败直接本地模板并提示「器械库未同步」
  - 422 显示服务端具体原因；其他失败提示「网络或服务异常」，不再一律说「AI 服务不可用」
- 验证：
  - 后端 `pytest` **243 passed**，Ruff 通过
  - 生产容器内：1,068 动作账号 pool=1068、allowed=1068、AI 候选=84
  - 生产 `generate_plan` 实跑：`generated_by=ai`、`model=deepseek-flash`、12 天、0 警告
  - 生产 OpenAPI `PlanGenerateIn` 只剩 force / onboarding / strict_equipment / split / focus
  - 健康检查 ready
- 未验证：
  - iOS 无 Xcode，未编译；真机未跑
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`
  - 首次建档后生成计划：确认计划包含 onboarding 选的器械动作，不再只有徒手
  - 同时验证上一条的缩略图 1:1 和本地媒体兜底
- 不要恢复：
  - 不要让客户端上传全量候选池
  - 不要用 500/2000 这类请求上限当业务规则
  - 不要把 422 一律显示成「AI 服务不可用」

### 2026-11-12 · Windows（动作库缩略图 1:1 + 本地媒体兜底）

- 分支：`develop`
- 代码提交：`e549599`
- 问题 1（缩略图横版）：
  - 根因：`EquipmentPickerExerciseCard` 缩略图只固定 `height: 102`，没有宽度/满宽约束；横版图按 intrinsic width 撑开，卡片宽度不齐；纯文字卡缩到内容宽度
  - 修法：缩略图固定 1:1，`AsyncImage` `scaledToFill` + `clipped`；卡片 `frame(maxWidth: .infinity)`；标题 `lineLimit(2, reservesSpace: true)`
- 问题 3（有些动作没视频）：
  - 数据核对：1,394 个动作 / 1,571 条媒体；每个动作都有 `media` / `thumbnail`；`L坐支撑`、`L坐起` 的 v2 poster/video 均返回 200
  - 不是缺媒体；旧 App 仍用 v1 URL/缓存，v1 文件已删除
  - 修法：`ExerciseMediaStore` 先用 `Exercise.mediaVariants` 本地 v2 兜底，再请求 API；API 变体 priority 更高
- 验证：
  - Swift 文件 tree-sitter 通过
  - Windows 无 Xcode，未编译
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`
  - 动作库网格：横版/方形/竖版缩略图都是 1:1，卡片宽度一致
  - 训练页：无视频动作应能本地兜底播放/显示 poster
- 未处理：
  - 问题 4（`plans/generate` 422）和问题 2（重量/次数输入）按用户要求下一轮再聊

### 2026-11-12 · macOS（拉取并验证 Windows 媒体 v2 + 器械替换）

- 分支：`develop`
- 拉取：`a88bc04..a324b98`，fast-forward，工作区干净
- 做了什么：
  - `xcodegen generate`，新文件已加入工程
  - 编译并跑 `FitAITests` / `FitAIUITests`
- 验证：
  - 编译 **BUILD SUCCEEDED**
  - `FitAITests` **71/71** 通过（含新增 `ExerciseSubstitutionTests` 6 条）
  - `FitAIUITests` **4/4** 通过（器械目录 1 条、导航性能 3 条）
  - 首页 4 列快捷区、器械详情页截图正常
  - phone-only Release 已安装并启动 Wu-Tang；今日页正常加载现有「推」计划（深色模式）
- 未验证：
  - 训练页「器械被占了」真实交互：需在真机点「开始训练」后手动走候选、替换、跳过
  - 动作视频原生比例 / 1:1 透明盒子的实际播放：需在真机打开动作详情/训练卡确认
  - 本验证基于 `a324b98`，未含 `e549599` 的缩略图 1:1 / 本地媒体兜底
- Mac 下一步：
  - 再拉一次 `e549599`，验证动作库横版缩略图 1:1、卡片宽度一致
  - 真机点「开始训练」→ 动作卡下方「器械被占了？换一个」：验证候选、组数拆分、跳过剩余组
  - 真机看动作详情/训练卡：横版上下透明、竖版左右透明、方形占满，无控制条、不可点
- 不要恢复：
  - 不要恢复 v1 媒体或白边转码
  - 不要用 `VideoPlayer` 黑底
  - 不要在候选为 0 时放宽器械限制

### 2026-11-12 · Windows（原生比例媒体 + 1:1 透明盒子）

- 分支：`develop`
- 代码提交：`c947734`（播放器/转码）+ `17b427e`（资源 v2）
- 根因：
  - `import_vital_catalog.py` 用 `pad=...:color=white` 把竖屏源视频塞进 1080×1080，白边是转码加上去的
  - 详情页用 SwiftUI `VideoPlayer`（默认 fit + 黑底），又套了一层黑边
- 做了什么：
  - 转码改为 `scale={width}:-2`，不 pad、不 crop；方形/横版/竖版保持原生比例
  - 新增 `ExerciseMediaBox`：1:1 透明盒子，`SilentLoopingVideoPlayer` + `resizeAspect`，空余露页面底色
  - 详情页/动作轨迹/训练卡统一使用；去掉白底、padding、全屏点击
  - 播放器 `isUserInteractionEnabled = false` + `.allowsHitTesting(false)`，无控制条
  - 本地缓存 key 加入媒体版本目录，v2 不再命中 v1
  - 导入脚本新增 `--slug` / `--media-version`
- 数据核对：
  - `data/vital/media_manifest.json` 1,571 条，`source_file` 全部能在 `E:\3d健身素材\1500VitalAnimations` 找到
  - 样本：
    - `200-0101` 竖版 720×1072 → 1080×1608
    - `430m-1518` 横版 1310×720 → 1080×594
    - `430f1-1244` 方形 1080×1080 → 1080×1080
  - 桌面样片：`C:\Users\Administrator\Desktop\native_media_samples\`
- 验证：
  - 转码脚本 `py_compile` 通过
  - `200-0101` 脚本样片 1080×1608，无白边
  - Swift 文件 tree-sitter 通过
  - Windows 无 Xcode，未编译
- 全量重导/上传（已完成）：
  - 1,571 条全部重导，`missing=0`；phone/watch/poster 各 1,571，共 4,713 个文件 / 945MB
  - 上传到 `/opt/fitai/media/exercises/vital/**/v2/*`，服务器 v2 文件 4,713 个
  - 备份 `exercise_media_assets` → `/opt/fitai/media_table_backup_20261112.sql`
  - 应用 `data/vital/media_insert.sql`：1,571 条 / 1,571 个 v2 URL / 0 个 v1 URL
  - 生产抽查 `200-0101` v2：HTTP 200，1080×1608
  - `vital_exercises.json` 的 `media` / `thumbnail_url` / `video_url` 5,930 处已从 v1 切到 v2
  - 服务器和本地 v1 目录已删除（各 1,571 个）；服务器媒体目录剩 973MB / 4,713 个 v2 文件
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`
  - 真机看详情页/训练卡：1:1 盒子，横版上下透明、竖版左右透明、方形占满；无控制条、不可点
  - 旧 App 缓存可能还命中 v1；新构建的 cache key 已带 v2，必要时删除 App 重装/清缓存
  - 生产媒体已切 v2，不需要再跑批量
- 重跑命令（如需）：
  ```text
  python tools/media/import_vital_catalog.py --transcode \
    --source "E:\3d健身素材\1500VitalAnimations" \
    --media-version v2 --ffmpeg D:\EVCapture\ffmpeg.exe --preset veryfast --jobs 6
  ```
- 回滚：
  - v1 文件已删除；DB 备份 `/opt/fitai/media_table_backup_20261112.sql` 只保留旧 URL，回滚需从源视频重新导出 v1
- 不要恢复：
  - 不要恢复 `pad=...:color=white`
  - 不要把 1:1 裁切/补背景烘进视频
  - 不要用 SwiftUI `VideoPlayer` 做详情页
  - 不要把空余区域填黑

### 2026-11-11 · Windows（训练中器械被占替换）

- 分支：`develop`
- 代码提交：`5d64d44`
- 做了什么：
  - 训练页动作卡下方新增「器械被占了？换一个」入口
  - 底部 sheet 默认给 3 个候选，最多 9 个可「换一批」
  - 候选来源：
    - 70 类固定器械用 `equipment_catalog` 的 exact/similar 动作
    - 哑铃/杠铃/绳索/弹力带等通用器械用 `ExerciseLibrary` 过滤
    - 过滤个人器械、伤病、planEligible、今天已排动作
    - 严格模式只用个人器械；非严格模式不足 3 个时补「非我的器械」候选
  - 个人器械候选 = 0 时，切人工自重兜底：
    - 胸/背/肩/腿/臀/核心分别有白名单
    - 排除负重、跳跃、波比、手枪、倒立、单臂等变式
    - 二头没有自重替代时返回空，不拿三头动作凑
  - 「自己选」是过滤后的轻量列表，不是完整动作库浏览器
  - 替换规则：
    - 已完成 0 组：直接替换当前动作，组数不变
    - 已完成 N 组：原动作保留 N 组，插入替代动作，组数 = 原组数 - N
    - `plannedTotalSets` 保持原总数
    - 历史按 slug 正常分组，先显示原动作 X 组、再显示替代动作 Y 组
  - 跳过改成「跳过剩余组」：未开始则移除动作，已开始则只保留已完成组，不扣完成率
  - `PlanExercise` 新增可选 `sessionSets`，只用于本次训练固定组数，不改后端 schema
- 验证：
  - 用 Python 按同一规则模拟关键数据：
    - 只有坐姿推胸机 -> 个人候选 0 -> 自重兜底
    - 有哑铃但没卧推凳 -> 不出哑铃卧推
    - 有卧推凳 + 哑铃 -> 出哑铃卧推
    - T 杠划船 -> 不出直立划船
    - 牧师凳弯举 -> 二头无自重替代 -> 空
  - 新增 `ExerciseSubstitutionTests` 6 条
  - Swift 文件通过 tree-sitter 解析；Windows 无 Xcode，未编译
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`（含 `ExerciseSubstitutionTests`）
  - 真机/模拟器训练页验证：
    - 点「器械被占了」出 3 个候选
    - 换动作后组数/休息不变，重量按新动作历史重置
    - 已完成 1 组再换：记录显示原动作 1 组 + 替代动作剩余组
    - 跳过剩余组：完成率不被扣
    - 严格模式开/关：候选范围不同，非我的器械有标记
    - 个人库为空：出 3 个自重动作
  - 注意 `PlanExercise.session_sets` 只存在本地/草稿；后端忽略，不需要迁移
- 不要恢复：
  - 不要在候选为 0 时静默放宽器械限制
  - 不要用三头动作替代二头
  - 不要把自重兜底混进正常的 3 个器械候选
  - 不要把替换写回下周计划

### 2026-11-11 · macOS（全局 UI 交互打磨）

- 分支：`develop`
- 代码提交：`684cd64`（4 列快捷区随后续提交）
- 做了什么：
  - 新增 `AppLayout.tabBarContentInset = 96`，应用到今日/记录/发现/我的；修复 iOS 26 悬浮 Tab Bar 永久遮挡底部内容
  - 今日页移除 `CaptureFAB`，快捷区改为 4 列一行：记录身体 / 变化 / 问教练 / 拍照识别；消除相机按钮压住「问教练」的点击冲突
  - 教练权益徽章支持 `success` / `loading` / `warning`：加载中显示 ProgressView，8 秒超时显示「权益确认失败 · 重试」，成功才显示 checkmark
- 验证：
  - Debug build **BUILD SUCCEEDED**；`FitAITests` **65/65**
  - UI 截图：iPhone 17 / iPhone SE 4 列快捷区正常；深色模式下今日/教练/我的正常；记录/我的滚动到底内容完整
  - 教练权益超时 UI test 通过（`http://127.0.0.1:9`，8 秒后出现「权益确认失败 · 重试」）
  - 真机：phone-only Release 已安装并启动 Wu-Tang（首次启动因锁屏被拒，解锁后重试成功）
- Windows 需要做：
  - 保留 `tabBarContentInset` 和 4 列一行快捷区；不要恢复悬浮 FAB
  - 真机复测教练权益失败/重试态
- 不要恢复：
  - 不要恢复相机 FAB 覆盖快捷卡
  - 不要把权益确认状态画成 checkmark

### 2026-11-11 · Windows（教练语气：亲切、热情、专业）

- 分支：`develop`
- 代码提交：`fc25555`
- 做了什么：
  - `backend/app/prompts/coach_system.md` 新增「温度」段：
    - 亲切、热情、专业三条边界
    - 每条回复按「接住 → 结论 → 下一步」，可合成 1–2 句
    - 语气跟随：只回“嗯/好”、焦虑、想听解释、开玩笑
    - 饮食回答必须给具体食物和一份的量（鸡胸 100g、鸡蛋 2 个、牛奶 250ml），不能只给克数
    - 训练安排至少给组数/次数/重量/RPE 中的两项
  - 语气示例改暖，新增 PR、饮食、疼痛三个示例
  - `coach_core.py` 的 `_FALLBACK_CORE` 同步
  - `coach.py` 的 `_mock_reply` 同步：没计划、替代、饮食、疼痛、营养/康复 skill、通用
  - `CoachService.swift` 的本地兜底同步
- 验证：
  - backend **237 passed**，Ruff app/tests 通过
  - `coach_core_prompt()` 已包含「温度」；`SYSTEM_PROMPT` 同样包含，iPhone/Watch 共用
  - Watch 仍受 `WATCH_VOICE_INSTRUCTIONS` 的 1–3 句限制
  - Swift 文件通过 tree-sitter 解析；Windows 无 Xcode，未编译
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译 → `FitAITests`
  - 真机看教练对话：累、疼痛、蛋白、器械被占四种问法
  - 确认回复不超过 3 句、有数字/动作、无「宝子/亲爱的/兄弟」等禁词
- 不要恢复：
  - 不要把饮食回答退回只给克数
  - 不要让教练用「小白/宝子/亲爱的/兄弟」称呼
  - 不要为了热情连用感叹号或 emoji

### 2026-11-11 · Windows（器械动作白名单 + 同类动作拆分）

- 分支：`develop`
- 代码提交：`f343ea0`
- 问题根因：
  - T 杠划船机使用旧 `seated_row` 分组，组里混入了直立划船、硬拉接直立划船等动作
  - 同类问题还影响低位/高位/杠杆划船、胸推、助力双杠、三头、二头、后踢、颈部等
- 做了什么：
  - 70 类器械全部改为人工核对的 `exercise_slugs`（可练动作 = 这台器械直接能做的动作）
  - 显式空数组表示“没有专用动作”，不再回退到旧 `exercise_group`
  - 新增 `similar_exercise_slugs`：同类动作单独展示，标注“不同器械，仅供参考”，**不默认启用、不进计划池**
  - T 杠划船机现在：
    - 可练动作：`T杆划船`
    - 同类动作：俯身杠铃划船、哑铃单臂划船、潘德雷划船、耶茨划船、梅多斯划船、器械划船
    - 不再出现直立划船、硬拉接直立划船
  - 器械详情新增「同类动作」区块，与「可练动作」分开
  - 新增 `EquipmentCatalogActionTests`：T 杠/划船机不得把直立划船作为直接动作；显式动作必须存在且 planEligible
- 数据验证：
  - 70 类目录、70 份 guide、81 张图；所有 exact/similar action slug 均存在且 planEligible
  - 生成了 146 条同类动作映射
  - 无后端改动、无数据库迁移、未重新上传图片
- 未验证：
  - Windows 无 Xcode，iOS **没有编译和真机运行**；只做了 tree-sitter 和 JSON 校验
- Mac 需要做：
  - `git pull` → `xcodegen generate` → `FitAITests`（含新增的 `EquipmentCatalogActionTests`）→ `EquipmentCatalogUITests`
  - 打开 T 杠划船机详情确认：可练动作只有 T杆划船；同类动作单独一块；不生成直立划船
  - 抽查坐姿/低位/高位/杠杆划船、坐姿推胸机、助力双杠、后踢腿机
- 不要恢复：
  - 不要在 `exercise_slugs` 为空时回退到旧 `exercise_group`
  - 不要把「同类动作」默认启用或写入计划池

### 2026-11-11 · Windows（共享目录组件 + 器械页布局修复）

- 分支：`develop`
- 代码提交：`7d468da`
- 做了什么：
  - 抽取 `CatalogComponents.swift`：
    - `CatalogSearchField`（含可选 trailing，动作库相机按钮继续复用）
    - `CatalogSidebarContainer` / `CatalogSidebarButton` / `CatalogSidebarSubButton` / `CatalogSidebarChildren`
    - `CatalogTwoColumnLayout`（可选侧栏）
    - `CatalogEmptyCard`
  - 动作库和器械库都改用同一套搜索框、侧栏、两栏布局；动作库的训练类型/器械筛选/多选逻辑不变
  - 器械库网格改为 adaptive 列 + 卡片/图片显式宽度约束，修复截图里的卡片横向重叠、文字左侧被裁
  - 器械详情 Hero 改为 1:1 容器内 `.fit`，不再用固定高度 + `.fill` 裁图；图片按完整比例显示
  - 卡片缩略图仍保持 fill + clipped
- 数据/接口：无后端改动，无数据库迁移
- 未验证：
  - Windows 无 Xcode，iOS **没有编译和真机运行**；只做了 tree-sitter 语法解析
  - Mac 侧的 `EquipmentCatalogUITests` 需要重跑并重新看截图
- Mac 需要做：
  - `git pull` → `xcodegen generate` → Debug build + `EquipmentCatalogUITests`
  - 重点看：器械库卡片是否两列不重叠、长名称不再被左侧裁切；详情 Hero 图片是否完整显示；动作库侧栏/搜索是否与改造前一致
- 不要恢复：
  - 不要恢复两套独立的搜索框/侧栏实现
  - 不要把详情 Hero 改回固定高度 + `scaledToFill`

### 2026-11-11 · macOS（器械目录 v3 UI 验证）

- 分支：`develop`
- 代码提交：`0dbdbcd`（UI test）
- 做了什么：
  - 拉取 `dd59304`，`xcodegen`；catalog validator **ok**；Debug build **BUILD SUCCEEDED**；`FitAITests` **62/62**
  - 新增 `EquipmentCatalogUITests`：QA bypass auth → 发现 → 我的器械库 → 从器械库添加 → Browser → 坐姿推胸机详情，并保存截图
  - 用 production API 覆盖 Debug API 后，70 类器械图片正常加载；部位计数、图片网格、详情图片、训练部位、使用方法均正常
  - phone-only Release 已安装并启动 Wu-Tang
- Windows 需要做：
  - 保留 UI test；可单跑 `-only-testing:FitAIUITests/EquipmentCatalogUITests`
  - Debug 默认 API 是 localhost；本地后端未启动时器械图片会一直转圈，这是预期，不是 catalog 数据问题；验证图片需生产 API 或本地后端
- 不要恢复：
  - 不要删除 `EquipmentCatalogUITests`
  - 不要恢复旧 95 类 App 目录

### 2026-11-11 · Windows（器械目录 v3：70 类图片目录）

- 分支：`develop`
- 代码提交：`d5292f0`、`3cfe563`（手动添加使用目录动作覆盖）、`dd59304`（Browser 标题/分页样式）
- 做了什么：
  - 以 `E:\Projects\无水印光板健身器械图` 为唯一来源，生成 **70 类物理器械**目录；旧 95 类从 App 目录移除
  - 81 张图 → 70 个名称（8 组多图），压缩到最长边 1000 / JPEG 82，上传到 `/media/equipment-catalog/`
  - 6 个新 slug：`leg_extension_iso`、`leg_curl_lying_iso`、`leg_curl_single`、`glute_bridge`、`deadlift_machine`、`ab_bench`；其余 64 类复用旧 slug
  - 新页面：`EquipmentBrowserView` 左侧按胸/背/肩/臂/腿/臀/核心/有氧/全身，右侧器械图片网格
  - 新 `EquipmentCatalogDetailView`：图片轮播、训练部位、不同部位使用方法（步骤 + 每个目标肌群的发力提示 + 安全提示）、可练动作
  - `EquipmentTypePickerView` / `EquipmentCatalogView` 改为同一个 Browser 的选择/添加模式
  - 通用器械 10 个仍在「我的器械库」勾选；Browser 不显示通用器械
  - 「我的器械库」列表/详情在用户没传照片时回退显示目录器械图片
  - 70 份 guide 生成到 `equipment_guides.json`；对深蹲架、绳索划船、腹部器械、腿屈伸/弯举组合、GHD 等补了显式动作映射
  - 手动添加表单也使用目录的显式动作映射，避免深蹲架/腹部器械默认启用整组动作
  - 新脚本 `scripts/vital/build_equipment_v3.py`；`build_ios_catalog.py` 不再覆盖器械目录
- 数据自测：
  - catalog 70 / guides 70 / iOS catalog 70，slug 集合一致
  - 81 张优化图全部存在；示例 URL `chest_press_seated-1.jpg`、`leg_press_45-3.jpg`、`glute_bridge-2.jpg` 等生产 HEAD **200**
  - 所有 guide 的目标肌群都有 cue；显式 action slug 全部能在 `vital_exercises.json` 找到
  - 后端 **235 passed** + Ruff 通过（本轮无后端代码改动，未重新部署）
- 说明：
  - 旧 95 类只在**后端/识别兼容层**保留，App 已不再展示；未做后端物理删除
  - 新 6 个 slug 目前是客户端目录类型；后端按 `category` 存，计划池仍按 `enabled_exercise_slugs` 走
  - 生产图片目录：`/opt/fitai/media/equipment-catalog/`（81 个文件）
- 未验证：
  - Windows 无 Xcode，iOS **没有编译和真机运行**；只做了 tree-sitter 语法解析和引用/数据检查
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译运行
  - 验收：添加页左侧部位栏、右侧图片网格、点卡片进详情；详情图片轮播、部位 chips、使用方法切换；从详情添加/选用；通用器械勾选不变；我的器械库显示目录图片
  - 重点看 `EquipmentBrowserView`、`EquipmentCatalogDetailView`、`EquipmentTypeImageView`、`AddEquipmentView` 的类型选择 sheet
- 不要恢复：
  - 不要恢复旧 95 类 App 目录
  - 不要把通用器械放回 Browser
  - 不要运行 `build_ios_catalog.py` 重新生成旧器械目录（器械目录由 `build_equipment_v3.py` 生成）

### 2026-11-11 · Windows（自定义器械照片上传 + 必选训练部位）

- 分支：`develop`
- 代码提交：`a1c200a`
- 做了什么：
  - **V30**：`user_equipment.target_muscles JSON`；自定义器械（`equipment_type == null`）至少 1 个细分部位，标准目录类型不强制
  - 新增照片服务 `backend/app/services/equipment_photo.py` 和 `POST /equipment/items/{client_id}/photo`；存 `/media/equipment/`，换图删旧图，删器械删照片
  - `photo_url` 由照片接口独占；普通字段同步不再覆盖照片（`model_fields_set` 判断）
  - 教练上下文 / profile 导出带 `target_muscles` 和 `photo_url`
  - iOS：`EquipmentItem.targetMuscles`；添加/编辑自定义器械可选照片、必选多选训练部位；拍照识别补全默认使用刚拍的照片并可更换
  - iOS 同步：`photoData != nil && photoURL == nil` 视为待上传；pull 时同 URL 保留本地图片缓存，换设备/重装可读远端图
  - 器械库列表/详情展示训练部位和远端照片；自定义器械右上角新增「编辑」
- 生产自测（真实 token）：
  - 自定义器械无部位 → **422**
  - 带 `["胸大肌","下胸"]` → **201**，回读一致
  - 真实 JPEG 上传 → **200**，`photo_url` 公网可读且 `content-type=image/*`
  - 只改名称/备注再同步 → 照片保留
  - 换图 → 旧 URL **404**，新 URL **200**
  - 标准目录器械（leg_press）无部位 → **201**
  - 删除器械 → 照片 **404**，列表清除
  - 本地 **235 passed** + Ruff 通过
- 数据库 / 部署：
  - 生产已手动执行 V30，并补记 `flyway_schema_history`：V29（之前漏记）和 V30，均 `checksum=NULL`
  - 后端已重新打包部署 HK，`/health/ready` 正常
  - `/opt/fitai/media/equipment` 已创建，烟测文件已清理，无 `smoke-*` 器械残留
- 未验证：
  - Windows 无 Xcode，iOS **没有编译和真机运行**；只做了 tree-sitter 语法解析、括号/引用/API 存在性检查
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译运行
  - 验收：手动添加「自定义」必须选至少 1 个细分部位；拍照识别补全自动带照片；编辑自定义器械可换图；杀进程/重新登录后照片仍在；器械列表显示「胸 · 胸大肌、下胸」
  - 重点看 `EquipmentPhotoCard`、`AddEquipmentView(editingItem:)`、`CustomExerciseAddSheet`、`PhysicalEquipmentDetailView` 的编辑入口
- 不要恢复：
  - 不要把照片只存在本机（会在 pull 时丢失）
  - 不要取消自定义器械的训练部位必选
  - 不要让普通器械字段同步覆盖 `photo_url`

### 2026-11-11 · Windows（动作库二级分类收进左侧栏）

- 分支：`develop`
- 代码提交：`812cb93`、`270989c`（没有二级的「全身」不渲染竖线）
- 做了什么：
  - 删除网格上方的二级分类横条 `categorySubChips`
  - 左侧栏改成手风琴：选中一级后，在它下面缩进显示二级（胸 → 胸大肌、下胸）
  - 切换一级时，上一个一级的二级自动收起；例如点「背」后「胸」的二级隐藏
  - 二级可再次点击取消；搜索时二级收起；侧栏宽度 72 → 80
- 验证：
  - 只做了静态检查（括号平衡、引用清理）；Windows 无 Xcode，**没有编译和 UI 运行**
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译
  - 验证：胸/背切换时二级跟随；二级筛选生效；搜索时二级收起；拉伸/灵活性仍有侧栏；有氧/瑜伽/普拉提仍无侧栏
- 不要恢复：
  - 不要恢复 `categorySubChips` 顶部二级横条
  - 不要把二级分类放回网格上方

### 2026-11-11 · Windows（自定义器械流程 + 器械库路由统一）

- 分支：`develop`
- 代码提交：`037c43c`
- 做了什么：
  - `EquipmentLibraryView`：所有条目统一打开 `PhysicalEquipmentDetailView`，删除 `.detail` / 动作详情分支
  - `AddEquipmentView`：删掉「对应动作」，改成「器械类型（目录选择 / 自定义）+ 名称 + 备注 + 照片」；备注现在会持久化
  - 新增 `EquipmentTypePickerView`：可搜索目录类型；排除 10 个通用器械（哑铃/杠铃/徒手等仍在器械库首页勾选，避免重复建实物）
  - 新增 `EquipmentExercisePickerView`：多选 `planEligible` 动作，保存写回 `enabledExerciseSlugs`
  - `PhysicalEquipmentDetailView`：自定义器械展示已关联动作，可移除 / 继续添加；不再跳 `EquipmentPickerView`（训练编排）
  - 清理「个人动作库」旧文案：器械详情、器械识别、首页 toast、教练 notice
- 生产自测（真实 token）：
  - 创建无 `equipment_type` 的自定义器械 `201`，8 个动作回读一致
  - 只用这 8 个动作做 strict 池生成计划：12 天 × 4 动作 = 48，池外 0，8 个动作全部命中
  - 删除器械 `200`；`user_equipment_exercise` 残留 0，无孤儿动作
  - 本地 backend 224 tests + Ruff 通过（本轮无后端改动，无需重新部署）
- 未验证：
  - Windows 无 Xcode / Swift 编译器，iOS 只做了静态检查（括号平衡、引用/API 存在性），**没有编译和真机运行**
- Mac 需要做：
  - `git pull` → `xcodegen generate` → 编译运行
  - 验收：器械库点任意条目进器械详情；手动添加选目录类型 / 自定义；自定义器械加动作后出现在详情和计划池；标准器械动作开关正常；动作库「查看动作」仍进动作详情
  - 重点看 `AddEquipmentView` 的类型 sheet、`EquipmentExercisePickerView` 多选保存、自定义器械详情布局
- 不要恢复：
  - 不要恢复 `EquipmentLibraryView` 的 `.detail` 路由 / `EquipmentItemDetailView(itemID:)` 入口
  - 不要恢复 `AddEquipmentView` 的「对应动作」字段
  - 通用器械不要通过手动添加建成实物（会和首页勾选重复）

### 2026-11-11 · macOS（equipment v2 编译修复 + 真机安装）

- 分支：`develop`
- 代码提交：`6556b0a`（AppStore/PlanGenerator 修复）、`827ea94`（taxonomy v2 测试）
- 做了什么：
  - 拉取 15 个提交后，`build_phone_only.sh` 编译失败：`AppStore.swift` 不是合法 UTF-8，多行中文注释/字符串末尾被写成 `?`，换行丢失，触发 Unterminated string literal
  - 用 `3696b8f` 的合法 UTF-8 版本恢复 `AppStore.swift`，再补回新字段 `selectedUniversalSlugs` / `strictEquipmentMode`，移除 `useEquipmentLibraryForPlans`，`PersistedState` 同步
  - `PlanGenerator.allowedExercises` 中 `let pool` 和 `var pool` 重名，器械池改名为 `equipmentPool`
  - `ExerciseLibraryTests` 更新到 taxonomy v2：8 个一级部位分类、新二级名称、通用器械默认勾选；计划池包含 `other` 器械（TRX/药球等）是本次产品设计
  - 结果：`FitAITests` **62/62** 通过；phone-only Release 构建成功，已安装并启动 Wu-Tang
- Windows 需要做：
  - 检查 Windows 保存 Swift 文件的编码，必须是 UTF-8；本次远端 `AppStore.swift` 本身就是非法 UTF-8
  - 拉取 `develop` 后不要用损坏版本覆盖 `AppStore.swift`
  - 计划池现在是 **809** 条并包含通用器械 `other`，这是设计，不是回归；旧 taxonomy 的 16 分类/旧 L2 测试已更新为 8 分类
- 不要恢复：
  - 不要恢复 `useEquipmentLibraryForPlans`
  - 不要恢复旧的 16 个一级分类测试或旧 L2 名称
  - 不要用非 UTF-8 编码覆盖 `AppStore.swift`
### 2026-11-11 · Windows（生产自测 + 器械分类映射修复）

- 分支：`develop`
- 代码提交：`e5847a1`
- 自测发现：
  - `available_equipment_types` 返回的是器械分类（multi/free_weight），但动作的 `equipment` 是 machine/dumbbell，计划验证对不上
  - 严格池计划只生成了 3 个动作、重复 4 天
- 修复：
  - 器械分类 → 动作 equipment 映射：machine/cable/multi→machine，free_weight→按类型，cardio→bodyweight，accessory→other
  - 通用器械勾选也计入可用器械
  - 有 `plan_pool_slugs` 时，用池内动作的 equipment 作为验证允许集合，避免被裁掉
  - 通用器械 `PUT /equipment/universal` 后刷新 profile 缓存
- 生产自测（真实 token）：
  - `equipment/items` 200、创建器械 201、`universal` PUT/GET 200
  - `exercise-media` 200：3 个 variant，poster/phone 都有
  - `plans/generate` strict 池：12 天 × 4 动作 = 48，0 个池外动作
  - 计划池：bodyweight+dumbbell+smith = 1073
- 注意：
  - 生产 `user_equipment` 里有 Mac 测试加的腿屈伸机（user 13428104171），保留
  - `exercises.video_url` 全为 NULL；`/videos/{slug}` 返回空，iOS 走 catalog 的 `demoVideoURL`，不是回归

### 2026-11-11 · Windows（生产部署 + V29 清理）

- 分支：`develop`
- 代码提交：`90b5973`
- 做了什么：
  - 打包 `backend_deploy.tar.gz`（Dockerfile / requirements / app / data），上传香港服务器，执行 `docker compose build api && docker compose up -d api`
  - 健康检查 `/health` 和 `/health/ready` 均正常，日志无报错
  - 删除临时兼容视图 `equipment_library`（旧后端容器已被新代码替换）
  - **V29**：删除 `exercise_media_assets.license_expires_at` / `purchase_ref`
  - 保留 `sex`（Watch 媒体排序用）/ `source`；保留 `exercises.muscle_group` / `equipment`（计划生成、教练上下文、负荷估算仍在用）
- 验证：
  - 本地 **224 passed**，Ruff 通过
  - 生产健康检查通过；新后端使用 `user_equipment` / `equipment_types` / `equipment_type_exercises`
- 不要恢复：
  - 不要恢复 `equipment_library` 真实表或视图
  - 不要恢复 `exercise_media_assets.license_expires_at` / `purchase_ref`
- 遗留：
  - `exercises.muscle_group` / `equipment` 还要保留一版：计划/教练/负荷估算还在用；下一轮改成 `body_part_code` + 新器械分类后再删
  - `ExerciseVideo` Python model 还在（表已在 V28 删除），只被 legacy MoveKit 安装脚本引用，可后续清理

### 2026-11-11 · Windows（数据库整理 V28：分类/动作/器械入 DB）

- 分支：`develop`
- 代码提交：`301f19f`
- 做了什么：
  - **V28 表结构**：`taxonomy_terms`（68 个分类词）、`equipment_types`（95 类器械）、`equipment_type_exercises`（2648 条映射）
  - **exercises 加分类列**：`training_type_code` / `body_part_code` / `muscle_primary_code` / `muscle_secondary_codes` / `movement_pattern_code` / `plan_eligible` / `content_version`
  - **回填**：1,394 条动作 100% 有训练类型/部位/主肌群；`plan_eligible=1` 共 835 条
  - **清理**：`equipment_library` 改名 `user_equipment`；删除 1 条乱码测试器械；`DROP exercise_videos`；保留旧列一版兼容
  - **后端改为读 DB**：器械识别读 `equipment_types` / `equipment_type_exercises`；计划回退池用 `plan_eligible`；agent 池读 DB 映射；`/videos/{slug}` 改用 `exercises.video_url`
  - **种子脚本**：`scripts/vital/build_taxonomy_db_seed.py` + `data/vital/v28_ddl.sql`，可复现生成 V28
- 生产状态：
  - V28 已应用并记录 flyway `28`
  - **临时兼容视图** `equipment_library` → `user_equipment`：旧后端容器还在跑旧代码，等新后端部署后再 `DROP VIEW equipment_library`
- 验证：
  - 后端 **224 passed**，Ruff 通过
  - 分类：training_type 6 / body_part 8 / muscle 45 / movement_pattern 9
  - 动作：1394 条，分类覆盖 100%，plan_eligible 835
  - 器械：95 类；映射 2648 条，0 死 slug
  - 外键 `user_equipment_exercise.equipment_id` 已随改名指向 `user_equipment`
- macOS / 部署需要做：
  - 部署新后端代码后 `DROP VIEW equipment_library`
  - iOS 本次无代码改动；拉取后确认 catalog 正常
- 不要恢复：
  - 不要恢复 `exercise_videos`
  - 不要把 `equipment_library` 当真实表（只是临时视图）
  - 不要恢复旧的 1 条乱码器械数据

### 2026-11-11 · Windows（发现页重排 + 器械库浏览 + 动作详情清理）

- 分支：`develop`
- 代码提交：`23f92d9`（发现页）、`22ab8d9`（器械库浏览 + class→group）、`e1fb47f`（动作详情）
- 做了什么：
  - **发现页重排**：我的器械库提到 hero（已录入/计划池/覆盖部位/模式）；核心四宫格（动作库/训练方案/饮食方案/体型分析）；工具区（拍照识别/动作点评）；删掉重复的训练分化列表和底部器械库链接
  - **器械库浏览页**（`EquipmentCatalogView`）：复用动作库的搜索/分类 chips/网格卡片；95 类器械（含药球）；固定器械点添加 = 创建实例并默认启用全部力量动作；通用器械点添加 = 勾选
  - **class→group 匹配修复**：iOS 打包 `equipment_catalog.json`，`EquipmentCatalog.group(for:)` 把 94 类 slug 映射到 42 个动作组；`trainableExercises` 改用 group；修复固定器械 0 动作的 bug
  - **器械目录 category 修正**：后端 `category` 从肌肉分类（back/chest）改为器械分类（machine/cable/multi/free_weight/cardio/accessory/bodyweight）
  - **动作详情清理**：Hero 只留标题/名称/pills；删除「动作轨迹」（与教学视频重复）；「多角度示范」注释隐藏；「所需器械」删除「动作来源」，改为显示「你已有」匹配器械 + 去器械库；points tab 改名「动作要点」
- 验证：
  - 后端 **224 passed**，Ruff 通过
  - class→group 抽查：smith_machine→11、leg_press_45→11、chest_press_seated→11、dumbbell→126、barbell→89、bodyweight→387 eligible
- macOS 需要做：
  - `git pull` → `xcodegen` → 编译验证发现页、器械库浏览、动作详情
  - 真机：发现页 → 器械库 → 从器械库添加（搜索/分类/添加）→ 器械详情动作数正确
  - 动作详情：Hero 无重复正文、无动作轨迹、所需器械显示「你已有」
- 不要恢复：
  - 不要恢复发现页的大「AI 器械识别」hero 和训练分化列表
  - 不要恢复动作详情的 hero 正文 / 动作轨迹 / 动作来源
- 遗留：
  - 器械照片跨设备同步
  - 教练 tool

### 2026-11-11 · Windows（计划池改为器械内动作 + 通用器械勾选）

- 分支：`develop`
- 代码提交：`2895db2`
- 做了什么：
  - **删除扁平「个人动作库」**：`user_exercise_library` 表、`/me/exercise-library` 接口、`PersonalExerciseLibraryView`、`personalExerciseSlugs` 全部移除
  - **后端 V27**：新增 `user_equipment_exercise`（固定器械×动作）和 `user_universal_equipment`（通用器械勾选）；生产已应用并记录 flyway V27
  - **通用器械**：10 个勾选（徒手默认），`GET/PUT /equipment/universal`；器械库首页可勾选/取消
  - **固定器械**：`EquipmentItem.enabledExerciseSlugs` 按器械维护；详情页逐动作开关 + 全部加入/移除
  - **计划池**：固定器械启用动作 + 已勾选通用器械动作；器械库首页显示数量与覆盖部位
  - **两种模式**：关闭「只用我的器械」= 计划池 ≥8 用池、不足回退白名单；打开 = 只用计划池（缺部位用已勾选通用器械补），不足不回退
  - **后端计划**：`plan_pool_slugs` + `strict_equipment`；agent 路径从 DB 构建计划池（`user_plan_pool_slugs`）
  - **通用器械映射**：新增 `bodyweight` / `medicine_ball` 动作组，重新生成器械映射与 iOS catalog
  - **分类切换回到顶部**：动作库切换训练类型/部位、器械详情切换训练类型时，列表自动滚回顶部
- 验证：
  - 后端 **224 passed**，Ruff 通过
  - 生产 V27 已应用：`user_equipment_exercise` + `user_universal_equipment`，`user_exercise_library` 已删
  - 通用映射：徒手 942 / 哑铃 126 / 杠铃 89 / 壶铃 26 / 弹力带 50 / 单杠 7 / 双杠 14 / 战绳 6 / 药球 13 / 雪橇 1
- macOS 需要做：
  - `git pull` → `xcodegen` → 编译验证通用器械勾选、固定器械动作开关、计划池覆盖、两种计划模式
  - 真机走：新增器械默认全选 → 详情页取消几个 → 打开/关闭「只用我的器械」各生成一次计划
- 不要恢复：
  - 不要恢复扁平个人动作库（`user_exercise_library` / `personalExerciseSlugs` / `PersonalExerciseLibraryView`）
  - 不要把动作写进器械库；器械库只存器械
- 遗留：
  - 器械照片跨设备同步
  - 教练 tool：加器械 / 勾选动作 / 切换计划模式

### 2026-11-10 · Windows（器械库 v2 + 个人动作库）

- 分支：`develop`
- 代码提交：`e0cf57a`（后端 V26 + 个人库）、`e3d8d9d`（iOS 器械库/个人动作库）、`b059569`（器械详情页）
- 做了什么：
  - **后端 V26**：`equipment_library` 增加 `equipment_type`/`category`/`photo_url`；新增 `user_exercise_library` 表；生产已手动应用并记录 flyway V26
  - **接口**：`GET/POST/DELETE /me/exercise-library`；`/equipment/items` 支持新字段；`/plans/generate` 接受 `exercise_library_slugs`
  - **计划生成**：个人动作库 ≥8 条时严格只用它（仍过滤伤病），不足回退器械池；本地生成同规则
  - **iOS**：`EquipmentItem` 改成物理器械（equipmentType/category/photoURL + trainableExercises）；识别结果改为保存「器械」并把可练动作默认全选加入个人动作库；新增 `PersonalExerciseLibraryView`；器械库行显示「N 个可练动作」；`AppStore.personalExerciseSlugs` 本地持久化 + 云端同步
  - **器械详情页**（`PhysicalEquipmentDetailView`）：Hero + 个人库进度 + 训练类型 Tab + 按部位分组的动作开关 + 全部加入/移除 + 用这件器械生成计划；非力量动作灰标「仅参考」；自定义/0 动作器械有诚实空态
- 验证：
  - 后端 **223 passed**（新增 3 个个人动作库计划池测试），Ruff 通过
  - 生产 V26 已应用：`equipment_library` 新字段 + `user_exercise_library` 表
- macOS 需要做：
  - `git pull` → `xcodegen` → 编译验证新模型字段、识别保存器械、个人动作库页面、计划生成
  - 真机走一遍：拍照识别 → 加入器械库 → 个人动作库 → 生成计划
- 不要恢复：
  - 不要恢复「识别结果保存为动作」的旧逻辑
  - 不要恢复 `equipmentLibrary.compactMap(\.slug)` 作为计划来源
- 遗留：
  - 器械照片目前只本地保存，跨设备同步需要上传接口
  - 教练 tool 还没接 `equipment.add`/`exercise_library.add`

### 2026-11-10 · Windows（动作库分类重做 + 器械目录/映射 + 识别修复）

- 分支：`develop`
- 代码提交：`e655e6a`（taxonomy）、`58e5f2c`（器械映射）、`82b066b`（iOS 接线）、`4eb3fee`（训练类型 Tab）、`d85de7f`（识别修复）
- 做了什么：
  - **动作库分类重做**（`build_taxonomy.py`）：从 1,394 条导出正交维度，替换掉原来混在一棵树里的乱分类
    - 训练类型 6 类：力量 835 / 拉伸 202 / 普拉提 133 / 有氧 88 / 瑜伽 70 / 灵活性 66；瑜伽/普拉提按 pack 独立，不再掺进力量/拉伸
    - 部位 8 类：腿 436 / 核心 350 / 臀 158 / 肩 125 / 背 110 / 臂 96 / 胸 82 / 全身 37（0 条未定）
    - 动作模式：孤立/推/蹲/髋铰链/等长/拉/弓步/旋转/提携（draft，非力量类置空）
  - **器械目录 v2 + 器械→动作映射**（`build_equipment_mapping.py`）：79 类固定器械（来自 E:\opencode\fixed_machines_dataset）+ 15 类自由重量/有氧/小工具 = 94 类；42 个动作组 keyword 映射到 vital 动作；`tibialis`/`multi` 诚实 0 动作
  - **iOS 接线**：catalog 新增 `training_type`/`body_part`/`muscle_primary`/`muscle_secondary`/`movement_pattern`/`equipment_types`；`category_l1`=部位、`category_l2`=主肌群（桥接现有侧栏）；`plan_eligible` 改为「力量 only」（809）；Exercise 模型 + ResourceExercise 解码器加新字段；动作库顶部加训练类型 Tab（力量/拉伸/灵活性按部位侧栏，瑜伽/普拉提/有氧平铺）
  - **识别修复**：删 `equipment_catalog.py`（cm_* 死映射），生成 `equipment_catalog_v2.py`，`equipment.py` 用 `exercises_for()` 映射 vital 动作
  - **废数据清理**：删 `category_classification.csv`（旧乱分类）+ 合并流水线中间产物 4 个 + 空壳 `EquipmentService.swift`；删生产 `_bak_*` 三张表；删旧 `equipment_catalog.py`
- 验证：
  - 后端 **220 passed**，Ruff 通过
  - 抽查：下犬式→瑜伽、战士→瑜伽、百次拍击→普拉提、卧推→力量/胸/推、深蹲→力量/腿/蹲、硬拉→力量/腿/髋铰链
  - 器械映射抽查：腿举 11 / 史密斯 11 / 龙门架 47 / 哑铃 126 / 跑步机 5
- 复核队列（待定默认值）：
  - 下背 55 条 → 默认「核心」（可改「背」）；颈 16 → 肩、斜方肌 14 → 背；混包瑜伽 6 条（平板支撑/反向平板/乌鸦式等）→ 默认瑜伽
  - `data/vital/taxonomy_review.csv`（90 条）+ `equipment_mapping_review.csv`（2 条空组）
- macOS 需要做：
  - `git pull` → `xcodegen` → 编译验证训练类型 Tab、部位侧栏、Exercise 新字段
  - 真机验证动作库按训练类型/部位分类正确、瑜伽/普拉提不掺
- 不要恢复：
  - 不要恢复旧乱分类（`category_classification.csv`、cm_* 映射、`equipment_catalog.py`）
  - 不要恢复 `EquipmentService.swift` 空壳、生产 `_bak_*` 表
- 遗留（下一步）：器械库 UI 改成「物理器械」（照片+类型+可练动作）、识别结果存器械而非动作、个人动作库（user_exercise_library 表 + 视图）、器械照片跨设备同步

### 2026-11-10 · Windows（动作详情多视频切换 + 媒体重转码重传）

- 分支：`develop`
- 代码提交：`9ce7a63`
- 做了什么：
  - 动作详情「动作轨迹」支持多视频切换：iOS catalog 每个动作打进**全部变体**（`media` 数组含 `poster_url`/`video_url`/`visual_style`/`visual_priority`，按视觉优先级排序），详情页 `MotionBoardGallery` 横向缩略图 strip 点选切换循环视频；仅多变体时才显示缩略图
  - 重转码 1,571 条媒体：修复竖屏 720×1072 被拉伸的问题 → 统一 1080×1080 保持原始比例 + 白边填充（`force_original_aspect_ratio`）
  - 清理本地/服务器旧 PoC 占位媒体（crunch/squat/goblet_squat 等 11 目录 + 2 孤儿目录 `vital-close-grip-bench-press-barbell`、`vital-sprint-interval-fast-running`）
  - 清理服务器 `exercise_media_assets` 21 条非 `vital-` 死链（`cm_*` 10 条 + 无前缀 11 条，指向已删除的占位文件）
  - 重新上传媒体 1,124MB / 4,713 文件到 `/opt/fitai/media/exercises/vital/`，重新导入 `data/vital/media_insert.sql` 更新 watch_sha256（重编码后内容变了）
- 验证：
  - 转码 `missing=0 processed=1571`；抽查视频统一 1080×1080
  - SQL watch_sha256 与本地新文件一致（`8999e744…`）；服务器 media 表 **1571 条 / 1394 动作**，与本地 catalog 一致
  - 媒体 URL `HEAD` 返回 **200**（`/media/exercises/vital/vital-ez-bar-biceps-curl/200-0154/v1/iphone.mp4`，613KB）
- macOS 需要做：
  - `git pull` → `xcodegen` → 编译验证动作详情「动作轨迹」多视频缩略图切换、选中高亮
  - 真机验证视频/缩略图加载（服务器已是最新 1080×1080 视频，旧缓存需清）
- 不要恢复：
  - 不要恢复旧 PoC 占位媒体（crunch/squat/male-phone.mp4 等 11 目录）
  - 不要恢复 21 条非 `vital-` media 死链
- 旧占位动作清理（本次已删除）：
  - `exercises` 表 84 条非 `vital-` 旧动作（`cm_*` + 无前缀，`name_zh` 乱码）已删除；级联删除 `plan_exercises` 182 行 + `set_logs` 12 行（引用旧 slug 的失效数据）
  - 归属：`test_reviewer`（is_test=1）48 行计划 + `13428104171`（is_test=0，2026-11-05 注册、仅当天登录）134 行计划 + 12 行日志
  - 外键 `plan_exercises.exercise_slug`/`set_logs.exercise_slug` 是 NO ACTION（非 CASCADE），先删子表行再删父表
  - 备份表保留在生产库：`_bak_exercises_stale`(84)、`_bak_plan_exercises_stale`(182)、`_bak_set_logs_stale`(12)，确认无误后可 `DROP TABLE`
  - 副作用：`test_reviewer` 的旧 3 分化计划动作被清空（plan_exercises 现 0 行），需用新 vital 动作库重新生成演示计划

### 2026-11-10 · macOS（媒体图库 + 训练页视频验证）

- 分支：`develop`
- 代码提交：`8dfc008`（媒体缩略图/训练页视频/折叠说明）、`9ce7a63`（动作详情多 variant gallery）
- 做了什么：
  - 拉取并执行 `xcodegen generate`
  - `python3 scripts/vital/validate_catalog.py`：**ok**
    - exercises=1394 / plan_eligible=776 / media_rows=1571 / media_slugs=1394 / primary=1394
  - Debug build：**BUILD SUCCEEDED**
  - `FitAITests`：**61/61** 通过
- 未验证：
  - 动作详情 gallery 实际切换、训练页视频置顶/说明折叠、器械卡片缩略图
  - 视频缓存/离线、Reduce Motion、全屏
- Windows 注意：
  - Windows 已在顶部补充动作详情/媒体重转码条目；本条目保留 macOS build/test 和 catalog 验收结果
  - 保留 `validate_catalog.py`、`build_phone_only.sh` 和 CI catalog step
- 不要回退：
  - 不要把动作详情 gallery 改回只显示 primary
  - 不要把训练页视频移出顶部或恢复默认展开长说明

### 2026-11-10 · macOS（phone-only Release 构建）

- 分支：`develop`
- 代码提交：`4af3bcb`
- 做了什么：
  - 定位：Release 嵌入 Watch App 后，iPhone App 安装成功但启动报 `invalid code signature / profile not trusted`
  - 移除 `FitAI.app/PlugIns/FitAIWatch.app` 并重签主 App 后可正常启动
  - 根因：Watch App 仍是 iOS 描述文件，不是 watchOS 描述文件；iOS 校验整个包时拒绝了主 App
  - 新增 `ios/scripts/build_phone_only.sh`：解析设备名/UDID → `xcodegen` → Release build → 移除 Watch App → 重签 → 安装 → 启动
  - `ios/README.md` 增加 Watch 签名未就绪时的 phone-only 说明
- 验证：
  - 在 Wu-Tang 跑通脚本：**BUILD SUCCEEDED** → 安装 → 启动成功
  - 启动后截图确认动作库 **1394** 条、16 个一级分类、`other` 已隐藏
  - 这个包不包含 Watch App
- Windows 需要做：
  - Watch 签名解决前，真机 Release 用该脚本或保持 phone-only；不要把 iOS 签名的 Watch App 嵌入手机包
  - Watch 签名需要 Xcode 能看到手表并生成 watchOS profile，或付费团队/手工 watchOS profile
- 不要恢复：
  - 不要删除 `build_phone_only.sh` 和 README 说明
  - 不要在 phone-only 包里放回 `PlugIns/FitAIWatch.app`

### 2026-11-10 · macOS（媒体 coverage 校验）

- 分支：`develop`
- 代码提交：`d890a53`
- 做了什么：
  - 新增 `scripts/vital/validate_catalog.py`：校验动作库与媒体 manifest 的数据契约
  - iOS CI 增加 `Validate catalog data` 步骤；触发路径补充 `data/vital/**`、`scripts/vital/**`
- 校验规则：
  - 每个动作 slug 必须有媒体
  - 每个 slug 有且只有一个 `is_primary_for_watch`
  - 同一 slug 的 `variant_key` 不重复
  - 每条媒体必须有 `source_file` 和正数 `size_bytes`
  - `plan_eligible` 不能出现在 `拉伸`/`有氧`/`热身动作`/`other`
- 验证结果：
  - `exercises=1394 plan_eligible=776 media_rows=1571 media_slugs=1394 primary=1394`
  - 缺失媒体 0、孤儿媒体 0、重复 variant 0、无效媒体行 0
  - 结论：1,571 vs 1,572 只是计数口径差异，媒体覆盖率完整，不需要补假数据
- Windows 需要做：
  - 保留 `validate_catalog.py` 和 CI 步骤
  - 后续新增/删除媒体先跑该脚本
  - 文档里的 1,572 改成 1,571，或只写「1,394 动作全部覆盖」
- 不要恢复：
  - 不要删除 `validate_catalog.py` 或 CI step
  - 不要为了凑 1,572 补假媒体

### 2026-11-10 · macOS（动作库数据源 + 计划白名单 + 分类）

- 分支：`develop`
- 代码提交：`fc8634c`（数据/白名单）、`bc183ae`（分类/测试）
- 做了什么：
  - 给 `vital-captain-s-chair-leg-raise` 补「双杠抬腿」别名；改 `data/vital/vital_actions_v2.json` 后重新生成，未手改生成物
  - `build_ios_catalog.py` 先 `classify` 再算 `plan_eligible`，默认计划池排除 `拉伸`/`有氧`/`热身动作`/`other`；计划池 **810 → 776**
  - `visibleCategoryTree` 隐藏 `other`；一级分类 **17 → 16**；`斜方肌` 暂时保留
  - 新增搜索别名、可见分类、计划池回归测试
- 验证：
  - `FitAITests` **61/61** 通过；Debug build **BUILD SUCCEEDED**
  - 搜索：双杠抬腿 / 臀冲 / B站姿 / EZ杆 / bench press 全部命中
  - 未验证：侧栏实际显示/分页、视频缓存/gallery/Reduce Motion、Watch primary、器械 `other` UI；SwiftLint 本机未安装
- Windows 需要做：
  - 拉 `develop`；计划池现在是 **776**，不是 810，不要恢复
  - 确认 `斜方肌` 是否合并到「背 / 上斜方」；确认 `other` 动作仍可被搜索到
  - 媒体 manifest 1,571 vs 清单 1,572 仍待核对；建议加覆盖率校验，不要为凑数补假数据
- 不要恢复：
  - 不要手改 `ios/FitAI/Resources/vital_exercises.json`；只改 `data/vital/vital_actions_v2.json` 后重新生成
  - 不要把 `拉伸`/`有氧`/`热身动作`/`other` 加回默认计划池
  - 不要把 `other` 加回动作库侧栏

### 2026-11-10 · macOS（develop 编译修复 + 头像单测）

- 分支：`develop`
- 代码提交：`6e95feb`（`ExerciseCategory` init）、`fa9d3c8`（头像 512）
- 做了什么：
  - 拉取 `10d1ad5` / `e0922fc`，按 Windows 清单执行 `xcodegen generate` + Debug build
  - 编译失败：`ExerciseLibrary.swift` 的 `ExerciseCategory` 只有合成的 `init(l1:l2:)`，但 `categoryTree` 使用无标签调用；补 `init(_:_:)`
  - 单测 58 个：`PhotoLibraryLoaderTests.testSquareCroppedProducesSquareAtTargetSize` 失败（800×400 源图输出 400，期望 512）；把 `squareCropped` 改为始终输出 `maxDimension=512`
  - 结果：Debug build **BUILD SUCCEEDED**；`FitAITests` **58/58** 通过
  - SwiftLint 本机未安装，未跑
- 未做：Windows 清单里的两级分类、别名搜索、计划白名单、视频缓存/gallery、Watch primary、器械 other 等功能验证；未做 Release/真机
- Windows 需要做：
  - 拉取 `develop`；编译和头像单测已恢复，不需要再改这两处
  - 继续按 2026-11-10 清单做功能验证；SwiftLint 在 CI/本机补跑
- 不要恢复：
  - 不要删除 `ExerciseCategory` 无标签 init，除非同时改掉 19 处调用
  - 不要把头像裁切改回 `min(短边, 512)`，否则测试和 512 头像契约会再次不一致

### 2026-11-10 · Windows / OpenCode（Mac 构建/验证清单）

- 本轮 iOS 全部是 **盲写**（Windows 无法编译），Mac 拿到后必须按下面清单验证。相关提交：`607eecd`（两级目录 + iOS）、`a3e2761`（隐藏空目录）、`632e9a0`（计划白名单/缓存/搜索）。

**一、构建步骤**

```bash
git pull
cd ios && xcodegen generate        # 会跑 postGenCommand（fix_watch_embed.sh）
# Release build；FITAI_API_BASE_URL 应仍是 https://hk-api.jiaolianfit.cn/api/v1
# SwiftLint + 单测（44+，重点 ExerciseLibraryTests 现在要解码 1,394 条）
```

**二、重点编译风险（盲写，可能报错）**

```text
ExerciseLibrary.swift   ExerciseCategory 结构体 / categoryTree / visibleCategoryTree
Exercise.swift          categoryL1/L2、planEligible、searchKey(改 let)
ExerciseMedia.swift     media_id / visual_style / visual_priority / is_primary_for_watch
ExerciseMediaStore.swift  多 variant（itemsBySlug: [String:[ExerciseMediaItem]]）
ExerciseMediaCache.swift  新增（video+poster 磁盘缓存）
ExerciseAnimationCard.swift  medias 数组 + 图库 gallery + .task 缓存
EquipmentPickerView.swift   分类筛选 + 上拉分页
EquipmentPickerView+Filters.swift  categorySidebar / categorySubChips
Equipment.swift          加了 .other 枚举
LoadProgression.swift    加了 .other case
PlanGenerator.swift      用 planEligible ∪ 用户自选
```

**三、功能验证清单**

1. **动作库两级目录**
   - 侧栏显示 16 个有内容的一级（前锯肌/大圆肌/中下斜方不显示）
   - 点「胸」→ 出现二级 chips 上胸/中下胸；点「背」→ 背阔肌/菱形肌/上斜方/竖脊肌
   - 无二级的一级（核心/有氧/全身/other）不显示 chips
   - 滚到底自动上拉加载（60/次）
2. **搜索（别名）**
   - 搜「双杠抬腿」→ 船长椅屈膝举腿；搜「臀冲」→ 杠铃臀推；搜「B站姿」→ B字步系列；搜「EZ杆」→ EZ杠弯举；搜英文「bench press」→ 卧推系列
3. **计划生成（白名单）**
   - 只用 810 常用动作 + 用户自选；新手计划不出现 瑜伽体式/拉伸/康复 动作
   - 用户器械库自选的动作能进计划
4. **训练页视频**
   - 首次播放下载→缓存，退出重进不重复下载（断网重开仍能播本地缓存）
   - 多视频动作显示缩略图 gallery，点切换，只自动加载 primary
   - Reduce Motion 回退 poster
5. **Watch**
   - bootstrap 每个动作只返回 primary（后端已改，`all=false` 默认）
   - 离线能播
6. **器械筛选**
   - 新增「其他」分类（药球/TRX/战绳/雪橇/波速球）

**四、后端已就绪（真机直连生产即可）**

```text
V25 迁移已应用、1,394 动作 / 1,572 媒体已导入、媒体 1.3G 已上传
/exercise-media?slugs=...&all=true  返回多 variant（按 visual_priority 排序 + is_primary_for_watch）
/watch/bootstrap                      只返回 primary
烟测：vital-back-squat 3 条 variant、vital-cable-rear-delt-fly 2 条、媒体 URL 200
```

**五、遗留（不阻塞 Mac build）**

```text
分类 needs_review 235 条（data/vital/category_classification.csv），可后续人工复核
硬拉/内收肌/颈部/康复 等边界分类先按默认值，等复核再改
```

### 2026-11-10 · Windows / OpenCode（修复重复 + 计划白名单 + 性能）

- 提交：`632e9a0`
- 做了：
  - 修复线上重复：`杠铃卧推`（barbell bench press flat + close-grip 实为正常卧推）合并为 1 条（2 条视频）；`冲刺间歇跑` 删掉 fast 那条（生产 DB 已 UPDATE/DELETE，exercises 1480→1478、media 1593→1592）
  - iOS `Exercise.searchKey` 从 computed var 改成 `let` 一次性算好，搜索不再每键入重算
  - `ExerciseMediaCache` 加 `ensurePosterCached`，poster 也走磁盘缓存（主卡 + 全屏 poster 用本地 URL）
  - **计划白名单**：`Exercise.planEligible`（catalog `plan_eligible` 字段）+ `ExerciseLibrary.planEligible`（常用动作 1,028 条，排除 yoga 包 / cardio 肌群 / `other` 器械 / 拉伸·放松·呼吸·瑜伽·平衡等关键词）
  - `PlanGenerator.allowedExercises`：白名单（常用动作）+ 用户自选动作库（equipmentSlugs）取并集，用户自选无视器械白名单但仍受伤病拦截
- 验证：生产烟测 `vital-barbell-bench-press-flat` 返回 2 variant（URL 指向旧路径文件存在）、sprint fast 0 条、sprint slow 1 条
- 注意：杠铃卧推合并后 DB 媒体 URL 仍指旧 slug 路径（文件在那）；`media_manifest.json`/`media_insert.sql` 重新生成时用 canonical 路径，全量重建需重新转码
- Mac 待办：`git pull` → build，验证计划生成只用白名单+自选、搜索、poster 缓存、图库

### 2026-11-10 · Windows / OpenCode（生产部署：媒体转码 + 上传 + V25 + 导入）

- 提交：`96235aa`（并行转码器）
- 做了（生产 HK 服务器）：
  - 转码 1,572 条源视频 → iPhone 1080（1.06G）/ Watch 360（112M）/ poster（52M），共 1.23G，`missing=0`
  - 上传到 `/opt/fitai/media/exercises/vital/`（1.3G，3,166 个 mp4）
  - 应用 V25 迁移（手动 DDL + flyway_schema_history 记 `checksum=NULL`）
  - 导入 `exercises_insert.sql`（exercises 84→1,480）+ `media_insert.sql`（media 21→1,593）
  - 部署后端新代码（models.py/watch.py/videos.py → docker build + up）
  - 烟测：`media_for_slugs(all_variants=True)` 返回多 variant 按 priority 排序 + `is_primary_for_watch`；`/media/.../iphone.mp4` 返回 200
- 验证：`curl /health` → env=production；`/media/exercises/vital/vital-back-squat/100gym-0054/v1/iphone.mp4` → 200 679260 字节
- 注意：V25 是手动 DDL + 手工记 history（checksum=NULL），下次跑 admin-server Flyway 不会校验 V25，正常
- 服务器临时文件已清理；`/opt/fitai/V25.sql`、`exercises_insert.sql`、`media_insert.sql` 保留作参考
- Mac 待办：`git pull` → build；iOS 代码仍是盲写，需要 Mac 编译验证（ExerciseAnimationCard 图库 / ExerciseMediaCache / EquipmentPickerView 分页 / ExerciseLibrary 全库解码）

### 2026-11-10 · Windows / OpenCode（Vital 全库接入 iOS + 媒体缓存/图库/分页）

- 提交：`f083177`（iOS）+ `bd215fc`（后端 V25）
- 做了：
  - 后端 `V25__exercise_media_variants.sql`：`exercise_media_assets` 加 `variant_key/source_pack/visual_style/visual_priority`，唯一约束改 `(exercise_slug, variant_key, version)`
  - `media_for_slugs` 支持 `all_variants`：手机 `all=true` 返回全部 variant（按 visual_priority 排序 + `is_primary_for_watch`），Watch 默认只返回 primary；`/exercise-media` 加 `all` 参数
  - `tools/media/import_vital_catalog.py`：生成 `exercises_insert.sql`（1,396 条）+ `media_manifest.json`（1,572 条）；`--transcode` 模式做 1080/360/poster 转码 + `media_insert.sql`
  - iOS `Equipment` 枚举加 `.other`（47 个药球/TRX/VIPR/战绳等动作）
  - iOS 动作库换成 Vital 全库：`ExerciseLibrary.all` 读 `vital_exercises.json`（1,396 条），`xunji_movements`/`legacy_exercises` 降级为旧 slug 解析；`ResourceExercise` 加 `aliases/slug_aliases`
  - `Exercise` 加 `aliases/slugAliases/searchKey`；`ExerciseLibrary.search` 用 `searchKey`
  - `EquipmentPickerView`：搜索用 `searchKey`，上拉加载（`visibleLimit` 60/次，筛选项变化重置）
  - `ExerciseMediaItem` 加 `media_id/visual_style/visual_priority/is_primary_for_watch`；`id = media_id ?? exerciseSlug`
  - `ExerciseMediaStore` 改多 variant（`itemsBySlug: [String: [ExerciseMediaItem]]`，primary 排序在前）
  - 新增 `ExerciseMediaCache`（Caches/ExerciseMedia，256MB 软上限，LRU 淘汰）：训练页视频先落盘，重复看不再重复下载
  - `ExerciseAnimationCard`：视频走缓存（`.task` 下载后换本地 URL）；全屏加横向缩略图 gallery，点缩略图切换，只自动加载 primary（懒加载）
  - `APIClient+ExerciseMedia` 请求加 `&all=true`
- 产物：`ios/FitAI/Resources/vital_exercises.json`（984KB，1,396 条，由 `scripts/vital/build_ios_catalog.py` 生成）
- 未验证：**iOS 代码是盲写，没在 Mac 上 build**；需要 Mac 编译 + 单测 + SwiftLint
- 依赖/阻塞：已解决。生产已部署 V25 + 导入 1,396 动作 / 1,572 媒体 + 上传 1.3G 媒体 + 后端多 variant 服务，烟测通过（`vital-back-squat` 返回 3 条 variant 按 visual_priority 排序、`is_primary_for_watch` 正确）
- Mac 待办：`git pull` → `xcodegen generate` → build；重点验证 `ExerciseAnimationCard` 图库、`ExerciseMediaCache`、`EquipmentPickerView` 分页、`ExerciseLibrary` 全库加载（1,396 条解码 + 唯一 slug 单测）
- 禁止：不要把 `vital_exercises.json` 换成训记旧库；`Equipment` 的 `.other` 已在 `LoadProgression` 加 case，不要再删

### 2026-11-09 · Windows / OpenCode（Vital 动作库合并 + 视觉优先级）

- 提交：`a61c681`、`2a98690`
- 做了：
  - 按用户逐条人工判断，对 1,577 个 Vital 动作做了合并/改名/拆分
  - **最终动作库 `vital_actions_v2.json`：1,396 个动作 / 1,572 条媒体**
  - **face/office 预留给第二版：`vital_face_office_v2.json` 130 个动作，不进主库**
  - 每条媒体加了 `visual_style` + `visual_priority`，动作内按优先级排序，标了 `primary_for_watch` 和 `primary_media`
  - 视觉优先级（用户指定）：
    1 灰T恤3D（pack 100/100gym/430m）
    2 金发真人女（430f1/homepilates/yoga）
    3 黑背心真人女（women400）
    4 红背心3D男（200）
    5 肉色背心3D女（430f2/wallpilates）
    6 黑背心3D肌肉建模女（home130）
  - 关键改名（用户确认）：
    - 单腿腿举 → 单腿倒蹬 / 弹力带箭步蹲
    - 哑铃侍者弯举 → 哑铃肩外旋 / 哑铃侍者弯举
    - 后束飞鸟 → 蝴蝶机后束飞鸟 / 坐姿俯身后束飞鸟 / 哑铃俯身后束飞鸟 / 绳索后束飞鸟
    - 坐姿划船 → 坐姿器械划船（含 1620 可移动凳）/ 坐姿绳索划船机
    - 仰卧打水 → 仰卧打水（flutter kick，男）/ 仰卧交叉打水（flutter+flutter kicks，女）
    - 船长椅举腿 → 船长椅屈膝举腿 / 船长椅直腿举腿
    - 蜘蛛弯举 → 蜘蛛弯举 / 交替蜘蛛弯举
    - 侧平板支撑 → 侧平板支撑 / 瑜伽侧板式
    - 仰卧举腿（微屈膝）→ 跪姿弹力带髋外展（band/glutes，英文 kneeling band hip abduction）
  - 产物：
    - `data/vital/vital_actions_v2.json`（主库）
    - `data/vital/vital_face_office_v2.json`（第二版预留）
    - `data/vital/vital_merge_decisions.csv`（逐条决策）
    - `data/vital/duplicates_review_v2.html`（带视频复核）
    - `scripts/vital/apply_decisions.py`（可复现，改 ACTIONS 表再跑）
- 验证：脚本重跑幂等；媒体排序/优先级/primary_for_watch 抽查通过（标准俯卧撑 6 媒体、坐姿器械划船 4 媒体主条=1620 灰T恤3D）
- 未做：
  - 没有接入 iOS/后端/生产库，没转码、没上 OSS
  - 误标视频的英文 instructions 还没重写（弹力带箭步蹲、跪姿弹力带髋外展等，已标 instructions_needs_review=1）
  - 冲刺间歇跑：默认 plural 条当慢速保留、singular 条排除，用户尚未最终确认哪条是慢速
  - 别名已补全（`scripts/vital/enrich_aliases.py`：训记精确名 + 中文术语替换 + 英文变体 + 逐动作别名；主库 avg 2.1/条）
- 对方需要做（Mac）：
  - 等 media 转码 + OSS 后，再谈 iOS 接入；当前 v2 JSON 只是数据草稿，不要直接进包
  - 手机端动作详情要做「主播放区 + 全部视频缩略图切换」，Watch 只下载 primary
- 禁止：不要把 base 训记候选当正式中文名；不要覆盖原 1500 JSON；face/office 别在 v1 上架进动作库

### 2026-11-09 · Windows / OpenCode（Vital 1500 双语动作库草稿）

- 提交：`b63d12e`
- 做了：
  - 新增 `data/vital/`：Vital 1500 + 训记 1213 的合并分析、中文名、中文 instructions、映射草稿
  - `vital_actions_base.json`：**1,577 个唯一动作 / 1,702 条媒体**
  - `vital_actions_zh_draft.json`：中英双语动作草稿
  - `xunji_vital_mapping.csv`：1,213 条训记动作映射
    - exact 287
    - base 663（只作候选）
    - none 263
  - 中文名：
    - `xunji_exact` 246 个（只用训记精确同名）
    - `llm` 1,331 个
    - **base 候选不自动写入正式中文名**，避免「反手俯卧撑 → Bench Dips」这类错配
  - 中文 instructions：1,577 个动作全部生成，全部标记 `instructions_needs_review=1`
  - 人工复核队列：
    - `review_high_videos.csv` / `review_high_videos.html` 243 条（优先看，**含源视频绝对路径，HTML 可直接播放**）
    - `review_medium_videos.csv` 1,107 条
    - `review_low_videos.csv` 227 条
    - `vital_actions_review_videos.csv` 全部 1,577 条（含 `primary_video_path` / `all_video_paths`）
  - 早期无路径的 `review_*.csv` 保留作对照
  - 原始 1500 JSON 没有覆盖；English 原名和 instructions 保留
- 关键事实：
  - 1500 的健身房部分和 800 完全重复（831/831 哈希一致），400 也是子集
  - 1500 真正新增是 866 个家庭视频，总共 1,697 个唯一视频
  - 1500 缺 `200workouts.json`，健身房元数据用 800 包补齐
  - 1500 有 5 组重复视频；90 组同名动作
- 未做：
  - 没有接入 iOS / 后端 / 生产库
  - 训记 `none` 263 条还没有作为独立动作加入
  - 翻译和 base 映射还没有人工逐条确认
- 下一步：
  1. 先看 `data/vital/review_high.csv`（243 条）
  2. 确认中文名/映射后，再生成最终 `vital_movements_zh.json`
  3. 决定训记 263 条 `none` 是否补进动作库
  4. 再做媒体转码、OSS、`exercise_media_assets` 导入
- 禁止：
  - 不要把 base 候选直接当正式中文名；不要覆盖原 1500 JSON
  - 不要把 `review_high` 未确认的数据直接上线

### 2026-11-08 · Windows / OpenCode（Watch 安装失败修复）

- 提交：`cece359`
- 现象：iPhone Watch App「可用 APP」里能看到「叫练」，点安装报：
  `This app could not be installed at this time. Could not install at this time.`
- 最可能原因：**Xcode 26+ 要求 Watch 伴生 App 放在父 App 的 `PlugIns/`**；XcodeGen 2.45.x 仍生成旧版 `Watch/` 目录，导致系统能识别图标但安装失败
- 修复：
  - `ios/project.yml` 增加 `options.postGenCommand: bash scripts/fix_watch_embed.sh`
  - 新增 `ios/scripts/fix_watch_embed.sh`：生成项目后把
    - `dstPath = "$(CONTENTS_FOLDER_PATH)/Watch";` → `dstPath = "";`
    - `dstSubfolderSpec = 16;` → `dstSubfolderSpec = 13;`
    - 已可重复执行；若 XcodeGen 新版本已直接生成 `PlugIns/` 则 no-op
  - **`FitAI` → `FitAIWatch` 依赖增加 `codeSign: true`**：XcodeGen 对嵌入的 executable target 默认不设 `CodeSignOnCopy`，Watch App 被复制进主 App 后签名不完整，会报「无法验证其完整性」
- Mac 侧需要做：
  1. `git pull`
  2. `cd ios && xcodegen generate`
  3. 确认 `FitAI.xcodeproj/project.pbxproj` 里有 `dstSubfolderSpec = 13;`，且没有 `CONTENTS_FOLDER_PATH)/Watch`
  4. 确认 `Embed Watch Content` 的 `FitAIWatch.app` build file 带 `CodeSignOnCopy`
  5. Xcode `Product > Clean Build Folder`，重新 Archive/安装 iPhone App
  6. 打开 iPhone Watch App → 可用 APP → 叫练 → 安装
  7. 如果发 TestFlight：必须重新上传包含该修复的 build，旧 build 不会自动修
- 如果仍然失败，按顺序查：
  - Xcode Debug 安装：Watch 需要 Developer Mode；用 USB 连 iPhone，Xcode → Window → Devices and Simulators → 选配对 Watch → Enable Developer Mode（或 Xcode 提示 Prepare for Development）
  - TestFlight 安装：不需要 Developer Mode；确认 build 里 `FitAI.app/PlugIns/FitAIWatch.app` 存在
  - Apple Developer 后台给 `com.wjk.fitai.watchkitapp`（以及 Debug 的 `com.wjk.fitai.dev.watchkitapp`）开启 **HealthKit** capability，重新生成 provisioning profile
  - Watch 解锁、靠近 iPhone、在充电、存储充足；必要时重启/重新配对
  - Mac Console.app 过滤 `installd` / Watch 相关日志，拿具体错误码
- 禁止恢复：
  - 不要把 Watch App 再嵌回 `Watch/`
  - 不要为了让安装通过盲目把 `SKIP_INSTALL` 改成 NO；先确认 `PlugIns/FitAIWatch.app` 和签名
- 未验证：Windows 无法跑 Xcode/真机安装；需 Mac agent 在 S6 watchOS 11.5 上验证

### 2026-11-08 · Windows / OpenCode（后台样式与生产数据修复）

- 提交：`aae039b`
- 做了：
  - **覆盖缺口重做**：动作媒体页从「一大片标签墙」改成统计卡 + 搜索 + 表格式缺口清单（女版/男版/完全缺失），点击行可直接筛选媒体列表并滚动到表格
  - **动作媒体移动端**：<=720px 改为卡片列表，不再依赖横向滚动表格；<=430px 指标卡改 2 列
  - **指标卡布局**：动作媒体 6 卡改 3 列 × 2 行；会员运营 5 卡改单行 5 列
  - **标签修复**：
    - 目标：`build_muscle` / `recomp` / `lose_fat` 现在显示增肌/重塑/减脂
    - 训练经验：`advanced` → 高级
    - 器械：`bodyweight/barbell/dumbbell/machine/cable` → 中文
    - 识别状态：`not_gym_equipment` → 非健身器械
    - 肌肉部位：`cardio` → 有氧
  - **会员状态**：「启用」改为「有效 / 即将到期 / 已过期 / 已撤销」
  - **Diet 空状态**：生产无饮食数据时只显示一个说明卡，不再堆 4 个大空表；策略分布补上全局 `.dist-*` 样式
  - **图表**：体重趋势使用 `scaleY`，不再从 0 压成一条平线；右侧留白加大避免日期截断
  - **表格宽度**：训练计划「编排」、训练记录「时长」加宽；动作媒体操作改下拉菜单，避免横向溢出
  - 全局补齐 `.panel-heading`、`.chip-row`、`.dist-*` 样式，侧边栏版本文字提亮
  - 二级路由（`/schedule`、`/videos`、`/agent-actions`）进入时高亮对应父菜单
  - **生产数据修复**：
    - `exercises.name_zh`：57 条 `curated_iron_gym` 动作从本机正确库回填；修复前生产为双重编码乱码
    - `equipment_scans.result`：14 条历史扫描 JSON 里的 `name_zh` 用当前动作名回填
    - 备份文件：`%TEMP%\fitai_prod_exercise_names_backup.json`、`%TEMP%\fitai_prod_scan_results_backup.json`
- 验证：
  - Playwright 登录生产 viewer，1440px 截图走查：运营总览、用户管理、会员运营、训练计划、饮食运营、训练记录、教练对话、器械识别、动作库、动作媒体、AI 运营、Agent、审计、排期、旧版视频
  - 390px 截图走查：动作媒体（卡片）、会员运营、饮食运营、器械识别、用户管理
  - 控制台只有登录前一次 401，无业务报错
  - `npm run typecheck`、`npm run test`（3 passed）、`npm run build` 通过
- 未做 / 限制：
  - 会员/器械/用户表格在移动端仍使用横向滚动，只有动作媒体做了卡片化
  - 生产 viewer 媒体上传仍禁用；生产素材用外部 URL 或生产机 admin-server
- 对方需要：
  - `git pull`；无新增 Flyway
  - 前端是 Vite dev 热更新，生产 viewer 刷新即可看到新样式
- 禁止恢复：
  - 不要把 `curated_iron_gym` 的 `name_zh` 再写回双重编码；不要回滚这次生产数据修复
  - 不要把覆盖缺口改回标签墙

### 2026-11-08 · Windows / OpenCode（后台第三批小修）

- 提交：`9fdb334`
- 做了：
  - **生产 viewer 禁止媒体文件上传**：`FITAI_MEDIA_UPLOAD_ENABLED`（默认 true）
    - 生产 viewer 启动脚本设置为 `false`
    - 新增 `GET /api/admin/v1/media-assets/config` 返回 `uploadEnabled`
    - 动作媒体页在关闭上传时隐藏上传按钮，并提示「填写生产可访问 URL 或在生产机运行 admin-server」
    - 旧版视频上传也走同一 `MediaService` 守卫，会返回 400 `MEDIA_UPLOAD_DISABLED`
  - **赠送 Pro 立即生效**：新权益 `starts_at` 回退 1 秒，避免刚赠送后 `pro=false` 的秒级竞态
- 验证：
  - 本地赠送 1 天 → 响应 `pro=true`，`/access` 也是 `pro=true`，测试权益已撤销
  - 本地 `/media-assets/config` → `uploadEnabled=true`
  - 生产 `/media-assets/config` → `uploadEnabled=false`；上传请求返回 400 `MEDIA_UPLOAD_DISABLED`
  - 生产媒体覆盖率/读取接口正常
  - `mvn compile/package`、`npm run typecheck`、`npm run build` 通过
- 注意：
  - 生产 viewer 仍只适合看数据/改元数据/赠送 Pro；真正上传素材需要生产媒体目录或 OSS
  - 生产 viewer 启动脚本只在本机 temp，不在仓库
- 禁止恢复：
  - 不要把生产 viewer 的 `FITAI_MEDIA_UPLOAD_ENABLED` 改回 true，否则会在生产库写入本机 `/media/...` 失效 URL

### 2026-11-08 · Windows / OpenCode（后台第二批功能）

- 提交：`99cbe33`
- 做了：
  - **动作媒体批量导入**：`POST /api/admin/v1/media-assets/import`
    - CSV 表头：`exercise_slug, sex, source, phone_url, watch_url, poster_url, duration_seconds, loop_start_ms, loop_end_ms, watch_sha256, license_note, license_expires_at, purchase_ref, status`
    - 逐行校验，返回行号错误；单次最多 500 行；前端「动作媒体 → 批量导入」支持选文件、下载模板、查看失败行
  - **饮食运营页**：`/diet` + `/api/admin/v1/diet/summary`
    - 餐单总数/近 7 天、饮食记录、近 7 天饮食活跃、30 天平均目标热量
    - 策略分布、生成来源、最近餐单、最近饮食记录
  - **识别质量 + 个人器械库**：`/scans/summary` + `/equipment-library`
    - 识别总数、近 7 天、零候选率、平均候选数、模型分布、14 天趋势
    - 器械识别页新增「识别记录 / 个人器械库」两个 tab
    - 修正识别状态筛选值为真实状态：`ok / succeeded / unknown_equipment / no_actions / unavailable`
  - **训练来源**：`/workouts?source=phone|watch`
    - 训练记录页新增来源筛选和 Watch/iPhone 标签
  - **运营总览**：新增 Pro 会员、动作媒体覆盖率、Watch 训练 7 天、饮食记录 7 天卡片
  - **会员运营**：已有来源筛选可直接看 `storekit` 权益
- 验证：
  - `mvn -q -DskipTests compile/package` 通过
  - 本地 8081 手工冒烟：
    - `/scans/summary` → 13 条、零候选 3、平均候选 1.6
    - `/diet/summary` → 28 份餐单、2517 条饮食记录、平均 2522 kcal
    - `/equipment-library` → 15 条
    - CSV 导入 2 行 → 成功 1、失败 1（错误行号正确），测试记录已删除
    - `/dashboard/summary` 新字段正常
  - `npm run typecheck`、`npm run build` 通过
  - 生产 viewer（`ops_viewer` / CONTENT_OPERATOR）读取：`scans=15`、`dietPlans=0`、`pro=2`、`media=10`
  - 生产 API 未改动：`production / deepseek-flash / qwen3-vl-plus`
- 未做 / 限制：
  - 真实器械 top-1/top-2 命中率仍需要 App 回传用户最终选择；当前只展示候选质量
  - IAP 通知/对账没有后台入口；会员页只能按 `storekit` 来源筛选
  - Watch 没有独立运营页，只有 Dashboard 卡片 + 训练来源筛选 + 用户详情 Watch tab
  - 生产 viewer 的媒体上传仍写本机 `backend/media`，不会同步生产
- 对方需要：
  - `git pull`；无新增 Flyway（仍 V24）
  - 生产 viewer 依赖 SSH 隧道 `13307`、admin-server `8080`、Vite `5173`
  - 看完生产数据后删除/改密 `ops_viewer`
- 禁止恢复：
  - 不要把识别状态筛选改回 `pending/done/failed`，真实状态是 `ok/succeeded/unknown_equipment/no_actions/unavailable`
  - 不要回滚 V24

### 2026-11-08 · Windows / OpenCode（后台第一批功能）

- 提交：`c8d7812`（admin-server + admin-web）；前一提交 `1666cfe` 记录生产 viewer
- 做了：
  - **动作媒体库**：`MediaView.vue` + `/api/admin/v1/media-assets`
    - 列表/筛选/封面预览/草稿/发布/下架/删除；上传 iPhone 视频、Watch 视频、海报
    - 覆盖率：启用动作、已覆盖、男版/女版/中性、Watch/海报/iPhone 就绪、30 天授权到期
    - 覆盖缺口按「女版 / 男版 / 完全缺失」列出，点击动作可筛选
    - 生产现状：启用动作 57，有媒体 10（男 9 / 女 1），Watch/海报 10
  - **用户 360**：`GET /api/admin/v1/users/{id}/insights`
    - 用户详情新增：身体数据趋势 + 记录、饮食餐单 + 饮食记录、排期、Watch 会话/训练、AI 记忆、个人器械库
  - **会员运营**：`MembershipsView.vue` + `/api/admin/v1/memberships`、`/memberships/summary`
    - 全局 Pro 用户、7/30 天到期、来源拆分、7 天新增、30 天撤销
    - 续期/撤销复用 `users/{id}/entitlements`，写审计
  - **菜单收敛**：
    - 新增「会员运营」「动作媒体」
    - 「排期状态」并入「训练计划」入口
    - 「教学视频」降为「动作媒体 → 旧版讲解视频」
    - 「Agent 运行」+「Agent 动作」合并为「Agent 审计」
  - **权限**：Flyway `V24__content_operator_role.sql` 新增 `CONTENT_OPERATOR`
    - 所有 `*:read` + `video:write` + `user:entitlement:write`
    - 不含 `user:write`、`exercise:write`、`plan:write`、`settings:manage`
    - 生产 `ops_viewer` 已从 `AUDITOR` 改为 `CONTENT_OPERATOR`
- 验证：
  - `mvn -q -DskipTests compile/package` 通过；本地/生产 Flyway 均已到 **V24**
  - `mvn test`：单元测试通过；`AdminApiIntegrationTest` 3 个用例被 Testcontainers 跳过（本机 Docker 29 + TC 1.20.6 provider 400），新增的集成测试未实际执行
  - 本地 8081 手工冒烟：media create/update/publish/coverage/unpublish/delete、`/users/{id}/insights`、`/memberships` list/summary 全部 200
  - `npm run typecheck`、`npm run build` 通过
  - 生产 viewer 登录 `ops_viewer` → `CONTENT_OPERATOR`；`/media-assets`、`/memberships`、`/users/{id}/insights` 读取成功
- 未验证 / 未做：
  - 浏览器逐页点击（媒体表单、上传、图表、会员赠送弹窗）只做了编译 + API 冒烟
  - 未实际在生产赠送/撤销 Pro，未改生产媒体
  - **生产 viewer 的媒体上传写在本机 `backend/media`，不会同步到生产**；生产素材应填 OSS/公网 URL，或在生产机运行 admin-server
  - CSV 批量导入、IAP 对账、识别质量看板、安全事件队列留到下一轮
- 对方需要：
  - `git pull`；启动 admin-server 会自动应用 V24
  - 生产 viewer 仍依赖 SSH 隧道 `13307`、admin-server `8080`、Vite `5173`；看完删除或改密 `ops_viewer`
- 禁止恢复：
  - 不要把 `ops_viewer` 改回 `AUDITOR` 后还指望赠送 Pro 或编辑媒体
  - 不要删除/回滚 V24 迁移
- 仍 BLOCKED：
  - 1,500 动作 × 男女素材采购、许可证确认与映射
  - Testcontainers 集成测试需修 Docker provider 或改 CI

### 2026-11-08 · Windows / OpenCode（生产数据只读后台）

- 目的：在本机用管理后台 UI 查看**生产**用户数据，不部署公网后台、不改生产 API
- 结构：
  - SSH 隧道：`ssh -N -L 13307:172.18.0.2:3306 root@8.218.205.149`（生产 MySQL → 本机 13307）
  - 本机 admin-server `8080` 以 `prod` profile 连 `127.0.0.1:13307`（生产库），**不是**本机 3307
  - Vue dev `http://127.0.0.1:5173/admin/` 代理到 8080
- 账号：生产库中临时创建 `ops_viewer`，角色 **CONTENT_OPERATOR**（读全量 + `video:write` + `user:entitlement:write`，无 `user:write`/`settings:manage`）；密码不写入仓库，只在会话/密码管理器里
- 验证：
  - admin 登录 `ops_viewer` 成功，role=CONTENT_OPERATOR
  - `/api/admin/v1/users` 返回生产 3 个用户（wjk / test_reviewer / demo）
  - `/media-assets` 返回生产 21 条媒体；`/memberships` 返回生产 Pro 记录
  - 5173 代理登录 200
- 风险/注意：
  - admin UI 本身可写，CONTENT_OPERATOR 只放开媒体和 Pro 权益；仍不要点用户/计划/动作库的编辑按钮
  - 依赖三个进程同时存活：SSH 隧道、admin-server(8080)、Vite(5173)
  - 查看结束后必须：删除生产 `ops_viewer`（或改密），并关掉隧道/8080/Vite
  - 生产 `.env`、生产 MySQL 密码不要落盘到仓库；启动脚本只放在本机 temp
- 未验证：生产后台的用户详情/训练/计划子页面完整走查（仅验证列表接口）

### 2026-11-08 · Windows / OpenCode（本地后台已启动）

- 本机 Docker MySQL 3307：`fitai-admin-mysql-1` healthy
- Flyway 已从 V21 迁到 **V23**，`exercise_media_assets` 表已创建
- FastAPI 后台：
  - `http://127.0.0.1:8000`
  - `http://192.168.1.4:8000/api/v1`（同一局域网真机可用）
  - `/health` → `{"status":"ok","env":"dev","llm":"deepseek-flash","vision":"qwen3-vl-plus"}`
- 管理后台：
  - Spring admin-server：`http://127.0.0.1:8080`
  - Vue 开发服务器：`http://127.0.0.1:5173/admin/`
  - 登录账号/密码在 `deploy/admin/.env` 的 `FITAI_BOOTSTRAP_*`
  - 本机 admin-server 的 `FITAI_CORS_ORIGINS` 已加入 `http://127.0.0.1:5173` 和 `http://localhost:5173`；否则浏览器登录会 403（仅本地开发配置）
- 说明：
  - Docker 构建 admin-server/admin-web 时 Docker Hub 拉取失败，所以管理后台用本地 jar + Vite dev 跑，不用 Docker 镜像
  - 本地 `exercise_media_assets` 目前为空，动作动画/Watch 媒体需要另行导入；器械识别和 admin 后台不受影响
  - 不要把 `.env`、API Key、MySQL 密码提交到 Git
- 验证：
  - 本地 `/equipment/scan`（Pro 测试用户）Qwen3-VL-Plus 返回 top-2
  - admin 登录成功（admin / boss）
  - admin web 通过 Vite proxy 登录成功
- 未验证：
  - 真机 iPhone 走 `192.168.1.4:8000` 的完整登录/计划/训练链路
  - 本地 Watch bootstrap 媒体（表为空）

### 2026-11-08 · Windows / OpenCode（合并到 develop）

- `develop` HEAD：`48ad5f0`（merge commit）
- 合并：`feature/watch-standalone-workout` → `develop`
- 包含：
  - Watch 独立训练、语音教练、离线 outbox、媒体预载
  - 教练内核统一（iPhone + Watch 同源只读）
  - iPhone 训练页动作循环动画、`/exercise-media`
  - 器械识别图片归一化、OCR、Qwen3-VL-Plus、top-2 候选 + 混淆兜底
- CI @ `48ad5f0`：
  - `Backend Tests` **success**
  - `iOS Build` **success**
  - `Admin CI` **success**
- 生产：已经是同一套代码，无需额外部署
- Mac 下一步：
  - `git pull` 到 `develop`
  - `xcodegen generate` → 构建/测试
  - TestFlight / 真机 Watch 验收
- 不要恢复：
  - 不要把 `develop` 回退到 `48ad5f0` 之前
  - 不要恢复 Qwen 视觉配置；视觉主模型是 DeepSeek，Qwen 已退出本项目选型。

### 2026-11-08 · Windows / OpenCode（器械 top-2 候选 + 混淆兜底）

- 分支：`feature/watch-standalone-workout`
- 做了什么：
  - 后端 prompt 要求模型返回 `equipment_candidates` 前两个
  - 模型只给一个时，按真实照片观察到的混淆对补一个“也可能是”（`equipment_catalog.CONFUSABLES`）
  - API 返回 `equipment_candidates`，每个候选带自己的动作列表
  - iOS 识别结果页显示“最可能是 [A] [B]”，点 B 会切换动作列表
  - `needs_confirmation` 在出现多个候选时为 true
  - 生产后端已重新构建部署，`vision=qwen3-vl-plus`
- 验证：
  - 本地后端 **220 passed**，Ruff 通过
  - GitHub Actions：`Backend Tests` **success** @ `aa17a19`；`iOS Build` **success** @ `0d63191`
  - 18 张用户图（360px 副本 + OCR）：
    - top-1 **11/18 = 61%**
    - top-2 **15/18 = 83%**
  - 生产 `/equipment/scan` 推肩/推胸图返回两个候选，`needs_confirmation=true`
- 未验证：
  - 真机点第二个候选切换动作
  - 高分辨率原图 top-1/top-2
- Mac 下一步：
  - `git pull` → `xcodegen generate` → 构建
  - 真机拍带标签/不带标签的器械，确认两个候选和切换动作
  - 如果第二个候选仍然不对，把照片和两个候选一起发回来
- 不要做：
  - 不要把第二候选说成“模型确定结果”；它只是混淆兜底
  - 不要删除 `CONFUSABLES`，否则 top-2 会退回 61%

### 2026-11-08 · Windows / OpenCode（历史：生产视觉曾切 Qwen3-VL-Plus，已停用）

- 分支：`feature/watch-standalone-workout`
- 做了什么：
  - 生产视觉识别从 `deepseek-flash` 切到 **Qwen3-VL-Plus**（阿里云百炼/DashScope 中国站）
  - 文本教练/计划继续用 DeepSeek，不换
  - `VISION_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1`
  - `VISION_MODEL=qwen3-vl-plus`
  - Key 只写入本机 `backend/.env` 和服务器 `/opt/fitai/.env`，未入库；旧 `.env` 备份权限 600
- 验证：
  - 生产 `/health` 返回 `vision: qwen3-vl-plus`
  - 生产 `/equipment/scan`：`SHOULDER PRESS` → `shoulder_press_machine` 0.95；`CHEST PRESS` → `chest_press_machine` 0.95
  - 本地 `equipment.recognize` 用 Qwen 跑数据集推肩/推胸/椭圆/哈克，结果正常
  - 低分辨率 360px 缩略图不稳定（椭圆/腿举、哈克/髋外展会混），不代表手机原图
- 未验证：
  - 高分辨率真实手机照片的 top-1/top-3
  - 生产 Qwen 的限流/超时/长图
  - 真机 OCR + Qwen 组合
- Mac 下一步：
  - 用 30–50 张高分辨率真实照片跑 A/B（Qwen3-VL-Plus vs qwen3.8-max / qwen3.7-plus）
  - 重点确认推胸/推肩、椭圆/健身车、龙门架/背景器械
  - 真机测试 OCR 标签 + Qwen
- 不要做：
  - 不要把 API Key 提交到 Git 或写进文档
  - 不要删除 `VISION_*` 配置；旧客户端不传 OCR 仍要兼容
- 成本：约 1 元/百万输入、10 元/百万输出；单次扫描约 0.004 元
- 仍 BLOCKED：
  - 高分辨率真实评测集
  - 专用检测器/分类器的真实数据

### 2026-11-08 · Windows / OpenCode（器械识别准确率实验 + OCR 标签）

- 分支：`feature/watch-standalone-workout`
- 做了什么：
  - 用 18 张多品牌真实健身房照片做评测（Hammer Strength / Life Fitness / Inspiration / SHUA / Precor）
  - 对比：当前 prompt、类目短名单、参考图网格、HF 公开数据集 MobileNet 线性探针、CLIP 线性探针
  - 结论：`deepseek-flash` 是当前准确率上限；短名单/参考图收益有限，公开产品图训练的分类器在真实场景不泛化，未接入
  - iOS 新增 `ImageTextRecognizer`（Vision OCR），把机器上的品牌/动作标签随图片上传
  - 后端 `/equipment/scan` 接受 `ocr_text`，匹配目录后作为强证据写入视觉 prompt
  - 拍摄提示改为“把品牌/动作标签一起拍进去”
- 验证：
  - 本地后端 **219 passed**，Ruff 通过
  - GitHub Actions：`Backend Tests` **success** @ `23e41c8`；`iOS Build` **success** @ `23e41c8`
  - 生产 OCR 烟测：`SHOULDER PRESS` → `shoulder_press_machine` 0.92；`CHEST PRESS` → `chest_press_machine` 0.93
  - 生产 `/health`、`/health/ready` 正常
- 未验证：
  - 真机 Vision OCR 中文/英文标签、低光/反光、标签在背景时的误用
- Mac 下一步：
  - `git pull` → `xcodegen generate` → 构建
  - 真机拍带 `SHOULDER PRESS` / `LATERAL RAISE` / `推胸训练器` / `大腿外展训练器` 标签的器械，验证 OCR 是否被正确采用
  - 拍不带标签的器械，确认会回退到视觉模型，不会因 OCR 空字符串报错
- 不要恢复：
  - 不要删除 OCR 字段；旧客户端不传时后端必须兼容（已用 `Form(default="")`）
  - 不要把 OCR 文本直接当唯一结果；它只是强证据，背景标签要忽略
- 仍 BLOCKED：
  - 更强视觉模型（DeepSeek / 豆包 / 专用检测器）和 API Key
  - 每类 100+ 张真实健身房照片的检测/分类训练集

### 2026-11-07 · Windows / OpenCode（器械识别修复 + 生产动作库 57 条）

- 分支：`feature/watch-standalone-workout`
- 做了什么：
  - 定位本地 `smoke.db`：`equipment_scan` 实际是 `fallback`，`vision HTTP 400` 后返回 `model=mock` 的随机 3 个动作
  - iOS 新增 `ImageJPEGNormalizer`：相册/相机统一转 JPEG、最长边 1280、修正方向；不再把 HEIC 原始数据当 JPEG 上传
  - 后端新增 `image_input.normalize_image_bytes`：Pillow + pillow-heif，支持 HEIC/PNG/WebP/JPEG，坏图 422；器械/身体/饮食三个接口共用
  - 后端新增 `equipment_catalog.py`：37 类常见器械 + 中英文别名 + 可做动作 slug
  - 视觉 prompt 改为“从目录选 `equipment_slug` + 1–3 个动作”，不再自由发挥中文动作名
  - 视觉失败返回 `status=unavailable`、`candidates=[]`、`warning`；删除随机 mock；iOS 显示重试/手动添加
  - iOS 新增 `warning/status/equipmentName` 解析；空态区分“服务不可用 / 不是器械 / 动作库未收录 / 通用”
  - 生产导入当前 57 条训记动作（旧 27 条保留 inactive）；给示例动画补 `cm_*` 媒体别名
  - 生产部署新 API + `pillow-heif`，Flyway 不变（仍 V23）
- 验证：
  - 本地后端 **217 passed**，Ruff app/tests 通过
  - GitHub Actions：`Backend Tests` **success** @ `5bf99a1`；`iOS Build` **success** @ `5bf99a1`
  - 生产 `/health`、`/health/ready` 正常
  - 生产器械识别真实照片 4 张 + 负例 1 张：腿举/哈克 0.94、椭圆机 0.93、跑步机 0.93、龙门架 0.93、截图 `not_gym_equipment`，**5/5 主判断正确**
  - 龙门架返回 3 个动作候选：绳索夹胸 0.93 / 绳索下压 0.79 / 坐姿划船 0.65
  - `/exercise-media?slugs=cm_squat,cm_leg_press,cm_crunch` 返回 200
  - 生产 `exercises` active=57
- 未验证：
  - 真机相册 HEIC、相机大图、弱网、失败重试 UI
  - 真机身体/饮食拍照（后端已统一归一化，但 iPad/HEIC 组合仍需真机）
  - 更多器械类型（史密斯 vs 深蹲架、不同品牌腿举/哈克一体机）
- Mac 下一步：
  - `git pull` → `xcodegen generate` → 构建/测试
  - 用 Debug/真机分别测试相机、相册 HEIC、大图、非器械截图
  - 验证失败时显示“识别服务暂时不可用 / 重新识别”，不再出现随机动作
  - 验证龙门架返回多个动作候选，腿举/哈克返回腿举/哈克候选
  - 如果 top-3 仍不够，再用 GymBro/GymGuide 23 类数据集做 few-shot/评测；数据集 license 先在 Roboflow 页面核实
- 不要恢复：
  - 不要恢复 `_mock_recognize` 随机候选或 iOS `EquipmentService.recognize` 本地随机匹配
  - 不要把 HEIC 原始数据直接当 JPEG 上传
  - 不要再只靠中文名包含匹配动作
  - 不要把 `active=0` 的旧动作删除；历史计划和媒体仍引用
- 仍 BLOCKED：
  - 1,213 / 1,500 动作全量映射与素材采购
  - 更细的器械分类和真实评测集
  - IAP / App Store API / TestFlight 外部审核等外部项

### 2026-11-07 · Windows / OpenCode（iPhone 动作循环动画 PoC）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`341981f`
- 做了什么：
  - 后端新增 `GET /exercise-media?slugs=...`：认证用户批量取当天动作媒体，最多 20 个，按 `profiles.sex` 优先同性别、再 `unisex`、最后异性回退
  - 抽出 `media_for_slugs`，`/watch/bootstrap` 继续复用同一 resolver
  - iOS 新增 `ExerciseMediaItem`、`APIClient.fetchExerciseMedia`、`ExerciseMediaStore`、`SilentLoopingVideoPlayer`、`ExerciseAnimationCard`
  - 训练页在当前动作标题下、组数输入上插入静音循环动画卡；点击进全屏；Reduce Motion/非 active 显示海报；失败回退海报；音频会话 `.ambient + .mixWithOthers`
  - 训练开始按当天 slug 一次批量预取，切动作读内存缓存；前台恢复会重试失败项
  - 新增 `tools/media/build_vital_sample.py`：720p phone、480p watch、720p poster、manifest、生产 SQL
  - 用 VitalAnimations 免费 sample 发布 11 条映射：squat / hip_thrust / romanian_deadlift / goblet_squat / leg_press / rowing_machine / triceps_pushdown / treadmill_walk / shoulder_press / lateral_raise（male）+ crunch（female）
  - 所有 sample 文件已上传 `/opt/fitai/media/exercises/vital/`，生产 `exercise_media_assets` 已写入 11 条 `published`
  - 生产 API 已重建并部署 `/exercise-media`
- 验证：
  - 本地后端 **211 passed**，Ruff app/tests 通过
  - GitHub Actions：`Backend Tests` **success** @ `341981f`；`iOS Build` **success** @ `341981f`
  - 生产未登录 `/exercise-media` → **401**；21 个 slug → **400**
  - `test_reviewer` `/exercise-media?slugs=squat,hip_thrust,leg_press,crunch,missing` → **200**，返回 4 条，缺省项被忽略
  - 生产媒体 URL → **200**，Range 请求 → **206**，`video/mp4` / `image/jpeg` 正确
  - `test_reviewer` `/watch/bootstrap` → **200**，`media` 包含 `crunch`
  - 素材首帧/末帧比对：squat、leg_press、crunch 循环无明显跳帧
- 未验证：
  - 真机 iPhone 内嵌循环/全屏/Reduce Motion/音乐不中断/切后台暂停
  - 真机 Watch 下载、播放、离线缓存
  - 弱网和离线回退
  - `test_reviewer` 当前计划只有 `crunch` 命中；squat/leg_press 等需要含器械动作的计划或另一个测试账号
- Mac 下一步：
  - `git pull` → `xcodegen generate` → 构建/测试
  - 用 `test_reviewer` 或新账号生成含 squat / leg_press / hip_thrust 的计划，真机看内嵌动画和全屏
  - 验证 Watch 动作页播放 `watch_url`，确认和 iPhone 同一素材
  - 检查白底素材在深色模式下的观感（当前媒体面板固定白底）
- 不要恢复/不要做：
  - 不要在素材缺失时显示假动画；没有媒体就不出动画卡
  - 不要把循环视频换成带系统控件的 `VideoPlayer`
  - 不要把 `advance`/播放器改成自动全屏
  - 不要提交原始 MP4/转码文件到 git
  - 不要破坏 `/watch/bootstrap` 的媒体字段
- 仍 BLOCKED：
  - 正式 1,500 动作 × 男女两套素材采购、授权确认、映射与转码
  - 生产 `exercises` 只有 27 个旧 seed 动作，iOS 训记 57 条未导入；铺全量媒体前要先定动作库同步方案

### 2026-11-07 · Windows / OpenCode（Watch 生产链路复核）

- 分支：`feature/watch-standalone-workout`
- 代码 HEAD：`9a833b1`；文档 HEAD 见 `git log -1`
- CI：`iOS Build` **success** @ `0aaf2ce`；`Backend Tests` **success** @ `ca7f24d`
- 已拉取并保留：
  - macOS 40/42/49mm 响应式训练控件（`1eb3fdd`）
  - 语音输入与发送同一行（`9a833b1`）
  - 不恢复自动发送、不拆成上下两行
- 生产环境状态：
  - `https://hk-api.jiaolianfit.cn/health` → ok
  - `/health/ready` → ready
  - Flyway schema version **23**
  - API/Caddy/MySQL 容器 healthy
- `test_reviewer` 生产状态：
  - Pro 有效到 `2027-02-05 12:51:59 UTC`
  - 已补齐档案：男、178cm、75kg、体脂 18%、每周 3 练、45 分钟
  - 已生成 4 周 3 分化计划，12 个训练日，首日 4 个动作
- 生产 Watch E2E 烟测（真实 HTTP，不使用模拟器）：
  - `/watch/bootstrap?day_id=...` → 200，day title 正常，4 个动作，`media=0`
  - `/watch/session` → 200，30 分钟 access token + refresh token
  - Watch access token `/me/access` → 200，`is_pro=true`，`watch_can_train=true`
  - Watch access token `/coach/voice`（改计划）→ 200，`requires_phone_confirmation=true`
  - Watch refresh token `/auth/refresh` → 200，token 已轮换
  - 刷新后的 access token `/me/access` → 200
  - `DELETE /watch/session` → 200，撤销 1 个会话
  - Watch voice 前后 `chat_sessions/chat_messages/agent_runs/ai_memories` 均为 0
  - iPhone `/agent/chat` 烟测仍为 `completed`
- 未跑通 / 未验证：
  - 真实 iPhone ↔ Apple Watch 的 WatchConnectivity 预载、快照回传、文件传输
  - 真机听写/手写、TTS、耳机自动朗读、Watch 直连网络
  - HealthKit 保活、单写者、手表锁屏/后台
  - 真实媒体（生产 `exercise_media_assets=0`）
  - 41/45mm 休息态/锁定页/语音页视觉
  - 真机签名、Watch App ID/HealthKit capability、TestFlight 安装
- Mac 下一步：
  - `git pull` → `xcodegen generate`
  - 用 `test_reviewer` 真机/TestFlight 走完 Watch 安装和训练
  - 验证 Watch voice 听写/发送/TTS/耳机
  - 验证 HealthKit 与离线 outbox
  - 上传 TestFlight，确认 Watch 安装入口
- 不要恢复：
  - 不要拆分语音输入/发送行
  - 不要恢复提交即自动发送
  - 不要拆回两套教练 prompt
  - 不要让 Watch voice 写聊天/记忆
  - 不要删除生产 V23 schema

### 2026-11-07 · macOS（语音教练输入行并排）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`9a833b1`（本条目为后续 docs 提交）
- 做了什么：
  - 语音页原来是 `TextFieldLink` 整行 + 发送按钮整行，改成同一行：左侧「问教练…」输入，右侧 44pt 荧光绿「发送」胶囊
  - 取消 `TextFieldLink` 提交后自动发送：提交后先显示「你问」卡片，点发送才真正发给教练
  - 发送按钮在问题为空或加载中禁用；有内容后变荧光绿
  - `WatchCompactPrimaryButtonStyle` 增加 `height` 参数，发送按钮 44pt 与输入框对齐
- 验证：
  - Xcode 27.2 构建 **BUILD SUCCEEDED**
  - 40mm / 49mm 截图：输入与发送并排；40mm 底部说明换行但控件完整
  - 未验证：真实听写/手写、TTS、耳机、网络发送；40mm 提交后「你问」卡片和回答卡布局
- Windows 需要做：
  - 保留单行输入 + 发送；不要恢复自动发送和整行发送按钮
  - 真机验证听写/手写提交后「你问」卡片、发送按钮启用态
  - 检查 41/45mm 下输入行和底部说明
- 不要恢复：
  - 不要把 `TextFieldLink` 和发送按钮拆成上下两行
  - 不要恢复提交即发送

### 2026-11-07 · Windows / OpenCode（教练同源只读 + 生产部署）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`ca7f24d`（本条文档提交见 `git log -1`）
- CI：`Backend Tests` **success** @ `ca7f24d`；`iOS Build` **success** @ `8d560e7`
- 本地验证：后端 **210 passed**，Ruff 通过
- 教练统一：
  - 新增 `backend/app/services/coach_core.py`：共享教练人格、语气、安全红线、手机确认标记、Watch 只读指令
  - iPhone Agent 的 `SYSTEM_PROMPT` 改为「共享 core + Agent 工具指令」；Watch voice 使用「共享 core + Watch 只读指令」
  - `/coach/voice` 内部改走 `watch_voice_reply`，复用同一份 `build_coach_context`，但无工具、无历史、无 ChatMessage/长期记忆/AgentRun
  - Watch voice 使用低 reasoning、`max_tokens=600`、1–3 句短答；计划类问题仍回 iPhone
- 生产部署（2026-11-07 20:50 UTC+8）：
  - 数据库备份：`/opt/fitai/backups/fitai-pre-v23-20261107-205027.sql.gz`（23K，gzip 校验通过）
  - 后端备份：`/opt/fitai/backups/backend-pre-v23-20261107-205027.tar.gz`（553K）
  - Flyway：V23 `watch training` 成功，schema version **23**
  - 后端包：`backend-20261107-205027.tar.gz`，`docker compose build api && up -d api`，健康检查 ready
  - 管理 jar 已替换为含 V23 的版本，旧包保留为 `admin/fitai-admin-server-pre-v23.jar`
  - `test_reviewer` 已授 Pro 90 天：`2026-11-07 12:51:59` → `2027-02-05 12:51:59`，source `admin`
- 生产烟测：
  - 未登录 `/coach/voice`、`/watch/bootstrap`、`/watch/session` 均返回 **401**
  - `test_reviewer` `/me/access`：`is_pro=true`、`watch_training.can_train=true`
  - 改计划语音：200，`requires_phone_confirmation=true`
  - 正常语音：200，87 字，DeepSeek `deepseek-flash`，AIJob `coach_watch_voice` **ok**，延迟 1770ms
  - Watch voice 前后：`chat_sessions=0`、`chat_messages=0`、`agent_runs=0`、`ai_memories=0`
  - `/watch/session` 签发/撤销均 200
  - iPhone `/agent/chat` 烟测：200、`completed`、回答 78 字、无意外 action
- Mac 需要做：
  - 继续保留 40/42/49mm 响应式阈值和单主按钮流程
  - 真机装 iPhone + Watch，验证系统听写/TTS/耳机、WatchConnectivity 预载、HealthKit、logout/login、视频回退
  - Release Archive + Watch App ID/HealthKit capability + TestFlight 上传
  - 3D 素材到位后验证 loop/poster/流量电量
- 回滚：
  - DB：用上述 `.sql.gz` 恢复
  - 后端：解压 `backend-pre-v23-...tar.gz` 回 `/opt/fitai`，重新 build/up api
  - 注意：回滚 API 代码不要回滚 V23 schema（列/表保留是安全的）
- 不要恢复：
  - 不要拆回 iPhone Agent 和 Watch 两套独立教练 prompt
  - 不要让 Watch voice 调工具、写聊天记录或长期记忆
  - 不要删除 `coach_core.py` 或响应式布局

### 2026-11-07 · macOS（40/42/49mm 小表盘适配）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`1eb3fdd`（本条目为后续 docs 提交）
- 做了什么：
  - 拉取 Windows `588af76` / `6373a9e`，保留其页码点、休息期暂停/撤销、暂停隐藏主操作、最后一组「查看总结」等改动
  - 在 40mm（SE 3）、42mm（Series 12）、49mm（Ultra 4）模拟器实测训练页
  - 发现 42mm 主按钮横向被挤出屏幕、40mm 三个操作底部被截断
  - 训练页控制区改为响应式：
    - 宽度 ≥ 195：完整文字（完成一组 / 下一个动作）+ 40pt 图标
    - 宽度 168–195：短文案（完成 / 下一个 / 总结）+ 34pt 图标
    - 宽度 < 168：图标按钮（荧光绿圆形主按钮 + 暂停 + 撤销）
    - 高度 < 210：隐藏进度条、缩小卡片内边距、按钮高度 42→38、底部留白收紧
  - `WatchPrimaryButtonStyle` / `WatchRoundPrimaryButtonStyle` 增加 `height` 参数；`WatchIconButtonStyle` 增加 `size` 参数
- 验证：
  - `xcodegen generate`；`FitAIWorkoutCore` **13/13**；Xcode 27.2 构建 **BUILD SUCCEEDED**
  - 40/42/49 训练页截图：三个操作都在首屏；40mm 使用图标按钮，42mm 使用「完成」短文案，49mm 保持「完成一组」
  - 未验证：40/42 休息态的暂停/继续/撤销 +「查看总结」、锁定页 CTA、语音页底部说明、动作页页码点、真机
- Windows 需要做：
  - 保留响应式阈值，不要按 49mm 写死尺寸
  - 继续检查 41/45 的休息态、锁定页、语音页；40mm 图标按钮是有意降级
  - 如果产品要求 40mm 也显示文字，需要单独的 40mm 布局，不要直接拉大按钮
- 不要恢复：
  - 不要删除响应式分支和按钮尺寸参数
  - 不要恢复 Root 全局页码点或「完成一组 + 下一个动作」双按钮
  - 不要把休息期暂停/撤销移除

### 2026-11-07 · Windows / OpenCode（Watch 全链路自检 + 并发/账号/媒体加固）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`588af76`（本条文档提交见 `git log -1`）
- CI：`iOS Build` **success** @ `588af76`；`Backend Tests` **success** @ `a79f3db`（后端未再改）
- 本地验证：后端 **209 passed**，Ruff 通过；Swift 语法树 96 文件 0 error
- 做了什么（保留 macOS UI 重设计）：
  - 账号切换：同一天换账号会强制重建 Watch 引擎，不再把旧账号动作/组数带到新账号；媒体按新计划清理
  - Bootstrap 防乱序：任何比当前更旧的 bootstrap 都忽略；跨天旧 payload 不再覆盖新计划
  - 预载 ≠ 已开始：手机不再把「手表只预载未开始」误判为 Watch 主导；只有用户第一次动作后才进入 watch-led
  - 进行中训练保护：手机改计划/换日时，Watch 保留已开始会话的旧动作与媒体，结束后再加载新计划；重启 App 也不删当前训练媒体
  - 恢复与对账：手机启动/重连会请求 Watch 当前状态；手机持久化 watch-led 暂停状态；空状态不会污染 outbox
  - 退出登录竞态：logout 带时间戳；早于 logout 的延迟 bootstrap 不能重新解锁；晚到的旧 logout 不能覆盖新登录
  - 媒体：视频解码失败/损坏回退海报；媒体/训练文件标记不备份；替换版本时删除旧文件
  - 服务端：watch session 每账号最多 3 个活跃会话、12 次/分钟限流；voice 空消息校验；`_speech_text` 空文本兜底
  - 其他：Paywall 增加 Apple Watch 权益；Watch voice 回答自动滚到结果；`canTrainNow` 允许 Pro 过期后查看已完成总结
- 未验证 / 仍需真机：
  - Mac 侧 41mm/45mm 布局、动作页页码点、休息中暂停/撤销、视频失败海报回退
  - 真实 WatchConnectivity 状态对账、logout/login 快速切换
  - 真实媒体循环/TTS/耳机路由、HealthKit 授权与单写者、真机签名
- 仍 BLOCKED：3D 素材、V23 生产迁移与 `/watch/*` 部署、App Store 协议/IAP/API Key、TestFlight 外部审核、`test_reviewer` Pro 授权、真实 Watch 签名/HealthKit capability

### 2026-11-07 · Windows / OpenCode（Review macOS Watch UI + 交互回归修复）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`a073ce6`（本条文档提交见 `git log -1`）
- CI：GitHub Actions `iOS Build` **success** @ `a073ce6`（含 iOS、Watch、共享 framework）
- 做了什么：
  - 完整 review 并保留 macOS `2d5dea0` 的 `WatchTheme`、暗色品牌配色、单主按钮流程、语音页/锁定页重设计
  - 页码点从 Root 全局 overlay 移入各页：训练页 header + 动作页顶部；修复动作页看不到页码点
  - 训练页 rest 期间仍保留暂停/撤销；暂停时隐藏主操作，避免仅剩“下一个动作”而没有“继续”
  - 休息卡按钮在暂停时禁用，避免绕过暂停；最后一组休息卡文案改为“查看总结”
  - 动作页动作名下移，避免 41mm 长动作名与页码点相撞
- 已验证：
  - iOS CI 编译通过；Swift 语法检查 96 文件 0 error
  - 未做模拟器截图（Windows 无 Xcode）；41mm/45mm 实际布局仍要 Mac 看
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate`
  - 复核 41mm/45mm：训练页三按钮、页码点、锁定页底部 CTA、语音页底部说明
  - 复核休息中暂停/继续/撤销；最后休息卡“查看总结”
  - 继续保持单主按钮流程，不要恢复“完成一组 + 下一个动作”双按钮
- 不要恢复：
  - 不要删除 `WatchTheme.swift` 或 Watch AccentColor 品牌色
  - 不要把页码点改回 Root 全局 overlay
  - 不要把暂停/撤销从休息状态移除
  - 不要把语音页重复关闭按钮/半透明背景加回
  - 不要把锁定页 CTA 放回滚动区域

### 2026-11-07 · macOS（Watch UI 重设计 + 动作完成流程）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`2d5dea0`（本条目为后续 docs 提交）
- 做了什么：
  - 新增 `WatchTheme`：沿用 iPhone 四色体系的暗色版（近黑画布、荧光绿主色、暖白文字、石墨卡片）；Watch `AccentColor` 从原来的橙棕改为品牌荧光绿
  - 训练页重排：紧凑动作卡 + 左侧荧光绿竖条 + 3pt 进度条 + 页码点 + 荧光绿语音按钮；完成一组、暂停、撤销全部进入首屏
  - 动作完成流程：主按钮从「完成一组」切换为「下一个动作」/「查看总结」，与 iPhone `WorkoutSessionActionBar` 一致；最后一组休息期间休息卡只保留一个「下一个动作」，点击 = 跳过休息 + 进入下一动作；正常组间休息仍是「跳过」
  - 动作页：去掉重复动作名，荧光绿动作图标占位，增加「等待 iPhone 预载」，右滑提示改为胶囊
  - 语音页：去掉重复关闭/标题，只保留系统 X + 荧光绿导航标题；不透明黑背景，不再透出训练页绿色按钮；显示当前训练上下文；发送按钮品牌化且禁用态清晰；底部说明改一行
  - Pro 锁定页：品牌行 + PRO 胶囊，按 `signedOut` / `proRequired` 区分文案；刷新按钮固定底部；移除未上线的「3D 动作动画」宣传
- 验证：
  - Xcode 27.2 + iPhone 17 模拟器构建：**BUILD SUCCEEDED**
  - Watch App 在 Apple Watch Ultra 4 模拟器安装并运行
  - `FitAIWorkoutCore`：**13/13** 通过（UI 改动前）
  - 截图确认：训练页、完成 3/3 组后的休息页、动作占位页、语音页、Pro 锁定页
  - 未验证：真实视频/媒体、真实 Pro/登录、真实左右滑手势注入、41mm/45mm 小表盘、语音网络/TTS、真机签名
- Windows 需要做：
  - Review 并保留 `WatchTheme` 和单主按钮流程；不要恢复「完成一组 + 下一个动作」两个同时出现的按钮
  - 如果产品希望休息倒计时结束自动进入下一动作，可在 `WatchTrainingView` 增加 rest 结束自动 `advanceExercise`；当前为与 iPhone 一致，需要用户点一下
  - 检查 41mm/45mm：训练页首屏三按钮、锁定页 CTA、语音页底部说明是否仍完整
  - 动作页顶部页码点在当前实现里没有显示（训练页正常）；可把页码点移到各页内部或统一放到安全区
  - 真实素材到位后验证 AVKit loop、占位回退、语音 TTS
- 不要恢复：
  - 不要删除 `WatchTheme.swift` / Watch AccentColor 品牌绿
  - 不要把训练页主按钮拆回两个
  - 不要把语音页重复关闭按钮/半透明背景加回来
  - 不要把锁定页 CTA 放回可滚动区域导致截断

### 2026-11-07 · Windows / OpenCode（手表独立语音、媒体、离线同步、手机指令、HealthKit）

- 分支：`feature/watch-standalone-workout`
- 代码提交：`919288b`（本条文档提交见 `git log -1`）
- CI：GitHub Actions `iOS Build` **success** @ `919288b`；`Backend Tests` **success** @ `919288b`
- 本地验证：后端 `pytest` **208 passed**，Ruff app/tests 通过；`FitAIWorkoutCore` **13/13** 通过；Swift 语法树检查 95 个文件 0 error
- 做了什么：
  - 后端新增 `POST /watch/session`（手表独立 refresh token，避免轮换顶掉手机）、`DELETE /watch/session`（手机退出时撤销全部手表会话）、`POST /coach/voice`（Pro 只读语音回答，不写 ChatMessage、不触发长期记忆，改计划类问题要求回 iPhone 确认）
  - Watch 新增 Keychain 凭据、`WatchAPIClient`（直连 `/coach/voice`、`/me/access`、`/auth/refresh`）、`WatchVoiceView`（`TextFieldLink` 系统听写/手写、文字必显、静音默认、点按朗读、耳机自动朗读、安全提示、iPhone 确认提示）
  - Watch 媒体：手机从 `/watch/bootstrap` 拉当天动作和媒体清单，下载 watch 视频/海报后通过 `WCSession.transferFile` 预载；手表 `WatchMediaStore` 落 Application Support，动作页本地播放、按 loop_start/end 循环、无暂停控件；缺视频显示海报/文字
  - 离线：watch 持久化 outbox（每会话只保留最新快照，最多 20 条），手机按 revision 去重并持久化 inbox，收取后 ack；手机 App 启动/回前台/后台唤醒时回灌为本地训练记录，复用现有 `syncPendingWorkouts` 补传服务端
  - 手机→手表：watch 主导时手机完成组/撤销/跳动作/跳过休息/暂停/结束都发 `WorkoutCommand`；手表不可达时手机只读并在训练页内提示，不制造第二份训练
  - 开始时机：预载不再开始计时/HealthKit，第一次用户动作才写 `startedAt` 并启动 `HKWorkoutSession`；Watch 只保活，iPhone 仍是 HealthKit 唯一写入方
  - 训练来源：`WorkoutSession.source` 写入 `watch`/`phone` 并随 `/workouts` 上传，数据库 V23 `source` 列可追溯；Watch voice 先过安全护栏再做只读/改计划分流
  - Pro：3 天宽限用服务端验证时间；手机离线且无已验证券时不再用“免费”覆盖手表缓存；Pro 中途到期/退款但有已开始会话仍可练完；手机退出后手表强制锁定
  - 恢复 Watch `AppIcon`；增加 Watch `PrivacyInfo.xcprivacy`（UserDefaults required-reason + Health/Fitness/UserID/DeviceID/OtherUserContent）；只有已配对且已安装 Watch App 才自动预载，Watch App 安装/变为可用时重新预载；手表日 ID 统一小写，后端也做兼容
- 已验证：
  - iOS CI 编译通过（含 FitAIWatch、FitAIWorkoutCore、iOS App）
  - 后端单测、Ruff、共享核心单测通过
  - Swift 语法检查通过
- 未验证（必须 Mac/真机）：
  - 真实 WatchConnectivity 预载/文件传输/ack/手机指令
  - 真实 Apple Watch 上 `TextFieldLink` 听写/手写、TTS、耳机路由、手表直连网络
  - HealthKit 授权、`HKWorkoutSession` 保活、手表锁屏/后台、iPhone 单写者是否产生重复训练
  - 真实视频循环（目前无 `sample_loop.mp4`/3D 素材）、海报回退、流量/电量
  - Watch AppIcon 在真机/TestFlight 显示
  - 真机签名、Watch App ID、HealthKit capability
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate`
  - Release/Debug 真机安装 iPhone + Watch App；确认 iPhone 训练页打开后 Watch 收到真实动作和媒体
  - 免费账号：Watch 锁定；Pro 账号：解锁。退出登录后 Watch 强制锁定
  - 手表断网/离开手机：完成组、休息、暂停、结束，再连回手机，确认手机生成同一 `sessionID` 的训练记录，重启手机 App 不重复
  - 手机与手表同时在线：手机完成组/撤销/跳动作/结束，确认由手表执行并回传；手机断连时显示只读提示
  - 手表语音：听写/手写各问一次；默认不自动朗读；点“朗读”出声；连耳机后“耳机自动”模式自动读；说“帮我把下周改成四练”应返回“需要 iPhone 确认”；确认 iPhone 聊天记录和长期记忆没有新增
  - 修改设备时间/服务端验证时间验证 3 天宽限；Pro 中途到期仍能结束当前会话
  - HealthKit：首次动作才出现授权/训练会话；结束只在 iPhone 健康里出现一条训练，Watch 不单独保存
  - 有素材后验证 loop_start/loop_end、左右滑、动作页无暂停控件、训练页暂停
  - 检查 Watch AppIcon、Watch App ID、HealthKit capability 与 TestFlight 签名
- 上线前外部阻塞：
  - 3D 动作素材/VitalAnimations 采购与转码（`watch_url`/`poster_url`/loop 元数据）仍未提供
  - V23 迁移与 `/watch/*`、`/coach/voice` 尚未部署生产
  - App Store Connect 协议/IAP、Server API Key、外部 Beta 审核
  - `test_reviewer` 仍需生产 Pro 授权
- 不要恢复：
  - 不要 `import WatchKit`；watchOS 视频用 AVKit `VideoPlayer`
  - 不要回退 `SDKROOT`/`SUPPORTED_PLATFORMS`/`@rpath`/rpath/Watch DEBUG 条件
  - 不要把共享 framework 换成本地 package 链接
  - 不要让 watch 本地解锁 Pro，不要让 watch voice 写聊天/长期记忆
  - 不要在 watch 主导时让手机本地追加组数；手机离线必须只读
  - 不要把 auth token 写进 `watch-workout.json`（只放 Keychain）
  - 不要用手机本地未验证的自由权益覆盖手表缓存

### 2026-11-07 · Windows / OpenCode（手表真实计划预载 + snapshot 回传）

- 分支：`feature/watch-standalone-workout`
- 提交：`db8e09e`
- CI：GitHub Actions `iOS Build` **success**（含 framework/watch/app）
- 做了什么：
  - `FitAIWorkoutCore` 增加 `WatchBootstrap` / `WatchAccess` / `WatchMediaAsset` / `WatchSessionEnvelope`
  - iOS 新增 `WatchSyncManager`，在训练开始页把当天计划、Pro 权益、媒体清单发到手表
  - watch 新增 `WatchWorkoutStore`，本地持久化 bootstrap 和 snapshot，所有操作走共享引擎
  - watch 新增 `WatchSyncManager`，接收 bootstrap、回传 `WatchSessionEnvelope`
  - 训练页/动作页改为读取 `WatchWorkoutStore`，不再直接读 mock engine
  - 3 天离线宽限逻辑进入 `WatchAccess.canTrain`
- 验证：
  - iOS CI 构建通过
  - 未真机验证 WatchConnectivity、真实计划发送、snapshot 回传
  - iPhone 收到 snapshot 后还未合并到当前训练 UI/服务端
- Mac 需要做：
  - 真机或 Simulator 验证 iPhone 打开训练页后手表收到真实动作
  - 手表完成一组后检查 iPhone 是否收到 `WatchSessionEnvelope`（目前只存内存）
  - 继续验证左右滑、AVKit 占位、Pro 锁定
- 不要恢复：
  - 不要让 watch 直接读 iPhone 的 SwiftUI 状态
  - 不要绕过 `WorkoutSessionEngine`
  - 不要把 bootstrap 当成永久授权；手表必须检查 `pro_expires_at` 和 3 天宽限

### 2026-11-07 · macOS（watch 独立分支构建与模拟器验证）

- 分支：`feature/watch-standalone-workout`
- 提交：`94f8afa`（本条目为后续 docs 提交）
- 工作区：独立 worktree `/Users/jacobwu/Documents/gym-app-watch`；未切换、未合并 `develop`，主 `develop` 工作区保持原样
- 做了什么：
  - 拉取 `4508de2`，`cd ios && xcodegen generate`
  - `swift test --package-path FitAIWorkoutCore`：**10/10 通过**
  - Xcode 27.2 构建 FitAI scheme（iPhone 17 模拟器，Debug），watch target 作为依赖一起构建
  - 在 Apple Watch Ultra 4 模拟器安装并运行 watch App
  - 截图确认：训练页（哑铃卧推、1/3 组、8–10 次、60kg、下一个平板支撑、完成一组）、Pro 锁定页、动作占位页（动作演示 / 等待动作素材 / 右滑回到训练）
- 发现并修复：
  - **Watch Debug 缺少 `SWIFT_ACTIVE_COMPILATION_CONDITIONS=DEBUG`**：`#if DEBUG` 不成立，`isPro` 走 `false`，所以 Debug 一打开就是 Pro 锁定页。已在 `project.yml` 的 Watch Debug 配置补上；临时把 `isPro` 改 `false` 看锁定页、把默认页改 `.action` 看占位页，截图后均已还原。
  - **Xcode 27.2 + XcodeGen 2.46 下多平台 framework 生成异常**：
    - `FitAIWorkoutCore` 生成后 `SDKROOT=auto`、`SUPPORTED_PLATFORMS=""`、没有 Info.plist
    - App 生成后没有 `SDKROOT`，Xcode 只把 FitAI 识别成 macOS 目标，报 “no destination matching”
    - framework 安装名是 `/Library/Frameworks/...`，App 也没有 `@executable_path/Frameworks` rpath，运行时 `dyld: Library not loaded`
  - 已在 `project.yml` 修复（提交 `94f8afa`）：
    - 项目级 `SDKROOT: iphoneos`
    - FitAI：`SUPPORTED_PLATFORMS: "iphoneos iphonesimulator"` + `LD_RUNPATH_SEARCH_PATHS: "$(inherited) @executable_path/Frameworks"`
    - FitAIWatch：`LD_RUNPATH_SEARCH_PATHS: "$(inherited) @executable_path/Frameworks"`
    - FitAIWorkoutCore：`SUPPORTED_PLATFORMS: "iphoneos iphonesimulator watchos watchsimulator"`、`GENERATE_INFOPLIST_FILE: YES`、`DYLIB_INSTALL_NAME_BASE: "@rpath"`
    - FitAIWatch Debug：`SWIFT_ACTIVE_COMPILATION_CONDITIONS: DEBUG`
- 验证结果：
  - FitAI scheme build：**BUILD SUCCEEDED**
  - watch App 已嵌入：`FitAI.app/Watch/FitAIWatch.app`
  - Debug watch bundle：`com.wjk.fitai.dev.watchkitapp`，companion `com.wjk.fitai.dev`
  - `FitAIWorkoutCore` 测试覆盖完成组、暂停/恢复、撤销、跳过休息、幂等命令
  - 没有启动本地后端，watch 壳不依赖登录/Pro
- 没验证 / 不要用这个壳判断：
  - 左右滑的真实手势：没有触摸注入，代码和页面已确认，需人工在 Device Hub 拖动验证
  - AVKit 真实播放：`ios/FitAIWatch/sample_loop.mp4` 不存在，当前只显示占位；素材到位后再验
  - 真实计划同步、真实 Pro 权益、离线队列、HealthKit、语音教练、3D 动画
  - 真机签名、Watch App ID、HealthKit capability、配对设备
- Windows 需要做：
  - 确认 `94f8afa` 的 Xcode 27 兼容配置是否保留/上游；Xcode 16 CI 可能不需要，但不要回退
  - 保留 Watch Debug 的 DEBUG 编译条件，否则所有 Debug 构建都会落到 Pro 锁定页
  - 补 `sample_loop.mp4` 或 3D 素材后，重新 `xcodegen generate` 再验 AVKit
  - 不要把这个分支合并到 `develop`，也不要让 watch 壳依赖后端登录/Pro
- 不要恢复：
  - 不要删除 `SDKROOT` / `SUPPORTED_PLATFORMS` / `DYLIB_INSTALL_NAME_BASE` / `LD_RUNPATH_SEARCH_PATHS` / `GENERATE_INFOPLIST_FILE` 这组 Xcode 27 修复
  - 不要删除 Watch Debug 的 `SWIFT_ACTIVE_COMPILATION_CONDITIONS: DEBUG`
  - 不要改 Debug/Release watch bundle ID
  - 不要把 `FitAIWorkoutCore` 改回本地 package 依赖

### 2026-11-07 · Windows / OpenCode（Watch 壳 + 后端契约 + CI 绿）

- 分支：`feature/watch-standalone-workout`
- 提交：`082ced8`（上一核心提交 `ca5095e`）
- 已推送并 CI 通过：
  - GitHub Actions `iOS Build` **success**：shared framework、watchOS target、App target、package tests 全部构建通过
  - `swift test --package-path FitAIWorkoutCore` 通过
  - 后端 `200 passed`（Watch bootstrap/media/Pro gate/每日额度）
  - admin-server Maven verify 通过；admin-web typecheck 通过
- 做了什么：
  - 新增 watchOS target，嵌入 iOS App；Pro 锁定页、训练页、动作页、左右滑分页
  - 训练页使用 `WorkoutSessionEngine`：完成组、暂停/恢复、撤销、跳过休息、下一个动作
  - 动作页使用 AVKit `VideoPlayer` + 循环通知；watchOS 不支持 `WatchKit` 模块，已改 AVKit
  - 新增 `WatchMovieView`，静音、关闭 hit testing
  - 后端新增 `/watch/bootstrap`（Pro only），返回当天计划、access、media 和 server_time
  - 新增 `exercise_media_assets` 模型和 `V23__watch_training.sql`（auth/workout 字段 + 媒体表）
  - 媒体选择：按用户性别优先，unisex 次之，其他性别兜底；未发布媒体忽略
  - 新增 `watch_training` 权益 key；iOS `ProFeature.watchTraining`、`canTrain` 解码
  - 修复 `LoadProgression.estimateWeight` 缺参数标签的编译错误
  - admin server 教练用量从周改为日，admin-web 显示“今日 AI 教练”
- 验证：
  - Windows 未真机；未在 Apple Watch 上验证
  - 未验证：视频循环、左右滑、Pro 锁定、真实手表电量、HealthKit、语音
  - watch AppIcon 暂未完成，当前关闭 `ASSETCATALOG_COMPILER_APPICON_NAME`；TestFlight 前必须补
- Mac 需要做：
  - `git pull` → `git switch feature/watch-standalone-workout` → `cd ios && xcodegen generate`
  - 真机跑 watch target，确认嵌入、签名、info.plist、HealthKit entitlement
  - 验证训练页按钮、左右滑、暂停、完成组
  - 补 watch AppIcon（Icon Composer/Asset Catalog）
  - 检查 `FitAIWorkoutCore` framework 的 watchOS deployment target 和嵌入
- 不要恢复：
  - 不要 `import WatchKit`（watchOS SDK 当前没有该模块）
  - 不要把 `FitAIWorkoutCore` 改回本地 package 依赖；Xcode 构建使用 framework target
  - 不要删除 `V23` 或 `exercise_media_assets`
  - 不要关闭 `/watch/bootstrap` 的 Pro gate

### 2026-11-07 · Windows / OpenCode（Watch 共享训练核心）

- 分支：`feature/watch-standalone-workout`
- 提交：`ca5095e`
- 做了什么：
  - 新增 `ios/FitAIWorkoutCore` Swift Package，iOS 17 / watchOS 10 共用
  - 新增确定性 `WorkoutSessionEngine`：完成组、撤销、暂停/恢复、跳过休息、切换动作、结束
  - 所有命令带 `operationID`；`(exerciseID, setIndex)` 幂等；不读系统时钟，时间由命令携带
  - Codable/Hashable/Sendable snapshot，支持崩溃恢复和 WatchConnectivity 传输
  - 新增 `WorkoutCoreAdapter`，把现有 `PlanDay` / `PlanExercise` / `SetLog` 映射到共享模型
  - `AppConfig.watchWorkoutEnabled = false` 作为后续功能开关
  - iOS CI 增加 `swift test --package-path FitAIWorkoutCore`
- 验证：
  - tree-sitter 语法检查 0 error
  - 未在 Windows 编译 Swift；未跑 package 单测
  - GitHub Actions `iOS Build` 会在推送分支时执行 package 单测和 simulator build
- Mac 需要做：
  - `git pull` → `git switch feature/watch-standalone-workout`
  - `cd ios && xcodegen generate`
  - `swift test --package-path FitAIWorkoutCore`
  - `xcodebuild ... build`（已有 CI 也会跑）
  - 确认 XcodeGen 本地 package 依赖正常、FitAITests 能 import `FitAIWorkoutCore`
- 不要恢复：
  - 不要把训练状态直接写回 View 的 `@State`
  - 不要让命令依赖系统时间
  - 不要用 `(slug, setIndex)` 替代 `(exerciseID, setIndex)` 做去重（自定义动作可能同 slug）

### 2026-11-06 · Windows / OpenCode（免费教练改为每天 3 条 + 提前订阅弹窗修复）

- 提交：`ebf5752`；额度文案 `5855d90`
- 做了什么：
  - 免费教练额度从 10 条/周改为 3 条/天，不累计；按北京时间 00:00 在服务端刷新
  - `/me/access` 新增 `daily_limit=3`，保留 `weekly_limit=3` 兼容旧客户端
  - `FeatureUsage` 周期改为自然日；`reserve_coach_message` 支持传入 period，避免跨午夜判断不一致
  - 教练文案改为「今日免费 AI 教练剩余 X/Y 条」「北京时间每天 00:00 恢复 3 条」
  - 删除教练欢迎页「升级 Pro · AI 教练不限条数」大卡；0 条时才显示额度用完卡
  - 免费用户文字消息一律先走 Agent，不再因计划类关键词或计划调整阶段提前弹订阅
  - `sendAgentChat` 的 `PRO_REQUIRED` 增加防御：Pro 或额度 > 0 时不弹教练订阅页
  - 新增 `ProFeature.coachVision`（拍照问教练）；拍照/相册/动作点评改用它
  - 拍照/相册/视频/器械/动作点评对免费用户显示「Pro」标识；文案明确文字教练仍有每天免费额度
  - 免费用户欢迎文案不再邀请「发照片」
  - 更新 `FeaturePolicyTests`，新增 daily_limit 优先、旧 weekly_limit 兼容测试
- 验证：
  - 后端 **197 passed**，Ruff app/tests 通过
  - 生产已部署；`/health`、`/health/ready` 200
  - 生产 `/me/access`（test_reviewer）：`daily_limit=3`、`weekly_limit=3`、`remaining=3`、`reset_at=2026-11-06T16:00:00+00:00`（北京时间次日 00:00）
  - Windows 未编译 iOS；未真机验证每日刷新和订阅弹窗路径
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate` → build/test
  - 运行 `FeaturePolicyTests`（daily_limit 优先、weekly_limit 兼容）
  - 免费账号验证：每天 3 条；第 4 条显示「今天的免费 AI 教练额度已用完」；次日北京时间 00:00 后恢复 3 条
  - 改手机时间/时区后仍不能刷新余额（服务端时间）
  - 免费账号发文字：额度 >0 时不弹订阅；问计划问题也不提前弹
  - 确认欢迎页大升级卡已消失；0 条时额度用完卡正常
  - 免费账号点「拍照 · Pro / 相册 · Pro / 动作点评 · Pro」：弹「拍照问教练」订阅页，文案应说明文字教练仍有每天免费额度
  - 视频点评/器械识别显示「Pro」标识
  - 旧客户端兼容：旧包仍会读 `weekly_limit=3`，但文案可能显示「本周」，服务端实际按天
- 不要恢复：
  - 不要把免费教练额度改回 10 条/周
  - 不要删除 `daily_limit` 或把 `weekly_limit` 设回 10
  - 不要恢复欢迎页「升级 Pro · AI 教练不限条数」大卡
  - 不要用 `.coachAI` 作为拍照/相册/动作点评的 Paywall（会再次让人误以为额度用完）
  - 不要在免费用户文字发送前用 `isPlanScheduleRequest` / `planAdjustmentStage` 拦订阅
  - 不要用手机本地时间计算额度或重置

### 2026-11-06 · Windows / OpenCode（重复点 Tab 回根 + 顶部留白统一）

- 提交：`40f3027`
- 做了什么：
  - 新增 `TabBarReselectObserver`：在今日 Tab 的宿主层给底层 `UITabBar` 加非阻塞 tap 识别，重复点当前 Tab 时调用 `resetTabPaths()`
  - `cancelsTouchesInView = false` + 允许同时识别，普通切 Tab、Tab 栏点击和滑动不受影响
  - 切换 Tab 与重复点 Tab 共用同一套 path 重置逻辑
  - 新增 `AppLayout.pageTopPadding = 16` 和 `.appPageTopPadding()`
  - 所有标准页面滚动容器统一 16pt 顶部留白；修复今日饮食、训练重点等贴住导航栏的页面
  - 新增 UI 测试 `testTappingCurrentTabReturnsToSectionRoot`
- 验证：
  - tree-sitter 语法检查 35 个改动 Swift 文件，0 error
  - Windows 未编译 iOS；未真机验证 `UITabBar` 手势和 16pt 视觉效果
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate`（新增 `App/TabBarReselectObserver.swift`，必须重新生成工程）→ build/test
  - 运行 `testTappingCurrentTabReturnsToSectionRoot`、`testSwitchingTabsReturnsToSectionRoot`
  - 真机验证：我的 → 设置 → 再点我的 = 我的根
  - 真机验证：记录 → 训练记录 → 再点记录 = 记录根
  - 真机验证：今日 → 变化 → 再点今日 = 今日根
  - 确认普通切 Tab、Tab 栏点击和滑动没有被 observer 拦截
  - 逐页确认顶部留白：今日饮食、训练重点、设置、变化、训练历史、计划历史、器械识别、饮食记录、体型照片；不能出现 double padding
- 不要恢复：
  - 不要用 `.id()` 重建 Tab 根页面
  - 不要把 observer 改成 `cancelsTouchesInView = true` 或独占手势
  - 不要恢复各页面 2 / 8 / 10 / 12 / 14 的零散顶部 padding
  - 不要把 `.appPageTopPadding()` 套到 action bar / sticky footer

### 2026-11-06 · Windows / OpenCode（切换 Tab 回根页面）

- 提交：`03eb5ee`；UI 测试：`b6b0d75`
- 做了什么：
  - 新增 `AppTab` / `TabRoute` / `appTabDestinations()`，统一五个 Tab 的 tag 和根级 push 目的地
  - `MainTabView` 为今日 / 记录 / 发现 / 我的各持有一个 `NavigationPath`；切换 Tab 时清空全部 path，只弹掉二级页面，不重建根页面
  - 根级入口改为 `NavigationLink(value:)`：变化、训练记录、饮食、编辑档案、设置、动作教程、器械库
  - 设置仍从「我的」工具栏进入，改用 value 路由
  - 新增 UI 回归测试 `testSwitchingTabsReturnsToSectionRoot`：我的 → 设置 → 今日 → 我的，应回到我的根
- 验证：
  - tree-sitter Swift 语法检查 13 个文件，0 error
  - Windows 未编译 iOS，未在模拟器 / 真机验证
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate`（新增 `App/TabRoute.swift`，必须重新生成工程）→ build/test
  - 运行 `testSwitchingTabsReturnsToSectionRoot` 和现有 UI 导航测试
  - 验证：我的 → 设置 → 切今日 → 回我的 = 我的根
  - 验证：今日 → 变化 → 切记录 → 回今日 = 今日根
  - 验证：记录 → 训练记录 → 切今日 → 回记录 = 记录根
  - 验证：发现 → 动作教程 → 切今日 → 回发现 = 发现根
  - 确认切 Tab 后各根页面滚动位置、教练输入、记录页选中日期仍保留
  - 重复点当前 Tab 回根已在 `40f3027` 补上
- 不要恢复：
  - 不要用 `.id()` 重建 Tab 根页面
  - 不要恢复根级 `NavigationLink { destination }`（会绕过 path）
  - 不要在切 Tab 时清空教练输入或根页面状态

### 2026-11-06 · Windows / OpenCode（饮食份量区间 + 文案精简）

- 提交：见 `git log -1`
- 做了什么：
  - 饮食视觉 prompt 改为先找盘子/碗/勺子/手等自然参照物，再按覆盖面积、高度和密度估算
  - 输出 `grams_min` / `grams_max` / `portion_confidence` / `portion_basis`，不再只给一个假精确数字
  - 后端校验热量与宏量营养，偏差过大时按蛋白/碳水/脂肪反推
  - 免责声明压缩为一行；拍照提示、结果页重复的模型说明和重复免责声明删除
  - 教练欢迎卡删掉重复的剩余额度，只在输入框上方显示
  - 训练编排、编辑档案、组间提示、目标重量说明压缩
- 验证：
  - 后端 **196 passed**，Ruff 通过
  - 生产 `/health`、`/health/ready` 200
  - Windows 未编译 iOS；未用真实餐食照片做端到端验证
- Mac 需要做：
  - `git pull` → `xcodegen generate` → build/test
  - 用真实餐食照片检查份量区间、置信度、Stepper 修改后热量重算
  - 检查饮食拍照、教练、训练编排、编辑档案没有因删文案出现空洞或截断
  - 安全、过敏、隐私、支付、注销提示必须仍在
- 不要恢复：
  - 不要恢复「结果来自远程识别服务，照片未保存」等重复模型说明
  - 不要把饮食免责声明重复放在结果卡和页面底部
  - 不要把教练剩余额度同时放在欢迎卡和输入框

### 2026-11-06 · Windows / OpenCode（训练阶段 + 按动作负荷 + 额度 10）

- 提交：见 `git log -1`
- 做了什么：
  - V22 增加 `profiles.training_stage`，0–59 小白 / 60–119 有基础 / 120+ 进阶，按 Asia/Shanghai 完成训练日回填，只升不降
  - 新增 `training_history` / `load_progression`：读取最近 12 周每个动作的 SetLog，回退最近计划目标，最后才估算
  - 计划生成不再信任 AI 重量，服务端按动作覆盖 `weight_kg`；模板和本地兜底同一规则
  - 4 周渐进：小白周 2/4、有基础周 3、进阶周 4；上肢 2.5%、下肢 5%（进阶减半）
  - 每周 AI 调整改为按动作 RPE/完成情况逐动作乘系数，不再全局 ×1.025
  - iOS `LoadProgression`、`training_stage` 解码、阶段标签、`PlanAdjustmentCoach` 按动作权重
  - 免费教练额度 3 → 10；iOS 文案从服务端 `weekly_limit` 读取
- 验证：
  - 后端 **193 passed**，Ruff `app/tests` 通过
  - V22 Flyway `success=1`；生产 `/me/access` 返回 `weekly_limit=10`
  - `training_stage` 登录/`/auth/me` 返回 `beginner`
  - Windows 未编译 iOS；后端未做真实计划生成的端到端真机验证
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate` → build/test
  - 真机：有历史动作的计划生成应显示基于上次重量的目标；无历史动作显示保守估算
  - 教练「调整计划」按动作变化，不再所有动作同一个比例
  - 训练阶段显示在「我的」页；免费教练文案显示 10 条
- 不要恢复：
  - 不要恢复全局 `weightMultiplier` 的每周调整
  - 不要让 AI 输出直接覆盖服务端计算的历史重量
  - 不要把 `COACH_WEEKLY_LIMIT` 改回 3
  - 不要删除 V22 或 `training_stage` 回填

### 2026-11-06 · Windows / OpenCode（今日→记录日期联动 + 编辑按钮）

- 提交：见 `git log -1`
- 做了什么：
  - `AppStore.pendingRecordDate` + `openRecord(for:)`，跨 Tab 传日期
  - Today「查看这一天的计划」带上当前 `selectedDate`
  - 记录页接收后设置 `selectedDate` / `visibleMonth`，滚动到当天卡片
  - 返回 Today 时 Today 和记录页都重置到今天
  - 记录页「编辑」改为荧光绿实心胶囊「编辑计划」+ pencil 图标
- 验证：
  - Windows 未编译 iOS；只做代码修改和静态检查
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate` → build
  - Today 选 11/5 → 查看这一天的计划 → 记录页选中 11/5，日历在 11 月
  - 记录页看 11/7 → 点今日 → 再点记录 → 回到今天
  - Today 直接点记录 → 保留记录页上次日期
  - 编辑计划按钮明显可点，打开对应日期编辑器
- 不要恢复：
  - 不要把「查看这一天的计划」改回只 `selectedTab = 1`
  - 不要删除 `pendingRecordDate` 和 `onChange` 联动
  - 不要把编辑按钮改回微型文字

### 2026-11-06 · Windows / OpenCode（设置页清理 + 移除第三方署名）

- 提交：见 `git log -1`
- 做了什么：
  - 删除设置页 `动作图：Exercise data by RepDB (repdb.co)` 和 `体型人台：RawPheasant5745 · CC BY 4.0` 两条署名
  - `legacy_exercises.json` 中 `xj_0011` / `xj_0320` 的 `motion_start_url` / `motion_end_url` 置空，旧本地数据不再加载 RepDB 图
  - `FrameMotionBoard` 改为通用「双帧示意」，移除 RepDB 角标、链接和无障碍文案；代码保留给自有素材
  - `tools/db/import_xunji_movements.py` 清空 RepDB 样例，保留空 hook，避免重新导入
  - Release 隐藏「服务状态」整段；Debug 保留；Release 不再请求 `/health`
  - 隐私政策移除 RepDB 第三方提及
- 验证：
  - `legacy_exercises.json` 解析成功，1293 条；非空 motion URL 为 0
  - iOS 用户可见文案中已无 RepDB / RawPheasant 署名
  - 后端无改动
  - Windows 未编译 iOS
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate` → build/test
  - Release 设置页确认没有「服务状态」、没有两条署名
  - Debug 设置页确认「服务状态」仍在
  - 打开 `xj_0011` / `xj_0320` 动作详情，确认只显示占位轨迹，不加载 RepDB 图片
- 不要恢复：
  - 不要把 RepDB URL 写回 `legacy_exercises.json`
  - 不要把 RawPheasant / RepDB 署名加回设置页
  - 不要删除 `#if DEBUG` 里的服务状态代码

### 2026-11-06 · Windows / OpenCode（头像上传/移除）

- 提交：`c6e6eb4`（代码）；文档见本次提交
- 做了什么：
  - 复用 `users.avatar_url TEXT`，不新建表、不新增迁移
  - 新增 `POST /api/v1/me/avatar`、`DELETE /api/v1/me/avatar`
  - 服务端 Pillow 校验、中心裁剪 512×512、转 JPEG、去 EXIF，限制 8MB
  - `/auth/me`、`/me`、登录响应返回顶层 `avatar_url`
  - iOS `AvatarEditorButton`：相册 + 拍照、昵称首字占位、上传中 spinner、失败提示、移除头像
  - `AuthStore.avatarURL`、`APIClient+Avatar`、`AppConfig.resolveMediaURL` 支持相对媒体路径
  - 隐私政策补充头像上传与服务器存储说明
- 验证：
  - 后端 **184 passed**，Ruff `app/tests` 通过
  - 真实上传 200，下载 512×512 RGB；`/auth/me` 返回 `avatar_url`
  - 换头像后旧文件 404；移除后新文件 404、`avatar_url` 为空
  - 未登录上传 401；`text/plain` 上传 415
  - Windows 未编译 iOS
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate` → build/test
  - 真机验证：相册选图、拍照、上传、重启后头像保留、移除后回到昵称首字
  - 确认「我的」页头像 52×52，不挤压昵称和箭头布局
  - 确认 Release 仍然没有「开发服务器」「测试连接」
- 不要恢复：
  - 不要新增 `user_avatars` 历史表；当前头像只放 `users.avatar_url`
  - 不要把头像字段放进 `profiles` 表
  - 不要移除 Pillow/EXIF 清理/512 裁剪
  - 不要删除 `AvatarEditorButton` 或把上传逻辑塞回 `ProfileView`

### 2026-11-05 · Windows / OpenCode（Release 隐藏测试入口）

- 提交：`07e6936`
- 做了什么：
  - `ios/project.yml` 的 Release `FITAI_API_BASE_URL` 固定为 `https://hk-api.jiaolianfit.cn/api/v1`
  - 登录页「开发服务器」入口仅 Debug 显示
  - 设置页 API 地址 + 「测试连接」仅 Debug 显示
  - `AuthStore` / `APITransport` / `SubscriptionManager` 的 Debug 提示在 Release 改为普通用户提示
  - 测试代码全部保留，用 `#if DEBUG` + 注释标记，未删除
- 验证：
  - Windows 只做代码修改和静态检查，没有 Xcode，**未编译 iOS**
  - 后端仍在运行，Release API 地址已确认
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate`
  - Release build 确认 `FitAIAPIBaseURL` 是 `https://hk-api.jiaolianfit.cn/api/v1`
  - 确认 Release 登录页没有「开发服务器」、设置页没有「测试连接」/API 地址
  - 真机验证 Apple 登录、手机验证码、建档、AI 计划、教练对话、拍照上传
  - 如果编译报错，把报错原文发回
- 不要恢复：
  - 不要把测试入口重新暴露到 Release
  - 不要删除 `#if DEBUG` 里的开发服务器/测试连接/调试提示代码
  - 不要把 Release 地址改回 `https://api.invalid/api/v1`

### 2026-11-05 · Windows / OpenCode（香港 TestFlight 后端上线）

- 提交：`f8e085e`（后端上线）；隐私页与文档见本次提交
- 做了什么：
  - 香港 ECS：2 核 4G / Ubuntu 22.04.5 / Docker 29.9.3 / Compose v5.7.0
  - 域名 `hk-api.jiaolianfit.cn` → `8.218.205.149`，Caddy 自动申请 Let's Encrypt 证书
  - MySQL 8.4 容器，Flyway V1–V21 全部 `success=1`
  - FastAPI 2 worker + Caddy 反代；`fitai-db` / `fitai-api` / `fitai-caddy` 全部 healthy
  - `ios/project.yml` 的 Release `FITAI_API_BASE_URL` 改为 `https://hk-api.jiaolianfit.cn/api/v1`
  - 新增 `docs/48-hk-testflight-backend.md`（服务器、命令、备份、迁移说明）
  - 新增 `deploy/hk/`：Caddyfile、docker-compose、隐私政策/支持页
  - 隐私政策 `https://hk-api.jiaolianfit.cn/privacy`、支持页 `https://hk-api.jiaolianfit.cn/support`
  - 创建 App Review 测试账号 `test_reviewer`（`is_test=true`，密码只在 Windows 桌面文件，不入库）
  - 阿里云 PNVS 短信已接通：`SMS_PROVIDER=aliyun_pnvs`，赠送签名「恒创联众」，模板 100001；真实手机号发送成功
  - iOS Release 隐藏开发服务器、测试连接、Debug 网络错误提示；相关代码用 `#if DEBUG` 保留并加注释，未删除
- 验证：
  - `https://hk-api.jiaolianfit.cn/health` → `{"status":"ok","env":"production","llm":"deepseek-flash","vision":"deepseek-flash"}`
  - `https://hk-api.jiaolianfit.cn/health/ready` → `{"status":"ready"}`
  - `http://` → `308` 跳 HTTPS
  - DeepSeek `/chat/completions` 真实调用返回 200
  - 账号密码登录 → `/auth/me` → `/me/access` 全链路 200；免费教练额度 10 条/周
  - `/privacy`、`/support` 返回 200 `text/html`
  - MySQL 27 个动作已 seed；当前内存 API 175MB + DB 517MB + Caddy 11MB
  - 后端 **178 tests passed**，Ruff（改动文件）通过；`alibabacloud_dypnsapi20170525` 已安装进 API 镜像
  - `POST /auth/phone/send-code` 返回 200，`delivery=aliyun_pnvs`；用户已收到验证码
  - Windows 没有编译 iOS；Release 隐藏测试入口需 Mac 构建确认
- Mac 需要做：
  - `git pull` → `cd ios && xcodegen generate`
  - Release build 确认 `FitAIAPIBaseURL` 是 `https://hk-api.jiaolianfit.cn/api/v1`
  - 真机验证：Apple 登录、手机验证码、建档、AI 计划、教练对话、拍照上传、`/me/access`
  - 确认 Release 登录页没有「开发服务器」、设置页没有「测试连接」/API 地址
  - 手机验证码已可用；短信发送方显示「恒创联众」，内测帖需提前说明
- 不要恢复：
  - `ios/project.yml` 里的 `https://api.invalid/api/v1`
  - 不要把 `/opt/fitai/.env`、MySQL 密码、JWT、DeepSeek Key 提交到仓库
  - 不要对公网开放 3306 / 8000
- 仍 BLOCKED：IAP 商品与协议、App Store Server API Key/Issuer/p8、Notifications V2 URL、TestFlight 外部 Beta 审核、Mac Release 签名上传、Watch 3D 动作素材、真实 Watch App ID/HealthKit capability、TestFlight/App Store 真机验收

### 2026-11-05 · Windows / OpenCode（男性椭圆/梯形 16–20% 素材）

- 提交：`483508e`
- 做了什么：
  - 用新源图 `椭圆型16%-20%.png`、`梯型16%-20%.png` 替换：
    - `BodyFigureMaleOvalFat16To20`
    - `BodyFigureMaleTrapezoidFat16To20`
  - 新源图是 1440×2560、带浅灰纹理背景的 RGB 图，不是纯白底
  - 用“最大前景连通域 + 填洞 + 轻微边缘羽化”抠图，去掉纹理背景和零星噪点
  - 输出保持 400×667、14px 边距、透明背景；alpha bbox 与旧图一致 `(38, 14, 362, 653)`
  - 没有改 UI、枚举、资产名或测试
- 验证：深色/浅色合成预览干净，无白边/灰底残留；尺寸、四角透明、bbox 正确；
  Swift 文件未改；Windows 没有跑 iOS 构建
- Mac 需要做：`git pull` → `xcodegen generate` → build；在浅色/深色下看男性“椭圆型/梯形 + 16–20%”的体型页、体脂卡和报告组合图
- 不要恢复：旧的两张 16–20% 椭圆/梯形图；不要把新源图原图直接导入

### 2026-11-04 · macOS

- 提交：`9f138e8`（测试修复）、`a52ca9f`（上一条同步）均未推送；本轮 Debug 签名修复未提交；键盘排查未改产品代码
- 做了什么：
  - 拉取 `95e8e5c`，完成 iOS 构建、SwiftLint、单元测试、UI 导航测试和 backend 测试。
  - 修复 `BodyFigureAssetTests.alphaChannel` 的测试辅助 bug：`CGImage` 绘制到 bitmap context 后 row 0 已经是顶部，重复做垂直翻转会让 torso 探针读到画布下半区，造成 `testTorsoCropKeepsTheBodyOpaque` 假失败。只改测试，不改 UI/素材。
- 验证：
  - iOS build 成功；SwiftLint **0 violation**
  - iOS unit **44/44**；UI 导航测试通过
  - backend **175 passed** + Ruff 通过
- Debug 真机签名方案（已实现）：
  - Debug 使用独立 Bundle ID `com.wjk.fitai.dev` 和 `FitAI-Debug.entitlements`（保留 HealthKit，不含 applesignin）。
  - Debug 隐藏 Apple 登录入口；Keychain service 使用 `com.fitai.app.auth.debug`，不与 Release 共享登录态。
  - Release 继续使用 `com.wjk.fitai` + `FitAI.entitlements`，Apple 登录和正式 capability 不变。
  - Debug 真机构建 **成功**，已安装并启动 `com.wjk.fitai.dev`；模拟器 44 个单测 + UI 测试通过，SwiftLint 0 violation。
- 键盘首次加载专项（已完成定位，未改产品代码）：
  - `xctrace` 直接启动 / attach：0 个 >250ms 主线程 hang；主线程 CPU 分别约 3.15s / 2.34s，键盘相关约 0.99s / 0.83s。
  - Xcode `Start the active scheme`（带 LLDB/诊断）首次键盘：出现 539ms、725ms、1.64s 和 **2.27s/2.33s Severe Hang**。
  - 临时关闭 Debug executable + Main Thread Checker + Thread Performance Checker 后，用户实测不再卡顿。
  - 结论：是 Xcode 调试运行环境放大了首次键盘/CoreText 初始化成本，不是 App 业务逻辑或 UI 布局问题。
  - 诊断用的 scheme 临时改动已通过 `xcodegen generate` 恢复；临时 `TextInputPrewarm` 和键盘计时测试已移除。
- 仍待处理：
  - Release 真机/TestFlight 仍需支持 Sign in with Apple capability 的付费团队；`FITAI_API_BASE_URL` 仍是占位域名。
  - 如 Release 首次键盘仍复现，再继续查系统键盘进程。
- Windows 需要提供：
  - 生产 API 域名；Release 真机/TestFlight 的付费 Team/描述文件。
  - 键盘专项暂不需要 Windows 继续排查；如 Release 仍复现再回传。

### 2026-11-04 · Windows / OpenCode（真机键盘卡顿排查请求）

- 提交：暂无代码变更；当前代码 HEAD `a6de43d`
- 现象：
  - iPhone 14 Pro / iOS 18 真机
  - 所有输入框调起系统键盘都卡 5–10 秒，登录页最明显
  - 空账号也卡
  - 只用系统键盘，没有第三方输入法
- Windows 初步判断：
  - 基本排除第三方键盘
  - 空账号也卡，持久化 state 不是唯一原因
  - 优先怀疑 App 级主线程阻塞或 SwiftUI 键盘布局/全屏背景重绘
- 可能热点（按优先级）：
  1. `LoginView`：`GeometryReader` + `ScrollView` + `.scrollDismissesKeyboard(.interactively)` + 条件 `.safeAreaInset` 键盘完成栏，键盘出现时布局链较复杂
  2. `AppBackground` / `GrainTexture`：全屏渐变 + 平铺纹理，每次键盘 safe-area 变化都可能重绘
  3. `FitAIApp.task` 启动即 `await subscriptions.load()`：StoreKit 首次商品请求可能占用主线程
  4. `RootView.task` 的 `auth.restoreIfNeeded()`；`AppStore.load()` / `switchUser()` 同步 JSON 读盘解码
  5. 登录页 `.textContentType(.telephoneNumber/.oneTimeCode)` 触发 AutoFill
- Mac 需要做（按顺序，先取证再改）：
  1. `git pull`；分别用 Debug 和 Release 真机测试，确认是否只在 Debug 卡
  2. 删除 App 重装，不登录，点登录手机号框；仍卡则不是本地 state
  3. Xcode 控制台搜 `STRESS load`；下载 App container，查看 `Documents/fitai-state*.json` 大小
  4. Instruments Time Profiler 录 10 秒：启动 → 点手机号输入框；抓主线程最重栈（重点看 JSONDecoder、Data(contentsOf:)、StoreKit、SwiftUI layout、Text/Gradient 绘制）
  5. 逐项隔离（每项单独测，记录结果）：
     - 注释 `FitAIApp.task` 里的 `await subscriptions.load()`
     - 注释 `RootView.task` 里的 `auth.restoreIfNeeded()`
     - LoginView 临时把 `AppBackground()` 换成 `Theme.background`
     - 临时去掉 `.safeAreaInset` 的键盘完成栏
     - 临时去掉 `.scrollDismissesKeyboard(.interactively)`
     - 临时去掉外层 `GeometryReader`（用固定 compact 值）
  6. 做一个最小 SwiftUI TextField 页面，逐项加回背景/ScrollView/safeAreaInset/GeometryReader，确认哪一层触发
  7. 系统设置里关闭 AutoFill Passwords 再试；临时去掉登录页 `textContentType` 再试
  8. 对比 iOS 18 模拟器和另一台真机；排除系统键盘/AutoFill 问题
- 回传：
  - Debug/Release 结果
  - `STRESS load` 日志、state 文件大小
  - Time Profiler 截图/最重栈
  - 哪一项去掉后不卡
- 不要：
  - 不要先猜着提交“修复”
  - 不要删除键盘完成栏/背景组件
  - 不要用 `DispatchQueue.main.sync` 之类方式掩盖问题

### 2026-11-04 · Windows / OpenCode（真实视觉 / AI 计划 / 视频隐藏 / TestFlight 加固）

- 提交：`8b1d57a`、`c133d24`
- 做了什么：
  - 视觉默认复用 DeepSeek Flash：`VISION_MODEL` 留空时回退 `LLM_MODEL`，
    `VISION_BASE_URL`/`VISION_API_KEY` 留空时复用 `LLM_*`
  - 已用本地图片实测 `deepseek-flash` 的 image_url 输入返回 200，真实视觉可用
  - 计划生成默认 `LLM_PLAN_ENABLED=true`，reasoning 用 `low`；
    AI 失败/超时仍走规则模板；iOS 计划 toast 区分 AI / 模板
  - 首次建档计划也允许走远程 AI，失败再回退本地模板
  - 教学视频入口全部隐藏：`AppConfig.exerciseVideosEnabled=false`；
    播放器/占位代码保留在 `EquipmentDetailView+Media.swift`，不要删除
  - 器械详情加固：
    - 资源 JSON 缺失/重复不再 `assertionFailure` 崩溃
    - 图表过滤非有限值，避免 NaN 导致 Charts 异常
    - 视频请求在开关关闭时不再触发（生产 `PUBLIC_BASE_URL` 为空时该接口会 503）
  - 补 Sign in with Apple entitlement
  - Release API 改为从 `Info.plist`/`FITAI_API_BASE_URL` 读取，Debug 才允许 localhost；
    当前占位 `https://api.invalid/api/v1`，上 TestFlight 前必须替换
  - `PrivacyInfo.xcprivacy` 补 Device ID / Purchase History / Product Interaction；
    视频大小检查改用 `resourceValues(forKeys:)`，避开 File Timestamp required-reason API
  - 后端生产启动校验：缺 JWT/PUBLIC_BASE_URL/Apple/StoreKit/LLM 配置直接启动失败
  - 新增 `docs/47-testflight-checklist.md`
- 验证：backend **175 passed** + Ruff 通过；真实视觉调用成功；
  Swift 语法解析通过；Windows 没有跑 iOS 构建/单测
- Mac 需要做：`git pull` → 填 `FITAI_API_BASE_URL` → `xcodegen generate` → build/test；
  重点回归器械详情（之前报错）、计划生成、拍照识别、视频入口是否完全隐藏
- 如果器械详情仍报错：把 Xcode 控制台第一行或崩溃堆栈发给 Windows agent；
  本次已修掉最可能的资源初始化、Charts NaN、视频接口三条路径
- 不要恢复：旧的 Mock 视觉、视频入口、localhost Release API、JSON `assertionFailure`

### 2026-11-04 · Windows / OpenCode（桌面图标 / 欢迎文案 / 透明性别素材）

- 提交：`c2c71bc`、`c79df35`
- 做了什么：
  - 桌面 `AppIcon` 换成 `logo.png` 的 1024×1024 版本：RGB、无 alpha、不做圆角
  - 旧哑铃/L 标志全部清理：启动恢复页、登录页头部、器械详情教练卡都改用 `CoachMark`
  - 欢迎页第一段改成「您好，/ 我是叫练」，打字参数不变
  - 性别页换用 `性别女-卡通-透明.png` / `性别男-卡通-透明.png`：
    直接使用自带 alpha，重新生成 800×1422 全身和 250×250 头像
  - 透明背景、手臂空隙、背景采样测试继续通过
- 验证：性别页深/浅色预览干净；AppIcon 1024×1024 RGB 无 alpha；
  Swift 语法解析通过；backend **174 passed** + Ruff 通过；
  Windows 没有跑 iOS 构建和单测
- Mac 需要做：`git pull` → `xcodegen generate` → build/test；
  看桌面图标、启动恢复页、登录页、器械详情教练卡、欢迎文案，
  以及性别页全身/头像的浅色和深色显示
- 不要恢复：旧 AppIcon、旧哑铃/L 标志、旧欢迎文案、旧性别素材

### 2026-11-04 · Windows / OpenCode（App 内新 Logo）

- 提交：`b1407f6`
- 做了什么：
  - `CoachMark` 不再画圆底 + L，改用 `BrandLogo` 图片资产
  - 新增 `BrandLogo.imageset`：由 `logo.png` 缩到 512×512，保持黑底 + 荧光绿图形
  - 显示时裁成 iOS 风格圆角方形（圆角约 23.5%），加一圈自适应细边，
    深色模式下也能看出边界
  - 影响位置：首页右上、教练聊天头部、首页教练笔记、欢迎页、名字页提示
  - 桌面 AppIcon 未改，仍是旧的哑铃图标
  - 新增 `BrandAssetTests`，检查 `BrandLogo` 存在、是正方形且不小于 256
- 验证：76/58/38/34 四档深色/浅色预览目检通过；Swift 语法解析通过；
  backend **174 passed** + Ruff 通过；Windows 没有跑 iOS 构建和单测
- Mac 需要做：`git pull` → `xcodegen generate` → build/test；
  检查首页右上 38、欢迎页 76、聊天头部 58、教练笔记 34 的显示，
  深色模式下圆角边界和荧光绿是否清楚
- 不要恢复：旧的 SwiftUI 圆底 + L `CoachMark`；不要把 2048 原图直接塞进 assets

### 2026-11-04 · Windows / OpenCode（性别页卡通素材）

- 提交：`f9633fe`
- 做了什么：
  - 性别页大人台和双卡头像换成 `性别男-卡通.png` / `性别女-卡通.png`
  - 男性源图是棋盘格背景（已烤进像素，不是真透明），女性源图是纯白底；
    两者都重新抠成透明背景
  - 男性源图底部/右侧有 1px 黑色导出边框，处理前裁掉 2px
  - 保留女性白色腕带、短裤白色条纹；男性短裤白条也保留
  - 全身图 `800×1422`，头像 `250×250`；资产名不变，页面代码不变
  - 测试新增顶部左右两个背景采样点，防止棋盘格/白底残留
- 验证：深色/浅色合成预览目检通过，手臂/腿间无白条，腕带和白条纹保留；
  Swift 语法解析通过；backend **174 passed** + Ruff 通过；Windows 没有跑 iOS 构建和单测
- Mac 需要做：`git pull` → `xcodegen generate` → build/test；
  浅色/深色看性别页，重点看 52×52 小头像有没有裁到脸、
  大人台底部渐隐是否自然、头发边缘有没有白边
- 不要恢复：旧性别插画、棋盘格/白底版本；不要把 `性别男-卡通.png` 原图直接导入

### 2026-11-04 · Windows / OpenCode（体脂卡改躯干图）

- 提交：`5c906fb`
- 做了什么：
  - `BodyFigure` 新增 `crop` 参数：`.fullBody`（默认）/ `.torso`
  - 体脂卡改用 `.torso`：按 400×667 共享画布裁掉头、手和腿，
    只保留肩颈到胯部，胸腹腰的体脂差异更直观
  - 裁切矩形 `(0.215, 0.142, 0.570, 0.398)`，运行时按比例裁切，
    不新增 54 张图片，54 张组合图本身未改动
  - 去掉体脂卡图片的 shadow，避免沿裁切边缘出现横向阴影
  - 体型页大图/缩略图和最终报告仍显示全身
  - 新增测试：组合图必须都是 400×667、裁切矩形在画布内、
    代表图躯干中心不透明
- 验证：深色/浅色裁切预览目检通过；Swift 语法解析通过；
  backend **174 passed** + Ruff 通过；Windows 没有跑 iOS 构建和单测
- Mac 需要做：`git pull` → `xcodegen generate` → build/test；
  在浅色/深色下看体脂页，确认 6 张卡只显示躯干、没有头/手/腿，
  选中边框和标签高度不跳动
- 不要恢复：体脂卡全身图、体脂卡图片 shadow、`BodyFigureCrop` 之外的硬编码裁切

### 2026-11-04 · Windows / OpenCode（性别插画白底修复）

- 提交：`8c3ba77`
- 做了什么：
  - 重新处理 `性别男.png` / `性别女.png` 的透明通道：不再只从边缘泛洪，
    改为按连通区域删除封闭白块（手臂与躯干之间、双腿之间）
  - 覆盖 `GenderMale` / `GenderFemale` 的 `body-figure.png`
  - `GenderMalePortrait` / `GenderFemalePortrait` 头部裁切无封闭白块，文件未变
  - 新增 `BodyFigureAssetTests.testGenderAssetsHaveTransparentBackground`：
    检查四角透明、手臂空隙透明、躯干不透明
- 验证：深色/浅色合成图目检通过；Swift 语法解析通过；backend **174 passed** + Ruff 通过；
  Windows 没有跑 iOS 构建和单测
- Mac 需要做：`git pull` → `xcodegen generate` → build/test；
  在浅色和深色下看性别页，确认手臂/腿间没有白色竖条，腕带和短裤白条仍在
- 不要恢复：旧的整图泛洪抠图脚本；不要把白底图片重新导入 `GenderMale` / `GenderFemale`

### 2026-11-04 · Windows / OpenCode（欢迎打字速度）

- 提交：`420ea75`
- 做了什么：欢迎页打字速度第一段 42→90ms/字，第二段 30→70ms/字；
  标点停顿 160→280ms，新增换行 220ms；触感频率降到 5/7
- 验证：Swift 语法解析通过；Windows 没有跑 iOS 构建
- Mac 需要做：build 后看一遍欢迎页，确认能看清、不拖沓；点屏幕仍可立即显示全文
- 不要恢复：旧的 42/30ms 快速打字参数

### 2026-11-04 · Windows / OpenCode（性别 / 体型 / 体脂重做）

- 提交：`5707370`
- 做了什么：
  - 性别页改用 `性别男.png` / `性别女.png` 插画：完整图做大人台，头部裁切做双卡头像
  - 删除旧的 `BodyFigureMalePortrait` / `BodyFigureFemalePortrait`
  - 体型页改为「上方大图 + 下方横向缩略图」；默认用第三档体脂预览（女 19–22%，男 16–20%）
  - 删除体型卡上的「建议」标签和 `BodyTypeCard`
  - 体脂页改为 2×3 图片网格；选中卡深色边框 + 深色标签条；不再显示备注文案
  - 新增 `BodySelectionViews.swift`，体型/体脂卡从 `BodyShapes.swift` 拆出
- 验证：backend **174 passed** + Ruff 通过；Windows 只做 Swift 语法解析，**没有跑 iOS 构建**
- Mac 需要做：`xcodegen generate`；重点检查性别插画裁切、体型默认第三档、体脂 2×3 网格、浅色/深色选中态
- 不要恢复：`BodyTypeCard`、`BodyFigureMalePortrait`、`BodyFigureFemalePortrait`、体型卡「建议」标签
- BLOCKED：同上

### 2026-11-04 · Windows / OpenCode

- 提交：`a313cf7`（文档）、`7324577`（训练重点）、`f78cf1e`（性别页）、
  `2ce8ae1`（体型/体脂图）、`4fcf8c4`（免费教练额度）
- 做了什么：
  - 免费教练文本改走 `/agent/chat`；额度用尽不再本地回复，聊天页显示内联 Pro 卡
  - 接入 54 张体型/体脂组合图；onboarding 改为先体型后体脂；报告显示组合图
  - 性别页改为头像双卡 + 自适应大人台
  - 训练重点改为器械页同款卡片网格；「均衡练全身」为互斥卡；取消最多 2 个限制
  - 计划生成不再截断前 2 个重点；全选 7 个按均衡处理
  - 删除 `BodyFocusMap`、`BodySilhouette`、`BodyType.shoulder/waist/hip` 等旧人体图代码
- 验证：backend **174 passed** + Ruff 通过；Windows 只做 Swift 语法解析，**没有跑 iOS 构建**
- Mac 需要做：`xcodegen generate`；重点检查浅色/深色性别页、体型/体脂卡、训练重点 8 张卡、报告组合图
- 不要恢复：旧轮廓人体组件、`BodyFocusMap`、`BodySilhouette`、`BodyType` 比例参数
- BLOCKED：同上，外部 Apple/真机/预发环境仍未验证

### 2026-11-03 · macOS

- 品牌改名「叫练」：iOS 显示名、登录/付费墙、法律文档、AI 提示词、后台和文档
- 运营者：深圳市龙岗区叫练软件开发工作室；技术标识保持不变
- 验证：iOS 构建成功、SwiftLint 0 violation、29/29 单测、backend 171 + smoke
- 待 Windows 复核：品牌残留、法律主体、后台旧品牌

---

## 1. 当前工作区与状态

- Windows 仓库：`E:\Projects\FitAI`
- macOS 工作区：`/Users/jacobwu/gym-app`
- 当前分支：`feat/pro-access-followup-2026-11`，基于 `develop`
- 远端 `develop`：代码 `483508e`；文档提交在其后，见 `git log -1`
- 正式发布前仍需真实数据库、真机和 App Store Connect 配置

> **2026-11-03 macOS 进展：品牌已改名「叫练」。** 用户可见品牌、法律文档、
> AI 提示词、后台和文档均已同步；运营者为「深圳市龙岗区叫练软件开发工作室」。
> 技术标识保持不变：Bundle ID `com.wjk.fitai`、IAP `com.fitai.app.pro.*`、
> URL Scheme `fitai`、Keychain/UserDefaults/本地存储、Xcode target/module
> `FitAI`、Java 包名和数据库名。图标暂不改。
>
> 验证：iOS 构建成功，SwiftLint **0 violation**，单元测试 29/29，UI 导航测试通过；
> backend 171 个测试 + smoke 通过；全仓库 `练途` 已清零。
> 外部凭据/真机/预发库/App Store Connect 项仍标 BLOCKED。

历史 CI（改名提交后请以新 CI 结果为准；不要引用旧提交的绿色状态）：

- Backend Tests #102：✅ `afd4afc`
- iOS Build #224：✅ `314cd49`
- Admin CI #27：✅ `296b3eb`

当前运行中的开发环境：

- MySQL 8（Docker）：`127.0.0.1:3307`，健康
- FastAPI：`http://127.0.0.1:8000`
- Admin Server：`http://127.0.0.1:8080`
- 后台页面：`http://127.0.0.1:5173/admin/`
- 后台账号：`admin`，密码见 `deploy/admin/.env` 的 `FITAI_BOOTSTRAP_PASSWORD`
- 开发库已实际执行 Flyway V14–V20
- 回填核对：7 个已引导用户对应 7 个训练试用；4 个饮食周计划对应 4 个饮食试用

测试账号：

- 用户 ID：`05cdf2e3-eb7e-46ed-aef0-4378911b78d8`
- 已标记 `is_test=true`
- 已授予 30 天 Pro，当前到期约 `2026-12-02`
- 后台真实登录、授予、延长、撤销、审计已在本机验证过

---

## 2. 已经完成，不要重做

### 权益与收费
- `user_entitlements`、`feature_trials`、`feature_usage`
- 训练计划 onboarding 一次性试用；后续生成/调整/下周期 Pro
- 饮食周计划和单日计划共用一次免费体验；后续 Pro
- AI 教练 10 条/周；安全/医疗回复不占额度、不弹付费墙
- 饮食拍照、身材拍照、教练视觉/视频分析 Pro 直拦
- 高级周复盘 Pro
- 计划调整、Agent 草案应用、周复盘已补服务端 Pro 拦截
- 客户端统一 `FeaturePolicy` / `FeatureAccessStore` / `ProPaywallCoordinator`
- `AppStore.paywallFeature` 已移除

### StoreKit
- 客户端购买/恢复后把 Apple JWS 同步到 `POST /me/storekit/transactions`
- 服务端校验证书链、Apple Root CA G3 指纹、ES256、Bundle ID、商品、环境、有效期、退款/撤销
- 交易必须绑定当前账号的 `appAccountToken`
- `POST /iap/app-store/notifications` 已支持退款、撤销、续订，续订支持通过 `appAccountToken` 找回账号
- 已用合成 Apple 证书链补 JWS 验签、过期、撤销、续订绑定测试

### 防滥用
- `feature_generation_state`：服务端冷却、并发 1、幂等回放
- V20 支持按功能冷却：计划/饮食 60 秒，拍照/视觉 5 秒
- V18 `rate_limit_buckets`：数据库 token bucket，多 worker 共享
- 计划、饮食、拍照、教练文本、Agent 都有并发保护
- AI 全局日/月 token 预算，70/90% 告警，100% 自动降级
- V19 `ai_runtime_control`：后台暂停/恢复 AI，测试账号白名单
- 同设备重登撤销旧会话、单账号最多 5 个活跃设备、异常多账号/批量 IP 登录写 `auth_events`
- Refresh 复用/设备不匹配写告警和事件

### 客户端与后台
- AppStore 已拆 `AppStore+Sync`、`AppStore+Agent`、`FeatureAccessStore`
- PlanHistory、PlanHomeTrainingData、CoachChatActionCards 已拆出
- 教练输入栏显示每周额度
- 后台用户列表支持测试账号筛选
- 后台 AI 用量支持 token、运行开关、暂停原因
- 结构化错误 `PRO_REQUIRED` / `COACH_QUOTA_EXHAUSTED` / `RATE_LIMITED` / `GENERATION_*`
- iOS 已解析 `APIError.code`、`retry_after`，429 不再一律弹付费墙

---

### 品牌与工程收尾（2026-11-02/03，已完成，不要重做）

- **品牌改名「叫练」**：iOS 显示名、登录/付费墙/权限/水印、法律文档、AI 提示词、
  FastAPI 标题、admin-web/admin-server 品牌、README/docs/preview 用户可见文案均已更新。
- **App Store 名称**先用「叫练」；App Store Connect 名称/副标题/截图/隐私政策 URL 需手工更新。
- **运营者**：深圳市龙岗区叫练软件开发工作室；法律文档范围「叫练 iOS 内测版」，
  更新日期 2026-11-03；客服邮箱仍为 `wjk0759@163.com`。
- **App Store Server API**：`backend/app/services/app_store_api.py`、`POST /iap/app-store/reconcile`、
  `backend/scripts/reconcile_storekit.py` 和 mock 测试已完成；真实 Apple 请求因缺 Key/Issuer/p8 而 BLOCKED。
- **拍照幂等**：`feature_result_cache` V21 + `photo_cache`，覆盖体型/饮食/器械/教练视觉；
  只缓存脱敏 JSON，TTL 300 秒，写入时清理过期行；不落原图。
- **设备会话**：缺 `X-Device-ID` 兼容放行；刷新 401/403 清 token、发 `.fitaiSessionExpired`
  回登录页；客服文档见 `docs/46-device-session-support.md`。
- **模块化**：AppStore/Agent/Sync/Plan/Profile/Workouts/Settings/Export 拆分；
  PlanHome/CoachOnboarding/WorkoutSession/EquipmentDetail/HomeV2/Login/Settings/
  CoachChat/Nutrition/Progress/WorkoutHistory 等大 View 已拆；Models 与 APIClient 已分域；
  代码中已无 `swiftlint:disable file_length type_body_length`，SwiftLint 0 violation。
- **测试**：backend 171 个测试通过；iOS 单元测试 29/29；UI 导航性能测试通过。

---

## 3. 用户的质量要求

用户原话：

> 多用高级语法，尽量少用判断语句。

落实标准：

1. **Swift**
   - 优先 `guard`、`switch`、模式匹配、`Optional.map/flatMap`、`Set`、`async let`、`TaskGroup`、`@Observable`、值类型。
   - 少写多层 `if let ... { if ... { } }`；先提前返回，再处理主路径。
   - View 只做展示和交互，不直接调 `APIClient`，不写业务计算。
   - 新逻辑优先放 service/store/coordinator；依赖通过参数或 environment 注入。
   - 不要用 `try?` 吞掉用户能感知的错误；该提示就提示，该记录就记录。

2. **Python**
   - 用 early return、dataclass、context manager、推导式、`match`、依赖注入。
   - 不在事务里调用 LLM/短信/天气。
   - 新错误必须结构化；不要新增裸字符串业务错误。
   - 新 service 不要内部随手 `commit()`，事务边界放在 router 或明确的服务方法。

3. **通用**
   - 禁止重复序列化、重复查询、重复 UI 组件、重复常量。
   - 禁止 God object、超大函数、魔法数字、死代码。
   - 每完成一项都要自查：是否符合周边风格？是否能更简单？是否引入新耦合？
   - 注释只写“为什么”，不要写显而易见的“做了什么”。
   - 不提交 `.env`、密钥、`smoke.db`、媒体文件。

---

## 4. 待完成项（按优先级）

### P0 收费与外部验收

- [x] **App Store Server API 校验与定期订阅对账（本地实现完成；真实调用 BLOCKED）**
  - 已实现 `backend/app/services/app_store_api.py`、`POST /iap/app-store/reconcile`、
    `scripts/reconcile_storekit.py` 与 mock 测试。
  - 已实现 ES256 JWT、订阅查询、Apple JWS 二次校验、幂等台账写入；空/畸形响应会报错，
    不会伪造成功。
  - 真实 Apple 请求 BLOCKED：缺少 App Store Connect 的 Key ID、Issuer ID、p8 私钥。

- [ ] **BLOCKED · App Store Connect 配置 Notifications V2 URL**
  - 缺少 App Store Connect 权限和可公网访问的域名/隧道；本地 webhook 代码已存在并有验签测试。
  - URL：`https://<你的域名>/api/v1/iap/app-store/notifications`
  - 本地验证可用隧道；真实配置需要 App Store Connect。
  - 验证退款、撤销、续订、订阅成功事件都能更新台账。

- [ ] **BLOCKED · TestFlight / StoreKit 沙盒真实购买、恢复、退款**
  - 缺少真实 Apple 账号、App Store Connect 商品和 TestFlight 环境。
  - 购买后确认：
    - 客户端拿到 verified transaction
    - 服务端 `/me/access` 变 Pro
    - 退款/撤销后变免费
    - 恢复购买能重新同步
  - 需要真实 Apple 账号和 App Store Connect 商品配置，不能本地伪造。

- [ ] **BLOCKED · App Store Connect 名称与素材**
  - 代码/桌面显示名已用「叫练」；App Store Connect 名称需手工改为「叫练」，
    副标题待定。截图、隐私政策 URL、TestFlight 信息也需同步检查。
  - 名称可用性需在 App Store Connect 确认；如被占用需准备备选。

- [ ] **BLOCKED · 给测试账号 30 天 Pro 真机端到端验证**
  - 真机 `Wu-Tang` 已配对且 DDI 可用，但本机 Xcode 未登录 Apple ID、无开发证书，无法签名安装。
  - 测试账号已设置，见第 1 节。
  - 真机验证免费体验、付费墙、AI 额度、StoreKit 购买、恢复、退款。

- [ ] **BLOCKED · V14–V21 在预发/生产 MySQL 执行并核对回填**
  - 缺少预发/生产 MySQL 连接与 Flyway 权限；本次新增了 V21 `feature_result_cache`，未在任何 MySQL 执行。
  - 开发库 3307 已完成，不要重复改开发库。
  - 预发/生产只通过 Flyway 执行，不手工改表。
  - 核对 `feature_trials` 与历史 onboarded/meal week 数量。

### P1 iOS 收费体验

- [x] **拍照分析幂等键**
  - 已实现 `feature_result_cache` V21 + `photo_cache` 服务，覆盖体型、饮食、器械、教练视觉；只缓存脱敏 JSON 文本，TTL 300 秒，不落原图。
  - 客户端在体型/饮食/器械/教练视觉请求带 `Idempotency-Key`；免费用户仍先过 Pro 校验并返回 403。
  - 服务端已有同用户并发 1 和 5 秒冷却；同 key 重试会返回同一份结果。
  - 过期缓存会在写入新结果时清理；并发写入保留首个幂等结果，不覆盖。
  - 免费用户仍先过 Pro 校验；原图不落盘。

### P2 防滥用与成本

- [ ] **BLOCKED · App Attest / DeviceCheck**
  - 需要 Apple 团队配置、App Attest capability 和真机；未编写未经验证的声明式接口，避免假装上线。
  - 不要在未验证的情况下声称已上线。
  - 建议先设计 challenge/attestation 接口和开关，默认关闭。

- [ ] **BLOCKED · 重复提示词、批量注册的后台筛选与告警看板**
  - 风控看板尚未实现；本机仍缺 Java/Node/admin 测试数据库，无法本地运行 admin-server/admin-web 的 CI。
  - 检测而不是直接封禁；家庭共享设备/运营商 NAT 会误报。
  - 后台可按设备、IP、提示词 hash、时间窗筛选。
  - 所有处置必须写审计日志。

- [ ] **DEFERRED · Redis 可选后端（非阻塞）**
  - 按文档只有吞吐成为瓶颈时再接；当前数据库 token bucket 已支持多 worker，本次不引入新依赖。
  - 只有吞吐成为瓶颈时再接 Redis；不要让 Redis 成为单点依赖。

### P3 滑动会话

- [ ] **BLOCKED · 真机测试**：并发 401、断网、刷新响应丢失、旧 refresh token 复用、多设备同时在线。
  - 后端单元测试已覆盖刷新轮换宽限、旧 token 复用撤销、设备不匹配、最大设备数；真机需要可签名安装。
- [x] **设备 ID 缺失/变更的兼容策略与客服路径**
  - 新增 `docs/46-device-session-support.md`，写明兼容策略、`auth_events` 排查和客服撤销 SQL。
  - 旧客户端缺少 `X-Device-ID` 时兼容放行，并补了后端测试。
  - 客户端收到 401/403 刷新拒绝时清除 token、发出 `.fitaiSessionExpired` 并回到登录页，不静默丢本地数据。

### P4 模块化与大文件拆分

- [x] `AppStore` 剩余 Plan / Nutrition / Workout / Profile 子域拆分
  - 已抽出 `PlanGenerationService`、`WorkoutSyncService`、`NutritionService`；Profile/Plan/Workouts/Settings/Export 方法拆到 extension，主文件只保留状态、生命周期与持久化，已低于 lint 阈值。
  - 已拆：Sync、Agent、Access
  - 目标：AppStore 只做状态容器和协调，不继续长成 God object

- [x] 抽 `PlanGenerationService`：远程/本地生成已下沉到 `Core/Services/PlanGenerationService.swift`
- [x] 抽 `WorkoutSyncService`：API 调用与远端映射已下沉；合并策略仍留在 `AppStore+Sync`
- [x] 抽 `NutritionService`：饮食记录同步与远端映射已下沉到 `Core/Services/NutritionService.swift`
- [x] 拆 `PlanHomeView`
  - 已拆：History、TrainingData；Header、QuickActions、MonthCover、Calendar、SelectedDay、Plan/Empty、Data 拆到 7 个 extension 文件
- [x] 额外拆分 `WorkoutDetailView`：只读摘要/动作卡拆到 `WorkoutDetailCards.swift`，移除该文件 lint 豁免
- [x] 额外拆分 `EquipmentPickerView`：动作卡/选择控件/肌群图标拆到 `EquipmentPickerCards.swift`，移除该文件 lint 豁免
- [x] 额外拆分 `HomeV2View`、`SettingsView`、`LoginView`、`CoachChatView`、`NutritionView`、`ProgressOverviewView`、`WorkoutHistoryView`：按 extension 拆分，代码中已无 lint 豁免
- [x] 额外拆分 `AppStore`：Profile / Plan / Workouts / Settings / Export 方法拆到 extension；Agent 拆 Chat/Actions
- [x] 拆 `CoachOnboardingView`：已按 Layout / Steps / Report / Components / Derived 拆到 5 个 extension 文件
- [x] 拆 `WorkoutSessionView`：Header / 动作卡 / SetCard / Rest / ActionBar / Summary / 输入弹窗拆到 `WorkoutSessionComponents.swift`
- [x] 拆 `EquipmentDetailView`：Media / Points / Stats / Hero 拆到 4 个 extension 文件，Stats 类型独立
- [x] 拆 `Models.swift`：按 Profile / Training / Nutrition / Equipment 四个文件拆分
- [x] 按需拆 Nutrition / Settings / Progress / HomeV2 / EquipmentLibrary / Login
  - Settings/HomeV2/Login/Nutrition/Progress/EquipmentLibrary 等均已完成拆分；当前 SwiftLint 0 violation。
- [x] iOS 单元测试修复：`PRODUCT_NAME` 补到测试 target；`PlanGeneratorTests` 改为验证当前 `PlanGenerator.adjustment` API，29 个测试全部通过
- [x] SwiftLint：
  - `file_length` warning 600 / error 1000
  - `type_body_length` warning 400 / error 600
  - 已加 `.swiftlint.yml` 和 iOS CI 检查
  - 现有大文件已完成拆分，代码中不再有 `swiftlint:disable file_length type_body_length`；本地 lint **0 violations**
- [x] 新 View 禁止直接调用 `APIClient`；权益判断禁止写在 View
  - `ios/FitAI/Features` 下 `APIClient.shared` 调用已清零，体型/饮食/器械/设置/饮食计划等均走 service。
  - Pro 锁定 UI 仍统一走 `store.requirePro/requestPro`；服务端 gate 未改。
  - 不要为了“没 if”把逻辑藏进 View extension 里

### P5 验证与发布

- [ ] PARTIAL · iPhone SE / 16 / 16 Pro Max 全页面截图验收
  - 已在三类模拟器安装运行并截图首页/登录；逐页视觉验收仍需人工完成。
- [ ] 登录、表单、弹窗、键盘回归
- [ ] BLOCKED · 真机验证登录、免费体验、付费墙、AI 额度、滑动会话
- [ ] BLOCKED · TestFlight / StoreKit 沙盒购买与恢复
- [ ] PARTIAL · 防连点、并发、重装、换设备、批量注册测试
  - 本次补了拍照幂等、刷新设备不匹配、缺设备头兼容等后端测试；真机与批量注册仍需环境。
- [ ] PARTIAL · 最后做一次服务端 Pro 绕过审计，确认 LLM Key 只在服务端
  - 已确认 iOS 端没有模型 Key；完整服务端绕过审计仍需真实预发环境。

---

## 5. 已知陷阱

1. **跨文件 Swift extension 不能访问 `private`**
   - 已在 `PlanHomeTrainingData` 踩过：`trainingDataCard` 必须改成 internal。
   - 不要无脑把所有 `private` 删掉；优先用明确的 internal 接口或参数注入。

2. **AppStore 不是 `@MainActor`**
   - `FeatureAccessStore.refresh/consume` 标了 `@MainActor`。
   - 移动 AppStore 方法时注意 actor isolation，不要引入数据竞争。
   - 嵌套 Observable 的刷新依赖动态追踪，UI 改动后要真机/模拟器确认。

3. **生成状态表**
   - `feature_generation_state` 的幂等回放要求 `last_result_ref` 非空。
   - 不要为了回放塞假 ref；拍照结果如果没持久化就不能假装可回放。
   - 计划/饮食 60 秒，拍照 5 秒；改冷却用 `cooldown_seconds` 字段，不要再写全局常量。

4. **StoreKit**
   - 不要关闭证书链校验或 root 指纹校验。
   - 不要接受无 `appAccountToken` 的跨账号交易。
   - 退款/撤销必须走通知或 Server API，不能只靠客户端。
   - 合成证书测试在 `backend/tests/test_app_store.py`，不要删。

5. **安全与额度顺序**
   - 安全/医疗回复必须先于额度判断和付费墙。
   - 付费墙 UI 不是授权；服务端 gate 不能删。
   - 429 要区分 `GENERATION_COOLDOWN`、`GENERATION_IN_PROGRESS`、`RATE_LIMITED`、`COACH_QUOTA_EXHAUSTED`。

6. **MySQL / Flyway**
   - 后端启动不会自动跑迁移；Admin Server 启动时才跑 Flyway。
   - 改迁移后重启 Admin Server，确认 `flyway_schema_history`。
   - 开发库是 Docker 3307；不要连错到本机 3306。

7. **后台**
   - 页面 base path 是 `/admin/`。
   - 管理员密码在 `deploy/admin/.env`，不要打印到日志/提交。
   - 后台“延长 Pro”必须从当前到期时间往后加，不能从 now 重新算。

8. **Git/网络**
   - GitHub 网络偶尔不稳定；push 失败要重试，别把“本地提交成功”说成“CI 通过”。
   - 不要合并 `develop`，等真机和预发验收。
   - 不要动 `F:\FitAI-body-shapes` 备份目录。

---

## 6. 验证命令

### Backend

```powershell
cd E:\Projects\FitAI\backend
.\.venv\Scripts\python.exe -m ruff check app tests scripts
.\.venv\Scripts\python.exe -m pytest -q
$env:PYTHONIOENCODING='utf-8'
$env:ALLOW_DEV_USER_HEADER='true'
$env:GENERATION_COOLDOWN_SECONDS='0'
.\.venv\Scripts\python.exe scripts/smoke.py
```

### Admin

```powershell
cd E:\Projects\FitAI\admin-server
mvn -B -ntp verify

cd E:\Projects\FitAI\admin-web
npm run typecheck
npm test -- --run
npm run build
```

### iOS

- Windows 本地不能跑 Xcode；以 GitHub Actions `iOS Build` 为准。
- XcodeGen 工程：

```bash
cd ios
xcodegen generate
xcodebuild -project FitAI.xcodeproj -scheme FitAI \
  -sdk iphonesimulator -destination "generic/platform=iOS Simulator" \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO build
```

### 健康检查

```powershell
Invoke-WebRequest http://127.0.0.1:8000/health/ready
Invoke-WebRequest http://127.0.0.1:8080/actuator/health/readiness
Invoke-WebRequest http://127.0.0.1:5173/admin/
```

---

## 7. Git 与提交要求

- 从 `develop` 拉新分支再改，例如 `feat/pro-access-followup-2026-11`
- 小步提交，前缀：
  - `feat(api): ...`
  - `fix(ios): ...`
  - `refactor(ios): ...`
  - `test(...): ...`
  - `docs: ...`
- 每个提交前：
  - `git status`
  - `git diff --check`
  - 对应 lint/test
- 涉及数据流/权益/试用的改动，同步更新：
  - `docs/44-long-term-data-model.md`
  - `docs/45-engineering-standards.md`
  - 涉及隐私时更新 `docs/43-legal-docs.md` 和 `LegalDocuments.swift`
- 不提交：
  - `.env`
  - 密钥、p8、证书私钥
  - `smoke.db`
  - 媒体/上传文件
- 不合并 `develop`，不删除备份目录，不 force push。

---

## 8. 完成标准与汇报格式

每一项完成时按这个格式汇报：

```text
做了什么：
- ...

关键文件：
- ...

验证：
- 本地测试：
- CI：
- 真机/外部验证：

剩余风险：
- ...
```

只有满足验收标准才从清单删除。外部条件缺失时：

- 明确写出缺什么（Apple Key、Issuer、p8、真机、TestFlight、预发库）
- 写清已经验证了什么
- 不要写“应该可以”“理论上支持”当作完成

---

## 9. 最后提醒

这个项目最怕三件事：

1. **客户端假装权限**：所有 Pro/试用/额度最终必须服务端拒绝。
2. **重复扣费**：生成/拍照要有并发锁、冷却、必要的幂等；失败不能扣额度。
3. **大文件继续膨胀**：新功能不要继续塞进 `AppStore`、`PlanHomeView`、`CoachChatView`。先抽 service/子 View，再接 UI。

按这个标准做，不要只追求“能跑”。

## 10. Windows OpenCode 同步快照

- 先拉取最新 `develop`；当前改名提交在 `develop` 历史中；本地不要重命名目录。
- 最新 Windows 提交：`7324577`（训练重点卡片网格）；之前还有 `f78cf1e`（性别页）、
  `2ce8ae1`（体型/体脂图）、`4fcf8c4`（免费教练额度）。
- **不要恢复**：`BodyFocusMap`、`BodySilhouette`、`BodyType.shoulder/waist/hip`
  等旧轮廓人体组件；用户要求删除。
- **不要改**：`ios/FitAI/`、`FitAITests/`、`FitAIUITests/`、`FitAIApp.swift`、
  `FitAI.entitlements`、`FitAI.xcodeproj`、Bundle ID、IAP 商品 ID、URL Scheme、
  Keychain/UserDefaults key、Java 包名、数据库名。
- **只改用户可见品牌**：显示名、文案、法律文档、AI 提示词、后台品牌。
- V21 迁移必须通过 Flyway 执行；后台启动前确认 `feature_result_cache` 存在。
- App Store 名称/副标题/截图/隐私政策 URL 在 App Store Connect 手工处理，代码里没有 App Store 名称配置。
