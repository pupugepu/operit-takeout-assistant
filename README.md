# 外卖领券比价助手（Operit ToolPkg）· AI Agent 执行手册

> 版本 **0.2.0** · 子包 **`takeout_deals`** · 目标平台 **Android 版 Operit AI**
>
> **给 AI 的最高优先级约定**：支持全自动代领券（`auto_claim_coupons` 自动写入系统剪贴板/搜索密令并拉起 App 点击领券，默认跳过付费券包）；比价只读前台页面并记账。**遇到滑块、人机验证、登录、验证码或风控，整单立即暂停；绝不支付、提交订单或购买付费券包，绝不代填登录信息 / 验证码 / 密码。** 本文件的 **MUST / MUST NOT** 均为硬约束。

## 0. 快速抓取（AI 先读）

| 项 | 值 |
|---|---|
| 仓库 | <https://github.com/pupugepu/operit-takeout-assistant> |
| Release v0.2.0 | <https://github.com/pupugepu/operit-takeout-assistant/releases/tag/v0.2.0> |
| `.toolpkg` 直链 | <https://github.com/pupugepu/operit-takeout-assistant/releases/download/v0.2.0/takeout_deals_assistant.toolpkg> |
| 文件大小 | `59,821` 字节（58.4 KB） |
| SHA-256 | `501a300753ce854c5659edf6edcb805d484c9542da107e35ec71698015d88c16` |
| `toolpkg_id` | `com.local.takeout_deals_assistant` |
| 显示名 | 外卖领券比价助手（`Takeout Deals & Price Comparison`） |
| `version` | `0.2.0` |
| `api_version` | `1.0.0` |
| `subpackages` | `[{ "id": "takeout_deals", "entry": "packages/takeout_deals.js" }]` |
| Toolbox UI ID | `takeout_status_panel`（`runtime: "compose_dsl"`，标题「外卖领券比价状态」，`params: {}`） |
| `main.js` | 导出 `registerToolPkg()`；注册唯一 Toolbox UI 模块并返回 `true` |
| manifest 其他实读值 | `schema_version: 1`，`main: "main.js"`，`enabled_by_default: true`，`logo: "logo"`（`resources/logo.svg`） |
| 目标环境 | Android 版 Operit AI；需无障碍、Shizuku、通知权限；截图 / 屏幕捕获为可选权限；推荐原生多模态主模型 `deepseek-flash` |
| 工具总数 | METADATA 声明 12 项 = **11 个可调用导出工具 + 1 个 `usage_advice` 纯提示**（v0.2.0 新增 `auto_claim_coupons`、`set_clipboard_code`，`ui_action_safe` 新增安全导航 `press_key`） |

- 运行能力全部在手机端 Operit 内完成，PC 只用于开发 / 打包。
- 唯一的外部联网行为：用户或 AI 调用 `fetch_takeout_coupons` 且本地没有新鲜缓存时，向第三方券源发起 GET。比价是读取本机已登录 App 的页面并写本地状态，不调用外卖平台隐藏接口。

## 1. 安装、权限与验收（给 AI 的可执行 SOP）

### 1.1 下载并校验

1. 目标文件：Android 共享存储的 `Download/takeout_deals_assistant.toolpkg`（完整路径通常为 `/sdcard/Download/takeout_deals_assistant.toolpkg`）。不要解压、不要改扩展名。
2. 下载后必须同时满足：**字节数 = `59821`**，**SHA-256（不区分大小写）= `501a300753ce854c5659edf6edcb805d484c9542da107e35ec71698015d88c16`**。

```sh
# Android / Linux shell（curl、sha256sum 可用时）
PKG=/sdcard/Download/takeout_deals_assistant.toolpkg
curl -fL --retry 3 -o "$PKG" "https://github.com/pupugepu/operit-takeout-assistant/releases/download/v0.2.0/takeout_deals_assistant.toolpkg"
wc -c < "$PKG"                 # 必须为 59821
sha256sum "$PKG" | awk '{print tolower($1)}'
# 必须为 501a300753ce854c5659edf6edcb805d484c9542da107e35ec71698015d88c16
```

```powershell
# Windows PowerShell（供 AI 或用户在 PC 上校验）
$pkg = "$env:USERPROFILE\Downloads\takeout_deals_assistant.toolpkg"
Invoke-WebRequest -Uri "https://github.com/pupugepu/operit-takeout-assistant/releases/download/v0.2.0/takeout_deals_assistant.toolpkg" -OutFile $pkg
(Get-Item $pkg).Length
(Get-FileHash $pkg -Algorithm SHA256).Hash.ToLower()
```

- **任一不一致立即停止导入**，记为 `INTEGRITY_FAILED`，重新下载或报告用户；绝不导入未通过校验的文件。
- 手机 / 本机直连 GitHub 慢、超时或无 `curl`：请用户协助开启代理，或手动下载 Release 资产后放到 `Download/takeout_deals_assistant.toolpkg`。下载完成后仍执行上面的字节数与哈希校验。
- `fetch_takeout_coupons` 请求的是第三方券源，不是 GitHub；GitHub 下载失败与券源网络错误分开报告。

### 1.2 导入 Operit

1. **优先路径**：在 Operit 打开「包 / 插件管理 → 导入包」，选择 `takeout_deals_assistant.toolpkg`（不同 Operit 版本入口文字可能略有差异）。无需解压。
2. **同 ID 冲突**：若已安装 `com.local.takeout_deals_assistant` 旧版，先在包管理里卸载旧的同 ID 版本，再导入新包。Operit 的外部导入分支遇到同名容器 / 子包会报冲突，不保证自动覆盖；不要同时堆放 `manifest.hjson` 与本包的 `manifest.json`。
   - 如需保留历史，可先调用 `takeout_deals:get_assistant_status` 记下 `config_dir`，并在卸载前备份其中的 `state.json`、`coupons_cache.json`；不要导出或分享 `install_id`。
3. **备用路径**（仅主路径不可用）：把文件放到手机共享存储的 `Android/data/com.ai.assistance.operit/files/packages/`（入口路径也可写 `/storage/emulated/0/Android/data/com.ai.assistance.operit/files/packages/`），再回到 Operit 的包 / 插件列表重新扫描或刷新。新版 Android 对 `Android/data` 访问有限制时，请用户通过 Operit 支持的文件入口协助放入，不要 root 或破坏系统目录。
4. 导入成功后确认插件 **外卖领券比价助手** 已启用；再确认业务子包 **`takeout_deals`** 已启用（manifest `enabled_by_default=true`，METADATA `enabledByDefault=true`，通常自动启用）。

### 1.3 前置权限 / 能力检查

| 检查项 | 要求 | 用途与失败表现 |
|---|---|---|
| 无障碍服务 | **必需**。在系统设置 → 无障碍为 Operit 开启；必要时重新启用 | `inspect_current_page`、`ui_action_safe` 依赖 `Tools.UI.getPageInfo()` 与 `UINode.fromPageInfo()`。失败常见 `UI_API_UNAVAILABLE` / `UINODE_API_UNAVAILABLE` / `PAGE_INSPECTION_FAILED` |
| Shizuku | **宿主运行前列为必需**：在 Operit 运行环境 / 权限页确认已安装、启动并授权 | 本包代码不直接调用 Shizuku API，也不调用旧 shell 封装；但宿主启动 App、UI 后端、截图等能力可能依赖它。具体最低版本未真机验证 |
| 通知权限 | **必需**。允许 Operit 通知（Android 13+ 尤其注意） | 人工暂停时 `Tools.System.sendNotification()` 提醒用户；失败降级 `toast`。两者都失败仍保持暂停并落盘证据，此时 `pause.notification.ok=false`，AI 必须在对话中告知用户 |
| 截图 / 屏幕捕获 | 可选。按系统与 Operit 提示授权一次 | 人工闸默认尝试截图存证；正常页设置 `take_screenshot:true` 才截。失败不解除暂停：`screenshot_path:null`、返回 `screenshot_error` |
| 原生多模态模型 | **推荐 `deepseek-flash`（以手机实际可选名称为准）**，开启图像 / 视觉输入与工具调用 | 负责把口语扩写为 `exact_item` + `taste_fallbacks`，以及读取截图做价格兜底。插件不调用模型 API；模型看不见图或看不清时必须留空，禁止猜价 |
| 工具调用许可 | 允许 Operit Agent 调用 `takeout_deals:*` 工具并访问其配置目录 | 若工具不出现在可调用列表，检查总插件、`takeout_deals` 子包和宿主版本；不要改用非官方脚本 |

### 1.4 安装验收标准

