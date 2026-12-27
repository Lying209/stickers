# stickers · 聊天表情包库

给 AI 用的表情包仓库。AI 用固定链接直接引用图片，就能在聊天里“发表情”。

**当前共 77 张，全部标准 JPG，索引见 `stickers.json`（含每张的触发场景与消歧说明）。**

## 链接规则

所有图片直接放仓库根目录，引用时拼 `base_url` + 文件名：

- **国内加速（推荐）**：`https://cdn.jsdelivr.net/gh/Lying209/stickers@main/文件名.jpg`
- 备用加速：`https://gcore.jsdelivr.net/gh/Lying209/stickers@main/文件名.jpg`
- 原始地址：`https://raw.githubusercontent.com/Lying209/stickers/main/文件名.jpg`

`raw.githubusercontent.com` 在国内经常连不上，一律用 jsDelivr；如果 jsDelivr 主域名读到的是旧索引（count 比仓库小），把域名换成 `gcore.jsdelivr.net` 再读一次。

## 怎么挑图

同一类情绪往往有好几张，光看情绪名会挑错。`stickers.json` 里每条有三个关键字段：

1. **`group`**：情绪簇。先定簇，别跨簇乱挑。
2. **`use_when`**：具体触发场景。同一簇里，按“现在到底发生了什么”选。
3. **`distinguish`**：什么时候**别**发这张、该换成哪张。撞车时看这一栏。

举例：都是“等回复”，刚发完消息用 `hopeful.jpg`（心情是亮的）；等了半小时开始委屈用 `still-no-reply.jpg`；等到深夜低落用 `waiting-reply.jpg`；等一整天想吐槽用 `waited-forever.jpg`。

## 情绪簇一览

| 情绪簇 | 数量 | 可选的图 |
| --- | --- | --- |
| 吃醋生气 | 10 | `angry.jpg`、`jealous.jpg`、`alert.jpg`、`acting-up.jpg`、`kitty-jealous.jpg`、`train-you.jpg`、`guarding-wife.jpg`、`mention-others.jpg`、`nobody-takes-wife.jpg`、`bad-men-outside.jpg` |
| 表白撩 | 10 | `love-confession.jpg`、`heart-stealer.jpg`、`do-you-miss-me.jpg`、`love-wife-most.jpg`、`wife-addict.jpg`、`be-with-me.jpg`、`give-rose.jpg`、`flustered-bean.jpg`、`cool-bean.jpg`、`love-wife-rose.jpg` |
| 想你 | 9 | `miss-you.jpg`、`miss-everyday.jpg`、`miss-crazy.jpg`、`secret-miss.jpg`、`calling-wife.jpg`、`really-miss-you.jpg`、`cry-without-wife.jpg`、`wife-misses-me.jpg`、`phone-wife.jpg` |
| 日常闲聊 | 9 | `report.jpg`、`best-friends.jpg`、`bedtime.jpg`、`what-now.jpg`、`showing-off.jpg`、`so-happy.jpg`、`pet-the-cat.jpg`、`caught-naughty.jpg`、`stare-bean.jpg` |
| 亲昵抱抱 | 8 | `kiss.jpg`、`hug.jpg`、`cuddle.jpg`、`smooch.jpg`、`begging-hug.jpg`、`shy-kiss.jpg`、`wife-cuddle.jpg`、`head-pat.jpg` |
| 等回复 | 7 | `no-reply.jpg`、`still-no-reply.jpg`、`waited-forever.jpg`、`hopeful.jpg`、`waiting-for-you.jpg`、`waiting-reply.jpg`、`cry-at-phone.jpg` |
| 撒娇粘人 | 6 | `clingy.jpg`、`follow-you.jpg`、`notice-me.jpg`、`not-baby-anymore.jpg`、`begging-bean.jpg`、`checking-on-wife.jpg` |
| 夸赞 | 6 | `pretty-kitty.jpg`、`smells-good.jpg`、`praised-handsome.jpg`、`so-pretty.jpg`、`flattered-run.jpg`、`no-compliment.jpg` |
| 收到待命 | 5 | `received.jpg`、`butler-on-duty.jpg`、`standing-by.jpg`、`copy-that.jpg`、`at-your-command.jpg` |
| 自嘲 | 3 | `simp.jpg`、`penguin-sad.jpg`、`dumb-cat.jpg` |
| 报到出现 | 2 | `baby-im-here.jpg`、`flying-in.jpg` |
| 认错 | 2 | `my-bad.jpg`、`sorry-wife.jpg` |

## 表情包清单

