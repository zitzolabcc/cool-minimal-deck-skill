# Cool Minimal Deck Skill

**性冷淡杂志风 × 强打击力直球策略提案** —— 专治“碎图乱贴、小图标堆砌、报告腔黑话”的 AI PPT 风格 Skill。

给它一份业务简报或策略大纲，直接产出**整块压图、零细碎装饰、克制高级且句句直击要害**的商业演示稿。

---

## 核心风格特征

- **克制性冷淡风**：大面积纯白留白 × 深冷暗调光影 × 单一高纯度冷静主色（默认 `#0046C8`，可一键换肤），冷静高级、不喧哗不油腻。
- **整块压图，拒绝稀碎**：全部采用电影级实景大片，顶天立地全出血或 `0px` 零缝隙直角硬切拼图，绝无浮空小图、白边、圆角和投影。
- **零细碎辅助元素**：彻底消灭扁平小图标、背景点线底纹、阴影卡片与手机壳框，只靠实心色块、极细直线与留白建立秩序。
- **极端字重反差 × 直球文案**：超大极细体拉出杂志呼吸感，粗体主色/警示色大字一锤定音；去黑话、说人话，每页只打透一个判断。

---

## Demo 展示 · 5 页《KOS 增长破局》实战简报

以下 5 页均由本 Skill 直接生成并经 PowerPoint 实机导出（可点击直接下载可编辑原稿 👉 **[KOS-Strategy-Brief.pptx](./demo/KOS-Strategy-Brief.pptx)**）：

**01 · 封面｜全出血电影级暗调大片 + 左侧负空间极简标题**
![Slide 01 - Cover](./assets/01-cover.png)

**02 · 行业环境｜左 42% 顶天立地竖图 + 右 58% 纯白大留白直球诊断**
![Slide 02 - Environment](./assets/02-environment.png)

**03 · 切入逻辑｜顶栏 30% 建筑光影压图 + 下方三块无边框实心色块**
![Slide 03 - Why KOS](./assets/03-why-kos.png)

**04 · 正向红利｜上半屏三联 0px 无缝大片 + 下半屏品牌主色硬切四大红利**
![Slide 04 - Benefits](./assets/04-benefits.png)

**05 · 现实代价｜左 68% 纯白犀利揭短 + 右 32% 顶天立地冷峻竖图**
![Slide 05 - Risks](./assets/05-risks.png)

---

## 一键安装与使用

### 1. 安装 Skill（Claude Code / Antigravity / Codex / OpenCode 通用）

```bash
mkdir -p ~/.agents/skills/cool-minimal-deck
curl -fsSL https://raw.githubusercontent.com/zitzolabcc/cool-minimal-deck-skill/main/SKILL.md \
  -o ~/.agents/skills/cool-minimal-deck/SKILL.md
```

或直接克隆整个仓库（含 `SKILL.md` 与可编辑 PPTX Demo）：

```bash
git clone https://github.com/zitzolabcc/cool-minimal-deck-skill.git
```

### 2. 对话调用示例

```text
请使用 cool-minimal-deck skill，根据以下资料输出一份 5 页商业策略 PPT（16:9 PPTX）。
严格遵守性冷淡风、全出血压图、零细碎装饰与去黑话直球文案，品牌主色使用 #0046C8（可替换为任意主色）。
```

### 3. 直接下载 Demo PPTX 套用

不想写提示词？直接下载仓库里的 [demo/KOS-Strategy-Brief.pptx](./demo/KOS-Strategy-Brief.pptx)，在 PowerPoint / Keynote / WPS 中替换图片填充与文字即可直接复用版式。

---

*MIT License · [LICENSE](./LICENSE)*