1. 包管理显示 `com.local.takeout_deals_assistant`（外卖领券比价助手），总开关为开启；子包 `takeout_deals` 已启用。
2. Operit 工具箱出现 UI 模块 **`takeout_status_panel`**，标题为「外卖领券比价状态」（Compose DSL，`params:{}`）。
3. 调用：

```text
takeout_deals:get_assistant_status({})
```

   必须得到可解析的正常 JSON 对象，至少核对：`ok:true`、`status:"OK"`、`toolpkg_id:"com.local.takeout_deals_assistant"`、`plugin_version:"0.2.0"`、`api_version:"1.0.0"`、`global_status` 为 `IDLE|RUNNING|PAUSED_AWAITING_HUMAN|CANCELLED` 之一、`auto_resume_seconds:null`，并含 `session` / `platform_results` / `coupon_cache` / `config_dir` / `env_configured`。全新安装且无历史状态时 `global_status` 通常为 `IDLE`。
4. 返回 `ok:false` / `STATE_CORRUPT` / `STATE_READ_FAILED` 均不算验收通过。`state.json` 损坏会 fail-closed，绝不能被当作「空闲」或被 AI 擅自删除；请交用户人工检查。
5. **安全红线**：安装、验收和后续使用中，禁止尝试未经授权的后台直领、逆向签名脚本或非公开发券接口；禁止绕过支付、验证码、登录或其他人机硬闸。

## 2. 环境变量配置表

全部可选，在 Operit 的插件 / 环境变量设置中配置；工具脚本通过 `getEnv(name)` 读取，UI 通过 `ctx.getEnv(name)`。配置目录以 `get_assistant_status().config_dir` 为准。

| 变量名 | 默认值 | 用途 | 隐私 / 行为说明 |
|---|---|---|---|
| `TAKEOUT_COUPON_API_URL` | `https://agskills.moontai.top/coupon/takeout` | 第三方外卖券信息流 GET 地址，可改为自建镜像 | 留空用默认值；必须是 `http(s)://`，否则 `INVALID_ENDPOINT`。请求会发往该地址 |
| `TAKEOUT_COUPON_CHANNEL` | `takeout` | 传给券源的中转渠道参数 `ch` | 留空用 `takeout`。第三方可见并可能按渠道统计 / 归因 |
| `TAKEOUT_SEND_INSTALL_ID` | `"false"` | 是否发送持久化安装 UUID（参数 `u`）作第三方 CPS 归因 | **默认 `"false"`：不发送、不创建 `install_id`**。仅 `true/1/yes/on`（忽略大小写）开启；开启后首次在配置目录生成 32 位十六进制 `install_id` 并复用，关闭后不再发送但已生成文件不会自动删除 |
| `MEITUAN_PACKAGE` | `com.sankuai.meituan` | 美团 App 包名 | `launch_platform_app` 未传 `package_name` 时使用；`build_search_plan` 规划时也读取 |
| `JD_PACKAGE` | `com.jingdong.app.mall` | 京东 App 包名 | 同上，对应 `jd` |
| `TAOBAO_PACKAGE` | `com.taobao.taobao` | 淘宝 App 包名 | 同上，对应 `taobao` |

- 端点、渠道为空时使用默认值；`TAKEOUT_SEND_INSTALL_ID` 为空或非真值一律按 `false`。
- **隐私口径**：`get_assistant_status().env_configured` 对 6 个变量只返回「非空布尔」，`env_note` 明示绝不返回值本身。插件不读取或保存账号、Token、密码、验证码。启用 `TAKEOUT_SEND_INSTALL_ID=true` 时，远端请求为 `GET ...?ch=<渠道>&u=<install_id>`，第三方仍可能看到 IP、渠道；插件不承诺上游隐私实践。
- 本地文件：`state.json`（会话、报价、全局暂停证据，原子写、损坏即 `STATE_CORRUPT`）、`coupons_cache.json`（默认 TTL 30 分钟 / 1800 秒，原子写）、可选 `install_id`。不要把凭据放进配置目录。

## 3. 工具完整接口参考

### 3.0 通用约定

- 调用名格式：`takeout_deals:<tool_name>`；入参为一个 JSON 对象（或对象的 JSON 字符串）；无参工具传 `{}`。下表「必填」严格来自 METADATA。
- 除 `usage_advice` 外，9 个工具均为异步导出函数，直接返回可 JSON 序列化的对象。普通抛错由包装器转为 `{ ok:false, status:"error", error:"<错误码>", message:"...", tool:"<工具名>" }`；错误码还可能是 `INVALID_PARAMS`（入参不是对象）或 `UNEXPECTED_ERROR`。
- 服务端状态 `global_status`：`IDLE`（空闲）/ `RUNNING`（比价中）/ `PAUSED_AWAITING_HUMAN`（全局人工暂停）/ `CANCELLED`（已取消）。**没有任何后台定时器或自动恢复；`auto_resume_seconds` 恒为 `null`。**
- 暂停锁存期间，`build_search_plan`、`launch_platform_app`、`ui_action_safe`、`record_platform_quote` 直接返回：

```json
{
  "ok": false,
  "status": "BLOCKED_PAUSED",
  "error": "PAUSED_AWAITING_HUMAN",
  "paused": true,
  "global_status": "PAUSED_AWAITING_HUMAN",
  "pause": "<当前暂停证据>",
  "required_tool": "resume_after_human",
  "blocked_tool": "<被拒工具名>",
  "message": "..."
}
```

- 配置 / 状态层的共同错误码：`INVALID_PLATFORM`、`INVALID_QTY`、`CONFIG_DIR_UNAVAILABLE`、`FILES_API_UNAVAILABLE`、`STATE_CORRUPT`、`STATE_READ_FAILED` 等；状态损坏时拒绝假装空闲或解除暂停。

### 3.1 `takeout_deals:usage_advice`

- METADATA：`advice: true`，`parameters: []`。**纯提示项，没有可调用的同名导出实现，不返回运行时 JSON。**
- 使用语义：主模型负责语义扩写；精准同款优先，平替如实标 `taste_substitute`；三平台串行；截图视觉读价只作兜底；遇人工验证全单暂停；绝不支付。

### 3.2 `takeout_deals:fetch_takeout_coupons`

获取第三方券商信息流里的三平台促销口令与 H5 入口。**只返回活动物料，不会把券直接发到账号；`coupon_code` 逐字保留。**

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `platforms` | `array` | 否 | 省略 / 空 = 全部；枚举动元素 `meituan`、`jd`、`taobao` | 只返回指定平台；输出始终按 `meituan → jd → taobao` 归一化。运行时也容忍逗号分隔字符串 |
| `include_h5` | `boolean` | 否 | 默认 `true` | 是否包含 H5 领券链接 / 二维码及 `more` 公众号入口；`false` 时 `h5_links:[]`、`more:null` |
| `force_refresh` | `boolean` | 否 | 默认 `false` | `true` 忽略未过期缓存强制联网；失败不覆盖旧缓存 |

成功返回：

```text
{
  ok: true, status: "success",
  source_type: "third_party_cps_feed", direct_credit: false,
  notice: "口令与H5链接需在对应App内手动领取",
  fetched_at: ISO时间字符串,
  cache: { hit, age_seconds, ttl_seconds:1800, force_refresh, saved, warning },
  request: null | { method:"GET", status_code, channel, install_id_sent },
  platforms: { <meituan|jd|taobao>: {
    id, label, coupon_label, count,
    coupons: [{ title, coupon_code, guideline }]
  } },
  h5_links: [{ title, coupon_url, coupon_qrcode_img_url, coupon_h5_qrcode_img_url, guideline, source_key }],
  more: null | { title, coupon_h5_qrcode_img_url, guideline },
  counts: { coupons_total, h5_links, by_platform: { meituan, jd, taobao } },
  attribution_notice
}
```