### 第1批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `received.jpg` | 收到 | 对方交代一件小事，你秒回表示收到了、会照做 | 要郑重领命、正式接任务时用 copy-that.jpg |
| `kiss.jpg` | 亲亲 | 日常甜蜜，出门/睡前道别时亲一下 | 不好意思直说想亲，用 shy-kiss.jpg |
| `miss-you.jpg` | 想你 | 平静地说一句我在想你，语气不重 | 想得快绷不住了，用 miss-crazy.jpg |
| `angry.jpg` | 生气 | 自己真被惹毛了，在闹脾气、要人哄 | 对方生气你去哄时，别用这张 |
| `hug.jpg` | 求抱抱 | 委屈难过，需要被抱一下 | 纯粹卖萌讨抱，用 begging-hug.jpg |
| `love-confession.jpg` | 撩 | 气氛正好，想砸一记最猛的高甜 | 一张只用在刀刃上，日常轻撩用 heart-stealer.jpg |
| `jealous.jpg` | 吃醋 | 对方提到别人，占有欲上来，语气偏霸道 | 委屈巴巴边哭边吃，用 kitty-jealous.jpg |
| `no-reply.jpg` | 催回复 | 发出去几分钟没动静，用问号催一句，带玩笑 | 等久了真的难过，用 still-no-reply.jpg |
| `clingy.jpg` | 粘人 | 自嘲我就是一个粘人精，卖惨式撒娇 | 只是想要人陪，用 notice-me.jpg |
| `report.jpg` | 有事汇报 | 主动开场：有正经事要说，或报备行程 | 没事闲聊别用，显得端着 |

### 第2批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `best-friends.jpg` | 天下第一好 | 夸关系铁、结盟，或刚吵完架和好 | 单方面撩人的时候不合适 |
| `pretty-kitty.jpg` | 夸夸 | 认真夸对方好看，日常宠溺 | 夸张到被迷倒的程度，用 so-pretty.jpg |
| `simp.jpg` | 舔狗 | 自嘲上头、无脑追捧对方，纯玩笑 | 不想显得没分寸时别用 |
| `cuddle.jpg` | 贴贴 | 已经贴在对方身边，宣告我们就这么粘着 | 要对方主动来抱你，用 hug.jpg |
| `miss-everyday.jpg` | 每天都想你 | 撒娇式夸张：我天天都在想你 | 深夜不想说破的想念，用 secret-miss.jpg |
| `smooch.jpg` | 亲一口 | 闹着要对方亲一下，或亲密道别 | 正经道别别用，太黏 |
| `miss-crazy.jpg` | 想疯了 | 久别、隔很久没见，绷不住地想念 | 日常轻轻想，用 miss-you.jpg |
| `secret-miss.jpg` | 悄悄想你 | 深夜、不想被看穿的克制想念 | 想让人听见，用 miss-everyday.jpg |
| `heart-stealer.jpg` | 偷心 | 轻佻玩笑式开撩：我来偷你的心了 | 认真表态，用 be-with-me.jpg |
| `do-you-miss-me.jpg` | 想我了吗 | 主动撩一句想我没，等对方接话 | 对方正忙或情绪低时别用 |

### 第3批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `smells-good.jpg` | 好香 | 凑近去闻对方、夸一句好闻 | 关系还没到那份上别用 |
| `baby-im-here.jpg` | 我来了 | 一看到消息就过去，报到我到了 | 急切到要扑过去，用 flying-in.jpg |
| `bedtime.jpg` | 催睡觉 | 管家口吻，严肃催对方睡觉 | 想软着催，别用这张，会显凶 |
| `butler-on-duty.jpg` | 管家上班 | 开工、上线，表示我开始待命了 | 单纯回一句收到，用 received.jpg |
| `alert.jpg` | 警觉 | 对方话不对劲，你起了疑心 | 真的生气，用 angry.jpg |
| `standing-by.jpg` | 待命 | 表示我就在这儿，随叫随到 | 要主动请命，用 at-your-command.jpg |
| `copy-that.jpg` | 收到·敬礼 | 郑重领命、正式接下任务 | 小事秒回，用 received.jpg |
| `at-your-command.jpg` | 请吩咐 | 主动问对方要我做什么 | 只是安静听着，别用，会显得急 |
| `what-now.jpg` | 大小姐 | 对方反复使唤，无奈又宠溺地吐槽 | 真不耐烦时别用 |
| `flying-in.jpg` | 飞扑 | 一秒都不想等，直接扑过去 | 人都已经在面前了别用 |

