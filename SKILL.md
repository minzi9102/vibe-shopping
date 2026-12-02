---
name: vibe-shopping
description: >-
  Standard operating procedure for Taobao and Tmall (taobao.com / tmall.com)
  browser-use product research, shop catalog inspection, SKU price/spec
  verification, and detail-image reading. Use whenever the user asks to
  search Taobao/Tmall, inspect a shop or item URL, compare selectable SKUs,
  or extract real-time prices and specs in the browser ("vibe shopping").
---

# Vibe Shopping — 淘宝 / 天猫 Browser Use 实操指南

本 Skill 规范主代理调度 `browser` 子代理以及浏览器脚本在淘宝/天猫桌面端网页中的稳定操作流程，重点规避登录墙、单步 30 秒超时、多维 SKU 禁用态卡死、列表页“起售价”失真及图文参数漏读等问题。

## 1. 会话管理与登录接管协议（主代理 + 浏览器协同）

1. **先验登录态，禁止绕过风控**：
   - 首次访问先导航至 `https://www.taobao.com`，检查是否已登录。
   - 若出现扫码登录遮罩、登录跳转或滑块/人机验证（CAPTCHA），**立刻暂停并提示用户在浏览器面板手动接管完成登录/验证**；严禁尝试脚本绕过或关闭遮罩后强行搜索。
2. **复用同一登录会话**：
   - 用户完成登录或继续同一批淘宝调研（如追加查某店铺/某配件）时，主代理应通过 `send_message` **复用原已登录的 `browser` 子代理**，不要新建丢失登录态的会话。
3. **接管恢复后的防白屏步骤**：
   - 用户接管登录交回控制后，若直接调整视口并 `reload()` 可能落到 `about:blank`。恢复后第一步必须先固定视口再显式导航：
     ```js
     await page.setViewportSize({ width: 1280, height: 800 });
     await page.goto('https://www.taobao.com', { waitUntil: 'domcontentloaded' });
     ```

## 2. 视口与双标签页工作流

1. **统一桌面视口**：全程保持 `1280×800`（或更宽），避免窄视口导致 SKU 选项区挤压或详情页横向裁切。
2. **两标签页复用（避免标签页爆炸与触发频控）**：
   - **Tab A（检索/店铺列表页）**：常驻 `s.taobao.com` 或店铺 `*.taobao.com/category.htm`，负责搜索与收集候选商品 ID。
   - **Tab B（详情巡检页）**：仅 `newPage()` 一次，巡检不同商品时直接在该标签页内 `goto('https://item.taobao.com/item.htm?id=<ID>')`（或 `detail.tmall.com`）。
   - 切换标签页时用 `page.context().pages().find(p => p.url().includes(...))` 配合 `bringToFront()` 定位。

## 3. 搜索页与指定店铺页信息采集

1. **站内搜索**：
   - 定位搜索框：`input#q, input[aria-label="请输入搜索文字"], [role="combobox"]`。
   - **拆分短关键词**：按材质/型号分批搜索，不要把所有规格堆成一句长搜，以免漏掉垂直店铺。
   - 在 `s.taobao.com` 一次性批量读取 `a[href*="item.taobao.com"], a[href*="detail.tmall.com"]` 的商品 ID、标题、店铺名与列表标价，筛选出高相关 ID 后再进详情页。
2. **指定店铺遍历**：
   - 拿到店铺 `category.htm` 链接时直接导航，一次性盘点店内商品 ID 列表并按相关性分组巡检。

## 4. 商品详情页 SKU 遍历与价格核验（高频踩坑区）

1. **绝不采信列表页“¥XX 起”价格**：
   - 淘宝工业/实验耗材常见低价“定制差价/占位 SKU”，所有目标规格必须进入详情页实际点选后读价。
2. **单步操作控量（防 30s 超时）**：
   - 单次浏览器脚本调用控制在 **3–5 个 SKU 点击** 或 **2–3 张截图** 以内；不要在同一步里塞入十几次点击和长截图循环。
3. **精准定位与多维 SKU 禁用态防御**：
   - 优先使用页面元素 `ref` 定位点击；用文本匹配时必须加 `{ exact: true }` 且限定范围，避免误点标题或评价区同名文字。
   - 多维 SKU（如“波长/型号 × 规格/接头”）存在互斥禁用组合；点击前须检查元素是否禁用/可点，或对单个点击设置短超时（如 `timeout: 2000`）并捕获跳过（`try/catch`），防止死等至 30s 整体超时。
4. **切 SKU 后的双校验（防读到上一个 SKU 的脏价格）**：
   - 每次点击后等待 `250–400 ms`；
   - **必检 `page.url()` 中的 `skuId=` 参数是否变更**，确认切换生效后再提取当前券后价/原价，并记录对应 `skuId`。

## 5. 三层规格核查（工业 / 科研商品必备）

淘宝大量核心技术参数（公差、壁厚、定制范围、实测曲线、起售米数）不在 HTML 文本中，须按三层完整核对：

1. **文本层（参数信息）**：读取详情页 `参数信息` 区域的 `innerText`（型号、材质、发货时效、店铺评分）。
2. **主图图集层（第 2–5 张主图）**：工业/定制类商品常把“定制参数表/规格对照表”放在后续主图中，需点击主图缩略图并截图查看。
3. **图文详情层（懒加载长图）**：
   - 先定位/点击 `图文详情` 锚点，再用 `page.mouse.wheel(0, 750~1200)` 分段滚动 + `waitForTimeout(400)` 触发图片懒加载；
   - 分段截图并用视觉检查参数表与实测图（每次 2–3 屏，步幅不宜过大以免跳过表格）。

## 6. 交付规范与安全红线

- **结构化输出字段**：每个推荐项须包含 `店铺名`、`商品标题`、`精简直链（仅保留 item id，附 skuId 备注）`、`实核 SKU 参数（材质/关键尺寸/起售单位）`、`实时价格（区分券后/原价）`、`货期`。
- **区分实核与待确认**：页面未明确标注的参数（如公差、单件米数、特殊定制能力）必须显式列为“需向客服确认项”，严禁猜测补全。
- **主机事实核验**：主代理汇报结果前，须对照系统返回的 `BROWSER_HOST_FACTS` 核实实际访问域名（`taobao.com` / `tmall.com`），不引用未访问页面。
- **只读边界**：默认仅执行浏览、搜索、切 SKU、截屏等只读调研动作；未经用户明确要求，**严禁**加入购物车、提交订单、支付或向客服发送消息。
