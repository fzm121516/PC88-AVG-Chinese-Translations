# Zarth 完整主线逐步指令攻略

适用本目录 PC-88 FD 中文测试版（2026-12-09 更新，264 条指令词典记录）。路线覆盖从森林开局到 THE END；包含正常取得关键线索的过程，含完整剧透。本攻略以本地原盘 BASIC 的条件与状态变化为主要依据，网上攻略用于交叉核对；本次回放范围见下方验证说明。

**请使用本次更新后的模拟器和磁盘整套文件。** 更新补齐海岬会谈四个关键词，并修复原盘月面场景的损坏代码。旧版在飞往月球后可能出现 `Direct statement in file`，仅替换攻略无法解决。原盘中的部分基地机器人可选调查文字已损坏，本版没有编造恢复；不影响下面的主线路线。

## 输入规则

开始菜单直接按 `2`。表格每行是一条独立操作；“对应中文”说明词语含义和游戏预览，实际请在英文输入状态下输入“拼音”或“英文”列，然后按 Enter；两词之间保留一个空格。等待画面完成、出现 `>_` 或本步骤指定的追问，再输入下一行。不要把整章一次粘贴进游戏。

正文停在“按空格”时按 Space，直到回到命令提示。名字、灯、电池用途和密码等追问也用表中输入并按 Enter。只有加蒙加入的 `Y` 是直接按键，不加 Enter，也不用 `shi/yes`。灯的 `anzhuang/attach` 在词典中显示“安装”，但在 `deng anzhuang` 这条命令中原程序把它解释为“开灯”。

若忽然插入昼夜切换、无线电、同伴提示或剧情，原命令可能没有执行。读完后核对表中“执行后检查”，确认未执行才重发。例如 `battery insert` 后只显示“天黑了”而没有询问装入对象，就重输 `battery insert`，直到追问出现再输入 `lamp`。特别不能盲目重复射击机器人。画面与检查项不一致时停下核对，不跳步。

## 时间与危险处理（适用于各章）

- 地面每次非空命令推进游戏时间，昼夜长度变化；空 Enter 不推进时间。跨区域移动在夜间会被拒绝。
- **森林露天和阿德拉山顶，夜间不要睡觉**：分别会遭野兽袭击或冻死。森林可先进入房屋再睡；山顶可反复 `mu kan` / `grave look`，每次检查画面，出现天亮后再移动。建议最多检查 50 次仍不符即停下核对状态，不无限盲发。
- 鬼城、阿斯塔、普通地下通路和海岬需要过夜时，可输入 `shuijiao` / `sleep`，再检查天亮。已在白天不要为恢复白天再睡，因为会睡到夜间。
- 收容所突袭必须在夜间：在海岬机甲驾驶舱读完操作说明后，若仍是白天，反复 `hai kan` / `sea look`，每次核对“天黑了/夜晚”及变暗的地面画面。到夜间立即执行南移与破坏，期间不做可选调查。这里不要睡到白天。
- 月面存储库有会靠近的探测器。若出现逼近/要求躲避提示或移动被挡，输入 `duokai` / `dodge`，等危险解除再执行原步骤；不能用射击代替躲避。无线电可能取消动作，核对反馈后重输。
- 建议离开森林前、海岬突袭前、起飞前分别存档：`baocun` / `save` 后，在数字提示输入 `1`–`8` 加 Enter。特殊对话和结局逃离期间不要插入存档。保存写入当前 D88，可事先复制磁盘备份。

## 分章步骤

原文指令、逐步依据及结构化数据保存在工作区 `research/zarth/walkthrough`。玩家直接使用下面拼音或英文即可；不要直接输入中文汉字。