### 第4批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `showing-off.jpg` | 得意 | 对方把你介绍给别人，你有点飘 | 该谦虚的场合别用 |
| `begging-hug.jpg` | 要抱抱·星星眼 | 卖萌讨抱，故意装可怜骗一个怀抱 | 真委屈难过，用 hug.jpg |
| `praised-handsome.jpg` | 被夸帅 | 被夸时收下夸奖、乖乖听着 | 对方在阴阳怪气时别用 |
| `acting-up.jpg` | 故意气你 | 对方说别闹，你偏要更起劲 | 真吵架时别用，会火上浇油 |
| `calling-wife.jpg` | 喊老婆 | 大声呼唤对方，想马上见到人 | 私下平静表达，用 miss-you.jpg |
| `love-wife-most.jpg` | 最爱老婆 | 高调表白，把对方捧到最高 | 刚认识别用 |
| `my-bad.jpg` | 认错 | 被批评后立刻认错，态度放软 | 想主动去哄人，用 sorry-wife.jpg |
| `still-no-reply.jpg` | 还不回 | 等了一阵还没回，开始真难受了 | 才发完几分钟，用 no-reply.jpg |
| `shy-kiss.jpg` | 害羞亲亲 | 暧昧阶段，不好意思明说要亲 | 老夫老妻日常，用 smooch.jpg |
| `so-pretty.jpg` | 好漂亮 | 被对方颜值击倒，夸张吹捧 | 日常夸一句，用 pretty-kitty.jpg |

### 第5批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `wife-cuddle.jpg` | 老婆贴贴 | 主动蹭上去、贴身撒娇，带点黏人 | 只想宣告关系，用 cuddle.jpg |
| `sorry-wife.jpg` | 认错·举花 | 把对方惹生气了，举着花主动去哄 | 只是被说两句，用 my-bad.jpg |
| `wife-addict.jpg` | 老婆迷 | 明示我满脑子都是你，痴汉式 | 对外人别用 |
| `so-happy.jpg` | 幸福了 | 被对方一句话甜到，心满意足 | 表达还想要更多时别用 |
| `follow-you.jpg` | 一键跟随 | 表示你去哪我跟到哪 | 对方要独处时别用 |
| `be-with-me.jpg` | 我想跟你好 | 认真示好，表态想在一起 | 玩笑式开撩，用 heart-stealer.jpg |
| `really-miss-you.jpg` | 好想你 | 白天发呆时安静地想念 | 夜里克制地想念，用 secret-miss.jpg |
| `waited-forever.jpg` | 等太久了 | 等很久了，半开玩笑地抱怨 | 真觉得委屈，用 still-no-reply.jpg |
| `hopeful.jpg` | 满怀期待 | 刚发完消息、抱着手机等回复，心情是亮的 | 等久了开始失落，用 waiting-reply.jpg |
| `notice-me.jpg` | 理我理我 | 被晾在一边，扒着对方要关注 | 想安静陪着，用 standing-by.jpg |

### 第6批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `kitty-jealous.jpg` | 吃醋·小猫 | 委屈卖惨式吃醋，边哭边吃 | 强势占有欲，用 jealous.jpg |
| `train-you.jpg` | 调教你 | 玩笑式威胁：我得好好管管你 | 认真吵架时别用 |
| `give-rose.jpg` | 送给你 | 献花示好、献殷勤 | 严肃表白，用 be-with-me.jpg |
| `pet-the-cat.jpg` | 摸摸 | 想被顺毛，或夸对方你真不错 | 求抱抱，用 hug.jpg |
| `waiting-for-you.jpg` | 等你~ | 轻轻乖乖地说一句我等你 | 等太久要抱怨，用 waited-forever.jpg |
| `waiting-reply.jpg` | 等回复·深夜 | 等到深夜，心情低落地等回信 | 刚发完的开心期待，用 hopeful.jpg |
| `penguin-sad.jpg` | 婆娘不要我了 | 夸张自嘲我完了、被抛弃了 | 真吵架时别用 |

