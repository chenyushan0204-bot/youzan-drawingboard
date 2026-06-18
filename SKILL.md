---
name: youzan-drawingboard
version: 1.0.0
description: 有赞 CSM 专属飞书画板技能。用户写完飞书文档后，读取内容，自动判断版式和配色，在原文段落后插入可编辑的飞书画板，实现图文并茂。不替代原文，只补充可视化。需要 lark-cli 已安装并完成认证。
---

# Youzan Drawingboard

适配了有赞CSM 团队工作场景的飞书文档配图工具。写完文档 → 自动配图 → 插入原文后。

9 种内容版式（5 对内 + 4 对外）× 3 套配色。不问用户选什么，直接判断、直接做。

画廊预览：https://chenyushan0204-bot.github.io/youzan-drawingboard/

---

## ⚠️ 前置检查（必须先过，缺一不做）

```bash
lark-cli --version          # 检查是否安装
lark-cli config list        # 检查是否已登录
```

未安装：
```bash
npm install -g @larksuite/cli
lark-cli config init --new   # 扫码登录
lark-cli auth login
```

未完成认证 → 停止，告知用户完成后再来。

---

## 工作流

### Step 1：读文档

```bash
lark-cli docs +fetch --doc-token <token> --as user
```

没有指定段落就读全文，识别主要内容类型。

### Step 2：场景路由 → 自动选版式

读 `LAYOUTS.md` 了解版式结构，按下表命中触发信号最多的版式：

| 内容信号                           | 版式         | 适用方向 |
| ------------------------------ | ---------- | ---- |
| 商家名+行业 / GMV / 健康度 / 机会点风险点    | 商家画像卡（01）  | 对内   |
| 拜访类型+日期 / 亮点/待改进/下步行动 / 评分     | 访后复盘卡（02）  | 对内   |
| 百分比+达标 / 交付率/续费率/KPI / 环比      | 数据看板（03）   | 对内   |
| M1/M2/M4/M9 / 里程碑/节点/阶段 / 新人入职 | 里程碑时间线（04） | 对内   |
| 案例+商家名 / 核心问题/解决方案/成果 / A类B类   | 内部案例卡（05）  | 对内   |
| 成果/阶段汇报 / 增长/提升 / 给商家看         | 阶段成果卡（06）  | 对外   |
| vs/对比 / 旗舰版/至尊版 / 升级前后         | 方案对比卡（07）  | 对外   |
| 案例分享+商家对象 / 同类/同行业 / 给客户看      | 行业案例卡（08）  | 对外   |
| 项目进度/阶段总结 / 已完成/进行中 / 给商家的汇报   | 项目阶段卡（09）  | 对外   |

同时命中多个 → 选命中信号数最多的。命中相同 → 优先对内。

**判断完直接说一句话，然后继续。不要问确认。**

> 例：「内容是 Q2 业绩数据，选了数据看板 + 深色配色。」

### Step 3：自动选配色

读 `THEMES.md`，每个版式 3 套，**默认选第 1 套**。

用户要换配色时，接受日常说法并映射：

| 用户说 | 动作 |
|---|---|
| "换个正式的" / "商务一点" | 选第 2 套 |
| "换个冷色" / "蓝色系" | 选含蓝色的套 |
| "换个暖一点的" | 选含暖棕/橙色的套 |
| "深色版" | 选以深色为主背景的套 |
| "给我看看其他选项" | 列出该版式 3 套的场景描述，让用户选 |

### Step 4：生成 SVG + 本地验证

读 `RULES.md` 了解飞书 SVG 硬规则。

1. **提取内容**：从原文提取关键信息填入版式。**不编造，信息不足标注「待填写」**。
2. **构建 SVG**：坐标空间宽 **520**（见 `LAYOUTS.md`），只用 rect/circle/ellipse/line/text，不用 path/渐变/滤镜/透明度；浅色用 6 位 hex 实色，禁止 8 位 alpha hex。
3. **本地渲染验证**（不可跳过）：
   ```bash
   npx -y @larksuite/whiteboard-cli@^0.2.11 \
     -i <dir>/board.svg -o <dir>/board.png -f svg
   
   npx -y @larksuite/whiteboard-cli@^0.2.11 \
     -i <dir>/board.svg -f svg --check
   ```
4. **看图修正**：打开 board.png，检查：文字溢出 / 元素重叠 / 内容被裁切 / 数字贴边没内边距。发现问题 → 改 SVG → 重新渲染。循环到干净为止。

### Step 5：写入飞书文档

```bash
# 目标文档没有画板块时，先创建（或追加）
lark-cli docs +create --api-version v2 \
  --content '<title>文档标题</title><whiteboard type="blank"></whiteboard>' \
  --as user

# 写入 SVG
npx -y @larksuite/whiteboard-cli@^0.2.11 \
  -i <dir>/board.svg --to openapi --format json \
  | lark-cli whiteboard +update \
    --whiteboard-token <tok> \
    --source - --input_format raw \
    --idempotent-token <unique-string> \
    --overwrite --as user

# 查看真实效果
lark-cli whiteboard +query \
  --whiteboard-token <tok> \
  --output_as image --output <dir> --as user
```

**注意**：PNG 导出对文字颜色渲染不可靠（常显示黑色）。验证文字颜色用 `--output_as raw` 看 hex 值，或直接在飞书里看。

### Step 6：交付

给用户三样东西：
1. **飞书文档链接**（打开就能看到画板已插入）
2. **画板预览图**
3. **一句话说明**：版式 + 配色 + 如何换

> 例：「已在「月度业绩」段落后插入数据看板（深色配色），适合 QBR 汇报用。想换亮色版本说「换配色」就行。」

---

## 沟通原则

- 判断完直接做，不问用户要哪个版式、哪套配色
- 告知用户的只有：选了什么、为什么、怎么改
- 信息不够不编造，标「待填写」
- 配色描述用场景语言（「适合发给商家微信」），不说设计术语（「饱和度」「色相」）

---

## 文件说明

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 本文件，入口和工作流 |
| `LAYOUTS.md` | 9 种版式的结构定义和触发信号 |
| `THEMES.md` | 27 套配色方案（9版式×3套）及场景描述 |
| `RULES.md` | 飞书 SVG 画板的硬规则（形状/颜色/字体/阴影限制） |
| `index.html` | 画廊预览页，展示所有版式效果 |
