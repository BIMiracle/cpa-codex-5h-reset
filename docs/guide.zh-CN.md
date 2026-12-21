# CPA Codex 5h Reset · 详细使用指南

[返回中文首页](../README.md) | [English README](../README_EN.md)

CLIProxyAPI（CPA）原生动态库插件，支持 Windows、macOS 和 Linux。按每日计划为指定的 Codex 账号发送轻量请求；失败后查询该账号的**五小时限额重置时间**，等待重置后再尝试，并提供管理页面、手动唤醒和失败提醒。

> 插件不能强制重置上游额度。唤醒请求本身会消耗少量额度；“请求成功”与“额度已重置”是不同状态。

## 功能与重试规则

- 默认处理所有启用的 Codex **Plus** 凭据，也可选择账号。**Business Premium**、其他套餐和套餐未知的账号不参与定时、手动唤醒或重试；已有等待任务在检测到套餐不符合时取消。套餐从凭据元数据读取，不按账号名称推断。通过 `host.model.execute` 指定 `auth_id`，无需额外的下游唤醒 Key；不同账号独立执行，同一账号只有一个未完成任务。额度查询和额度路由独立于此唤醒限制。
- 默认模型 `gpt-6-luna`、推理档 `low`；可在页面更改。模型必须是当前 CPA 与该账号实际支持的名称，插件不会替换为其他模型。
- 默认时区 `Asia/Singapore`，每日 `05:00、10:01、15:02、20:03`。支持增删时点、逐项启停；全部停用后仍能手动唤醒。
- 失败后通过 CPA 读取对应凭据，并通过 `host.http.do` 请求官方 Codex usage 接口。唤醒重试只使用 **18000 秒**窗口，不将周限额当作五小时限额；同时解析 **604800 秒**周窗口，供额度路由和页面展示使用。
- 已知未来重置时间：等待到重置时刻；重置时间未知或已过去：失败后等待 **30 秒**。每次重试失败重新查询，新的未来重置时间优先。
- `max_retries: 3` 表示首次请求之外最多再试三次，总计最多四次。等待、额度查询不扣次数；每次实际模型请求扣一次。可设为 `0`（首次失败即结束），最大 `120`。查询到新时间不重置计数。
- 成功响应仍处于旧窗口时，会等待重置后继续请求，后续请求也计入同一任务的有限重试预算。成功但无法确认重置时间时标记“请求成功 · 重置未知”。
- 未完成任务、计数、额度快照和有限日志持久化；重启后继续任务，已完成任务不重跑。新计划与同账号未完成任务合并；重复手动请求返回 HTTP 409。

**例子：**15:02 首次失败，查到 15:15 重置，则在 15:15、15:15:30、15:16 依次重试（假设没有新的未来重置时间）。三次全部失败后停止并提醒。调度精度约一秒，实际响应耗时和 CPA 内部请求重试会影响完成时间；插件重试次数指对 CPA 的调用次数。

## 安装

需要支持原生插件 ABI 1、schema 6、管理资源和 `host.model.execute` / `host.auth.get` / `host.http.do` 的 CPA。Windows 本机已使用 **CPA 8.0.4（d33f63f8）**加载验证。其他 CPA 版本应先验证兼容性。

### 通过 CPA 插件商店安装

