# 任务：按设计稿重做 silimind.net 首页（中文首页 index.html）

## 背景
- 本站是**静态站点**（纯 HTML/CSS/JS，无构建）。中文首页 = 仓库根 `index.html`。
- 设计参考图在 `design-refs/`：
  - `ref-05.jpg`（2720×1530）：**官网首屏** 大稿（横版）——本次主要依据
  - `ref-04.jpg`（1344×756）：视觉手册「03 应用示例」页（含 官网首屏 / 演示文稿 / 社媒封面 三个小样）
  - `ref-02.jpg`（1664×2496）：**竖版**（移动端）版式参考
  - `hero-main.png`（5461×3072）：首屏主图原图（已压缩为 `images/hero-main.jpg` / `images/hero-main-1200.jpg`）

## 品牌规范（权威，必须遵守）
- 紫（主色）`#9141F0` ／ 黄（强调）`#FCDA21` ／ 米白（页面底）`#F7F4EC` ／ 白（卡片）`#FFFFFF` ／ 正文黑 `#1A1A1A`
- 派生：深紫 `#6A1FD4`（文字/链接/hover）、浅紫 `#A96BF5`、次级底 `#F1EDE4`、描边 `rgba(26,26,26,.12)`
- Logo：`images/logo-silimind.svg`（词标，导航 + footer 已用）；favicon 已生成 `favicon.svg`

## 首屏文案（已从设计稿读出，照用）
- 小标签：`AI Agent`
- 主标题：**重新定义 Sales + Marketing 的组织级智能**
- 副标题：把线索、跟进、内容与复盘交给同一套智能体，团队只需要做决定。
- 按钮：**免费开始**（主，紫底白字）｜**看 Demo**（次）
- 小字：无需信用卡
- 右侧：主图（`images/hero-main.jpg`，可用 srcset 1200/2400）
- 布局：桌面两栏（左文案 ~50% / 右主图 ~50%），移动端上下堆叠

## 菜单（照设计稿）
产品 ｜ 解决方案 ｜ 客户故事 ｜ 定价 ｜ 文档 ＋ 右上 **登录**
- 目标链接沿用：/products /solutions /cases /#pricing /developers 与 https://agent.silimind.net/
- 桌面横排显示；≤960px 折叠为汉堡菜单（现有 `.sm-toggle` 逻辑保留）

## 硬性约束
- **保留** GA4 片段（`G-RJ7HH4824R`）、favicon、注册链接（`https://agent.silimind.net/register`）、联系方式与页脚现有信息链接
- **不要动**：`baidu_verify_*.html`、其它语言目录（en/ja/ko/zh）、其它页面文件（本次只改根 `index.html`）
- 首屏以下区块：按现有内容重构配色与视觉（米白底 + 紫/黄点缀 + 白卡片），保持原有信息与链接不丢失；版式向设计稿靠拢（左文右图、卡片化、紫色 CTA 带、深色 footer 可选）
- 无障碍：正文对比度 ≥ 4.5:1（大字 ≥ 3:1）；不要出现浅底浅字
- 输出必须是有效 HTML（标签闭合、div 平衡）；不要引入外部依赖/CDN
- 保持 `<title>` 与 meta description 语义正确（可微调，勿留旧主题冲突文案）

## 交付
- 改好 `index.html`（如需新样式文件可加，但保持无构建）
- 完成后用 3–6 行说明改了什么、有哪些取舍
