# 照魔镜的传说｜PC-88 简体中文 v0.11 测试版

Shoumakyou no Densetsu [FD] · 照魔鏡の伝説 · STARCRAFT · 1986

**开始游戏**　把整个目录放在可写的英文路径下，双击 `QUASI88.exe`。看到标题按 Enter。源尘斋出现后，等左下方的输入光标闪烁，输入 `I` 并回车，再按 Enter 进入牢房。

**开局第一步**　键入 `YIDONG BEIRU` 或 `MOVE MATTRESS`，输入栏应显示「移动 被褥」。回车后西墙会露出洞口。接着打开 [中文逐步攻略](攻略_AI整理仅供参考.md)，从第 1.2 节的第 2 步继续。

## 文件与换盘

| 驱动器 | 启动盘 | 换盘时 |
|---|---|---|
| Drive1 | SHOUMAKYOU_CN_v0.11-DiskA.d88 | 常驻，保管存档 |
| Drive2 | SHOUMAKYOU_CN_v0.11-DiskB.d88 | 按中文提示在 B、C 间切换 |

建议用游戏内的 SAVE GAME 和 RESTORE GAME 保存、恢复进度。模拟器即时存档跨进程恢复曾出现异常，请勿将它作为唯一备份。

用模拟器的 Drive2 菜单或 F12 选择磁盘。选文件后返回游戏，按 Enter。不要复位。启动设置见 `quasi88.ini`。模拟器版本为 QUASI88 0.7.4，V2、8 MHz。

- [汉化使用说明](汉化使用说明.txt) 包含按键、存读档、换盘和故障排查。
- [攻略](攻略_AI整理仅供参考.md) 包含 5 章连续路线，包含公主遗书、玻璃球挑战和密室留言。
- `translation_master.jsonl` 为 UTF-8 译文主稿，含原盘字节、逻辑偏移、D88 文件位置、中文和输入映射。原文使用游戏自制字表转写。
- 游戏从盘内脚本和配套 `ROM/n88knj1.rom` 读取中文。请保留同目录字库、DLL 和配置。授权信息见 `LICENSES.txt` 与 `ChillBitmap_16px_License.txt`。

## 输入速查

先切到英文键盘，关闭假名锁定。按键不分大小写，每次只提交一条命令。动词和对象之间用一个半角空格。输入完整词会自动显示中文，退格按原始字母逐个删除。英语与无声调拼音可以混输。没有候选框，未匹配的字母会保留。对象必须在当前场景中有对应动作。

| 中文 | 英语 | 拼音或混输 |
|---|---|---|
| 移动 被褥 | MOVE MATTRESS | YIDONG BEIRU |
| 调查 男人 | LOOK MAN | DIAOCHA MAN |
| 打开 窗户 | OPEN WINDOW | DAKAI CHUANGHU |
| 给 望远镜 | GIVE TELESCOPE | GEI WANGYUANJING |
| 存档 游戏 | SAVE GAME | CUNDANG YOUXI |
| 读档 游戏 | RESTORE GAME | DUDANG YOUXI |

「英语或罗马音」一列列出游戏识别的指令。屋顶可输入 ROOF，原作拼写 LOOF 也有效。物品栏中马蹄铁的括号内是拼音 MATITIE，英文为 HORSESHOE。N 指北，否定请完整输入 NO。v 代替拼音中的 ü。遇到同音词，按表中完整名称输入，如敲 QIAO、桥梁 QIAOLIANG、竹林 ZHULIN、柱子 ZHUZI。


### 方向与状态

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 北 | bei | N | north |
| 南 | nan | S | south |
| 东 | dong | E | east |
| 西 | xi | W | west |
| 上 | shang | U | up、climb |
| 下 | xia | D | down |
| 物品 | wupin | I | inv、inventory |
| 现身 | xianshen | MIERO | — |
| 隐身 | yinshen | KIERO | — |
| 时间 | shijian | TIME | — |

