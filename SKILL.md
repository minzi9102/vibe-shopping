---
name: vibe-shopping
description: >-
  Standard operating procedure for Taobao and Tmall (taobao.com / tmall.com)
  browser-use product research, shop catalog inspection, SKU price/spec
  verification, and detail-image reading. Use whenever the user asks to
  search Taobao/Tmall, inspect a shop or item URL, compare selectable SKUs,
  or extract real-time prices and specs in the browser ("vibe shopping").
  Do not use for automated checkout, payment, order placement, or static web
  queries that do not require inspecting live Taobao/Tmall pages.
---

# Vibe Shopping — 淘宝 / 天猫 Browser Use 实操指南

本 Skill 规范 AI 代理在浏览器自动化环境中操作淘宝/天猫（`taobao.com` / `tmall.com`）桌面端网页的稳定调研流程，重点规避登录墙、单步超时、多维 SKU 禁用态卡死、列表页“起售价”失真及图文参数漏读等问题，同时适配 **OpenAI Codex** 与 **Antigravity**。

## 1. 会话管理与登录 / 风控边界

1. **先验登录态，严禁绕过风控**：
   - 首次访问先核对 `https://www.taobao.com`（或已认领的淘宝标签页）登录状态。
   - 出现扫码登录、登录跳转或滑块/人机验证（CAPTCHA）时，**立刻停止自动化尝试**，按当前运行时安全机制交由用户接管完成登录或验证；严禁尝试关闭遮罩强行搜索或脚本绕过验证。
2. **复用已登录会话**：
   - 同一批淘宝调研或追查同店/配套配件时，优先复用已有已登录浏览器标签页或子代理会话，避免反复重开会话丢失 Cookie 或触发频控。
3. **接管恢复后的防白屏核验**：
   - 用户接管登录交回控制后，不要依赖旧页直接 `reload()`（可能落入 `about:blank` 或卡在登录弹窗残态）；应显式检查或新建标签页导航至目标域名并读取可见页面状态确认已登录。

## 2. 视口与双标签页工作流

1. **桌面视口原则**：保持足够宽度的桌面视口，避免 SKU 选项区挤压或详情页参数表横向裁切；仅在当前视口过窄导致页面内容裁切时，调整为 `1280×800`（并在 Codex 中按需于结束后恢复默认）。
2. **两标签页复用（避免标签页爆炸与触发频控）**：
   - **Tab A（检索/店铺列表页）**：常驻 `s.taobao.com` 或店铺 `*.taobao.com/category.htm`，负责搜索与收集候选商品 ID。
   - **Tab B（详情巡检页）**：仅新建一次详情标签页，巡检不同商品时直接在该页内跳转 `https://item.taobao.com/item.htm?id=<ID>`（或 `detail.tmall.com`），避免每查一个商品就开新标签页。
   - 若标签页已在目标 URL 上，不要对同一 URL 重复执行导航，以免刷新丢失当前交互状态。

## 3. 搜索页与指定店铺页信息采集

1. **站内搜索**：
   - 定位搜索框：`input#q, input[aria-label="请输入搜索文字"], [role="combobox"]`。
   - **拆分短关键词**：按材质/型号/规格分批搜索，不要把过多参数堆成一句长搜，以免漏掉垂直店铺。
   - 在 `s.taobao.com` 一次性批量读取 `a[href*="item.taobao.com"], a[href*="detail.tmall.com"]` 的商品 ID、标题、店铺名与列表标价，筛选出高相关 ID 后再进详情页核验。
2. **指定店铺遍历**：
   - 拿到店铺 `category.htm` 链接时直接导航，一次性盘点店内商品 ID 列表并按相关性分组巡检。

## 4. 商品详情页 SKU 遍历与价格核验（高频踩坑区）

1. **绝不采信列表页“¥XX 起”价格**：
   - 淘宝工业/实验/定制耗材常见低价“定制差价/占位 SKU”，所有目标规格必须进入详情页实际点选后读价。
2. **单步操作控量（防 30s 超时）**：
   - 单次脚本或工具调用控制在 **3–5 个 SKU 点击** 或 **2–3 张截图** 以内；不要在同一步里塞入十几次点击和长截图循环。
3. **精准定位与多维 SKU 禁用态防御**：
   - 优先使用元素引用或 `{ exact: true }` 文本定位并限定在 SKU 区域内，避免误点标题或评价区同名文字。
   - 多维 SKU（如“波长/型号 × 规格/接头”）存在互斥禁用组合；点击前须检查是否禁用/可点，或对单个点击设置短超时（如 `2000 ms`）并捕获跳过（`try/catch`），防止死等至整体超时。
4. **切 SKU 后的双校验（防读到上一个 SKU 的脏价格）**：
   - 每次点击后等待 `250–400 ms`；
   - **必检当前 URL 中的 `skuId=` 参数是否更新**，确认切换生效后再提取券后价与原价，并记录对应 `skuId`。

## 5. 三层规格核查（工业 / 科研商品必备）

淘宝大量核心技术参数（公差、壁厚、定制范围、实测曲线、起售米数）不在 HTML 文本中，须按三层完整核对：

1. **文本层（参数信息）**：读取详情页 `参数信息` 区域的文本内容（型号、材质、发货时效、店铺评分）。
2. **主图图集层（第 2–5 张主图）**：工业/定制类商品常把“定制参数表/规格对照表”放在后续主图中，需点击主图缩略图并截图查看。
3. **图文详情层（懒加载长图）**：
   - 先定位/点击 `图文详情` 锚点，再每次分段下拉 `750–1200 px` 并等待约 `400 ms` 触发图片懒加载；
   - 分段截屏并用视觉检查参数表与实测图（每次 2–3 屏，步幅不宜过大以免跳过表格）。

## 6. 交付规范与安全红线

- **结构化输出字段**：每个推荐项须包含 `店铺名`、`商品标题`、`精简直链（仅保留 item id，附 skuId 备注）`、`实核 SKU 参数（材质/关键尺寸/起售单位）`、`实时价格（区分券后/原价）`、`货期`。
- **区分实核与待确认**：页面未明确标注的参数（如公差、单件米数、特殊定制能力）必须显式列为“需向客服确认项”，严禁猜测补全。
- **严格只读边界**：默认仅执行浏览、搜索、切 SKU、截屏等只读调研动作；未经用户明确要求，**严禁**加入购物车、提交订单、支付或向客服发送消息。

## 7. 运行时适配（Codex / Antigravity）

| 运行环境 | 浏览器控制方式 | 登录 / 接管 / 核验要点 | 详细指南 |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | 内置 `browser` / `chrome` 插件（`node_repl`）或 Playwright MCP | 用 `browser.user.openTabs()` + `claimTab()` 复用现有 Chrome 登录态；扫码登录优先用 `browserAuth.request({ ..., qr_code: true })`（CAPTCHA 仍须停机交由用户）；用 `const` 持久化 REPL 句柄；默认保持当前视口，仅裁切时临时调整并在结束前 `reset()` | 见 [references/codex.md](./references/codex.md) |
| **Antigravity** | 调度内置 `browser` 子代理（`invoke_subagent` / `send_message`） | 遇登录/滑块暂停并等待用户接管后用 `send_message` 复用同一子代理；接管恢复后显式 `setViewportSize({ width: 1280, height: 800 })` + `goto('https://www.taobao.com')`；汇报前对照 `BROWSER_HOST_FACTS` 核验访问域名 | 按本文件第 1–6 节直接执行 |