### 森林与同伴

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 1 | 尤格森林 | 北 | `bei` | `north` | 抵达房屋外 |
| 2 | 房屋外 | 进入 | `jinru` | `enter` | 进入屋内 |
| 3 | 屋内 | 步枪 拿取 | `buqiang na` | `rifle take` | 拿到步枪 |
| 4 | 屋内 | 绳子 拿取 | `shengzi na` | `rope take` | 拿到绳索；上山所需 |
| 5 | 屋内 | 出去 | `chuqu` | `exit` | 回到房屋外 |
| 6 | 房屋外 | 南 | `nan` | `south` | 回到森林，男孩已出现 |
| 7 | 男孩面前 | 名字 询问 | `mingzi wen` | `name ask` | 得知男孩叫利姆（线索步骤） |
| 8 | 男孩面前 | 过去 询问 | `guoqu wen` | `past ask` | 得知父亲与冯斯的关系（线索步骤） |
| 9 | 男孩面前 | 孩子 交谈 | `haizi jiaotan` | `child talk` | 请求同行；对白中按空格继续 |
| 10 | 男孩面前 | 带走 | `daizou` | `bring` | 利姆正式加入 |

检查点：步枪、绳索在身，利姆已明确答谢并加入。不要拿屋内腐烂电池代替后面的正常电池。

### 山顶与鬼城

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 11 | 森林 | 阿德拉 去 | `adela qu` | `adra go` | 携带绳索抵达阿德拉山顶 |
| 12 | 山顶 | 墓 查看 | `mu kan` | `grave look` | 看到碑文 |
| 13 | 山顶 | 文字 阅读 | `wenzi yuedu` | `letters read` | 读出冯斯墓碑的线索 |
| 14 | 山顶 | 墓 挖掘 | `mu wajue` | `grave dig` | 墓中露出灯 |
| 15 | 山顶 | 灯 拿取 | `deng na` | `lamp take` | 取得无电池的灯 |
| 16 | 山顶 | 鬼城 去 | `guicheng qu` | `ghosttown go` | 抵达鬼城；若夜间被拒绝，按本章夜间规则处理 |
| 17 | 鬼城老人面前 | 名字 询问 | `mingzi wen` | `name ask` | 得知老人叫加蒙 |
| 18 | 鬼城老人面前 | 过去 询问 | `guoqu wen` | `past ask` | 得知孙女遇害；置入协助前置条件 |
| 19 | 鬼城老人面前 | 帮助 | `bangzhu` | `help` | 触发猎人怪袭击；利姆救人；按空格看完对白 |
| 20 | 是否让加蒙加入 | 按 Y（是） | `Y` | `Y` | 直接按 Y 接纳加蒙；不要输入 yes |

检查点：带着灯，利姆和加蒙都已同行。利姆缺席会死于猎人怪；拒绝加蒙会失去薄片来源。

### 纳巴装备与卡片

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 21 | 鬼城 | 马克斯顿 去 | `makesidun qu` | `makiston go` | 抵达海岬 |
| 22 | 海岬 | 纳巴 查看 | `naba kan` | `naba look` | 首条命令触发守卫独白；等待结束 |
| 23 | 海岬 | 纳巴 推 | `naba tui` | `naba push` | 将守卫推落海中，别正面攻击 |
| 24 | 海岬 | 阿斯塔 去 | `asita qu` | `asta go` | 进入阿斯塔；等待纳巴坠落与遗言 |
| 25 | 阿斯塔入口 | 纳巴 查看 | `naba kan` | `naba look` | 发现头盔及喷气背包 |
| 26 | 阿斯塔入口 | 头盔 转动 | `toukui zhuandong` | `helmet turn` | 旋下头盔 |
| 27 | 阿斯塔入口 | 头盔 戴上 | `toukui daishang` | `helmet don` | 戴上头盔；后面地下强光区必需 |
| 28 | 阿斯塔入口 | 喷气背包 打开 | `penqibeibao dakai` | `jetpack open` | 打开喷气背包 |
| 29 | 阿斯塔入口 | 喷气背包 查看 | `penqibeibao kan` | `jetpack look` | 查看内部；若天黑看不见，安全处睡到白天 |
| 30 | 喷气背包 | 电池 拿取 | `dianchi na` | `battery take` | 拿到正常电池（不是森林屋内腐烂电池） |
| 31 | 喷气背包 | 电池 放入 | `dianchi fangru` | `battery insert` | 出现“装入什么”的追问 |
| 32 | 电池用途追问 | 灯 | `deng` | `lamp` | 将电池装入灯；是上一条命令的回答 |
| 33 | 阿斯塔入口 | 光缆 拿取 | `guanglan na` | `optical-cable take` | 取得后续修复计算机所需光缆 |
| 34 | 阿斯塔入口 | 北 | `bei` | `north` | 抵达终端 |
| 35 | 阿斯塔终端 | 计算机 查看 | `jisuanji kan` | `computer look` | 加蒙交出薄片；这条命令首先触发交物事件 |
| 36 | 阿斯塔终端 | 薄片 查看 | `baopian kan` | `sheet look` | 查看已拿到的薄片 |
| 37 | 阿斯塔终端 | 薄片 放入 | `baopian fangru` | `sheet insert` | 薄片插入终端，卡片弹出 |
| 38 | 阿斯塔终端 | 卡片 拿取 | `kapian na` | `card take` | 拿到卡片；月面修复必需 |
| 39 | 阿斯塔终端 | 南 | `nan` | `south` | 回到入口 |