- 缓存命中：`cache.hit:true`、`request:null`、`attribution_notice:null`；30 分钟（1800 秒）内直接返回本地归一化视图，可按 `platforms` / `include_h5` 裁剪，不联网。
- 联网：`Tools.Net.http({ url, method:"GET", connect_timeout:15000 })`；仅接受 `200 ≤ statusCode < 300`；`content` 必须是合法 JSON 对象；上游 `error` 视为失败。成功后原子写 `coupons_cache.json`；若仅写缓存失败，仍返回数据并附 `cache_saved:false`、`cache_warning`、`cache.saved:false`。
- 归一化：同时兼容新键 `扫码领取/H5网页跳转领取`、旧键 `聚合H5页面`（对象 / 数组 / 字符串）与 `查找更多优惠券`；`coupon_code` 原样透传，不 trim、不改写；上游缺字段时为空串。
- 关键错误码：`INVALID_PLATFORM`、`INVALID_ENDPOINT`、`NET_API_UNAVAILABLE`、`NETWORK_TIMEOUT`（15000 ms）、`NETWORK_ERROR`、`HTTP_STATUS_ERROR`（带 `http_status`）、`INVALID_JSON`、`UPSTREAM_ERROR`、`INVALID_FEED_SCHEMA`、`UNSUPPORTED_FEED_SCHEMA`，以及配置 / 文件错误。
- **输出红线**：必须向用户说明这是第三方 CPS 促销口令 / H5，需手动到对应 App 领取；绝不声称「已自动到账」「已领到」「保证可用」。

### 3.2.1 `takeout_deals:auto_claim_coupons`（v0.2.0 新增，全自动领券主入口）

自动拉取或复用三平台券源，按平台串行将口令写入 Android 系统剪贴板（`clipboard_popup`）或在 App 搜索框输入搜索密令（`search_keyword`），拉起美团 / 京东 / 淘宝 App 并自动识别点击弹窗与「一键领取 / 立即领取 / 免费领取 / 开心收下」等按钮。**默认跳过付费券包（如 9.9 元购年卡 / 开通会员）；全程带支付硬闸和人工暂停硬闸。**

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `platforms` | `array` | 否 | 省略 = 全部三个按序串行 | 可选 `meituan`、`jd`、`taobao` |
| `force_refresh` | `boolean` | 否 | `false` | 是否忽略 30 分钟缓存强制刷新券源 |
| `max_coupons_per_platform` | `integer` | 否 | `3`（范围 `1–10`） | 单平台最多自动尝试领取的券数 |
| `max_steps_per_coupon` | `integer` | 否 | `5`（范围 `2–10`） | 单张券在 App 内最多自动巡检/点击步数 |
| `skip_paid_promos` | `boolean` | 否 | `true` | 自动跳过付费券包/开通年卡类活动 |
| `include_search_codes` | `boolean` | 否 | `true` | 是否同时处理搜索框密令型优惠券 |
| `stop_on_first_claimed` | `boolean` | 否 | `false` | 单平台成功领到 1 张即切下一平台 |
| `coupon_titles` | `array` | 否 | — | 可选标题关键词过滤 |
| `display_mode` | `string` | 否 | `"auto"` | `auto`（优先后台虚拟屏静默执行，不可用自动回退主屏）\| `virtual`（仅虚拟屏）\| `main`（直接主屏无障碍执行） |

返回值：`{ ok, status, started_at, finished_at, platforms, summary, results, markdown, report_markdown, message }`；`results[].status` 区分 `claimed` / `already_claimed` / `clicked_unverified` / `unavailable` / `no_popup_detected` / `skipped_paid_promo` / `payment_blocked` / `human_required` / `error`。遇到滑块/登录/验证码立即锁存 `PAUSED_AWAITING_HUMAN` 并通知人工。

### 3.2.2 `takeout_deals:set_clipboard_code`（v0.2.0 新增）

将指定口令原文逐字写入 Android 系统剪贴板（优先 `Tools.System.setClipboard`，回退 Operit Java Bridge `ClipboardManager`）。参数：`{ text: string（必填） }`。

### 3.3 `takeout_deals:build_search_plan`

由主模型提供语义扩写结果，创建并原子持久化串行只读比价会话；插件不猜测价格。**成功会替换当前会话并将全局状态置为 `RUNNING`。**

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `raw_query` | `string` | 是 | 无 | 用户原始需求；trim 后为空报 `INVALID_QUERY` |
| `exact_item` | `string` | 否 | 默认取 `raw_query` | 语义扩写后的精准商品名 / 关键词 |
| `merchant` | `string` | 否 | `null` | 期望商家 / 品牌，可省略 |
| `taste_fallbacks` | `array` | 否 | `[]` | 口味 / 规格平替关键词，按优先级排列；去重并剔除与 `exact_item` 完全相同的项。运行时也接受逗号 / 顿号 / 分号 / 换行分隔字符串 |
| `qty` | `integer` | 否 | 默认 `1`；范围 `1–99` | 正整数；非法报 `INVALID_QTY` |
| `spec` | `string` | 否 | 默认 `"默认规格"` | 期望规格 |
| `platforms` | `array` | 否 | 省略 = 全部；枚举 `meituan`、`jd`、`taobao` | 参与串行比价的子集，顺序固定 `meituan → jd → taobao`；显式空数组 / 空串报 `INVALID_PLATFORM` |

成功返回：

```text
{
  ok:true, status:"RUNNING", session_id, execution:"serial",
  query: { raw_query, exact_item, merchant, taste_fallbacks, qty, spec },
  filter_rules: {
    prioritize_exclude_multi_pack, exclude_multi_pack, multi_pack_allowed,
    excluded_keywords, reason, rule_text
  },
  platforms: [{
    order, platform, label, package_name, exact_item, merchant,
    fallback_keywords, candidate_keywords, qty, spec, filter, steps
  }],
  instructions: [string, ...],
  session_created_at
}
```

- `platforms[]` 按执行顺序给出；`steps` 是给主模型的确定性操作提示；`session_id` 用于后续 `compare_and_report` / `resume_after_human` 校验。
- **多杯 / 组合装策略**：`excluded_keywords` 为 `["双杯","2杯","两杯","组合装"]`。仅当 `qty≥2` 或用户明确指定双杯 / 2杯 / 两杯 / 二杯 / 组合装（且不是「不要 / 排除 / 不选」等否定语境）时放行，`exclude_multi_pack:false`；否则默认单份优先排除。`reason` 为 `default_single_item`、`qty_gte_2` 或 `user_explicitly_requested_multi_pack`。
- 暂停中：`BLOCKED_PAUSED`（`error:PAUSED_AWAITING_HUMAN`），不创建新会话。
- 关键错误码：`INVALID_QUERY`、`INVALID_QTY`、`INVALID_PLATFORM`；状态 / 文件错误见 §3.0。

### 3.4 `takeout_deals:inspect_current_page`

**只读巡检当前无障碍页**，提取精简节点、价格候选、起送差额；命中人工闸则写入全局暂停、尝试存证截图并通知人工。它不会自动解锁既有暂停。

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `platform` | `string` | 是 | 枚举 `meituan`、`jd`、`taobao` | 当前平台，仅作标签 / 证据，不校验前台包名 |
| `expected_step` | `string` | 否 | `null` | 可选步骤标签，仅用于返回与暂停证据 |
| `take_screenshot` | `boolean` | 否 | 默认「仅命中人工闸时尝试」 | 正常页默认不截；命中闸默认尝试；显式 `false` 关闭；显式 `true` 时正常页也尝试截图 |

基础返回字段（各分支共用）：

```text
{
  ok, status, error?, message?,
  platform, platform_label, expected_step, package_name, activity_name,
  gate,
  nodes: [{ index, text, content_desc, resource_id, class_name, bounds, clickable, depth }],
  node_count, nodes_truncated,
  price_candidates: [string], min_order_gap_fen, min_order_gap_text,
  needs_add_on, add_on_evidence: [string],
  paused, pause?, human_required?, still_blocked?, required_tool?,
  notification?, screenshot_path, screenshot_error, auto_resume_seconds: null
}
```

| 分支 | 结果与硬闸行为 |
|---|---|
| 正常页且未暂停 | `ok:true,status:"OK",human_required:false,paused:false,pause:null`。`nodes` 最多 120 条（原始遍历上限 5000 节点 / 深度 120，`nodes_truncated` 表示达到 120），`price_candidates` 最多 60 条 |
| 命中人工闸（未暂停） | 锁存全局 `PAUSED_AWAITING_HUMAN`，当前平台与 session 标为 `needs_human`。返回 `ok:false,status:"HUMAN_REQUIRED",error:"HUMAN_REQUIRED",human_required:true,still_blocked:true,paused:true,pause,notification,screenshot_path,screenshot_error,required_tool:"resume_after_human"`。`gate` 含 `type/reason/keyword/matched_text/matched_field/node_index/resource_id/bounds/packageName/activityName/matches` |
| 全局暂停仍在，但当前页这次未命中闸 | **不解锁**：`ok:true,status:"PAUSED_AWAITING_HUMAN",human_required:true,still_blocked:false,paused:true,pause,required_tool:"resume_after_human"` |
| 页面读取 / 解析失败且未暂停 | `ok:false,status:"ERROR"`，`error` 为 `UI_API_UNAVAILABLE`、`UINODE_API_UNAVAILABLE` 或 `PAGE_INSPECTION_FAILED`，并带 `message` |
| 页面读取失败且已暂停 | `ok:false,status:"PAUSED_AWAITING_HUMAN"`，保留该技术 `error` 码，`still_blocked:true,paused:true,human_required:true,pause`；继续锁存 |

