# stickers · 聊天表情包库

给 AI 用的表情包仓库。图片传上来之后，AI 通过固定链接直接引用，就能在聊天里“发表情”了。

## 目录结构

```
stickers/       所有表情图片（png / gif / webp）
stickers.json   索引文件：文件名 ↔ 情绪标签 ↔ 使用场景
```

## 链接规则

传一张 `stickers/happy.png`，它就有两个固定地址：

- **国内加速（推荐）**：`https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers/happy.png`
- 原始地址：`https://raw.githubusercontent.com/Lying209/stickers/main/stickers/happy.png`

注意：`raw.githubusercontent.com` 在国内经常连不上，建议一律用 jsDelivr 那条。

## 怎么加一张表情包

1. 把图改名成**英文小写**，例如 `happy.png`、`cry.gif`。不要用中文、空格、括号（URL 里会变成一长串 `%E8%A1%A8` 编码）。
2. 上传到 `stickers/` 目录。
3. 在 `stickers.json` 的 `stickers` 数组里加一条：

```json
{
  "file": "happy.png",
  "emotion": "开心",
  "tags": ["开心", "笑", "哈哈", "赞同"],
  "usage": "表达高兴、认可、庆祝"
}
```

## 给 AI 的提示词

**基础版**（表情包不多时，直接把清单写进人设）：

> 你可以在回复末尾发表情包，用 Markdown 图片语法输出：
> 开心 → `![开心](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers/happy.png)`
> 无语 → `![无语](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers/speechless.png)`

**进阶版**（表情包多了以后，让 AI 先读索引再选图）：

> 表情包索引：https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers.json
> 当回复适合发表情时，先读索引，挑最贴合当前情绪的 file，然后用
> `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers/<file>)` 输出。每次最多一张，不要连着发。

## 命名建议

| 文件名 | 情绪 |
| --- | --- |
| `happy.png` | 开心 |
| `speechless.png` | 无语 |
| `cry.gif` | 哭 |
| `ok.gif` | 好 / 收到 |
| `angry.png` | 生气 |
| `shy.png` | 害羞 |

## 图片建议

- 格式：png / gif / webp
- 尺寸：宽 512px 左右
- 体积：单张控制在 500KB 以内，太大 AI 客户端加载会慢
