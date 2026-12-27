# stickers · 聊天表情包库

给 AI 用的表情包仓库。AI 用固定链接直接引用图片，就能在聊天里“发表情”。

**当前共 50 张，均为标准 JPG / PNG，无 HEIC，索引见 `stickers.json`。**

## 链接规则

所有图片直接放仓库根目录，引用时拼 `base_url` + 文件名：

- **国内加速（推荐）**：`https://cdn.jsdelivr.net/gh/Lying209/stickers@main/文件名.jpg`
- 原始地址：`https://raw.githubusercontent.com/Lying209/stickers/main/文件名.jpg`

`raw.githubusercontent.com` 在国内经常连不上，一律用 jsDelivr。

## 表情包清单

### 第一批 · 撒娇小狗 / 白猫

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

### 第二批 · 手绘小狗（蓝绿底）

| 文件 | 情绪 | 适用场景 |
| --- | --- | --- |
| `best-friends.jpg` | 天下第一好 | 夸关系铁、和好 |
| `pretty-kitty.jpg` | 夸夸 | 夸对方好看 |
| `simp.jpg` | 舔狗 | 自嘲上头 |
| `cuddle.jpg` | 贴贴 | 要亲昵接触 |
| `miss-everyday.jpg` | 每天都想你 | 持续想念 |
| `smooch.jpg` | 亲一口 | 索吻、道别 |
| `miss-crazy.jpg` | 想疯了 | 强烈想念、久别 |
| `secret-miss.jpg` | 悄悄想你 | 深夜暗戳戳 |
| `heart-stealer.jpg` | 偷心 | 撩人、心动 |
| `do-you-miss-me.jpg` | 想我了吗 | 求关注、撒娇 |

### 第三批 · 小狗管家（西装）

| 文件 | 情绪 | 适用场景 |
| --- | --- | --- |
| `smells-good.jpg` | 好香 | 夸好闻、贴上来 |
| `baby-im-here.jpg` | 我来了 | 看到消息就扑 |
| `bedtime.jpg` | 催睡觉 | 严肃管家口吻 |
| `butler-on-duty.jpg` | 管家上班 | 开工报到 |
| `alert.jpg` | 警觉 | 怀疑、有诈 |
| `standing-by.jpg` | 待命 | 随叫随到 |
| `copy-that.jpg` | 收到（敬礼） | 正式领命 |
| `at-your-command.jpg` | 请吩咐 | 主动请命 |
| `what-now.jpg` | 大小姐 | 无奈吐槽、宠溺 |
| `flying-in.jpg` | 飞扑 | 急切冲过去 |

### 第四批 · 老婆系列（带场景小字）

| 文件 | 情绪 | 适用场景 |
| --- | --- | --- |
| `showing-off.jpg` | 得意 | 被介绍给别人时 |
| `begging-hug.jpg` | 要抱抱（星星眼） | 讨抱抱、卖萌 |
| `praised-handsome.jpg` | 被夸帅 | 被夸时乖巧 |
| `acting-up.jpg` | 故意气你 | 越不让越起劲 |
| `calling-wife.jpg` | 喊老婆 | 撒娇呼唤 |
| `love-wife-most.jpg` | 最爱老婆 | 高调表白 |
| `my-bad.jpg` | 认错 | 犯错被说 |
| `still-no-reply.jpg` | 还不回 | 等消息委屈哭 |
| `shy-kiss.jpg` | 害羞亲亲 | 暧昧索吻 |
| `so-pretty.jpg` | 好漂亮 | 被颜值迷倒 |

### 第五批 · 老婆贴贴 / 等消息

| 文件 | 情绪 | 适用场景 |
| --- | --- | --- |
| `wife-cuddle.jpg` | 老婆贴贴 | 蹭上来撒娇 |
| `sorry-wife.jpg` | 认错（举花） | 惹生气后讨好 |
| `wife-addict.jpg` | 老婆迷 | 满脑子都是你 |
| `so-happy.jpg` | 幸福了 | 被甜到、满足 |
| `follow-you.jpg` | 一键跟随 | 去哪都跟着 |
| `be-with-me.jpg` | 我想跟你好 | 认真表白示好 |
| `really-miss-you.jpg` | 好想你 | 托腮发呆想念 |
| `waited-forever.jpg` | 等太久了 | 等得花儿都谢了 |
| `hopeful.jpg` | 满怀期待 | 抱手机等消息 |
| `notice-me.jpg` | 理我理我 | 被冷落求关注 |

## 新增表情包的规则

1. **必须是 JPG / PNG / GIF**。iPhone 的 HEIC 不能直接传——浏览器和聊天窗口都显示不出来（即使扩展名写成 .jpeg 也不行）。
2. 文件名用英文小写 + 短横线，如 `happy-2.jpg`。不要中文、空格、括号。
3. 尺寸 512×512 左右，单张控制 500KB 以内。
4. 传完在 `stickers.json` 里补一条（file / emotion / tags / usage）。

## 给 AI 的提示词

表情包到 50 张后，推荐用“读索引”的写法，不用把人设塞满：

> 表情包索引：https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers.json
> 当回复适合发表情时，先读索引，挑最贴合当前情绪的 file，用
> `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/<file>)` 输出。每次最多一张，不要连着发。

如果模型没法联网读链接，就用内联写法，格式如下（每张一行，可按需只取常用的十几张）：

> 你可以在回复末尾发表情包，用 Markdown 图片语法输出，每次最多一张。
> 收到 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/received.jpg)`
> 亲亲 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/kiss.jpg)`
> 想你 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/miss-you.jpg)`
> ……其余照上表的文件名拼即可