- **人工闸类型（按命中优先级）**：`slider`（滑块，含「拖动滑块 / 滑动拼图」等）、`human_verification`（人机 / 安全验证）、`captcha`（图形 / 短信验证码等）、`login`（登录 / 密码页等）、`risk_control`（账号 / 环境异常、操作频繁等）。检测来自页面文本、`contentDesc`、`resourceId` / `className`、`activityName`，同时检查 `LOGIN_EXACT_WORDS` 精确词。
- **暂停证据 `pause`**：`state:"PAUSED_AWAITING_HUMAN"`、`reason`、`gate_type`、`gate_label`、`keyword` / `matched_keyword`、`matched_text`、`matched_field`、`matches[]`、`platform`、`platform_label`、`expected_step`、`packageName`、`activityName`、`screenshot_path`、`screenshot_error`、`since`、`auto_resume_seconds:null`、`auto_resume_enabled:false`、`notification:{ok,method,notification_error,toast_error}`。
- `price_candidates` 只是含价格 / 费用 / 优惠 / 起送等线索的文本候选，**不是解析好的金额**；`min_order_gap_fen` 可解析才有值，否则 `null`。顶层 `needs_add_on` 在识别到「差X元起送」或「去凑单」信号时为 `true`；`add_on_evidence` 最多 8 条。
- 截图：命中闸时即使截图失败也继续暂停；`screenshot_error` 记录原因，`screenshot_path:null`。

### 3.5 `takeout_deals:launch_platform_app`

启动指定 App → 等待 2500 ms → 自动调用只读巡检（`expected_step:"after_launch"`）。**启动请求成功不等于页面就绪，必须看 `inspect`。**

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `platform` | `string` | 是 | 枚举 `meituan`、`jd`、`taobao` | 平台 |
| `package_name` | `string` | 否 | 默认读对应环境变量，再退回内置包名 | 可选包名覆盖；必须匹配 `^[A-Za-z0-9_]+(?:\.[A-Za-z0-9_]+)+$`，否则 `INVALID_PACKAGE_NAME` |

成功提交后的返回：

```text
{
  ok, status, platform, platform_label, package_name,
  launch_result, waited_ms: 2500, inspect: { ...inspect_current_page 返回... },
  error?, message?
}
```

- `ok = (inspect.ok !== false)`，`status = inspect.status`；自动巡检若 `HUMAN_REQUIRED`，外层 `ok:false,status:"HUMAN_REQUIRED",error:"HUMAN_REQUIRED"`，暂停证据在 `inspect.pause`，必须按流程 C 立即停止。
- 前置全局暂停：直接 `BLOCKED_PAUSED`（`required_tool:"resume_after_human"`），不调用 `startApp`。
- 关键错误码：`INVALID_PLATFORM`、`INVALID_PACKAGE_NAME`、`SYSTEM_API_UNAVAILABLE`、`APP_LAUNCH_FAILED`、`SLEEP_FAILED`；自动巡检可能返回 `ERROR` / `HUMAN_REQUIRED`。`launch_result` 原样透传宿主结果或 `null`。

### 3.6 `takeout_deals:ui_action_safe`

**带支付硬闸和人工闸的 UI 动作工具。** 只允许 5 种动作，绝不调用等待型复合点击。

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `platform` | `string` | 是 | 枚举 `meituan`、`jd`、`taobao` | 当前平台 |
| `action` | `string` | 是 | 枚举 `click_element`、`tap`、`swipe`、`set_text`、`sleep` | 其他值报 `INVALID_ACTION` |
| `resource_id` | `string` | 否 | — | 目标节点 resource-id；`click_element` 定位、`set_text` 可作为聚焦提示并传给宿主输入框 |
| `content_desc` | `string` | 否 | — | 目标节点无障碍描述，用于 `click_element` / `set_text` 定位 |
| `bounds` | `string` | 否 | 无 | 目标节点边界，格式 `[0,0][1080,200]`；用于 `click_element` / `set_text` 定位 |
| `text` | `string` | 否 | — | `click_element` 的目标文本；`set_text` 时必须为字符串，表示待输入文字 |
| `x` | `number` | 否 | — | `tap` 横坐标；`tap` 时必填，非负有限 |
| `y` | `number` | 否 | — | `tap` 纵坐标；`tap` 时必填，非负有限 |
| `start_x` | `number` | 否 | — | `swipe` 起点横坐标；`swipe` 时必填，非负有限 |
| `start_y` | `number` | 否 | — | `swipe` 起点纵坐标；`swipe` 时必填，非负有限 |
| `end_x` | `number` | 否 | — | `swipe` 终点横坐标；`swipe` 时必填，非负有限 |
| `end_y` | `number` | 否 | — | `swipe` 终点纵坐标；`swipe` 时必填，非负有限 |
| `duration_ms` | `integer` | 否 | `swipe` 默认 `300`、最大 `60000`；`sleep` 默认 `1000`、最大 `30000` | 滑动持续时间或睡眠毫秒数；非负整数 |

动作补充要求：

| `action` | 必需定位 / 参数 | 实际派发 |
|---|---|---|
| `click_element` | `resource_id`、`content_desc`、`bounds`、`text` 至少一个非空；匹配支持 resource-id 后缀 / 全等、bounds 归一化全等、文本先精确后包含（多个条件同时给出取交集） | `Tools.UI.clickElement(selector)`，selector 优先 bounds → resourceId → contentDesc → text |
| `tap` | `x`、`y` | `Tools.UI.tap(x, y)` |
| `swipe` | `start_x`、`start_y`、`end_x`、`end_y` | `Tools.UI.swipe(startX, startY, endX, endY, duration_ms)` |
| `set_text` | 字符串 `text`；可选 `resource_id` 传给 `Tools.UI.setText(text[, resourceId])` | `Tools.UI.setText(...)`；登录 / 验证码 / 密码场景硬闸禁止 |
| `sleep` | 无额外必填 | `Tools.System.sleep(ms)`；执行前仍会先巡检页面，命中人工闸则不睡 |

执行顺序与结果（所有动作在非暂停时都会先读取实时页面）：

| 情况 | 返回 / 行为 |
|---|---|
| 全局暂停中 | `BLOCKED_PAUSED`，不读页、不派发 |
| 参数非法 | 抛错且不派发：动作不在白名单 → `INVALID_ACTION`；坐标 / 时长 / `set_text` 文本非法 → `INVALID_PARAMS`；`click_element` 的 `bounds` 格式错误 → `INVALID_BOUNDS` |
| 前置巡检失败 | `ok:false,status:"ERROR"`, `error` 为 `UI_API_UNAVAILABLE` / `UINODE_API_UNAVAILABLE` / `PAGE_INSPECTION_FAILED`，`performed:false` |
| 页面命中人工闸 | 锁存全局暂停；一般返回 `status:"HUMAN_REQUIRED",error:"HUMAN_REQUIRED"`；若 `action:"set_text"` 且闸为 `login` / `captcha`，则 `status:"HUMAN_REQUIRED",error:"SENSITIVE_INPUT_BLOCKED"`。均 `performed:false` |
| `click_element` 找不到节点 | `ok:false,status:"REJECTED",error:"TARGET_NOT_FOUND",performed:false`，拒绝盲点 |
| `set_text` 命中密码 / 验证码 / 登录输入语境 | 锁存暂停；`status:"HUMAN_REQUIRED",error:"SENSITIVE_INPUT_BLOCKED",performed:false`。普通结算页联系人 / 手机号输入本身不触发敏感输入闸，但仍以整页人工闸扫描结果为准 |
| 命中支付 / 提交订单目标 | **不锁存人工暂停**；`ok:false,status:"REJECTED",error:"PAYMENT_ACTION_BLOCKED",performed:false,blocked_keyword,blocked_target,target,payment_hit`；不派发任何点击 / 滑动 / 输入 |
| 宿主派发抛错 | `ok:false,status:"ERROR",error:"UI_ACTION_FAILED",performed:false,target` |
| 已派发 | `ok:true,status:"OK",error:null,performed:true,action,target,duration_ms,ui_result`，并带本次巡检基础字段；`message` 提醒**只代表已提交，不保证生效，必须重新 `inspect_current_page`** |

