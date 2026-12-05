# Vibe Shopping

**Vibe Shopping** 是一个面向 Browser Use / AI 浏览器自动化场景的 **淘宝 & 天猫（`taobao.com` / `tmall.com`）商品调研与 SKU 核价 Skill**，同时支持 **OpenAI Codex（Desktop / CLI）** 与 **Antigravity**。

它从真实的工业与科研耗材采购调研实践中提炼而来，专门解决大模型操作淘宝桌面端网页时最容易踩中的几类工程坑。

## 核心特性与解决的问题

- **双运行时原生适配**：
  - **OpenAI Codex**：提供 `agents/openai.yaml` 与 [references/codex.md](./references/codex.md)，适配 Codex 内置 `browser` / `chrome` 插件（`claimTab` 认领已登录 Chrome 标签页、`browserAuth` 二维码安全移交、REPL 持久句柄与默认视口规范）以及外部 Playwright MCP。
  - **Antigravity**：适配内置 `browser` 子代理、用户接管恢复流程与 `BROWSER_HOST_FACTS` 事实核验。
- **登录态与风控合规**：先验登录态，遇扫码登录或滑块/人机验证立刻暂停交由用户手工接管；严禁绕过风控，并在接管恢复后通过新建核验页或显式导航避免落入 `about:blank`。
- **防误触发风控与温和节流**：单线程串行与单轮浏览预算控制（2–3 组关键词、3–6 个核心商品、按需点选目标 SKU），页面切换 `2–4 s` / 页内交互 `0.8–1.5 s` 非固定节流，并内置 L1 软限流退避、L2 滑块熔断及过验降级保护与 L3 硬阻断停机机制（严禁篡改指纹或绕过验证码）。
- **双标签页稳定工作流**：Tab A 常驻搜索/店铺 `category.htm` 列表，Tab B 单页复用来回巡检详情页，避免标签页爆炸与触发频控。
- **SKU 遍历防超时与防脏读**：单步控量（3–5 次点击 / 2–3 张截图），针对多维 SKU 互斥禁用态使用短超时跳过，并在每次点击后校验 URL 中 `skuId=` 是否变更后再读取券后价与原价，绝不轻信列表页“起售价”。
- **三层规格核查**：覆盖 HTML `参数信息` 文本、主图图集（第 2–5 张参数表）以及 `图文详情` 懒加载长图（分段下拉 + 视觉读取），避免漏掉公差、壁厚、定制区间等图片参数。
- **严格只读与事实核验**：显式区分“已实核参数”与“需向客服确认项”，禁止未经授权的加购、下单、支付与发消息行为。

## 仓库结构

```text
vibe-shopping/
├── SKILL.md               # Skill 主体说明、核心工作流与运行时路由表
├── agents/
│   └── openai.yaml        # OpenAI Codex UI 元数据与隐式触发策略
├── references/
│   └── codex.md           # OpenAI Codex 专用运行细则（内置 browser/chrome 插件 & Playwright MCP）
├── README.md              # 项目介绍与安装指南
├── LICENSE                # MIT License
└── .gitignore             # 本地系统与编辑器临时文件忽略规则
```

## 安装与使用

### 1. OpenAI Codex

推荐安装到 Codex 标准全局技能目录 `~/.agents/skills/vibe-shopping`（或兼容目录 `~/.codex/skills/vibe-shopping`）：

```bash
git clone https://github.com/minzi9102/vibe-shopping.git ~/.agents/skills/vibe-shopping
```

Windows PowerShell：

```powershell
git clone https://github.com/minzi9102/vibe-shopping.git "$env:USERPROFILE\.agents\skills\vibe-shopping"
```

安装并重启/刷新 Codex 后：
- 显式调用：在对话中使用 `$vibe-shopping`（例如：`$vibe-shopping 帮我在淘宝查一下 33G 针头和 PE10 软管的现货 SKU 和价格`）。
- 隐式调用：已开启 `allow_implicit_invocation: true`，直接要求 Codex 在淘宝/天猫检索选品或核对 SKU 价格时会自动加载本 Skill。
- 若本机启用了 Codex 内置 `browser` / `chrome` 插件，建议先在 Chrome 登录淘宝，让 Codex 直接通过 `claimTab` 认领已登录标签页，体验更稳定。

### 2. Antigravity

克隆到任意发现路径即可生效：

```bash
git clone https://github.com/minzi9102/vibe-shopping.git ~/.agents/skills/vibe-shopping
# 或 Antigravity 全局配置目录
git clone https://github.com/minzi9102/vibe-shopping.git ~/.gemini/config/skills/vibe-shopping
```

## License

[MIT](./LICENSE)
