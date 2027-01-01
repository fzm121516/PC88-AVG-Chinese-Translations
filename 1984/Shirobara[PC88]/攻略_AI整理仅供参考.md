# 白玫瑰连环杀人事件 · PC-88 中文逐步攻略

参考[日文完整流程](https://oldavg.blog.shinobi.jp/%E3%81%95%EF%BD%9E%E3%81%9D%20-18-%E3%80%80%E7%99%BD%E3%83%90%E3%83%A9%E9%80%A3%E7%B6%9A%E6%AE%BA%E4%BA%BA%E4%BA%8B%E4%BB%B6/%E7%99%BD%E3%83%90%E3%83%A9%E9%80%A3%E7%B6%9A%E6%AE%BA%E4%BA%BA%E4%BA%8B%E4%BB%B6%E6%94%BB%E7%95%A5%E3%80%80-%E5%AE%8C%E5%85%A8%E3%83%8D%E3%82%BF%E3%83%90%E3%83%AC-)及[PC-88 攻略索引](https://hori3948.g2.xrea.com/link/link-pc88.html)。原文未注明实测机型。另有 [PC-88 通关视频](https://www.youtube.com/watch?v=OykChcxr4fo)。以下含剧透。本路线已在 PC-88 汉化盘走到 THE END。

切换调查方式时输入 `investigate`。菜单默认是现场调查，按一次空格切到搜查住宅，两次切到询问证人。回车确认。人物用 `call` 加名字传唤。见到“按回车继续”时先翻页，等到双箭头出现再输入下一条指令。

## 1　堇来报警

1. 标题按 N。等堇开口，按回车。每条指令输入后用回车提交，看到“按回车继续”时先读完再翻页。
2. 依次输入 `name`、`family`、`home where`。记下家人和住址，听完正夫的补充。
3. 输入 `look letter`、`read letter`，读完恐吓信。回车推进来电和出警，进入三项菜单。

## 2　松吉遇害

选“现场调查”。依次输入 `look body`、`look wound`、`finder`、`look belongings`。注意第一发现人是武夫。查看白玫瑰后，连续两次按提示翻页。输入 `investigate`，空格一次选“搜查住宅”，回车确认。

### 搜查住宅

地图用数字 1、2、3 选楼层，空格切换房间，回车进入。以下各行均从该楼层的初始位置计算。每行完成后输入 `0` 回车返回地图，最后一行直接转讯问。

| 房间 | 选房 | 操作 | 获得 |
|---|---|---|---|
| 厨房 | 一楼默认 | `look drawer` → `take scissors` | 花剪 |
| 兰子的房间 | 2，空格两次 | `look bed` → `take blueprint` → `look desk` → `look jewels` → `look ring` → `take ring` | 设计图、戒指 |
| 藤夫的房间 | 2，空格三次 | `look desk` → `look diary` → `take diary` | 日记 |
| 武夫的房间 | 3 | `look desk` → `look knife` → `take knife` | 折刀 |
| 堇的房间 | 3，空格一次 | `look doll` 两次 → `take charm` | 护身符 |
| 百合的房间 | 3，空格两次 | `look bed` → `look handkerchief` → `look blood` → `take handkerchief` | 沾有 O 型血的手帕 |

### 第一次讯问

1. 输入 `investigate`，空格两次选“询问证人”。输入 `call fujio`，连续两次 `secret`。第二次回答要翻页，再输入 `someone who`，确认消息来自兰子。
2. 对每位嫌疑人先问年龄、职业、血型、爱好、家人和不在场证明，再核实证词。依次输入 `age`、`job`、`bloodtype`、`hobby`、`family`、`alibi`、`verify`。
3. 接着问白玫瑰、秘密和堇的母亲。分别问对松吉、樱、藤夫、武夫、兰子、百合、堇、植木的看法。
4. 依次出示信、花剪、设计图、戒指、日记、折刀、护身符和手帕。对每人都做完第 2 至 4 步。
5. 依次向兰子和百合追问和义送的手帕，再传唤武夫，追问发现松吉时的情况。返回现场调查。

本次实测按藤夫、樱、兰子、百合、武夫、堇、植木的顺序逐人完成第 2 至 4 步。对应姓名为 `fujio`、`sakura`、`ranko`、`yuri`、`takeo`、`sumire`、`ueki`。

- 第 3 步依次输入 `whiterose`、`secret`、`sumires mother`。问看法用 `matsukichi opinion`，再把第一个词换成 `sakura`、`fujio`、`takeo`、`ranko`、`yuri`、`sumire`、`ueki`。
- 第 4 步用 `show` 加物品名，顺序为 `letter`、`scissors`、`blueprint`、`ring`、`diary`、`knife`、`charm`、`handkerchief`。
- 第 5 步向兰子和百合分别输入 `kazuyoshi gift shoupa`，向武夫输入 `matsukichi discover`。

## 3　兰子遇害

1. 依次看遗体、痕迹，问第一发现人，检查右手。查看领带夹，再拿走。
2. 转住宅搜查。到二楼浴室，查看洗衣机、吹风机，再拿走吹风机。
3. 转讯问。先传唤武夫问不在场证明，再叫堇，确认取得口红，追问发现兰子时的情况。
4. 对每位在场嫌疑人询问并核实不在场证明，依次出示领带夹、吹风机和口红。最后切换到植木以外的证人，再转现场调查。

现场依次输入 `look body` → `look mark` → `finder` → `look hand` → `look tiepin` → `take tiepin`。住宅选 2，空格一次，回车。输入 `look washer` → `look dryer` → `take dryer`。

讯问时输入 `call takeo` → `alibi` → `call sumire` → `ranko discover`。按堇、武夫、樱、植木、藤夫、百合的顺序逐人输入 `alibi` → `take verify` → `show tiepin` → `show dryer` → `show lipstick`。武夫刚才已回答过，直接从核实开始。百合回答完后正夫报告新命案。

## 4　植木和义遇害

1. 连续查遗体两次，再看桌子、酒瓶、酒杯。拿走酒杯，查看遗留物。
2. 转讯问，向所有在场嫌疑人询问并核实不在场证明，再出示酒杯。
3. 回住宅逐间搜索毒药。到一楼和室查看柜子，查看药物，再拿走。
4. 再次讯问，首先叫堇，确认香水已加入证物。向每位嫌疑人依次出示药物、香水。
5. 问樱是谁杀的人，再向堇指出杀人的说法是谎言，最后追问真凶。继续读完供述及最后一问，直到片尾。

### 末案按键顺序

1. `look body` 两次 → `look table` → `look bottle` → `look glass` → `take glass` → `look belongings`。
2. 按藤夫、樱、百合、武夫、堇的顺序，逐人输入 `alibi` → `take verify` → `show glass`。
3. 按一楼至三楼的顺序，分别选遍 6、5、3 个房间。每次从地图选楼后按空格切换。可调查的房间输入 `search poison`，然后 `0` 返回。四个空房会自行返回。二楼樱的房间也必须查，即使正夫说没找到毒药。再进一楼第三间和室，输入 `look wardrobe` → `look medicine` → `take medicine`。
4. 依次传唤堇、藤夫、百合、武夫、樱。逐人输入 `show medicine`、`show perfume`。堇主动拿出香水，向她再出示时会提示已经看过。
5. 保持樱在场，输入 `killed who` → `call sumire` → `killed lie` → `culprit who`。按回车读完樱的供述和正夫的告别，直到出现 THE END。


## 指令速查

| 中文 | 可输入的拼音、英文及别名 |
| --- | --- |
| 是 | `shi`、`yes` |
| 否 | `fou`、`no`、`bu` |
| 询问 | `xunwen`、`ask`、`wen` |
| 传唤 | `chuanhuan`、`call`、`jiao` |
| 出示 | `chushi`、`show` |
| 看 | `kan`、`look`、`view` |
| 调查 | `diaocha`、`examine`、`inspect`、`check` |
| 拿 | `na`、`take`、`qu` |
| 阅读 | `yuedu`、`read`、`du` |
| 打开 | `dakai`、`open` |
| 搜索 | `sousuo`、`search` |
| 存档 | `cundang`、`save` |
| 笨蛋 | `bendan`、`idiot` |
| 拍打 | `paida`、`hit` |
| 打破 | `dapo`、`break` |
| 信 | `xin`、`letter` |
| 姓名 | `xingming`、`name`、`mingzi` |
| 年龄 | `nianling`、`age` |
| 职业 | `zhiye`、`job`、`work` |
| 家人 | `jiaren`、`family` |
| 不在场 | `buzaichang`、`alibi` |
| 核实 | `heshi`、`verify` |
| 事情 | `shiqing`、`story`、`talk` |
| 凶手 | `xiongshou`、`culprit`、`accuse` |
| 药 | `yao`、`medicine`、`drug` |
| 证据 | `zhengju`、`evidence` |
| 伤痕 | `shanghen`、`wound`、`scratch` |
| 桌子 | `zhuozi`、`table` |
| 书桌 | `shuzhuo`、`desk` |
| 床 | `chuang`、`bed` |
| 抽屉 | `chouti`、`drawer` |
| 血液 | `xueye`、`blood`、`xue` |
| 橱柜 | `chugui`、`cupboard` |
| 衣柜 | `yigui`、`wardrobe` |
| 书 | `shu`、`book` |
| 搜查 | `soucha`、`investigate` |
| 头绪 | `touxu`、`clue` |
| 哪里 | `nali`、`where` |
| 寄信人 | `jixinren`、`sender` |
| 家 | `jia`、`home`、`house` |
| 居住 | `juzhu`、`live` |
| 血型 | `xuexing`、`bloodtype` |
| 爱好 | `aihao`、`hobby` |
| 看法 | `kanfa`、`opinion` |
| 秘密 | `mimi`、`secret` |
| 礼物 | `liwu`、`gift` |
| 发现 | `faxian`、`discover` |
| 玫瑰 | `meigui`、`rose` |
| 母亲 | `muqin`、`mother` |
| 谁 | `shei`、`who`、`shui` |
| 撒谎 | `sahuang`、`lie` |
| 杀害 | `shahai`、`killed` |
| 藤夫 | `tengfu`、`fujio` |
| 樱 | `ying`、`sakura` |
| 兰子 | `lanzi`、`ranko` |
| 百合 | `baihe`、`yuri` |
| 武夫 | `wufu`、`takeo` |
| 堇 | `jin`、`sumire` |
| 植木 | `zhimu`、`ueki` |
| 和义 | `heyi`、`kazuyoshi` |
| 松吉 | `songji`、`matsukichi` |
| 自己 | `ziji`、`self` |
| 领带夹 | `lingdaijia`、`tiepin` |
| 酒杯 | `jiubei`、`glass` |
| 口红 | `kouhong`、`lipstick` |
| 手帕 | `shoupa`、`handkerchief` |
| 小刀 | `xiaodao`、`knife` |
| 日记 | `riji`、`diary` |
| 香水 | `xiangshui`、`perfume` |
| 剪刀 | `jiandao`、`scissors` |
| 花剪 | `huajian`、`shears` |
| 护身符 | `hushenfu`、`charm` |
| 戒指 | `jiezhi`、`ring` |
| 吹风机 | `chuifengji`、`dryer` |
| 设计图 | `shejitu`、`blueprint` |
| 状况 | `zhuangkuang`、`condition` |
| 白玫瑰 | `baimeigui`、`whiterose` |
| 什么 | `shenme`、`what` |
| 堇的 | `jinde`、`sumires` |
| 某人 | `mouren`、`someone` |
| 为什么 | `weishenme`、`why` |
| 道歉 | `daoqian`、`sorry` |
| 身世 | `shenshi`、`birth` |
| 发现人 | `faxianren`、`finder` |
| 振作 | `zhenzuo`、`focus` |
| 尸体 | `shiti`、`body` |
| 痕迹 | `henji`、`mark` |
| 花 | `hua`、`flower` |
| 酒瓶 | `jiuping`、`bottle` |
| 珠宝 | `zhubao`、`jewels` |
| 洗衣机 | `xiyiji`、`washer` |
| 遗留物 | `yiliuwu`、`belongings` |
| 娃娃 | `wawa`、`doll` |
| 手 | `shou`、`hand` |
| 毒药 | `duyao`、`poison` |
| 氰化钾 | `qinghuajia`、`cyanide` |