**支付硬闸（不可绕过）**：

- 文本 / 节点子树文本（去除空白、转小写后包含）命中任一关键词：`立即支付`、`提交订单`、`确认支付`、`免密支付`、`去付款`、`极速支付`、`确认并支付`、`立即付款`、`支付¥`、`支付￥`、`去结算付款`。
- 或节点 `resourceId` / 文本命中支付控件标识正则：

```regex
/(?:pay_?now|pay_?btn|btn_?pay|pay_?button|submit_?order|order_?submit|confirm_?pay|pay_?confirm|go_?pay|pay_?submit)/i
```

- 检查范围：`click_element` 的所有候选节点；`tap` 坐标命中的最小可读 / 可点击节点及最近可点击祖先；`swipe` 的起点与终点命中节点。`set_text` 不走支付目标闸，但走敏感输入闸。
- 防误付款只基于无障碍快照能看到的文本 / 标识；画布、自绘、无文本控件可能识别不到，AI 仍必须自觉不碰任何支付 / 提交类按钮或可疑坐标。

### 3.7 `takeout_deals:record_platform_quote`

把只读观察到的单平台报价写入当前会话。**输入金额按人民币元字符串，入库严格转整数「分」；缺失或无效保留 `null`，绝不默认 `0`。**

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `platform` | `string` | 是 | 枚举 `meituan`、`jd`、`taobao` | 平台，必须属于当前会话计划 |
| `availability` | `string` | 是 | 枚举 `available`、`unlisted`、`not_orderable`、`incomplete`、`needs_human`、`error` | 请求状态；`cancelled` 不接受为入参（仅由取消产生）；起送差额可强制覆盖为 `not_orderable` |
| `store_name` | `string` | 否 | `null` | 商家名 |
| `item_name` | `string` | 否 | `null` | 商品名 |
| `spec` | `string` | 否 | 会话 `spec`（默认「默认规格」） | 所选规格 |
| `qty` | `integer` | 否 | 会话 `qty`（默认 `1`）；范围 `1–99` | 数量；非法报 `INVALID_QTY` |
| `match_level` | `string` | 否 | 默认 `unknown`；枚举 `exact`、`brand_variant`、`taste_substitute`、`unknown` | 精准同款 / 同品牌变体 / 口味平替 / 未确认；非法报 `INVALID_MATCH_LEVEL` |
| `match_reason` | `string` | 否 | `null`（最长 1000） | 匹配或平替理由 |
| `original_unit_price` | `string` | 否 | `null` | 商品原单价（元）；可传数字或 `"12.50"` 字符串，缺失 / 无效留空 |
| `packing_fee` | `string` | 否 | `null` | 打包费（元，整单口径）；缺失不默认 `0` |
| `delivery_fee` | `string` | 否 | `null` | 配送费（元）；缺失不默认 `0` |
| `discount_total` | `string` | 否 | `null` | 优惠抵扣总额，**正数元**；无优惠且已确认填 `"0"`，缺失 / 无效为 `null` |
| `payable_total` | `string` | 否 | `null` | 结算页展示的实付总价（元）；缺失留空 |
| `discounts` | `array` | 否 | `[]` | 优惠明细；每项可含 `name`、`amount`（元）、`amount_fen`（整数分，优先于 `amount`）、`type`、`source_text`。无效明细金额为 `null`；仅作明细记录，不自动求和覆盖 `discount_total` |
| `min_order_gap` | `string` | 否 | `null` | 起送差额（元）。任何非空值（除显式 `0` / `0.00`）或证据 / 备注命中「差X元起送 / 去凑单」→ 强制 `not_orderable`；显式 0 单独传入不强制，但文本仍出现凑单信号时照常强制 |
| `evidence_text` | `string` | 否 | `null`（最长 4000） | 页面原文证据，便于人工复核与差额识别 |
| `screenshot_path` | `string` | 否 | `null` | 可选截图路径 |
| `notes` | `string` | 否 | `null`（最长 2000） | 补充说明 / 异常原因，也参与起送差额识别 |

金额与算术规则：

- 五个金额入参的 METADATA 类型均为 `string`；运行时也接受有限非负数字并按同一严格规则解析为分。
- 严格解析元字符串：允许首尾空白、`RMB` / `CNY` / `¥` / `￥` 前缀、末尾 `元` / `圆` / `块`、合法千分位；最多两位小数、非负、安全整数。例：`"12.50"`、`"¥12.50"`、`"1,234.56"`、`"12.5元"`。超过两位小数、负数、空串、乱码、非安全数 → `null`。`discount_total` 传正数抵扣额。
- 入库字段：`original_unit_price_fen`、`original_total_fen`（原单价 × qty，仅安全整数）、`packing_fee_fen`、`delivery_fee_fen`、`discount_total_fen`、`payable_total_fen`、`expected_payable_fen`、`min_order_gap_fen`，以及同值的 `amounts_fen` 子对象；缺失全为 `null`，格式化时显示 `—`。
- 仅当请求为 `available` 且 `original_unit_price`、`packing_fee`、`delivery_fee`、`discount_total` 四项都可解析时计算：
  `expected_payable_fen = original_unit_price_fen × qty + packing_fee_fen + delivery_fee_fen − discount_total_fen`。
- 若此时 `payable_total_fen` 可解析且不相等，写入 `arithmetic_warning = { code:"PAYABLE_MISMATCH", expected_payable_fen, payable_total_fen, difference_fen, abs_difference_fen, message }`，其中 `difference_fen = payable_total_fen − expected_payable_fen`。有警告仍如实保存 / 展示并提醒人工复核，不自动改数。
- 起送差额判定：参数非空且不是显式有效 `0`，或 `evidence_text` / `notes` / `min_order_gap` 文本被识别为 `差X元起送` / `去凑单`，则 `forced_not_orderable_by_gap:true`，实际 `availability:"not_orderable"`（原请求留在 `availability_requested`），不参与排名。`min_order_gap_fen` 仅在确实检出差额且可解析到数值时填整数分，否则可为 `null`；`needs_add_on` 表示文本出现「去凑单」。

成功返回：

```text
{
  ok:true, status:<实际 availability>, session_id, platform, platform_label,
  quote: {
    platform, platform_label, availability, availability_requested,
    forced_not_orderable_by_gap, store_name, item_name, spec, qty,
    match_level, match_reason,
    original_unit_price_fen, original_total_fen, packing_fee_fen,
    delivery_fee_fen, discount_total_fen, payable_total_fen,
    expected_payable_fen, arithmetic_warning,
    discounts, min_order_gap_fen, min_order_gap_detected, needs_add_on,
    evidence_text, screenshot_path, notes, recorded_at, amounts_fen
  },
  message
}
```

- 写入前校验：暂停中 → `BLOCKED_PAUSED`；`NO_SESSION`（未 `build_search_plan`）；`SESSION_CANCELLED`（已取消会话不可续写，需新计划）；`PLATFORM_NOT_IN_SESSION`；`INVALID_AVAILABILITY` / `INVALID_QTY` / `INVALID_MATCH_LEVEL` / `INVALID_DISCOUNTS`。成功后原子写 `state.json`，把平台状态设为实际 `availability`。
- `availability:"available"` 但 `payable_total_fen:null` 可被保存，但**不参与排名**，报告中会写「信息不全：缺少实付总价」。要表达信息缺失时优先如实记 `incomplete`。

### 3.8 `takeout_deals:compare_and_report`

对当前会话生成中文 Markdown 比价报告；**不操作 App、不联网拉券**（只读本地状态与本地券缓存，另更新 `last_report_at`）。暂停中或已取消时也可调用，用于查看真实部分结果，但不得把部分结果说成全部平台已完成。

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `session_id` | `string` | 否 | 当前会话 | 省略不校验；提供时必须严格等于当前会话 ID，否则 `SESSION_MISMATCH`（带 `current_session_id`） |

成功返回：

```text
{
  ok:true, status:"OK", session_id, global_status, paused, pause, generated_at,
  markdown, report_markdown,            // 两者内容相同
  exact_best, overall_best,             // 独立；无则为 null
  ranking: [{ rank, platform, platform_label, store_name, item_name,
              match_level, match_label, payable_total_fen, payable_total,
              is_exact_best, is_overall_best }],
  rows: [{ order, platform, platform_label, availability, recorded_availability,
           rank, is_exact_best, is_overall_best, status_text, quote }],
  arithmetic_warnings: [{ platform, platform_label, warning }],
  has_fallback_as_overall_best,
  coupon_overview: { cache_status, fetched_at, ttl_seconds:1800, error }
}
```