检查点：已戴头盔，灯装好电池，持有新光缆和卡片。取卡片后再离开终端。

### 地下计算机与救援

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 40 | 阿斯塔入口 | 灯 安装 | `deng anzhuang` | `lamp attach` | 灯触发光传感器，自动进入地下 |
| 41 | 地下通路 | 南 | `nan` | `south` | 抵达墙上有盖子的通路 |
| 42 | 地下通路 | 盖子 打开 | `gaizi dakai` | `lid open` | 打开盖子，发现计算机 |
| 43 | 地下通路 | 计算机 拿取 | `jisuanji na` | `computer take` | 拿到手持计算机 |
| 44 | 地下通路 | 马克斯顿 去 | `makesidun qu` | `makiston go` | 返回海岬；若夜间被拒绝，先睡到白天 |
| 45 | 海岬 | 乘坐 | `chengzuo` | `ride` | 登上步行机甲 |
| 46 | 机甲驾驶舱 | 计算机 查看 | `jisuanji kan` | `computer look` | 确认手持计算机及其开关 |
| 47 | 机甲驾驶舱 | 开关 放入 | `kaiguan fangru` | `switch insert` | 打开手持计算机 |
| 48 | 机甲驾驶舱 | 文字 阅读 | `wenzi yuedu` | `letters read` | 学会机甲操作；必须实际阅读 |
| 49 | 机甲驾驶舱 | 等待天黑；反复查看海 | `见夜间规则` | `见夜间规则` | 留在海岬，按本章规则等到夜间再继续 |
| 50 | 夜间海岬 | 南 | `nan` | `south` | 驾驶机甲抵达收容所外 |
| 51 | 夜间收容所外 | 破坏 | `pohuai` | `break` | 踩毁建筑，救出泽姆尼等人；若先出现同伴提示，读完后重输一次 |
| 52 | “怎么办”逃离追问 | 南 | `nan` | `south` | 及时回答，逃离追兵；此处是对白输入，不是普通地图移动 |

检查点：机甲操作说明已读，夜袭完成并进入泽姆尼会谈。破坏后出现“怎么办”追问，应立即回答南方；不要空等或反复输入无关命令。

### 真相与计算机修复

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 53 | 海岬会谈 | 纳巴 | `naba` | `naba` | 询问纳巴来历 |
| 54 | 海岬会谈 | 阿尔泽达 | `aerzeda` | `arzeda` | 询问阿尔泽达 |
| 55 | 海岬会谈 | 海底都市 | `haididushi` | `undersea-city` | 询问海底都市；原程序按该词干匹配 |
| 56 | 海岬会谈 | 罗曼诺夫 | `luomannuofu` | `romanov` | 询问罗曼诺夫 |
| 57 | 海岬会谈 | 奥利恩计划 | `aolienjihua` | `orion-project` | 听完奥利恩计划，满足结束会谈的条件 |
| 58 | 海岬会谈 | 去 | `qu` | `go` | 结束会谈，自动逃到利马农 |
| 59 | 利马农入口 | 东 | `dong` | `east` | 抵达带光传感器的柱子 |
| 60 | 柱子旁 | 灯 安装 | `deng anzhuang` | `lamp attach` | 打开地下入口，进入阿尔赛因终端 |
| 61 | 阿尔赛因终端 | 计算机 使用 | `jisuanji shiyong` | `computer use` | 确认计算机故障 |
| 62 | 阿尔赛因终端 | 桌子 查看 | `zhuozi kan` | `table look` | 查看控制桌，发现光缆 |
| 63 | 阿尔赛因终端 | 电缆 查看 | `dianlan kan` | `cable look` | 确认有一根腐坏的光缆 |
| 64 | 阿尔赛因终端 | 电缆 拿取 | `dianlan na` | `cable take` | 拔掉并丢弃腐坏光缆 |
| 65 | 阿尔赛因终端 | 电缆 放入 | `dianlan fangru` | `cable insert` | 装入从喷气背包取得的新光缆，系统恢复 |
| 66 | 阿尔赛因终端 | 计算机 使用 | `jisuanji shiyong` | `computer use` | 出现姓名追问 |
| 67 | 姓名追问 | 扎斯 | `zhasi` | `zarth` | 回答扎斯，获得月球任务提示 |
| 68 | 阿尔赛因终端 | 出去 | `chuqu` | `exit` | 回到柱子旁 |