仓库：[BIMiracle/cpa-codex-5h-reset](https://github.com/BIMiracle/cpa-codex-5h-reset)。发布 Release 后，在 `http://localhost:8317/management.html` 的插件商店中添加自定义源：

```text
https://raw.githubusercontent.com/BIMiracle/cpa-codex-5h-reset/main/registry.json
```

在该源中安装 **Codex 五小时重置唤醒**，启用插件，然后打开插件菜单同名页面。若管理页面没有添加源入口，可将下面字段并入 CPA 配置：

```yaml
plugins:
  enabled: true
  store-sources:
    - https://raw.githubusercontent.com/BIMiracle/cpa-codex-5h-reset/main/registry.json
```

`registry.json` 和对应版本的 Release 必须先上传到同一仓库；只有源码还无法从商店下载安装。自定义源无需官方商店收录。

### 手动安装

从 Releases 下载与你的 **CPA 进程架构**相同的 ZIP 及 `checksums.txt`，核验 ZIP 的 SHA256。ZIP 根目录包含动态库和 LICENSE 文件。

| 平台 | 架构 | 动态库 | 放置目录（相对于 `plugins.dir`） |
|---|---|---|---|
| Windows | amd64 | `cpa-codex-5h-reset.dll` | `windows/amd64/` |
| macOS | amd64 / arm64 | `cpa-codex-5h-reset.dylib` | `darwin/amd64/` 或 `darwin/arm64/` |
| Linux | amd64 / arm64 | `cpa-codex-5h-reset.so` | `linux/amd64/` 或 `linux/arm64/` |

Linux 构建使用 glibc，amd64 以 Ubuntu 22.04、arm64 以 Ubuntu 24.04 为基线；Alpine/musl 需在目标环境重新编译。Windows ARM、Linux ARMv7 暂无预编译包。macOS Gatekeeper 阻止加载时，请按组织安全政策验证来源，不要盲目关闭系统保护。

Windows 可使用附带脚本校验和安装：

```powershell
.\scripts\install-windows.ps1 `
  -ReleaseZip "C:\Downloads\cpa-codex-5h-reset_0.2.0_windows_amd64.zip" `
  -ChecksumsFile "C:\Downloads\checksums.txt"
```

默认稳定根目录为当前用户 `$env:LOCALAPPDATA\CLIProxyAPI`，可通过 `-StableRoot` 修改。改变已有 `plugins.dir` 时，可用 `-ExistingPluginsDir` 显式指定旧插件目录，脚本保留其他插件文件。使用**运行 CPA 的同一个用户**安装，保证状态目录可写。

macOS/Linux：用 `shasum -a 256` / `sha256sum` 校验 ZIP，解压后将动态库放入上表目录；复制和解压不需要运行第三方安装脚本。重启 CPA 或使用其插件重新加载功能。

## 配置与管理页面

将以下配置**合并到现有** `plugins` 块，保留 `key-account-bind` 等其他插件的配置。路径替换为本机稳定目录的绝对路径。

```yaml
plugins:
  enabled: true
  dir: /absolute/stable/CLIProxyAPI/plugins
  configs:
    cpa-codex-5h-reset:
      enabled: true
      priority: 1
      model: gpt-6-luna
      reasoning_effort: low
      prompt: "Reply with OK."
      timezone: Asia/Singapore
      skip_cn_holidays: false
      one_time_rule: {mode: none}
      max_retries: 3
      auth_ids: [] # 空列表 = 所有启用的 Codex Plus 账号，包括以后新增的 Plus 账号
      desktop_notifications: false
      max_log_entries: 200
      state_file: /absolute/stable/CLIProxyAPI/state/cpa-codex-5h-reset.json
      schedules:
        - {id: morning, at: "05:00", enabled: true}
        - {id: midday, at: "10:01", enabled: true}
        - {id: afternoon, at: "15:02", enabled: true}
        - {id: evening, at: "20:03", enabled: true}
```

Windows 推荐路径形如 `C:/Users/<用户名>/AppData/Local/CLIProxyAPI/plugins`；可在 PowerShell 用 `Join-Path $env:LOCALAPPDATA 'CLIProxyAPI\plugins'` 得到当前用户路径。未显式指定 `state_file` 时，使用 Go `os.UserConfigDir()` 下的 `CLIProxyAPI/state/cpa-codex-5h-reset.json`；容器请显式配置持久卷路径。

安装后从 `management.html` 的插件菜单打开页面，或直接访问：

```text
http://localhost:8317/v0/resource/plugins/cpa-codex-5h-reset/ui
```

页面自动复用 CLI Proxy API 管理中心的当前登录会话，无需再次输入管理密钥；插件不另行保存密钥。主题实时跟随管理中心主题菜单。独立打开时可复用同源管理中心已记住的登录会话；未记住登录时请从管理中心插件菜单打开。页面可保存设置、全部或逐账号手动唤醒，并展示额度用量、重置时间、下次尝试与日志。打开页面、手动刷新和每分钟会独立查询五小时额度，无需先执行唤醒。保存时会重新读取并保留 CPA 管理的 `enabled`、`priority`、商店信息和其他字段。

- 修改模型后，后续尝试使用新设置；进行中的任务保留创建时的最大重试次数。
- 取消某个每日时点不取消已经排队的任务；禁用、删除或取消选择某凭据后，其未完成任务会被取消。
- 关闭插件会暂停任务；重新启用后继续。首次安装只从当前分钟开始调度，不补发之前错过的所有时点。
- 状态文件保留最近七天已完成任务和所有未完成任务；日志最多 `max_log_entries` 条。

### 时区、节假日与一次性日期规则

时区改为下拉选择，常用时区优先展示，默认 `Asia/Singapore`。全部日期、午夜边界、明天和下次计划均按所选时区解释。日历按月显示固定六周，周一在第一列、周日在最后一列；月初和月末补齐相邻月份日期并淡化显示，圆形标记表示今天。可切换上个月、本月和下个月，查看放假日、普通周末、补班日、数据来源与更新时间。排除日期仍只能在今天起未来 30 天内选择；切换月份保留未保存的起止日期，支持跨月选择。

勾选“法定节假日”（`skip_cn_holidays: true`）后，中国大陆放假日及普通周末不自动唤醒，明确的调休补班日仍正常执行。默认不勾选。“排除日期”和“明天唤醒”为互斥的一次性规则，选择后点击“保存设置”生效：

- **按默认规则**：`one_time_rule: {mode: none}`。
- **排除日期**：在今天起未来 30 天内选择一段区间，含首尾两天。例如 `one_time_rule: {mode: exclude, start_date: "2026-10-02", end_date: "2026-10-07"}`。
- **明天唤醒**：保存为明天的明确日期，例如 `one_time_rule: {mode: wake_tomorrow, start_date: "2026-10-03", end_date: "2026-10-03"}`。仅该日覆盖节假日和周末限制，继续使用原账号、模型及启用的每日时点，不改变插件总开关。

具体日期不因刷新、重启或保存其他设置而后移。规则到期自动失效，下次保存清除过期配置。进入禁止日期时，未完成的自动任务及其等待重试会结束并记录跳过原因；已发出的请求允许完成，不继续受禁止的自动重试。跳过不会弹出失败通知，恢复后不补发旧任务。手动“立即唤醒”及其重试始终绕过日期限制，但仍遵守插件总开关、账号选择和任务冲突规则。

### 节假日来源、缓存与手动导入

后台按顺序尝试以下年度数据，无需 API Key，也不会向这些服务发送管理密钥或账号凭据：

1. [提莫年度接口](https://timor.tech/api/holiday/)：`https://timor.tech/api/holiday/year/{year}/`。
2. [holiday-cn](https://github.com/NateScarlet/holiday-cn)：`https://raw.githubusercontent.com/NateScarlet/holiday-cn/master/{year}.json`。
3. jsDelivr 镜像：`https://cdn.jsdelivr.net/gh/NateScarlet/holiday-cn@master/{year}.json`。

每个请求最多等待 10 秒，来源错误、空数据、错误年份或无效记录会切换到下一来源。数据按完整日期处理；跨年日历加载涉及的年份，12 月也检查次年公告中的跨年安排。后台获取不阻塞调度与状态查询，成功数据每天刷新，全部失败后每 30 分钟重试；页面可手动发起刷新。

年度缓存与手动数据单独保存在 `state_file + ".holidays.json"`。全部来源失败时，有缓存显示“节假日数据获取异常，正在使用缓存”；无该年缓存时仅跳过普通周末，其余日期照常执行，并提示“节假日数据获取异常，可手动导入节假日数据”。降级期间无法识别没有缓存的调休补班日，一次性规则仍正常生效。运行环境可通过标准 `HTTP_PROXY` / `HTTPS_PROXY` 变量设置节假日联网代理。

上传完整年度 JSON 文件，支持上述提莫响应和 holiday-cn 原始文件，最大 2 MiB。点击“预览导入”查看年份、放假与补班天数，再点击“确认导入”保存。手动数据按年份优先使用，在线刷新不覆盖；可清除指定年的手动导入，恢复在线数据或缓存。导入、清除和刷新是独立操作，直接生效；文件校验或写入失败不替换原有数据。请保留原文件，以便必要时重新导入。

上传区的“查看 JSON 数据格式模板”提供示例与字段说明。JSON 使用 `year` 和 `days` 字段，每条日期包含 `date`（`YYYY-MM-DD`）、`name` 和布尔值 `isOffDay`：`true` 表示放假，`false` 表示调休补班。请补齐全年所有放假日与补班日，普通周末无需逐日列出。未成功预览时“确认导入”保持禁用；更换文件会清除已有预览，必须重新预览后再确认。

## 失败提醒

中途失败只更新状态，**重试全部失败后**弹出页面对话框。点击“开启网页通知”并允许权限后，会同时通过浏览器向 macOS、Windows 或支持的 Linux 桌面发送系统通知。通知按任务 ID 去重，刷新页面不会反复提醒同一个失败任务。

网页通知需要页面保持打开、浏览器支持 Notifications API、系统允许提醒；通常需要 HTTPS 或 localhost。关闭页面后后台任务继续，重新连接时显示尚未通知的失败。插件仅在浏览器本地存储保留已通知任务 ID；管理中心自身的“记住登录”设置决定是否保存登录凭据。

如需关闭网页后仍提醒，可启用 `desktop_notifications`：Windows 使用桌面消息框，macOS 使用 `osascript` 通知，Linux 使用 `notify-send`。运行 CPA 的用户需要可访问桌面；服务、SSH、Docker 或未登录会话可能没有桌面。默认关闭；同时启用两种通知渠道可能分别提醒一次。

## 管理 API

以下接口均由 CPA 验证管理密钥，前缀为 `/v0/management/plugins/cpa-codex-5h-reset`：

| 方法与路径 | 功能 |
|---|---|
| `GET /status` | 当前配置、凭据列表、任务、额度快照、下一有效计划、`effective_rule`、`holiday_status` 与状态文件错误 |
| `POST /run` | `{}` 唤醒全部所选 Plus 账号；`{"auth_id":"..."}` 唤醒指定 Plus 账号，返回 202；无符合条件账号时返回 400 |
| `GET /logs` | 有界、脱敏的任务记录 |
| `GET /account-quotas` | 查询当前 Codex 账号及额度，不创建唤醒任务；`known`、`used_percent`、`reset_at` 描述五小时窗口，`weekly` 描述周窗口。仅有周窗口时 `known` 为 false，`weekly` 仍有效 |
| `GET /holidays` | `days` 保留未来 30 天日期，`display_days` 提供上个月、本月和下个月的完整六周月历日期，另附年度来源、更新时间和异常状态；可用 `?timezone=Asia/Shanghai` 预览其他时区，按需发起后台获取 |
| `POST /holidays/refresh` | 强制发起后台刷新，返回 202；手动导入年份仍优先保留 |
| `POST /holidays/import` | `{"data": <年度JSON对象>, "preview": true}` 仅校验预览；`preview: false` 确认导入 |
| `POST /holidays/clear-import` | `{"year": 2026}` 清除该年的手动数据，并刷新在线数据 |
| `GET /config`、`PUT /config` | CPA 标准配置接口，保存时保留非本插件拥有的字段 |

同账号已有任务时返回 409；“全部唤醒”若包含忙碌账号则整体返回 409，可改用逐账号按钮。HTML/JS 资源本身公开，但不携带管理数据。令牌、管理密钥、原始错误和请求正文不会写入插件的状态或日志。

当前管理中心没有公开的插件会话桥接接口，因此插件使用同源 React 登录守卫的内存快照，并兼容管理中心的混淆存储格式。该适配已验证当前管理页面；管理中心升级后若改变登录实现，可能需要更新适配。鉴权仍由 CPA 管理 API 验证。

## 从旧 Window Keeper 迁移

1. 备份原配置与状态文件，停止 `cpa-codex-window-keeper`，避免新旧插件同时运行。
2. 安装新动态库，将配置键改为 `cpa-codex-5h-reset`。旧 `times` 数组仍可读取；在新页面保存时转为 `schedules`。
3. 删除 `retry_attempts`、`retry_initial_seconds`、`retry_max_seconds`、`max_delay_minutes`、`grace_seconds`、`notification_script`；明确设置 `max_retries: 3`。旧的 50 次退避配置不会自动继承。
4. 新配置的 `state_file` 可先指向旧文件。首次加载会将 schema 1 转为 schema 2，保留已完成和未完成任务，保留已发生的请求次数，新上限为首次请求加三次重试。超过新预算的旧任务结束为失败。
5. 验证手动唤醒与状态后，再禁用旧的 Windows `CPA Codex Wake A/B` 任务，以免重复唤醒。未启用 `quota_routing` 时，现有 `key-account-bind` 可继续使用；启用额度路由时应先将其 `bindings`、`unbound` 迁入本插件，再禁用旧调度器，详见 [README 的额度路由说明](../README.md#周额度与五小时额度调度v030)。旧专用唤醒 Key 可在切换验证后自行撤销。

更新 CPA 时保留稳定的插件目录、状态文件和 `config.yaml`。未来若原生插件 ABI 改变，需要重新构建验证，不能无条件保证兼容。电脑关机、睡眠或 CPA 未运行时无法准点发请求；插件不会代替操作系统启动或唤醒电脑。`scripts/setup-computer-wake.ps1` 仅为旧 Windows 环境的可选辅助脚本，不参与插件重试。

崩溃发生在请求已发出但结果未保存的瞬间时，无法知道上游是否已执行；恢复会保留已扣除的次数，在剩余预算内尝试。插件不承诺网络请求严格“恰好一次”。

## 构建与验证

安装 `go.mod` 指定的 Go 版本及目标平台 C 编译器：Windows 使用 MinGW-w64 GCC，macOS 使用 Xcode Command Line Tools，Linux 使用 GCC。

```sh
go test -race ./...
go vet ./...
node --test web/app.test.cjs
CGO_ENABLED=1 go build -trimpath -buildmode=c-shared -o cpa-codex-5h-reset.so .
python scripts/abi-smoke.py ./cpa-codex-5h-reset.so
```

Windows 在 PowerShell 设置 `$env:CGO_ENABLED='1'`、`$env:CC` 后构建 `.dll`；macOS 构建 `.dylib`。ABI 测试使用模拟凭据和回调，不访问真实账号。

GitHub Actions 为五个平台运行 Go 测试、竞态检查、静态检查、网页逻辑测试及动态库 ABI 冒烟测试。手动触发工作流可下载构建包；推送 `v0.2.0` 等标签会汇总 ZIP、生成 `checksums.txt` 并发布 Release。发布新版本时同步更新 `registry.json` 的版本。

单元测试覆盖实际重置等待、30 秒重试、零次和三次预算、账号独立执行、手动任务恢复、配置变化、凭据停用、额度未知、仅周窗口账号、双窗口分配和长会话重新分配；网页测试覆盖双窗口剩余额度、保存字段保留、终态通知去重和拒绝权限降级。**构建/ABI 通过不等于所有操作系统桌面通知均已实测**。

## 故障排查

- **插件页面返回 404**：`/v0/resource/plugins/cpa-codex-5h-reset/ui` 是本插件声明的页面地址；只有当前 CPA 进程成功加载插件并注册资源后才可访问。先确认 `management.html` 可打开，再检查当前进程使用的配置文件、`plugins.enabled`、`plugins.dir` 与 `plugins.configs.cpa-codex-5h-reset.enabled`。启动日志应包含 `plugin loaded plugin_id=cpa-codex-5h-reset` 和 `plugin registered plugin_id=cpa-codex-5h-reset`；配置启用、磁盘存在 DLL 或旧日志曾加载成功，都不代表当前进程已加载。重新加载插件或重启 CPA 后再访问。若启动工作目录不确定，可显式使用 `cli-proxy-api.exe -config "C:/path/to/config.yaml"` 指定配置。页面 HTML/JS 本身无需 Management Key，因此页面的 404 不应通过修改密钥解决。
- **插件未显示**：检查 CPA 插件总开关、目录层级、进程架构和动态库依赖；插件 ID 与文件名需匹配。
- **额度未知**：检查凭据是否支持官方 Codex usage、网络与认证状态。支持 `host.auth.refresh` 的 CPA 会在 access token 到期前 5 分钟尝试刷新，或在 usage 返回 401 后刷新并重查一次；每次查询最多刷新一次，不发送模型请求。JWT 的 access token `exp` 优先于文件 `expired`，不使用 ID token 到期时间或文件建立时间。旧 CPA 不支持该回调时会提示升级或重新登录。刷新失败仍按原有有限重试处理，不虚构重置时间。
- **OAuth 凭据需要重新登录**：`invalid_refresh_token`、`invalid_grant`、refresh token 过期/撤销/已被使用，或缺少 refresh token，都无法靠继续重试恢复。请在 CPA 为该账号重新完成 OAuth 登录。Plus 额度耗尽后，Business Premium 可以作为已配置的备用账号，但其认证和自身额度必须可用；自动刷新凭证不会续订套餐或重置额度。
- **主号耗尽但备用号有额度，仍报 `quota_exhausted`**：检查已加载插件是否包含历史 `error` 状态恢复修复。CPA 的通用 `error` 会保留之前的 TLS/HTTP2 失败，并不代表该账号对当前模型仍不可用；冷却结束后，应允许 CPA 提供的候选参与备用切换。已有会话应在下一次请求更新绑定，无需重启客户端；当前模型的有效冷却、明确禁用及额度确实耗尽仍受限制。
- **等待很久**：查看该账号真实重置时间；不会为了固定时点提前重置额度，也不再采用旧的三小时截止限制。
- **无法保存状态**：检查运行 CPA 用户的目录写权限、磁盘空间。状态无法落盘时不继续发送新请求。
- **401 / 通知未出现**：分别检查 Management Key、网页是否仍打开，以及浏览器和系统通知权限。

本插件采用 [MITNC-1.0](../LICENSE)。参考 CPA 原生插件接入方式，未复制第三方插件实现代码。