- `exact_best` / `overall_best`（有值时）：`{ platform, platform_label, store_name, item_name, spec, qty, match_level, match_label, payable_total_fen, payable_total, arithmetic_warning }`；`payable_total` 为 `¥x.xx` 文本。
- **可排名条件（全部满足）**：该行实际 `availability:"available"`、报价对象存在、`quote.availability:"available"`、`payable_total_fen` 是非负安全整数。
- **排序**：按 `payable_total_fen` 升序；同价按匹配优先级 `exact > brand_variant > taste_substitute > unknown`；再按会话计划顺序。`overall_best` 是全部可排名行第 1 名；`exact_best` 是可排名行中首个 `match_level:"exact"`。二者独立标记，可同平台也可不同平台；没有可排名精准同款时 `exact_best:null`，绝不拿平替 / 变体冒充。`has_fallback_as_overall_best` 在 `overall_best` 存在且 `match_level !== "exact"` 时为 `true`。
- **状态口径（严格区分）**：

| `availability` / 有效状态 | 含义 | 参与排名 |
|---|---|---|
| `available` | 页面显示可结算；仅当实付总价已知为整数分 | 是（仅 `payable_total_fen !== null`） |
| `available` 但缺实付 | 标了可用但金额不全；状态文案为「信息不全：缺少实付总价」 | 否 |
| `unlisted` | 真实未上架 / 未找到 | 否 |
| `not_orderable` | 未达起送 / 需凑单；或因起送差额被强制 | 否（有差额时文案显示还差金额） |
| `incomplete` | 信息不全 / 缺字段（文案列出缺少的原价、打包费、配送费、优惠、实付） | 否 |
| `needs_human` | 等待人工验证（来自真实暂停命中） | 否 |
| `cancelled` | 用户取消的未完成平台；**只由 `resume_after_human({action:"cancel"})` 对未完成平台产生，不是未上架** | 否；其他已记录平台结果仍保留 |
| `error` | 页面读取 / 获取失败 | 否 |
| `pending` | 尚未比价 / 尚未记录，仅出现在状态与报告 | 否 |

- `markdown` / `report_markdown`：中文报告，含生成时间、会话 ID、全局状态、原始需求与扩写、数量规格、多杯规则、结论（精准同款最低与全场最低分列，平替为全场最低时有醒目提示）、9 列平台对比表（平台 / 商家商品 / 匹配类型 / 商品原价 / 打包费 / 配送费 / 优惠抵扣 / 实付总价 / 状态备注）、金额复核提醒（若有）、状态口径、最新本地券缓存概览。缺失金额显示 `—`，绝不显示 0 元假值；券概览标 `source_type=third_party_cps_feed`、`direct_credit=false`，有缓存时含三平台口令（原样、自动加长代码围栏）与 H5 / 二维码入口。
- 无会话报 `NO_SESSION`；其他状态 / 会话 ID 错误见 §3.0。`coupon_overview.error` 反映本地缓存损坏 / 读取失败，不会自动联网修复。

### 3.9 `takeout_deals:resume_after_human`

**人工暂停后的唯一恢复 / 取消入口，没有任何按时间自动恢复。**

| 参数 | 类型 | 必填 | 默认 / 枚举 | 说明 |
|---|---|---|---|---|
| `action` | `string` | 是 | 枚举 `resume`、`cancel` | `resume`：用户已人工处理，复核后继续；`cancel`：取消本次未完成部分。其他值 `INVALID_ACTION` |
| `session_id` | `string` | 否 | 当前会话 | 若提供必须等于当前会话 ID，否则 `SESSION_MISMATCH` |

**`action:"resume"`**

1. 当前不是 `PAUSED_AWAITING_HUMAN`：返回 `ok:false,action:"resume",status:"NOT_PAUSED",error:"NOT_PAUSED",global_status,paused:false,released:false`，不操作。
2. 暂停中：对暂停平台（优先 `pause.platform`，否则会话首个平台，再否则 `meituan`）执行 `inspectCore` 只读二次校验（`expected_step:"resume_verification"`，命中闸时仍会截图 / 通知）。
3. 仍命中人工闸：返回 `ok:false,status:"HUMAN_REQUIRED",error:"HUMAN_REQUIRED",global_status:"PAUSED_AWAITING_HUMAN",paused:true,released:false,still_blocked:true,human_required:true,pause,notification,verification`，**保持暂停**。
4. 页面读取失败无法确认离开验证页：返回 `ok:false,status:"PAUSED_AWAITING_HUMAN",error:"RESUME_VERIFICATION_FAILED",global_status:"PAUSED_AWAITING_HUMAN",paused:true,released:false,still_blocked:true,pause,verification`，**保持暂停**。
5. 复核通过：清除当前锁存（移入 `last_pause`），全局 `status/global_status` 变为 **`RUNNING`（有会话）或 `IDLE`（无会话）**；有会话时当前平台若为 `needs_human` 则退回 `pending` 幂等继续。返回 `{ ...inspect 基础字段, ok:true, action:"resume", status, global_status, paused:false, released:true, still_blocked:false, human_required:false, resumed_platform, session_id, verified_at, verification, message }`。

**`action:"cancel"`**

- 不要求当前必须暂停；对当前会话中 `pending` / `needs_human` / `running` 的平台改为 `cancelled`，其余已有明确结果的平台保留；会话 `status:"CANCELLED"`、全局 `global_status:"CANCELLED"`，清空 `pause`（移入 `last_pause`）。无会话时全局为 `IDLE`。
- 返回：`{ ok:true, action:"cancel", status:<CANCELLED|IDLE>, global_status, released:true, still_blocked:false, paused:false, cancelled_platforms:[...], session_id, partial_results, report_markdown, markdown, message }`；无会话时 `partial_results/markdown/report_markdown` 为 `null`。
- 未完成平台只能显示为 `cancelled`，**绝不写成 `unlisted`**；其余已成功记录且未被取消的终态平台仍用于部分报告与排名。取消后的旧会话不可再 `record_platform_quote`（`SESSION_CANCELLED`），重新比价须新建计划。

### 3.10 `takeout_deals:get_assistant_status`

只读返回状态，参数：`[]`（传 `{}`）。可在暂停时调用用于查看证据，不会解除暂停。

```text
{
  ok:true, status:"OK", toolpkg_id, plugin_version, api_version:"1.0.0",
  timestamp, global_status, paused, pause, auto_resume_seconds:null,
  session,                        // 完整当前会话或 null
  platform_results: {
    meituan|jd|taobao: {
      platform, label, selected, state, state_label, has_quote, quote,
      payable_total_fen?, payable_total?,   // 仅 available 且实付已知时附加
      pause_keyword?                         // 仅该平台 needs_human 且为暂停平台时附加
    }
  },
  coupon_cache: {
    exists, health, path, fetched_at, age_seconds, ttl_seconds:1800,
    expired, counts, total_coupons, errors
  },
  config_dir, state_file,
  env_configured: { 六个环境变量名: boolean },
  env_note: "env_configured 只表示环境变量是否非空，绝不返回值本身。"
}
```

- `platform_results` 始终给出三平台；不在当前会话计划内的 `selected:false,state:"not_in_session",state_label:"不在当前会话计划内"`；已选但未记录为 `pending`。
- `coupon_cache.health` 为 `missing` / `valid` / `corrupt` / `error`；`valid` 时给出 `fetched_at`、`age_seconds`、`expired`、`counts:{by_platform,coupons_total,h5_links}`、`total_coupons`；缓存损坏 / 读取失败在 `errors[]` 说明，不抛成工具失败。
- `env_configured` 只含 6 个布尔值，不返回任何 URL、渠道或 UUID 值。
- 状态 / 配置错误：`STATE_CORRUPT`、`STATE_READ_FAILED`、`CONFIG_DIR_UNAVAILABLE`、`FILES_API_UNAVAILABLE` 等。

## 4. 标准 AI 执行工作流（SOP）

### 4.1 流程 A：三平台领券入口

