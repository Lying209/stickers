# stickers · 聊天表情包库

给 AI 用的表情包仓库。AI 用固定链接直接引用图片，就能在聊天里“发表情”。

**当前已有 20 张，均为标准 JPG（无 HEIC），索引见 `stickers.json`。**

## 链接规则

所有图片直接放仓库根目录，引用时拼 `base_url` + 文件名：

- **国内加速（推荐）**：`https://cdn.jsdelivr.net/gh/Lying209/stickers@main/文件名.jpg`
- 原始地址：`https://raw.githubusercontent.com/Lying209/stickers/main/文件名.jpg`

`raw.githubusercontent.com` 在国内经常连不上，一律用 jsDelivr。

## 表情包清单

### 第一批（撒娇小狗 / 白猫）

| 文件 | 情绪 | 适用场景 |
| --- | --- | --- |
| `received.jpg` | 收到 | 秒回、卖乖 |
| `kiss.jpg` | 亲亲 | 贴贴、道别 |
| `miss-you.jpg` | 想你 | 表达想念 |
| `angry.jpg` | 生气 | 装生气、抗议 |
| `hug.jpg` | 求抱抱 | 委屈求安慰 |
| `love-confession.jpg` | 撩 | 高甜表白 |
| `jealous.jpg` | 吃醋 | 占有欲发作 |
| `no-reply.jpg` | 催回复 | 对方久不回 |
| `clingy.jpg` | 粘人 | 自嘲撒娇 |
| `report.jpg` | 有事汇报 | 报备、找话题 |

### 第二批（手绘小狗 / 蓝绿底）

| 文件 | 情绪 | 适用场景 |
| --- | --- | --- |
| `best-friends.jpg` | 天下第一好 | 夸关系铁、和好 |
| `pretty-kitty.jpg` | 夸夸 | 夸对方好看 |
| `simp.jpg` | 舔狗 | 自嘲上头、无脑掷 |
| `cuddle.jpg` | 贴贴 | 要亲昵接触 |
| `miss-everyday.jpg` | 每天都想你 | 持续想念 |
| `smooch.jpg` | 亲一口 | 索吻、道别 |
| `miss-crazy.jpg` | 想疯了 | 强烈想念、久别 |
| `secret-miss.jpg` | 悄悄想你 | 深夜暗戳戳 |
| `heart-stealer.jpg` | 偷心 | 撩人、心动 |
| `do-you-miss-me.jpg` | 想我了吗 | 求关注、撒娇 |

## 新增表情包的规则

1. **必须是 JPG / PNG / GIF**。iPhone 的 HEIC 不能直接传——浏览器和聊天窗口都显示不出来（即使扩展名写成 .jpeg 也不行）。
2. 文件名用英文小写 + 短横线，如 `happy-2.jpg`。不要中文、空格、括号。
3. 尺寸 512×512 左右，单张控制 500KB 以内。
4. 传完在 `stickers.json` 里补一条（file / emotion / tags / usage）。

## 给 AI 的提示词

**基础版**（粘进人设就能用）：

> 你可以在回复末尾发表情包，用 Markdown 图片语法输出，每次最多一张，不要连着发。
> 收到 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/received.jpg)` / 亲亲 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/kiss.jpg)` / 想你 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/miss-you.jpg)` / 生气 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/angry.jpg)` / 求抱抱 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/hug.jpg)` / 撩 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/love-confession.jpg)` / 吃醋 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/jealous.jpg)` / 催回复 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/no-reply.jpg)` / 粘人 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/clingy.jpg)` / 有事汇报 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/report.jpg)` / 天下第一好 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/best-friends.jpg)` / 夸夸 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/pretty-kitty.jpg)` / 舔狗 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/simp.jpg)` / 贴贴 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/cuddle.jpg)` / 每天都想你 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/miss-everyday.jpg)` / 亲一口 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/smooch.jpg)` / 想疯了 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/miss-crazy.jpg)` / 悄悄想你 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/secret-miss.jpg)` / 偷心 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/heart-stealer.jpg)` / 想我了吗 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/do-you-miss-me.jpg)`

**进阶版**（表情包再多以后，让 AI 先读索引再选图）：

> 表情包索引：https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers.json
> 当回复适合发表情时，先读索引，挑最贴合当前情绪的 file，用
> `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/<file>)` 输出。每次最多一张。