检查点：坏光缆拔除，新光缆装上，阿尔赛因明确恢复正常。四个新增关键词随本次配套程序更新；旧程序不认识时应重新使用更新后的整套目录。

### 飞往月球

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 69 | 柱子旁 | 太空港 去 | `taikonggang qu` | `spaceport go` | 抵达太空港 |
| 70 | 太空港 | 飞马号 查看 | `feimahao kan` | `pegasus look` | 首条命令触发兰德单独谈话；按空格继续 |
| 71 | 太空港 | 乘坐 | `chengzuo` | `ride` | 进入飞马号驾驶舱 |
| 72 | 驾驶舱 | 发射 | `fashe` | `launch` | 起飞；需已修复阿尔赛因并持有卡片 |

检查点：飞马号起飞并切换到月面。若提示准备不足，检查卡片与阿尔赛因修复；若插入兰德广播，读完并核实未起飞后再输入 launch。

### 月面识别装置

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 73 | 月面 | 机器人 查看 | `jiqiren kan` | `robot look` | 发现机器人腹部异常 |
| 74 | 月面 | 腹部 查看 | `fubu kan` | `belly look` | 看到盖子 |
| 75 | 月面 | 盖子 打开 | `gaizi dakai` | `lid open` | 确认盖子太紧打不开 |
| 76 | 月面 | 爆能枪 使用 | `baonengqiang shiyong` | `blaster use` | 射开盖子；只能执行一次，再射会死亡 |
| 77 | 月面 | 腹部 查看 | `fubu kan` | `belly look` | 看到破洞 |
| 78 | 月面 | 洞 查看 | `dongxue kan` | `hole look` | 发现识别装置 |
| 79 | 月面 | 识别装置 拿取 | `shibiezhuangzhi na` | `identification-device take` | 取走识别装置 |
| 80 | 月面 | 东 | `dong` | `east` | 抵达基地门前；必须已取识别装置 |
| 81 | 基地门前 | 机器人 查看 | `jiqiren kan` | `robot look` | 首条动作触发求救通信，原动作被打断 |
| 82 | 基地门前 | 东 | `dong` | `east` | 通过识别进入基地；剧情中按空格，随后醒在存储库 |

检查点：已取识别装置，进入基地后剧情转到存储库。机器人盖子只需射开一次，不要因无线电而未检查反馈就重射。

### 奥利恩与逃离

| 步骤 | 当前场景 | 对应中文 | 拼音输入 | 英文输入 | 执行后检查 |
|---:|---|---|---|---|---|
| 83 | 存储库西段 | 东 | `dong` | `east` | 抵达三岔路口 |
| 84 | 三岔路口 | 南 | `nan` | `south` | 抵达倒着人的通路 |
| 85 | 尸体旁 | 记事本 拿取 | `jishiben na` | `notebook take` | 拿到记事本 |
| 86 | 尸体旁 | 记事本 阅读 | `jishiben yuedu` | `notebook read` | 读出密码 4251 |
| 87 | 尸体旁 | 北 | `bei` | `north` | 返回三岔路口 |
| 88 | 三岔路口 | 东 | `dong` | `east` | 来到有屏障的奥利恩终端 |
| 89 | 奥利恩终端 | 扎斯 | `zhasi` | `zarth` | 首次触发“你是谁”；若已出现该问句，则回答姓名 |
| 90 | 奥利恩终端 | 交谈 | `jiaotan` | `talk` | 进入密码追问 |
| 91 | 密码追问 | 密码 4251 | `4251` | `4251` | 解除屏障 |
| 92 | 奥利恩终端 | 卡片 放入 | `kapian fangru` | `card insert` | 插入阿斯塔取得的卡片，启动结局剧情 |
| 93 | 逃离提示一 | 西 | `xi` | `west` | 向西到三岔路口 |
| 94 | 逃离提示二 | 西 | `xi` | `west` | 继续向西；不要向南 |
| 95 | 逃离提示三 | 西 | `xi` | `west` | 离开气闸，与特拉尔德会合 |
| 96 | 结局 | 等待结局 | `等待` | `等待` | 等待回忆画面与 THE END，无需再发命令 |