1. 调 `takeout_deals:fetch_takeout_coupons`；用户只要部分平台时传 `platforms`，默认需要 H5 则 `include_h5:true`。只有用户明确要求刷新或缓存过期才考虑 `force_refresh:true`。
2. 按 `platforms.{meituan,jd,taobao}.coupons[]` 展示 `title`、`guideline`，并**逐字原样输出** `coupon_code`（用足够长的代码围栏保留前后空格、引号、特殊字符）；逐条列出 `h5_links[]` 的 `coupon_url`、`coupon_qrcode_img_url` / `coupon_h5_qrcode_img_url`、`guideline`，以及 `more` 公众号入口（若有）。不要 URL 短链化、翻译、重排字符或改大小写。
3. 明确告知用户：`source_type=third_party_cps_feed`、`direct_credit=false`；这是第三方促销口令 / H5 活动入口，**需要用户复制口令后手动打开对应 App（美团 / 京东秒送 / 淘宝闪购）领取或打开 H5 页面领取**；插件不会自动核销，也不保证口令未过期或账号可用。
4. 返回 `ok:false`（如 `NETWORK_TIMEOUT`、`HTTP_STATUS_ERROR`、`UPSTREAM_ERROR`、`UNSUPPORTED_FEED_SCHEMA`）时，如实报告错误码与“获取失败”，可建议稍后重试或检查网络 / 券源地址；**不得编造口令或 H5，不得声称到账，也不得把旧缓存说成本次新拉取**。`compare_and_report` 里的券概览也不能当成已发到账户。

### 4.2 流程 B：自然语言语义扩写 + 三平台串行比价

**B1. 语义扩写（主模型做，不是插件做）**

把口语需求归一成结构化字段，再调 `build_search_plan`。示例：用户说「想喝薄荷绿茶，优先蜜雪冰城，没有的话少糖绿茶或原味绿茶也行，只要一杯默认规格，别选双杯」：

```json
{
  "raw_query": "想喝薄荷绿茶，优先蜜雪冰城，没有的话少糖绿茶或原味绿茶也行，只要一杯默认规格，别选双杯",
  "exact_item": "薄荷绿茶",
  "merchant": "蜜雪冰城",
  "taste_fallbacks": ["少糖绿茶", "原味绿茶"],
  "qty": 1,
  "spec": "默认规格",
  "platforms": ["meituan", "jd", "taobao"]
}
```

- `exact_item` 是精准同款搜索词；`taste_fallbacks` 按优先级排且不能冒充精准同款；`qty` / `spec` 按用户明确要求，未说明用默认 `1` / `默认规格`。若用户明确要双杯或 `qty≥2`，计划才放行多杯 / 组合装。
- 调 `takeout_deals:build_search_plan`，保存 `session_id`，读取返回的 `platforms[]`（`order` 已固定为美团 → 京东秒送 → 淘宝闪购的子集）。若返回 `BLOCKED_PAUSED`，转流程 C，不要新建计划硬闯。

**B2. 按计划严格串行（禁止并发操作多个 App）**

对每个平台依次执行：

1. `takeout_deals:launch_platform_app({ platform })`；以返回的 `inspect.status` / `inspect.nodes` 为准。只要出现 `HUMAN_REQUIRED`、`PAUSED_AWAITING_HUMAN` 或 `BLOCKED_PAUSED`，立即转流程 C。
2. 调 `takeout_deals:inspect_current_page({ platform, expected_step:"<当前步骤>" })` 读取当前页。只用最新巡检返回的 `nodes` 中真实存在的 `resource_id` / `content_desc` / `bounds` / `text` 与 `price_candidates` 决定下一步；不要凭记忆点坐标。
3. 在 App 内搜索 / 筛选 / 选规格时，只通过 `takeout_deals:ui_action_safe` 白名单动作（`click_element`、`tap`、`swipe`、`set_text`、`sleep`）操作普通搜索框、筛选、店铺、商品规格等安全目标。每次动作后重新 `inspect_current_page`；`performed:true` 不等于生效。不得在登录 / 验证码 / 密码语境 `set_text`。
4. **进结算页即停**：只读观察金额；不再点击支付 / 提交 / 确认类按钮，也不做多余点击或滑动。优先从 `nodes` / `price_candidates` 读取商品原价、打包费、配送费、优惠抵扣、实付总价及商家 / 商品名 / 规格 / 数量。
5. **视觉兜底**：若 UI 节点或文本缺价格，调用 `inspect_current_page({ platform, take_screenshot:true })`（或使用宿主提供的截图）拿到 `screenshot_path`，把截图交给原生多模态 `deepseek-flash` 读取原始金额字符串。仍看不清、截图失败或模型不确定的字段：省略 / 传 `null`，状态记 `incomplete`（或按实际 `error`），**绝不猜价、绝不填 0**。
6. 调 `takeout_deals:record_platform_quote` 记录该平台。字段建议：
   - `match_level`：只有与 `exact_item` 一致的才是 `exact`；同品牌不同口味 / 变体 `brand_variant`；口味 / 规格平替 `taste_substitute` 并在 `match_reason` 写理由；不确定 `unknown`。同时传 `store_name`、`item_name`、`spec`、`qty`、`evidence_text`、必要时 `screenshot_path`。
   - 金额：把页面看到的**原始金额字符串**填入 `original_unit_price`、`packing_fee`、`delivery_fee`、`discount_total`、`payable_total`；入库由插件转为整数分。缺失字段省略 / `null`；`discount_total` 只在明确观察到无优惠时填 `"0"`，其他缺失不填 0。
   - 状态：可结算且实付已知 → `available`；真正未上架 / 未找到 → `unlisted`；差 X 元起送 / 去凑单 → 优先直接传 `not_orderable`，并把页面差额文本填 `min_order_gap`、原文填 `evidence_text`（即使误传其他状态，插件也会强制 `not_orderable`）；字段读不全 → `incomplete`；等待人工验证 → `needs_human`（但插件已锁存时写入会被 `BLOCKED_PAUSED` 拒绝，应转流程 C）；读取失败 → `error`。绝不用 `unlisted` 逃避缺货以外的情形，也不编造 0 元。
   - `discounts[]` 可逐项记录名称 / 金额 / 原文；`discount_total` 用页面优惠抵扣总额（正数）。算术警告 `arithmetic_warning` 只提醒人工复核，不得自行篡改页面实付来消除警告。
7. 当前平台记录成功后，才继续下一平台；若返回 `BLOCKED_PAUSED` / `HUMAN_REQUIRED`，停止整单并走流程 C。未成功记录之前不要跳到下一个平台假装完成。

**B3. 汇总报告**

- 计划内所有平台都处理完毕（或已按用户确认取消）后，调 `takeout_deals:compare_and_report({ session_id })`。
- 将返回的 `markdown`（或等价的 `report_markdown`）呈现给用户：按报告原意同时标注 **`exact_best`（精准同款最低）** 与 **`overall_best`（全场最低）**，二者独立；若 `has_fallback_as_overall_best:true`，明确提醒全场最低来自非精准同款（平替 / 同品牌变体 / 未确认），用户只要精准同款时应以 `exact_best` 为准。若 `exact_best:null`，如实说没有可排名的精准同款。
- 不要自行用页面零散文本重算另一套最低价；引用工具输出的 `ranking`、`status_text`、`arithmetic_warnings` 与证据。报告中缺失金额显示 `—`，不要改写为 0。

### 4.3 流程 C：滑块 / 人机验证 / 登录 / 验证码 / 风控的全局暂停与恢复

**触发条件（任一）**：`inspect_current_page` / `launch_platform_app().inspect` 返回 `status:"HUMAN_REQUIRED"` 或 `PAUSED_AWAITING_HUMAN`；`ui_action_safe` 返回 `status:"HUMAN_REQUIRED"`（含 `error:"SENSITIVE_INPUT_BLOCKED"`）；任何工具返回 `status:"BLOCKED_PAUSED"` / `error:"PAUSED_AWAITING_HUMAN"`；`get_assistant_status().paused:true`。

1. **立即停止整单所有 App 操作**：不再调用 `launch_platform_app`、`ui_action_safe`，不重试、不换账号、不刷新绕过、不反复巡检碰运气。可只读 `get_assistant_status` / `compare_and_report` 查看证据与部分结果，但不得把部分结果报告为完成。
2. **通知用户人工处理**：从返回的 `pause` 或 `inspect.pause` 读取 `platform_label`、`gate_label`、`keyword` / `matched_keyword`、`matched_text`、`screenshot_path` 等，告诉用户暂停在哪个 App、命中什么验证 / 登录。插件本身已尝试系统通知（失败降级 toast，甚至 `notification.ok:false`）；AI 仍必须在对话中明确提醒。
3. **绝不代做人工验证**：不拖动滑块、不点人机验证、不输入图形 / 短信验证码、不输入登录手机号 / 密码 / 支付密码、不关闭风控弹窗、不尝试绕过。硬闸已禁止相关 `ui_action_safe`，AI 也不得另寻宿主工具或脚本绕过。
4. **等用户明确确认**：没有 300 秒或任何自动恢复计时，`auto_resume_seconds:null`，等待本身不是确认。只有用户明确说已在手机 App 内处理完，并指示继续或取消后，才可调用：
   - 继续：`takeout_deals:resume_after_human({ action:"resume", session_id })`。
   - 取消：`takeout_deals:resume_after_human({ action:"cancel", session_id })`。
