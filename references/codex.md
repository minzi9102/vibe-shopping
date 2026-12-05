# OpenAI Codex 运行时适配指南

本文档面向 **OpenAI Codex（Desktop / CLI）** 环境，补充 `vibe-shopping` 在 Codex 内置 `browser` / `chrome` 插件（`node_repl`）以及外部 Playwright MCP 下的具体调用细则。

## 1. 触发与放置路径

- **推荐放置路径**：`~/.agents/skills/vibe-shopping/`（Codex 全局默认发现路径，跨项目共享）。
- **兼容路径**：`~/.codex/skills/vibe-shopping/`。
- **触发方式**：用户显式调用 `$vibe-shopping`，或提问涉及在淘宝/天猫浏览检索商品、查看店铺目录、核对可选 SKU 实时价格与图文参数时由 Codex 自动匹配激活（受 `agents/openai.yaml` 控制）。

---

## 2. Codex 内置 `browser` / `chrome` 插件（`node_repl`）适配

### 2.1 复用已有 Chrome 登录态
- 若用户已在本地 Chrome 打开淘宝/天猫，或在对话中以 Tab Mention 指向某标签页，先解析或调用 `browser.user.openTabs()`，精确核对目标对象的 `providerTabId`、`title` 与 `url` 后再调用 `browser.user.claimTab(tab)` 接管已有会话，避免重新登录或触发额外风控。
- 严禁猜测 tab ID；必须使用当前 `openTabs()` 返回的精确对象。

### 2.2 持久化 REPL 句柄与防误刷新
- 在 `node_repl` 中使用 `const` 保存 `browser`、`searchTab`（Tab A）和 `detailTab`（Tab B）句柄（若仅可变引用用 `let` 重新赋值），不要使用 `globalThis` 或每轮反复重新获取句柄。
- 若目标标签页已处于目标 URL 上，**不要**对同一 URL 再次调用 `goto()`，以免刷新丢失当前登录态、筛选条件或已选 SKU 状态。

### 2.3 视口规范（遵循 `viewport` capability）
- 默认保持浏览器当前桌面视口，**不要在初始化时无故调用 `viewport.set()`**（包括不要单纯为了截图好看而缩放）。
- 仅当默认视口过窄导致 SKU 选项区或详情参数表被横向裁切、无法准确核查时，临时调用 `viewport.set({ width: 1280, height: 800 })`，并在任务结束前调用 `viewport.reset()` 恢复。

### 2.4 登录与风控移交（遵循 `browserAuth` 与中断规范）
- **扫码登录移交**：当淘宝弹出登录页或二维码登录界面时，优先使用 `browserAuth` 安全能力移交二维码：
  ```js
  const browserAuth = await tab.capabilities.get("browserAuth");
  await browserAuth.request({
    origin: new URL(await tab.url()).origin,
    fields: [],
    qr_code: true,
  });
  ```
  严禁通过 Playwright/视觉解析、打印、拼接或猜测二维码目标链接；严禁在聊天中索要密码、短信验证码或口令。
- **滑块 / CAPTCHA 边界与熔断分级**：`browserAuth` 不用于人机验证。一旦出现 L2 滑块、点选验证码或防机器人校验，立即停止自动化操作，自然提示用户自行在浏览器中完成验证；即使用户过验后要求继续，恢复后也须将页面切换间隔提高至 `4–6 秒` 并将本轮剩余商品收敛到 `1–2` 个核心项。若遇到 L1 软限流（价格/详情异常为空、“访问受限”），退避 `10–30 秒` 最多确认 1 次；若遇到 L3 强制登出、短信/人脸核验或 `493` 拦截，立刻彻底终止会话。
- **合规底线**：严禁任何对抗性绕过行为（不得篡改指纹、注入反检测脚本、逆向签名或尝试自动识别/破解滑块）。
- **登录后页面卡死恢复**：若登录完成后原标签页或弹窗处于空白、转圈、超时状态，**第一时间新建标签页核验登录态**，不要轮询旧标签页：
  ```js
  const vTab = await browser.tabs.new();
  await vTab.goto(targetOrigin);
  await vTab.getAXState();
  ```
- **人工中断接管**：若扩展或用户按停接管导致操作中断，用自然语言向用户概括（例如“已在浏览器中暂停操作”），不要输出内部 runtime 报错、retry 或插件原始错误栈。

### 2.5 状态检查、SKU 点击与截图规范
- **按需选用最便宜的状态检查**：
  - 定位控件、检查 SKU 是否禁用时优先使用 `await tab.getAXState()` 或 `await tab.playwright.domSnapshot()`；
  - 读取主图参数表或 `图文详情` 懒加载图片时再触发 JPEG 截图，避免每步同时请求全量 DOM 快照和截图。
- **多维 SKU 防卡死、温和节流与 `skuId` 校验**：
  - 优先用 `tab.playwright.locator(...)`（加 `{ exact: true }` 或使用稳定节点引用）点击，单个商品仅点选命中目标参数的 SKU（默认 `≤ 5–8 个`）；
  - 对单个 SKU 点击设置短超时（如 `{ timeout: 2000 }`）配合 `try/catch` 跳过互斥禁用选项；
  - 遵循温和节流：页内动态交互（切 SKU 查价/主图/滚动）之间保留 `0.8–1.5 秒` 非固定停顿，页面级切换（换商品详情/翻页/新搜索）保留 `2–4 秒` 非固定停顿；通过 `await tab.url()` 核对 `skuId=` 更新后再读取页面券后价与原价。
- **图片展示**：若向用户展示截图，按 Codex 规范使用 Markdown 图片语法 `![说明](image_path)` 内联呈现。

---

## 3. Codex + Playwright MCP / 外部浏览器 MCP 适配映射

若当前 Codex 会话未启用内置 `browser` 插件而连接了 Playwright MCP（或同类浏览器 MCP），按以下工具映射执行同一套淘宝/天猫工作流：

| 操作环节 | Playwright MCP 对应动作 | 执行要点 |
| :--- | :--- | :--- |
| 双标签页管理 | `browser_tabs`（list / select / new） | 保持 Tab A（搜索/店铺页）与 Tab B（详情页）各 1 个，避免不断开新页 |
| 页面与禁用态检查 | `browser_snapshot` | 在点击 SKU 前读取可访问性树，识别互斥禁用态并定位精确元素 `ref` |
| 搜索与切换 SKU | `browser_type` / `browser_click` | 拆分短关键词搜索（单轮 2–3 组、仅前 1–2 页）；单品仅点选目标 SKU（≤5–8 个），单次轮次控制点击 3–5 个且间隔 `0.8–1.5 秒` |
| 批量抽链接与校验 | `browser_evaluate` | 在搜索页批量抽取 `item.taobao.com` / `detail.tmall.com` ID 与标题；切换详情页间隔 `2–4 秒`；点击 SKU 后校验 `location.href` 中的 `skuId=` 再读价 |
| 主图与详情图读取 | `browser_evaluate`（`window.scrollBy`）+ `browser_take_screenshot` | 点击第 2–5 张主图缩略图或 `图文详情` 锚点后分段滚动 `750–1200 px`，等待 `400 ms` 触发懒加载再截屏 |