检查点：读到密码、解除屏障、插卡，按三个独立提示各向西一次，等待 THE END。第二个逃离提示向南会死亡；后两个提示严格使用单独的 xi / west。

## 验证说明与来源

共 96 个编号步骤，条件等待和剧情续页次数不计作固定命令次数。所有普通步骤均绑定当前输入词典，并与本地程序条件核对。2026-12-09 已使用独立测试盘从新游戏回放主线至 THE END；英文别名通过游戏正常输入，拼音与英文逐项绑定到同一原词。长对白按实际提示续页，夜间等待次数依当前状态而变。所有普通编号命令均在回放日志中按顺序匹配；非主线可选分支没有据此标为通过。

主要依据：用户提供的 `Zarth.d88`，SHA256 `62fa398888ddb56f91b33dd0cc408131660c3362e56c92abd25b5a738e42a828`，其中 SM/SY/SG/SA/SB/SC/SC END/SV2/SS/MG2/MK/MB/END 与 MAIN 场景及公共控制代码。逐步行号见研究目录中的结构化路线。

网络交叉参考：[レトロAVG《ザース攻略》](https://oldavg.blog.shinobi.jp/さ～そ%20-18-　ザース/ザース攻略　-完全ネタバレ-)（读取于 2026-12-09，完整地面及月面指令表）；[日文 PC-88 游玩记录](https://shamirgame.blog.fc2.com/blog-entry-595.html)（辅助核对输入形式与昼夜风险）。本文件为根据原程序重新组织的中文执行路线，没有复制来源的叙述。

## 完整输入词表

| 中文 | 拼音 | 英文 | 原词 |
|---|---|---|---|
| 北 | bei | north | キタ |
| 南 | nan | south | ミナミ |
| 东 | dong | east | ヒガシ |
| 西 | xi | west | ニシ |
| 查看 | kan | look | ミル |
| 调查 | diaocha | inspect | シラベル |
| 去 | qu | go | イク |
| 移动 | yidong | move | イドウ |
| 前进 | qianjin | forward | ススム |
| 拿取 | na | take | トル |
| 拾取 | shiqu | pick | ヒロウ |
| 索取 | suoqu | receive | モラウ |
| 敲打 | qiao | hit | タタク |
| 殴打 | ouda | punch | ナグル |
| 踢 | ti | kick | ケル |
| 战斗 | zhandou | fight | タタカウ |
| 投掷 | touzhi | throw | ナゲル |
| 放下 | fangxia | put | オク |
| 询问 | wen | ask | キク |
| 交谈 | jiaotan | talk | ハナス |
| 笑 | xiao | laugh | ワラウ |
| 哭 | ku | cry | ナク |
| 吓唬 | xiahu | scare | オドカス |
| 切割 | qiege | cut | キル |
| 切断 | qieduan | sever | キリハナス |
| 穿上 | chuanshang | wear | キコム |
| 换衣 | huanyi | change-clothes | キガエル |
| 吃 | chi | eat | タベル |
| 喝 | he | drink | ノム |
| 舔 | tian | lick | ナメル |
| 射击 | sheji | shoot | ウツ |
| 卸下 | xiexia | unload | オロス |
| 触碰 | chupeng | touch | フレル |
| 逃跑 | taopao | flee | ニゲル |
| 放入 | fangru | insert | イレル |
| 卖 | mai4 | sell | ウル |
| 买 | mai3 | buy | カウ |
| 拉 | la | pull | ヒク |
| 收买 | shoumai | bribe | バイシュウ |
| 挂住 | guazhu | hook | ヒッカケル |
| 挖掘 | wajue | dig | ホル |
| 进入 | jinru | enter | ハイル |
| 登乘 | dengcheng | board | ノリコム |
| 下来 | xialai | get-off | オリル |
| 攀爬 | panpa | climb | ノボル |
| 出去 | chuqu | exit | デル |
| 带走 | daizou | bring | ツレテイク |
| 上 | shang | up | ウエ |
| 下 | xia | down | シタ |
| 睡觉 | shuijiao | sleep | ネル |
| 阅读 | yuedu | read | ヨム |
| 背上 | beishang | carry | セオウ |
| 飞 | fei | fly | トブ |
| 使用 | shiyong | use | ツカウ |
| 跳起 | tiaoqi | jump | トビアガル |
| 环顾 | huangu | look-around | ミマワス |
| 跟随 | gensui | follow | ツイテイク |
| 救助 | jiuzhu | rescue | タスケル |
| 帮助 | bangzhu | help | テツダウ |
| 推开 | tuikai | shove | ツキトバス |
| 推 | tui | push | オス |
| 乘坐 | chengzuo | ride | ノル |
| 破坏 | pohuai | break | コワス |
| 踩碎 | caisui | crush | フミツブス |
| 转动 | zhuandong | turn | マワス |
| 安装 | anzhuang | attach | ツケル |
| 拆下 | chaixia | remove | ハズス |
| 拔出 | bachu | extract | ヌク |
| 戴上 | daishang | don | カブル |
| 打开 | dakai | open | アケル |
| 嵌入 | qianru | fit | ハメル |
| 保存 | baocun | save | セーブ |
| 读取 | duqu | load | ロード |
| 让开 | rangkai | clear | ドケル |
| 你好 | nihao | hello | コンニチワ |
| 晚上好 | wanshanghao | good-evening | コンバンワ |
| 早上好 | zaoshanghao | good-morning | オハヨウ |
| 抱歉 | baoqian | sorry | ゴメン |
| 出示 | chushi | show | ミセル |
| 返回 | fanhui | return | モドス |
| 名词 | mingci | nouns | メイシ |
| 动词 | dongci | verbs | ドウシ |
| 地名 | diming | places | チメイ |
| 可以 | keyi | okay | イイヨ |
| 是 | shi | yes | ハイ |
| 不行 | buxing | no | ダメ |
| 一起 | yiqi | together | イッショニ |
| 猎人怪 | lieren | hunter | マンハンター |
| 混凝土 | hunningtu | concrete | コンクリート |
| 道路 | daolu | road | ミチ |
| 裂缝 | liefeng | cracks | ヒビ |
| 建筑 | jianzhu | building | タテモノ |
| 大楼 | dalou | tower | ビル |
| 老人 | laoren | oldman | ジイサン |
| 加蒙 | jiameng | gamon | ギャモン |
| 人 | ren | person | ヒト |
| 孙辈 | sunbei | grandchild | マゴ |
| 孙女 | sunnv | granddaughter | マゴムスメ |
| 苏兰 | sulan | suran | スラン |
| 躲开 | duokai | dodge | ヨケル |
| 计算机 | jisuanji | computer | コンピュータ |
| 手持机 | shouchiji | handheld | ハンドヘルド |
| 记事本 | jishiben | notebook | テチョウ |
| 光 | guang | lightbeam | ヒカリ |
| 灯 | deng | lamp | ライト |
| 存储器 | cunchuqi | memory | メモリー |
| 存储库 | cunchuku | memorybank | メモリーバンク |
| 通道 | tongdao | passage | ツウロ |
| 地板 | diban | floor | ユカ |
| 栏杆 | langan | railing | テスリ |
| 沟槽 | goucao | groove | ミゾ |
| 天线 | tianxian | antenna | アンテナ |
| 探测器 | tanceqi | probe | プローブ |
| 爆能枪 | baonengqiang | blaster | ブラスター |
| 屏障 | pingzhang | barrier | バリアー |
| 控制台 | kongzhitai | console | コンソール |
| 电视 | dianshi | tv | テレビ |
| 显示器 | xianshiqi | display | ディスプレイ |
| 监视器 | jianshiqi | monitor | モニター |
| 软盘 | ruanpan | floppy | フロッピー |
| 磁盘 | cipan | disk | ディスク |
| 光缆 | guanglan | optical-cable | ヒカリケーブル |
| 电缆 | dianlan | cable | ケーブル |
| 打印机 | dayinji | printer | プリンター |
| 轨迹球 | guijiqiu | trackball | トラックボール |
| 键盘 | jianpan | keyboard | キーボード |
| 卡片 | kapian | card | カード |
| 密码 | mima | password | アンゴウ |
| 宇航服 | yuhangfu | spacesuit | ウチュウフク |
| 头盔 | toukui | helmet | ヘルメット |
| 锁 | suo | lock | ロック |
| 钥匙 | yaoshi | key | カギ |
| 碎片 | suipian | shards | ハヘン |
| 残骸 | canhai | ruins | ザンガイ |
| 森林 | senlin | forest | モリ |
| 山 | shan | mountain | ヤマ |
| 柱子 | zhuzi | pole | ポール |
| 外面 | waimian | outside | ソト |
| 光计算机 | guangjisuanji | optical-computer | ライトコンピュータ |
| 桌子 | zhuozi | table | テーブル |
| 控制面板 | kongzhimianban | panel | セイギョタク |
| 腐烂光缆 | fulanguanglan | rotten-cable | フショクケーブル |
| 玻璃 | boli | glass | ガラス |
| 数据 | shuju | data | データ |
| 更换 | genghuan | replace | ツケカエル |
| 操作 | caozuo | operate | ソウサ |
| 阿尔赛因 | aersaiyin | alsein | アルセイン |
| 扎斯 | zhasi | zarth | ザース |
| 墙壁 | qiangbi | wall | カベ |
| 盖子 | gaizi | lid | フタ |
| 开启 | kaiqi | on | オン |
| 开关 | kaiguan | switch | スイッチ |
| 传感器 | chuanganqi | sensor | センサー |
| 入口 | rukou | entrance | イリグチ |
| 光传感器 | guangchuanganqi | photosensor | ヒカリセンサー |
| 纳巴 | naba | naba | ナバ |
| 喷气背包 | penqibeibao | jetpack | ジェットパック |
| 电池 | dianchi | battery | デンチ |
| 陀螺仪 | tuoluoyi | gyro | ジャイロ |
| 氢气瓶 | qingqiping | hydrogen-tank | スイソボンベ |
| 气瓶 | qiping | tank | ボンベ |
| 尸体 | shiti | corpse | シタイ |
| 士兵 | shibing | soldier | ヘイタイ |
| 头 | tou | head | アタマ |
| 草 | cao | grass | クサ |
| 终端 | zhongduan | terminal | タンマツ |
| 屏幕 | pingmu | screen | スクリーン |
| 文字 | wenzi | letters | モジ |
| 插入口 | charukou | slot | ソウニュウコウ |
| 残像 | canxiang | afterimage | ザンゾウ |
| 薄片 | baopian | sheet | シート |
| 鸟 | niao | bird | トリ |
| 海鸥 | haiou | seagull | カモメ |
| 最好 | zuihao | best | サイコウ |
| 海 | hai | sea | ウミ |
| 天空 | tiankong | sky | ソラ |
| 步行机甲 | buxingjijia | walkie | ウォーキー |
| 推下 | tuixia | push-off | ツキオトス |
| 丢下 | diuxia | drop | オトス |
| 兰德 | lande | land | ランド |
| 飞马号 | feimahao | pegasus | ペガサス |
| 飞船 | feichuan | spaceship | ウチュウセン |
| 航天飞机 | hangtianfeiji | shuttle | シャトル |
| 铁 | tie | iron | テツ |
| 钢 | gang | steel | スチール |
| 杜拉钢 | dulagang | durasteel | デュラスチール |
| 泽姆尼 | zemuni | zemni | ゼムニ |
| 发射 | fashe | launch | ハッシン |
| 月球 | yueqiu | moon | ツキ |
| 驾驶舱 | jiashicang | cockpit | コクピット |
| 涂层 | tuceng | coating | コーティング |
| 墓 | mu | grave | ハカ |
| 地面 | dimian | ground | ジメン |
| 石头 | shitou | stone | イシ |
| 岩石 | yanshi | rock | イワ |
| 悬崖 | xuanya | cliff | ガケ |
| 字母 | zimu | alphabet | アルファベット |
| 掘开 | juekai | exhume | アバク |
| 石堆 | shidui | cairn | ツミイシ |
| 特拉尔德 | telaerde | traldo | トラルド |
| 利姆 | limu | rim | リム |
| 绳子 | shengzi | rope | ロープ |
| 系上 | jishang | knot | ムスブ |
| 捆绑 | kunbang | bind | シバル |
| 步枪 | buqiang | rifle | ライフル |
| 树 | shu | tree | キ |
| 叶子 | yezi | leaf | ハ |
| 手枪 | shouqiang | pistol | ピストル |
| 机器人 | jiqiren | robot | ロボット |
| MM21 | mm21 | mm-21 | エムエム21 |
| 识别装置 | shibiezhuangzhi | identification-device | ニンシキソウチ |
| 笨蛋 | bendan | idiot | バカ |
| 杀死 | shasi | kill | コロス |
| 载上 | zaishang | put-on | ノセル |
| 傻瓜 | shagua | fool | アホ |
| 太空港 | taikonggang | spaceport | スペースポート |
| 尤格 | youge | yugg | ユッグ |
| 内多姆 | neiduomu | nedom | ネドム |
| 利马农 | limanong | limanon | リマノン |
| 鬼城 | guicheng | ghosttown | ゴーストタウン |
| 阿斯塔 | asita | asta | アスタ |
| 阿德拉 | adela | adra | アドラ |
| 马克斯顿 | makesidun | makiston | マキストン |
| 地图 | ditu | map | チズ |
| 物品 | wupin | inventory | モチモノ |
| 画面 | huamian | picture | ガメン |
| 照明灯 | zhaomingdeng | light | ランプ |
| 阶梯 | jieti | stairs | カイダン |
| 地下 | dixia | underground | チカ |
| 装置 | zhuangzhi | device | ソウチ |
| 冷冻休眠 | lengdongxiumian | cold-sleep | コールドスリープ |
| 孩子 | haizi | child | コドモ |
| 少年 | shaonian | boy | ショウネン |
| 过去 | guoqu | past | カコ |
| 身世 | shenshi | background | オイタチ |
| 目的 | mudi | purpose | モクテキ |
| 房屋 | fangwu | house | イエ |
| 窗户 | chuanghu | window | マド |
| 椅子 | yizi | chair | イス |
| 海报 | haibao | poster | ポスター |
| 张贴纸 | zhangtiezhi | notice | ハリガミ |
| JANDORA | jandora | jandora | ジャンドラ |
| 天花板 | tianhuaban | ceiling | テンジョウ |
| 这里 | zheli | here | ココ |
| 星星 | xingxing | star | ホシ |
| R1 | r1 | r-one | アールワン |
| 腹部 | fubu | belly | ハラ |
| 洞 | dongxue | hole | アナ |
| 装甲 | zhuangjia | armor | ソウコウ |
| 薄膜 | bomo | film | ヒマク |
| 洞穴 | shandong | cave | ホラアナ |
| 铁丝 | tiesi | wire | ハリガネ |
| 爆裂弹 | baoliedan | burst-shell | サクレツダン |
| 管道 | guandao | pipe | パイプ |
| 年龄 | nianling | age | トシ |
| 名字 | mingzi | name | ナマエ |
| 出身 | chushen | origin | シュッシン |
| 去哪里 | qunali | where-going | ドコニイク |
| 做什么 | zuoshenme | what-doing | ナニシ |
| 阿尔泽达 | aerzeda | arzeda | アルゼダ |
| 海底都市 | haididushi | undersea-city | カイテイ |
| 罗曼诺夫 | luomannuofu | romanov | ロマノフ |
| 奥利恩计划 | aolienjihua | orion-project | オリオンケイカク |
| 奥利恩计划（兼容旧拼音） | liehuzuojihua | orion-project | オリオンケイカク |