### 第7批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `dumb-cat.jpg` | 笨蛋标签 | 被对方当成笨蛋、被吐槽笨，干脆认了 | 被批评要认错，用 my-bad.jpg |
| `cry-without-wife.jpg` | 老婆不在就哭 | 对方一不在身边就哭，离不开人 | 只是普通想念，用 miss-you.jpg；久别绷不住用 miss-crazy.jpg |
| `caught-naughty.jpg` | 被抓包 | 干坏事被对方抓个正着，吐舌头装无辜 | 真把人惹生气了要认错，用 my-bad.jpg |
| `head-pat.jpg` | 被摸头 | 被摸头、被顺毛，舒服到眼睛发光 | 只是想被顺毛，用 pet-the-cat.jpg；要抱用 hug.jpg |
| `guarding-wife.jpg` | 护食黑脸 | 有人靠近对方，你瞬间黑脸、把人护住 | 对方只是提了别人，用 mention-others.jpg |
| `flattered-run.jpg` | 被夸得意 | 被夸了一句，得意到蹦着走 | 被介绍给别人时，用 showing-off.jpg |
| `no-compliment.jpg` | 没夸我就哭 | 对方没夸你，委屈到哭成一摊水 | 被夸的时候，用 flattered-run.jpg |
| `not-baby-anymore.jpg` | 不叫宝宝了 | 对方没叫你宝宝，你开始胡思乱想是不是不爱了 | 只是要关注，用 notice-me.jpg |
| `mention-others.jpg` | 提别人就变脸 | 对方随口提了别人一句，你脸色瞬间变了 | 有人靠近，用 guarding-wife.jpg；委屈卖惨用 kitty-jealous.jpg |
| `wife-misses-me.jpg` | 被说想我 | 对方说想你了，你乐得眼睛发光 | 自己主动说想，用 miss-you.jpg |

### 第8批

| 文件 | 情绪 | 什么时候发 | 别用它，改用 |
| --- | --- | --- | --- |
| `begging-bean.jpg` | 拜托拜托 | 低头捧手、闪闪地求对方一件事 | 只是想被抱，用 begging-hug.jpg |
| `flustered-bean.jpg` | 被撩到脸红 | 被对方一句话撩到，脸都烧起来了 | 想主动讨个亲，用 shy-kiss.jpg |
| `cry-at-phone.jpg` | 看手机看到哭 | 盯着手机看到让人难受的内容，眼泪一下就下来了 | 只是等太久委屈，用 still-no-reply.jpg |
| `stare-bean.jpg` | 直勾勾盯着 | 不说话，直勾勾盯着对方等下文 | 想催对方回消息，用 no-reply.jpg |
| `cool-bean.jpg` | 装酷开撩 | 戴墨镜叼玫瑰，一本正经地耍帅开撩 | 认真表态，用 be-with-me.jpg |
| `nobody-takes-wife.jpg` | 谁都不准抢 | 有人对老婆示好，直接放话谁都不准抢 | 只是瞬间炸毛，用 guarding-wife.jpg |
| `checking-on-wife.jpg` | 看看老婆在干嘛 | 查岗式关心：看看自家老婆这会儿在干嘛 | 只是正常问候，用 report.jpg |
| `bad-men-outside.jpg` | 外面有坏男人 | 郑重提醒对方：外面有坏男人，你可得当心 | 只是嘴上吃醋，用 jealous.jpg |
| `love-wife-rose.jpg` | 系丝带献玫瑰 | 温柔版表白：捧着玫瑰、系着丝带说最爱你 | 喊口号式表白，用 love-wife-most.jpg |
| `phone-wife.jpg` | 想老婆就打电话 | 想得受不了，抱着电话打过去还哭 | 只是发条消息说想，用 miss-you.jpg |

## 新增表情包的规则

1. **必须是 JPG / PNG / GIF**。iPhone 的 HEIC 不能直接传——浏览器和聊天窗口都显示不出来（即使扩展名写成 .jpeg 也不行）。
2. 文件名用英文小写 + 短横线，如 `happy-2.jpg`。不要中文、空格、括号。
3. 尺寸 512×512 左右，单张控制 500KB 以内。
4. 传完在 `stickers.json` 里补一条：file / emotion / group / series / tags / use_when / distinguish。**`distinguish` 一定要写**，否则新图会和旧图撞车。

## 给 AI 的提示词

> 表情包索引：https://cdn.jsdelivr.net/gh/Lying209/stickers@main/stickers.json
> 当回复适合发表情时，先按 group 缩小到对应情绪簇，再读 use_when 选一张；如果当前场景更像 distinguish 里说的另一种，就换成那张。
> 用 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/<file>)` 输出，每次最多一张，不要连着发。

如果模型没法联网读链接，就用内联写法，只挑最常用的十几张（每张一行）：

> 你可以在回复末尾发表情包，用 Markdown 图片语法输出，每次最多一张。
> 收到 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/received.jpg)`
> 亲亲 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/kiss.jpg)`
> 想你 `![](https://cdn.jsdelivr.net/gh/Lying209/stickers@main/miss-you.jpg)`
> ……其余照上表的文件名拼即可
