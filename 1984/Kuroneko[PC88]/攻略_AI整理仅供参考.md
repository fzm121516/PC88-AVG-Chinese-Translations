# 黑猫庄遗产继承杀人事件 · PC-88 汉化盘攻略

依据[日文流程](https://oldavg.blog.shinobi.jp/%E3%81%8B%EF%BD%9E%E3%81%93%20-12-%E3%80%80%E9%BB%92%E7%8C%AB%E8%8D%98%E7%9B%B8%E7%B6%9A%E6%AE%BA%E4%BA%BA%E4%BA%8B%E4%BB%B6/%E9%BB%92%E7%8C%AB%E8%8D%98%E7%9B%B8%E7%B6%9A%E6%AE%BA%E4%BA%BA%E4%BA%8B%E4%BB%B6%E6%94%BB%E7%95%A5%E3%80%80-%E5%AE%8C%E5%85%A8%E3%83%8D%E3%82%BF%E3%83%90%E3%83%AC-)整理。[PC-88 攻略索引](https://hori3948.g2.xrea.com/link/link-pc88.html)收录了这篇攻略，作者未单独标注机型。以下为本项目汉化盘的实测输入，含结局剧透。

## 开始调查

标题按 N。输入 `yes` 查看全部八份笔录，每读完一份按一次回车。读完藤冈澄子的笔录并回到输入提示后，输入 `back scene` 开始勘查。笔录是本版录制补充的内容，之后按日文攻略调查。每条命令按回车提交。用上下键选房间，回车进入。提交证物后按回车确认，等到输入提示再继续。输入 `0` 返回地图，光标回到玄关。

## 十二个房间

| 房间 | 输入顺序 |
|---|---|
| 玄关 | `look threshold` → `look cigarette` → `take cigarette` |
| 别屋 | `look scroll` → `look letter` → `open letter` → `read note` → `take note` → `look closet` → `open bundle` → `take fingerprints` → `check blood` → `take knife` → `take gloves` |
| 会客室 | `look curtain` → `check stain` → `check blood` → `look showcase` → `check plate` → `take fingerprints` → `take plate` |
| 起居室 | `look table` → `check scratch` → `look floor` → `check button` → `take button` |
| 厨房 | `look cupboard` → `check cooker` |
| 客房一 | `look wardrobe` → `open cupboard` → `check medicine` → `take medicine` → `look bed` → `check box` → `take box` |
| 客房二 | `look table` → `look stationery` → `take stationery` |
| 实的房间 | `look desk` → `look frame` → `take frame` → `look bookshelf` → `look album` → `take album` |
| 书房 | `look bookshelf` → `read will` → `take will` |
| 卧室 | `look wardrobe` → `check clothes` → `check button` |
| 化妆间 | `look drawer` → `check document` → `take document` |
| 浴室 | `look tub` → `check towel` → `take towel` → `check basin` → `check blood` |

检查完浴室后输入 `do interrogation`。这里应已取得十四件证物。可用 `look evidence` 自查，自动路线不加这一步。

## 第一次讯问

同一件证物要按表中次数重复出示。每个 `then` 都要单独提交。

| 传唤对象 | 输入顺序 |
|---|---|
| 村濑 | `call murase` → `show pillbox` → `show will` → `reveal will` → `show document` × 2 |
| 玲子 | `call reiko` → `show document` → `show cigarette` → `show button` → `show plate` |
| 恭藏 | `call kyozo` → `ask alibi` → `take verify` → `ask alibi` → `show cigarette` × 2 → `show plate` × 2 → `then` → `show cigarette` → `show photo` |
| 实 | `call minoru` → `ask alibi` → `take verify` → `ask alibi` → `ask movie title` × 2 → `then` → `ask birthmark` × 2 → `ask realname` → `then` |
| 俊幸 | `call toshiyuki` → `show button` → `ask table scratch` → `show button` → `then` × 2 → `show medicine` → `show stationery` → `show gloves` |
| 澄子 | `call sumiko` → `show towel` → `show album` → `show pillbox` × 2 → `show gloves` × 2 |
| 玲子 | `call reiko` → `show album` → `show gloves` × 2 |
| 北山 | `call kitayama` → `ask alibi` → `take verify` → `ask alibi` → `show pillbox` → `show medicine` × 2 → `show note` × 2 |
| 澄子 | `call sumiko` → `show gloves` → `ask plate fragment` |

## 回厨房找碎片

等澄子承认将碎片藏进电饭锅后输入 `back scene`，向下四次选厨房。按回车进入，依次执行 `look cupboard` → `look cooker` → `stir rice` → `look plate fragment` → `take fingerprints` → `take plate fragment`。

## 再讯问和终幕

| 传唤对象 | 输入顺序 |
|---|---|
| 澄子 | `call sumiko` → `show plate fragment` |
| 恭藏 | `call kyozo` → `show plate fragment` |
| 俊幸 | `call toshiyuki` → `show towel` × 2 → `show plate fragment` × 2 → `then` × 2 → `show stationery` → `then` |
| 澄子 | `call sumiko` → `show plate fragment` → `show medicine` → `show knife` × 3 → `accuse you` |

最后一次指认后，等澄子开始供述。每页读完按一次空格，共十六页。正夫说完后自动出现片尾致谢。

## 本盘与攻略的差异

- 别屋查验菜刀血迹用 `check blood`，客房一开柜用 `open cupboard`。本盘解析器按关键字区分柜子和衣柜。
- 拿走碎片会自动进入讯问，因此直接传唤澄子。攻略中单列的切换模式操作在这里已由程序完成。
- 汉化盘保留电饭锅近景，查看碎片后显示原盘特写。原盘该处分支读取非图像数据，测试时发生卡死。

## 查阅笔录（汉化盘实测）

标题后按 N 开新游戏。正夫询问是否看笔录时输入 `shi` 或 `yes` 并回车。按回车逐份翻页，读完藤冈澄子的档案再按一次回车，回到输入提示。下表是笔录里的说法，未必都是真的。

| 顺序 | 姓名 | 年龄与血型 | 身份 |
|---|---|---|---|
| 1 | 大野木义藏 | 56，A | 死者，制药公司总经理 |
| 2 | 大野木玲子 | 32，B | 妻子，婚前担任秘书 |
| 3 | 羽岛恭藏 | 50，O | 弟弟，入赘羽岛家 |
| 4 | 大野木实 | 28，O | 离家多年的独子 |
| 5 | 宇佐美俊幸 | 26，O | 受义藏资助的博士生 |
| 6 | 村濑英夫 | 48，AB | 顾问律师，代管家产 |
| 7 | 北山太郎 | 65，A | 家庭医生 |
| 8 | 藤冈澄子 | 54，A | 在大野木家工作了十年的女佣 |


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
| 返回 | `fanhui`、`back`、`return` |
| 进行 | `jinxing`、`do` |
| 然后 | `ranhou`、`then` |
| 帮助 | `bangzhu`、`help` |
| 给我看 | `geiwokan`、`reveal` |
| 义藏 | `yizang`、`yoshizo`、`yoshizou` |
| 玲子 | `lingzi`、`reiko` |
| 恭藏 | `gongzang`、`kyozo`、`kyouzou` |
| 大野木实 | `dayemushi`、`minoru` |
| 俊幸 | `junxing`、`toshiyuki` |
| 村濑 | `cunlai`、`murase` |
| 北山 | `beishan`、`kitayama` |
| 澄子 | `chengzi`、`sumiko` |
| 文件 | `wenjian`、`document`、`insurance` |
| 相册 | `xiangce`、`album` |
| 手套 | `shoutao`、`gloves` |
| 盘子 | `panzi`、`plate` |
| 菜刀 | `caidao`、`knife` |
| 香烟 | `xiangyan`、`cigarettes`、`cigarette` |
| 信纸 | `xinzhi`、`stationery` |
| 毛巾 | `maojin`、`towel` |
| 纽扣 | `niukou`、`button` |
| 药盒 | `yaohe`、`pillbox` |
| 遗嘱 | `yizhu`、`will` |
| 照片 | `zhaopian`、`photo` |
| 遗书 | `yishu`、`note` |
| 电影 | `dianying`、`movie` |
| 继续 | `jixu`、`continue` |
| 心绞痛 | `xinjiaotong`、`angina` |
| 胎记 | `taiji`、`birthmark` |
| 真名 | `zhenming`、`realname` |
| 脸盆 | `lianpen`、`basin` |
| 片名 | `pianming`、`title` |
| 笔录 | `bilu`、`records` |
| 现场 | `xianchang`、`scene` |
| 碎片 | `suipian`、`fragment` |
| 审讯 | `shenxun`、`interrogation` |
| 颜色 | `yanse`、`color` |
| 撕开 | `sikai`、`tear` |
| 吃 | `chi`、`eat` |
| 提示 | `tishi`、`hint` |
| 移动 | `yidong`、`move` |
| 搅拌 | `jiaoban`、`stir` |
| 门槛 | `menkan`、`threshold` |
| 挂轴 | `guazhou`、`scroll` |
| 电视 | `dianshi`、`tv` |
| 被褥 | `beiru`、`bedding` |
| 拉门 | `lamen`、`partition` |
| 包袱 | `baofu`、`bundle` |
| 榻榻米 | `tatami`、`mat` |
| 花瓶 | `huaping`、`vase` |
| 沙发 | `shafa`、`sofa` |
| 椅子 | `yizi`、`chair` |
| 陈列柜 | `chenliegui`、`showcase` |
| 窗帘 | `chuanglian`、`curtain` |
| 污渍 | `wuzi`、`stain` |
| 地板 | `diban`、`floor` |
| 下方 | `xiafang`、`under` |
| 电饭锅 | `dianfanguo`、`cooker` |
| 隔热手套 | `gereshoutao`、`mitt` |
| 壁橱 | `bichu`、`closet` |
| 架子 | `jiazi`、`shelf` |
| 盒子 | `hezi`、`box` |
| 书架 | `shujia`、`bookshelf` |
| 相框 | `xiangkuang`、`frame` |
| 衣服 | `yifu`、`clothes` |
| 大衣 | `dayi`、`coat` |
| 梳妆台 | `shuzhuangtai`、`dresser` |
| 信封 | `xinfeng`、`envelope` |
| 浴室 | `yushi`、`bath` |
| 浴缸 | `yugang`、`tub` |
| 指纹 | `zhiwen`、`fingerprints`、`fingerprint` |
| 画 | `hua`、`painting` |
| 门 | `men`、`door` |
| 开启 | `kaiqi`、`on` |
| 关闭 | `guanbi`、`off` |
| 米饭 | `mifan`、`rice` |
| 你 | `ni`、`you` |

单独输入 `shi` 表示“是”，跟在动词后时表示人名“实”。