### 物品

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 戒指 | jiezhi | RING | — |
| 鱼 | yu | FISH | — |
| 扫帚 | saozhou | BROOM | — |
| 壶 | hu | POT | vase |
| 簪子 | zanzi | HAIRPIN | hair、pin |
| 斧头 | futou | AX | axe |
| 钥匙 | yaoshi | KEY | — |
| 望远镜 | wangyuanjing | TELESCOPE | — |
| 锄头 | chutou | HOE | — |
| 影子 | yingzi | SHADOW | — |
| 球 | qiu | BALL | — |
| 蜡烛 | lazhu | CANDLE | — |
| 风箱 | fengxiang | BELLOWS | — |
| 羽织 | yuzhi | COAT | — |
| 马蹄铁 | matitie | HORSESHOE | — |
| 骨头 | gutou | BONE | — |
| 米 | mi | RICE | — |
| 酒 | jiu | SAKE | — |
| 梯子 | tizi | LADDER | — |
| 绳子 | shengzi | ROPE | — |
| 花 | hua | FLOWER | — |

### 动作

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 提示 | tishi | HELP | hint |
| 调查 | diaocha | LOOK | kan、search |
| 拿 | na | GET | take |
| 放 | fang | PUT | drop |
| 进入 | jinru | GO | enter、jin |
| 打开 | dakai | OPEN | unlock |
| 关上 | guanshang | CLOSE | shut |
| 交谈 | jiaotan | TALK | say、hello |
| 战斗 | zhandou | FIGHT | kill |
| 跳 | tiao | JUMP | fly |
| 给 | gei | GIVE | show |
| 移动 | yidong | MOVE | push、pull |
| 等待 | dengdai | WAIT | deng |
| 使用 | shiyong | USE | — |
| 吃 | chi | EAT | — |
| 穿戴 | chuandai | WEAR | dai、chuan |
| 脱下 | tuoxia | REMOVE | zhai |
| 打碎 | dasui | BREAK | crush |
| 窥视 | kuishi | PEEK | — |
| 点燃 | dianran | LIGHT | — |
| 熄灭 | ximie | UNLIGHT | — |
| 喝 | he | DRINK | — |

### 城内

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 周围 | zhouwei | AROUND | — |
| 房间 | fangjian | ROOM | — |
| 男人 | nanren | MAN | — |
| 源尘斋 | yuanchenzhai | JINSAI | — |
| 牢房 | laofang | JAIL | — |
| 牢头 | laotou | GUARD | — |
| 被褥 | beiru | MATTRESS | — |
| 洞口 | dongkou | HOLE | — |
| 打扫 | dasao | CLEAN | — |
| 墙 | qiang | WALL | — |
| 架子 | jiazi | SHELF | — |
| 桶 | tong | BARREL | — |
| 读 | du | READ | — |
| 火 | huo | FIRE | flame |
| 书 | shu | BOOK | — |
| 柜子 | guizi | CABINET | — |
| 楼梯 | louti | STAIR | — |
| 走廊 | zoulang | CORRIDOR | — |
| 窗户 | chuanghu | WINDOW | — |
| 玻璃 | boli | GLASS | stained、caichuang |
| 敲 | qiao | KNOCK | — |
| 厨房 | chufang | KITCHEN | — |
| 锅 | guo | PAN | — |
| 灶 | zao | RANGE | — |
| 厨子 | chuzi | COOK | — |
| 大厅 | dating | HALL | great |
| 法师 | fashi | PLAYER | — |
| 琵琶 | pipa | BIWA | — |
| 挂轴 | guazhou | KAKEMONO | kakejiku |
| 壁龛 | bikan | TOKONOMA | — |
| 艺人 | yiren | ACROBAT | — |
| 武士 | wushi | SAMURAI | — |
| 弓 | gong | BOW | arrow |
| 地炉 | dilu | HEARTH | irori |
| 坐垫 | zuodian | CUSHION | — |
| 坐 | zuo | SIT | — |
| 图画 | tuhua | PICTURE | — |
| 拍 | pai | CLAP | — |
| 手 | shou | HANDS | hand |
| 柱子 | zhuzi | PILLAR | — |
| 天花板 | tianhuaban | CEILING | — |
| 地板 | diban | FLOOR | — |
| 门 | men | DOOR | — |
| 锁 | suo | LOCK | — |
| 床 | chuang | BED | — |
| 睡觉 | shuijiao | SLEEP | — |
| 路 | lu | WAY | — |
| 远处 | yuanchu | FAR | — |
| 告示 | gaoshi | SIGN | — |

