# Vibe Shopping

**Vibe Shopping** 是一个面向 Browser Use / AI 浏览器自动化场景的 **淘宝 & 天猫（`taobao.com` / `tmall.com`）商品调研与 SKU 核价 Skill**。

它从真实的工业与科研耗材采购调研实践中提炼而来，专门解决大模型操作淘宝桌面端网页时最容易踩中的几类工程坑。

## 核心特性与解决的问题

- **登录态与风控合规**：先验登录态，遇扫码登录或滑块/人机验证立刻暂停交由用户手工接管；严禁绕过风控，并在接管恢复后通过 `setViewportSize(1280, 800)` + 显式导航避免落入 `about:blank`。
- **双标签页稳定工作流**：Tab A 常驻搜索/店铺 `category.htm` 列表，Tab B 单页复用来回巡检详情页，避免标签页爆炸与触发频控。
- **SKU 遍历防超时与防脏读**：单步控量（3–5 次点击 / 2–3 张截图），针对多维 SKU 互斥禁用态使用短超时跳过，并在每次点击后校验 URL 中 `skuId=` 是否变更后再读取券后价与原价，绝不轻信列表页“起售价”。
- **三层规格核查**：覆盖 HTML `参数信息` 文本、主图图集（第 2–5 张参数表）以及 `图文详情` 懒加载长图（分段 `mouse.wheel` + 视觉读取），避免漏掉公差、壁厚、定制区间等图片参数。
- **严格只读与事实核验**：显式区分“已实核参数”与“需向客服确认项”，禁止未经授权的加购、下单、支付与发消息行为。

## 仓库结构

```text
vibe-shopping/
├── SKILL.md       # Skill 主体说明与操作规范（YAML frontmatter + 6 大章节）
├── README.md      # 项目介绍与安装指南
├── LICENSE        # MIT License
└── .gitignore     # 本地系统与编辑器临时文件忽略规则
```

## 安装使用

将本仓库克隆到你的 Agent 全局 Skill 目录即可生效：

### Antigravity / 通用 `~/.agents/skills`

```bash
git clone https://github.com/minzi9102/vibe-shopping.git ~/.agents/skills/vibe-shopping
```

或安装到 Antigravity 全局配置目录：

```bash
git clone https://github.com/minzi9102/vibe-shopping.git ~/.gemini/config/skills/vibe-shopping
```

Windows PowerShell 示例：

```powershell
git clone https://github.com/minzi9102/vibe-shopping.git "$env:USERPROFILE\.agents\skills\vibe-shopping"
```

## License

[MIT](./LICENSE)