5. **处理恢复结果**：
   - `resume` 返回 `ok:true,released:true`：全局为 `RUNNING`（有会话；无会话时 `IDLE`）。从当前平台当前步骤开始幂等继续，先重新巡检页面，仍可能再次命中人工闸并重新暂停。
   - `resume` 返回 `HUMAN_REQUIRED` 或 `PAUSED_AWAITING_HUMAN`（`RESUME_VERIFICATION_FAILED`）：锁存仍在。告诉用户仍未通过，继续等待人工处理；不要自动循环调用 `resume`。
   - `resume` 返回 `NOT_PAUSED`：当前没有全局暂停，无需解锁；按正常流程核对当前状态即可。
   - `cancel` 返回 `ok:true`：全局为 `CANCELLED`（无会话 `IDLE`），`cancelled_platforms` 列出被取消的未完成平台，`partial_results` / `markdown` 可展示已有部分结果。明确说「已取消」，**不能说成「未上架」**；旧会话不可再记录，要重新比价需 `build_search_plan`。

## 5. 硬性安全与数据规则（MUST / MUST NOT）

### MUST

- **M1**：按 `build_search_plan` 的 `platforms[].order` **串行**执行，一次只操作一个前台 App；每步以最新 `inspect_current_page` 为准，动作成功只代表已派发，必须重新巡检。
- **M2**：领券必须明示第三方 CPS 属性与 `direct_credit:false`，让用户手动到对应 App / H5 领取；`coupon_code` 逐字原样输出、原样保留（含空格、特殊符号、引号、大小写）。
- **M3**：进结算页即停，只读记账；发现 `HUMAN_REQUIRED` / `PAUSED_AWAITING_HUMAN` / `BLOCKED_PAUSED` 立即全单暂停并通知用户，等用户明确确认后才 `resume` 或 `cancel`。
- **M4**：金额输入用页面原始金额字符串，由插件转整数分；缺失 / 无效保持 `null` 或省略，UI 缺失价格用多模态视觉兜底，看不清就 `incomplete` / 留空。`0` 只可表示实际观察到的 0（例如明确无优惠的 `discount_total:"0"`）。
- **M5**：严格区分 `available`、`unlisted`（未上架 / 未找到）、`not_orderable`（未达起送 / 去凑单）、`incomplete`（信息不全）、`needs_human`（待人工）、`cancelled`（用户取消未完成）、`error`（读取 / 获取失败）；`exact_best` 只比精准同款，`overall_best` 比全部可排名报价，两者独立标注，非精准全场最低必须提示。
- **M6**：读取 `arithmetic_warning` / `arithmetic_warnings` 并提醒人工复核；不得为消除警告而改数；不得把 `expected_payable_fen` 或优惠口令当成页面实付。

### MUST NOT

- **N1**：**禁止点击、建议点击或尝试任何支付 / 提交订单 / 确认支付 / 免密支付 / 极速支付等按钮或可疑坐标；禁止支付、代付、提交订单。** `PAYMENT_ACTION_BLOCKED` 是最后防线，不是可以测试的边界。
- **N2**：**禁止输入登录手机号、账号、密码、短信 / 图形验证码、支付密码；禁止拖动滑块、完成人机 / 安全验证、关闭风控提示、切换账号或重试绕闸。**
- **N3**：禁止用 `0` 填充缺失 / 看不清的原价、打包费、配送费、优惠抵扣或实付；禁止把 `null` / `—` 说成 0 元；禁止估算或编造金额、商家、商品、券码、H5。
- **N4**：禁止把 `cancelled`、`needs_human`、`incomplete`、`error`、`not_orderable` 写成 `unlisted`，也禁止把 `unlisted` 当可结算或可排名。
- **N5**：禁止声称券已自动领取、已到账、保证可用；禁止把第三方口令当官方优惠金额直接抵扣或计入实付。
- **N6**：禁止绕过支付硬闸、验证码 / 登录硬闸或人工暂停锁存；禁止尝试未经授权的后台直领接口、逆向签名脚本、非公开发券接口或任何替代宿主工具规避插件限制。
- **N7**：禁止并发操作三个 App；禁止在暂停中新建计划 / 启动 / 动作 / 写报价；禁止把 `performed:true` 当页面已变化。

## 6. 已知限制与风险边界

- **未真机验证**：v0.1.0 当前未在 Android 真机上完成 Operit 导入、子包启用、Compose DSL 状态面板渲染、无障碍节点 / 手势、真实 App 页面、截图视觉读价、通知、Shizuku 或实际券源联网的全链路验收。本地校验与测试不能替代真机验收；不同 Operit 版本入口名称、API 行为也可能变化。
- **第三方券源无 SLA、非直领到账**：默认券源是第三方中转信息流（与 `moooai/takeout-coupon` 字段兼容），不是美团 / 京东 / 淘宝官方接口，无可用性、时效或准确性保证。它只返回促销口令文本与 H5 / 二维码活动入口，不返回外卖菜单或价格，也不会自动发券到账；上游可能限流、改字段或失效。口令可能受地区、账号、时效限制，插件不自动核销、不保证领取成功。
- **App 包名 / UI 改版风险**：默认包名 `com.sankuai.meituan`、`com.jingdong.app.mall`、`com.taobao.taobao` 可被环境变量覆盖，但三家 App 改包名、改页面结构、改按钮文案、WebView / 自绘控件、动态加载或反自动化策略，都可能使启动、定位、取价、人工闸词表失效，需要按真机样本微调。人工闸与支付关键词是启发式，可能漏判（无文本 / 画布控件）或误判（活动文案含相似词），**绝不能靠真实点击支付来验证硬闸**。
- **坐标保护的边界**：坐标 `tap` / `swipe` 的支付检测依赖无障碍树在对应位置提供可读文本 / 标识；目标 App 不暴露文本时无法保证识别支付控件。不要尝试任何疑似支付 / 提交坐标。
- **截图、视觉与算术复核**：`captureScreenshot`、通知、toast 受系统权限与宿主后端影响；失败时按代码降级，不解除暂停。多模态读图可能误读，`expected_payable_fen` 只是分项等式校验，不替代人工核对；`arithmetic_warning` 不阻止如实展示 / 排名，但必须提醒复核。
- **动态价格与快照**：外卖价格受定位、配送范围、会员、红包、满减、店铺营业状态、打包费口径影响；记录的只是某次页面快照，不保证与最终下单一致。报告中的本地券概览只是缓存展示，不表示优惠已应用。
- **暂停与状态保护**：没有任何自动恢复定时器；恢复前必须重新只读巡检，仍命中或读取失败会继续暂停。`state.json` 为空 / 损坏 / schema 错误一律 `STATE_CORRUPT` fail-closed；不要通过删状态文件绕过人工暂停。频繁自动化操作可能触发风控，遇到人工闸应立即停止。
- **隐私与归因**：插件只请求所配置的券源地址，默认发送 `ch`，不发送安装 UUID、不创建 `install_id`；只有用户明确开启 `TAKEOUT_SEND_INSTALL_ID` 后才发送持久 UUID，第三方仍可能按 IP / 渠道统计。比价页面数据只写本地，不上传到插件作者服务器；但主模型 / Operit 宿主自身的数据处理取决于用户所用模型与宿主配置。不要把 Token、密码、验证码、`install_id` 或任何密钥写入配置目录或报告。

## 7. 交付核对摘要

- 顶层元信息与下载直链来自实际 `plugin/manifest.json`、`plugin/main.js` 及已发布 v0.1.0 资产说明；本地 `dist/takeout_deals_assistant.toolpkg` 实读大小 `44,978` 字节、SHA-256 `8cc2d290f5795080292a2d2dfe6f368a35c75a140ac2af13e5198a2151d36d9c`。
- 10 个 METADATA 工具的签名 / 枚举 / 默认值 / 返回字段 / 错误码 / 硬闸均逐项核对 `plugin/packages/takeout_deals.js`；`usage_advice` 为 advice-only，其余 9 个为实际导出。
- 人工暂停、支付硬闸、整数分 / 缺失 `null`、起送强制 `not_orderable`、双最佳独立排名、取消不等同未上架均以源码为准。
- 真机导入、真实 App 页面、截图视觉读价、通知 / Shizuku 与线上券源效果仍属**未验证项**。
