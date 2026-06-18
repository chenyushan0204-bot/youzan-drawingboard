# 飞书 SVG 画板 · 硬规则

这些规则适用于所有版式，是飞书画板媒介的客观限制，不因版式不同而改变。
经过实际验证，必须遵守。

---

## 形状规则

**只能用以下原生形状**，这些形状在飞书里是真实可编辑的元素：
- `<rect>`（方形/圆角方形，通过 `rx` 控制圆角）
- `<circle>` / `<ellipse>`
- `<line>` / `<polyline>`（直线连接，模拟箭头）
- `<text>` / `<tspan>`

**禁止使用**：
- `<polygon>`、`<path>`（贝塞尔曲线）— 会被渲染成扁平图片，不可编辑，且显示效果差
- 有机形状：圆角流体、叶片、波浪、花朵、人物插画、不规则剪影等
- 任何需要 `<path>` 才能绘制的复杂图形

**如果参考内容里有有机图形**：只保留它的配色，用矩形和圆形重新搭建结构。

---

## 颜色规则

**透明度完全无效**。`opacity`、`fill-opacity`、`stroke-opacity` 在飞书里全部渲染为不透明。
**8 位 hex 色值（如 `#4FC3F718`）同样无效**，alpha 通道会被忽略或渲染异常。
要表现「浅色」或「淡色」，必须直接使用浅色 **6 位 hex** 实色（可用白底混合预计算），不能用 `rgba`、alpha 通道或后缀拼接。

**禁止使用**：
- `<linearGradient>` / `<radialGradient>`（渐变）
- `<filter>`（滤镜/模糊）
- `<pattern>`（纹理）
- `<clipPath>` / `<mask>`（裁切/遮罩）

---

## 字体规则

飞书画板只有一种字体（Noto Sans SC），**永远不要设置 `font-family`**。
字体变化只能通过：
- `font-size`（字号）
- `font-weight`（粗细，如 bold）
- `letter-spacing`（字间距）
- `text-transform`（大小写）

文字一律用 `<text>` 或 `<tspan>`，**不要把文字转成 `<path>` 轮廓**。

---

## 阴影规则

**不支持 CSS 阴影或滤镜阴影。**

需要阴影效果时，用「实心偏移复制」模拟：
- 复制一个相同形状（相同 rx、相同宽高）
- 用深色实心填充
- 将其放在原形状后面，偏移 3–6px
- 放在同一个 `<g rotate()>` 组内，确保旋转时阴影一起转

---

## 文字溢出规则

飞书的文字按字符逐个渲染（CJK 约 1em，拉丁约 0.6em），**容易溢出**。

要求：
- 所有文字框必须留出足够内边距，不贴边
- 长文本必须用多行 `<tspan>` 手动换行，不能让单行文字超过框宽
- 不要通过缩小字号来塞更多文字，宁可换行或简化内容
- **标题区必须配宽 rect 容器**（如商家画像卡标题区宽 370px），文字放在容器内；商家名超过 14 字截断加「…」

---

## 画布规则

**没有固定画布比例**，不要强制 16:9 或 A4。

- 坐标空间宽度 **520**（与 `LAYOUTS.md` 版式模板一致），高度由内容决定
- 内容决定边界，不要给画板加硬边框
- 所有元素不能超出右侧和底部，留足出血（至少 12px，约 2% 画布宽）
- 生成时严格按版式模板的 viewBox 尺寸，不要自行缩放或改用其他宽度

---

## 构建和验证流程

每次生成后必须执行以下步骤：

```bash
# 步骤 1：本地渲染为 PNG
npx -y @larksuite/whiteboard-cli@^0.2.11 \
  -i <dir>/board.svg \
  -o <dir>/board.png \
  -f svg

# 步骤 2：自动检查（会标记文字溢出和形状重叠）
npx -y @larksuite/whiteboard-cli@^0.2.11 \
  -i <dir>/board.svg \
  -f svg --check
```

**必须打开 board.png 看图**，检查以下问题后再继续：
1. 文字是否溢出方块
2. 元素之间是否有意外重叠
3. 右侧或底部是否有被裁切的内容
4. 数字和标签是否贴着边框（没有内边距）

发现问题 → 修改 SVG → 重新渲染 → 再看图。循环直到干净。

---

## 写入飞书和最终验证

```bash
# 写入飞书画板
npx -y @larksuite/whiteboard-cli@^0.2.11 \
  -i <dir>/board.svg --to openapi --format json \
  | lark-cli whiteboard +update \
    --whiteboard-token <tok> \
    --source - --input_format raw \
    --idempotent-token <unique-string> \
    --overwrite --as user

# 查看真实画板效果
lark-cli whiteboard +query \
  --whiteboard-token <tok> \
  --output_as image \
  --output <dir> --as user
```

**注意**：PNG 导出对**文字颜色**的渲染不可靠（常显示为黑色）。
验证文字颜色时，用 `--output_as raw` 查看存储的 hex 值，或直接在飞书文档里看真实效果。

---

## 创建新文档和画板块

如果用户没有指定目标文档：

```bash
# 创建新文档，含一个空白画板块
lark-cli docs +create --api-version v2 \
  --content '<title>文档标题</title><whiteboard type="blank"></whiteboard>' \
  --as user
```

从返回结果中取 `block_token`，用于后续写入操作。

如果要追加到已有文档，先 fetch 文档结构，找到目标位置，追加 `<whiteboard type="blank"></whiteboard>` 块后再写入。