### 城外与人物

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 城 | cheng | CASTLE | — |
| 屋顶 | wuding | LOOF | roof |
| 扔 | reng | THROW | — |
| 老人 | laoren | OLD | — |
| 城门 | chengmen | GATE | — |
| 景色 | jingse | SIGHT | — |
| 桥梁 | qiaoliang | BRIDGE | — |
| 护城河 | huchenghe | MOAT | — |
| 潜水 | qianshui | DIVE | — |
| 是 | shi | YES | y |
| 否 | fou | NO | — |
| 竹林 | zhulin | BAMBOO | bush |
| 酒馆 | jiuguan | BAR | — |
| 与助 | yuzhu | YOSUKE | — |
| 与作 | yuzuo | YOSAKU | — |
| 与太郎 | yutailang | YOTARO | — |
| 法念 | fanian | HOUNEN | honen |
| 和尚 | heshang | BONZE | — |

### 镇上

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 城镇 | chengzhen | CITY | — |
| 女人 | nvren | WOMAN | — |
| 巫女 | wunv | MEDIUM | — |
| 房屋 | fangwu | HOUSE | — |
| 铁匠 | tiejiang | SMITH | — |
| 旅人 | lvren | TOURIST | traveler |
| 婴儿 | yinger | BABY | — |
| 传六 | chuanliu | DENROKU | — |
| 传七 | chuanqi | DENHICHI | denshichi |
| 商人 | shangren | MERCHANT | — |
| 男孩 | nanhai | BOY | — |
| 狗 | gou | DOG | puppy |
| 寺院 | siyuan | TEMPLE | — |
| 卷轴 | juanzhou | SCROLL | — |
| 源内 | yuannei | GENNAI | — |
| 耍猴人 | shuahouren | SHOWMAN | — |
| 猴子 | houzi | MONKEY | — |
| 店 | dian | SHOP | — |
| 当铺 | dangpu | PAWNSHOP | — |
| 裁缝 | caifeng | TAILOR | — |
| 阿丝 | asi | OITO | — |
| 猫 | mao | CAT | — |
| 小玉 | xiaoyu | TAMA | — |
| 小偷 | xiaotou | THIEF | — |
| 木枷 | mujia | PILLORY | — |
| 药贩 | yaofan | SALESMAN | — |
| 药 | yao | MEDICINE | drug |

### 郊外与山路

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 墓地 | mudi | GRAVE | — |
| 地面 | dimian | GROUND | — |
| 挖 | wa | DIG | — |
| 野猪 | yezhu | BOAR | — |
| 旅店 | lvdian | INN | — |
| 马 | ma | HORSE | — |
| 骑 | qi | RIDE | — |
| 姑娘 | guniang | GIRL | — |
| 喜助 | xizhu | KISUKE | — |
| 阿清 | aqing | OKIYO | — |
| 麻雀 | maque | SPARROW | — |
| 大箱 | daxiang | BIG | large |
| 小箱 | xiaoxiang | SMALL | — |
| 箱子 | xiangzi | CHEST | box |
| 井 | jing | WELL | — |
| 牛棚 | niupeng | COWSHED | — |
| 牛 | niu | COW | — |
| 道路 | daolu | ROAD | — |
| 山 | shan | MOUNTAIN | — |
| 云 | yun | CLOUD | — |
| 悬崖 | xuanya | CLIFF | — |
| 山谷 | shangu | VALLEY | — |
| 河流 | heliu | RIVER | — |
| 船 | chuanbo | BOAT | — |
| 羚羊 | lingyang | ANTELOPE | — |
| 镜子 | jingzi | MIRROR | — |
| 大街 | dajie | STREET | — |

### 存读档

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 存档 | cundang | SAVE | — |
| 读档 | dudang | RESTORE | — |
| 游戏 | youxi | GAME | — |

### 绕口令答案（剧透）

| 中文 | 拼音 | 英语或罗马音 | 其他输入 |
|---|---|---|---|
| 生麦生米生蛋 | shengmaishengmishengdan | GRAIN | — |
| 竹篱立竹立竹作篱 | zhulilizhulizhuzuoli | FENCE | — |

## 本版实测范围

使用同版磁盘、字库与启动参数，在 QUASI88 回归测试版中从标题走到片尾。扩充路线共输入 299 条指令，切换五次数据盘。另测了游戏内存读档、英拼混输、退格重写和玻璃匠的两道题。不同周目的路人会有变化，请依攻略中的人物提示判断。

物品名称与命令仅在相应场景生效。部分支线与失败组合尚未逐一实玩。保留标题画面和游戏右上角的日文原图「照魔鏡の伝説」、原作标识、年份、英文物品提示和片尾 THE END。点阵字体按本作 16×11 字格适配，复杂字的细笔画有压缩。
