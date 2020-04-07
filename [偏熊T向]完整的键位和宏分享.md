感谢小德区的大佬们分享了许许多多经典好用的宏，也给了我不少灵感和启发。以下是我个人在练级过程中不断修改并最终保留下来的宏，在这里与大家分享。有不对的地方也烦请各位大佬斧正。

### 变形BUG问题整理

<details><summary>目前已知存在的bug有：</summary>

1. '激怒'天赋获取的能量/怒气略有延迟，导致不能立刻变熊冲锋
2. '狼头之盔'变熊，会<s>错误地</s>额外获得5点怒气，一共10点。配合'激怒'天赋一共是20点。这样的话，'狼头之盔'在三大会表现得非常亮眼。

'激怒'配合'狼头之盔'人变熊
先显示5点(来自狼头之盔)，然后又跳成20点。狼头+5，激怒+10，应该变熊后15怒
<img src=https://s2.ax1x.com/2019/09/22/u9zDQU.gif></img>

对比：'激怒'无'狼头之盔'人变熊

<img src=https://s2.ax1x.com/2019/09/23/uiFu7T.gif></img>

3. '自然武器'提供的伤害加成会在给自己激活后变为白字。但这个仅是个显示bug，白字数值与天赋加成后的绿字一致。

</details>
<details><summary>已修复的bug</summary>
**「猛兽攻击」「兽群领袖」消失bug已经修复，无需再变形宏中手动取消这两个光环**

1. 快速变猫(包括用宏，和快速手点)会导致'猛兽攻击'天赋的AP加成消失，变熊似乎没有这个问题。
2. 与1相同，快速变猫、快速变熊会导致'兽群领袖'buff消失。

针对1,2 感谢 @lqyeer 大佬的提点,我们可以通过在变形前主动取消这两个光环来解决。注意顺序必须在/cancelform之前。
```lua
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cancelform
```
3. 骷髅药在变形时无效
</details>


### 食用指南
1. 本帖希望可以起到抛砖引玉的作用，帮助大家形成适合自己的宏体系。
2. 涉及到的宏存在大量条件判断和技能、形态的混编，偏进阶向。一些宏的基础问题可能不会提及和回复，请谅解。
3. 需要删除其他所有带mod键(所谓mod键就是ctrl/alt/shift中的任意一个)的动作条快捷键，以免快捷键冲突导致宏失效。

那么我们开始吧

### 键位说明
<details>
人型：

![](https://s2.ax1x.com/2019/10/22/K39h0e.png)

人型按下mod键：

![](https://s2.ax1x.com/2019/10/22/K3926K.png)

熊：

<img src=https://s2.ax1x.com/2019/10/22/K39fmD.png></img>

熊按下mod键：

<img src=https://s2.ax1x.com/2019/10/22/K39gl6.png></img>

猫：

<img src=https://s2.ax1x.com/2019/10/22/K39ROO.png></img>

猫按下mod键：

<img src=https://s2.ax1x.com/2019/10/22/K394TH.png></img>

我的思路是把大部分技能整合到一个动作条里(12格)，再配合不同形态下自动切换动作条来实现各种操作。因此，我删除了其他所有带mod键(所谓mod键就是ctrl/alt/shift中的任意一个)的动作条快捷键。
主动作条的按键依次是1、2、3、4、5、6、Q、E、R、F、T、G
再加上鼠标M3，M5
</details>

### 最近更新说明
<details>

最近根据自己在团本中的感悟，对部分键位进行了[调整](https://github.com/lamueno/classicDruid/wiki/%5B%E5%81%8F%E7%86%8AT%E5%90%91%5D%E5%AE%8C%E6%95%B4%E7%9A%84%E9%94%AE%E4%BD%8D%E5%92%8C%E5%AE%8F%E5%88%86%E4%BA%AB/_compare/fa69f9c1876aef7b181d24fb9513196e24da10d4...5636427799b0004f5db1c3e6a9babc22d801f238?diff=split)。总体来说更加侧重后期的团本需求，可能不那么适合练级时采用。


- 全部宏增加了命名，便于识别。如「K5人」表示5键在人形态下的宏
- 全新「K5熊」「K5猫」，一键开启群拉/群伤模式。主要应用场景是MC中几个带小弟的boss，以及拉加尔小弟
- 突袭合并到KQ中，在潜行状态下按mod施放。
- 「KE猫」增加了使用大蓝和符文的功能
- 「KR」重新定位为「仇恨与生存调整技能」，猫形态不再是站起来回春。猛虎之怒从mod+3调整到R，畏缩从F调整到R
- 急奔从G调整到F
- 全新「K5熊」「K5猫」，定位为常用战斗药剂
- 「KH」整合了战斗中绷带
  
</details>


### Key 1 Buff和远程瞬发技能
<details><summary>包含野性印记/荆棘术/精灵之火/精灵之火（野性）/清晰预兆</summary>

##### K1
```lua
#showtooltip
/cancelform [@mouseover,help,nocombat][noexists,nocombat][mod,harm]
/施放 [btn:2]清晰预兆;[@mouseover,form:1/3,harm][form:1/3,harm]精灵之火（野性）;[mod,harm,nodead]月火术;[harm,nodead]精灵之火;[mod,@mouseover,help][mod]荆棘术;[@mouseover,help][]野性印记
```

**说明：**

| 人型：  | 鼠标指向友善目标     | 选中敌对目标 |
|------|--------------|--------|
| 默认   | 爪子/鼠标右键：清晰预兆 | 精灵之火   |
| mod键 | 荆棘术          | 月火术    |

| 变形状态下： | 非战斗，鼠标指向友善目标 | 敌对目标     |
|--------|--------------|----------|
| 默认     | 爪子           | 精灵之火(野性) |
| mod键   | 荆棘术          | 站起来月火术   |

主要是防止误触，导致战斗中站起来。而且一般战斗中也不会去补爪子和荆棘术
</details>

### Key 2 主要技能
<details><summary>包含触/槌击/爪击/扫击</summary>

#### 人型
##### K2人
```lua
#showtooltip
/dismount
/stand
/stopcasting
/cast [@mouseover,mod,help,nodead][mod,help,nodead][mod,@targettarget,help,nodead][mod]治疗之触(等级 7);[@mouseover,help,nodead][help,nodead][@targettarget,help,nodead][]治疗之触(等级 4)
```
**说明：** 
- 治疗之触，默认4级触，mod键7级触。可以根据实际情况修改
- 标准的治疗宏，施放顺序为：鼠标指向>友善目标>目标的友善目标>默认（自身）

##### K2人（迅捷版）
纯熊是没有迅捷的，但是很多奶熊问到这个
```
#showtooltip
/dismount
/stand
/stopcasting
/use [mod]自然迅捷
/use [@mouseover,mod,help,nodead][mod,help,nodead][mod,@targettarget,help,nodead][mod]治疗之触;[@mouseover,help,nodead][help,nodead][@targettarget,help,nodead][]治疗之触(等级 4)
```
**说明：**
- 与前面一个不同的是，mod键迅捷大触。

#### 熊、猫形态
##### K2野
```lua
#showtooltip [mod]手动惩戒器;[form:3]爪击;[form:1]槌击
/cancelaura [form:1]强效拯救祝福
/click [mod:shift]ElvUI_Bar2Button1
/startattack
/use [form:3]爪击;[form:1]槌击
/cast [form:1]精灵之火（野性）
```
**说明：**
- 熊形态槌击。同时绑定野火，保证卡cd施放
- 熊形态自动取消拯救祝福
- 猫形态爪击
- 按mod装绑/使用「手动惩戒器」。这里`ElvUI_Bar2Button1`是指动作条2按钮1，内容是从背包拖出来的惩戒器按钮，可以自动实现装备、使用、用尽换下一根的操作。

</details>

### Key 3 主要技能
<details><summary>包含愈合/挥击/凶猛撕咬</summary>

#### 人：愈合
##### K3人
```lua
#showtooltip
/dismount
/stand
/stopcasting
/cancelform
/cast [@mouseover,help] [help] [@targettarget,help] [] 愈合
```
**说明：** 标准的治疗宏，施放顺序为：鼠标指向>友善目标>目标的友善目标>默认（自身）

#### 猫：扫击，凶猛撕咬
##### K3野
```lua
#showtooltip
/startattack
/cast [mod,form:3]扫击;[form:3]凶猛撕咬;[form:1]挥击
```

</details>

### Key 4 辅助技能
<details><summary>包含飓风/宁静/挫志咆哮/撕扯</summary>

#### 人：飓风/宁静
##### K4人
```lua
#showtooltip
/dismount
/stand
/stopcasting [nochanneling]
/cast [mod:alt]宁静;[mod:shift]飓风;飓风(等级 1)
```
**说明：** 这个设计是偶尔用来树皮+飓风开怪，1级就够

#### 猫：撕扯
#### 熊：挫志咆哮
</details>

### Key 5 驱散、控制、群伤
<details><summary>包含解除诅咒/驱毒术/复生/休眠/安抚动物/献祭之油/闪电钉</summary>

#### 人：多功能驱散与控制技能
##### K5人
```lua
#showtooltip
/dismount
/stand
/stopcasting
/cast [mod,@mouseover,harm,nodead]安抚动物; [@mouseover,harm,nodead]休眠;[@mouseover,help,dead][help,dead][help,mod:shift]复生; [mod,@mouseover,help,nodead][mod:alt]驱毒术; [@mouseover,help,nodead][]解除诅咒
```
**说明：** 

| 人型：  | 鼠标指向或选中友善目标| 鼠标指向敌对目标 |
|------|--------------|--------|
| 默认   | 解除诅咒 | 休眠   |
| alt键 | 驱毒术          | 安抚动物    |
| 目标死亡/shift键 | 复生          | n/a    |

- 单独设计shift键进行战复是因为有时候目标已经释放，处于「不死不活」的状态。因此需要强制使用复生。

#### 熊：群拉
##### K5熊
<img src=https://s2.ax1x.com/2019/11/06/Mi9RBt.gif></img>
```lua
#showtooltip [mod:alt]地精工兵炸药;[mod:shift]爆炸水晶;献祭之油
/equipslot 14 拉姆斯登的闪电钉
/stopmacro [nocombat]
/use 拉姆斯登的闪电钉
/cast [form:1]巨熊形态
/use [mod:alt]地精工兵炸药;[mod:shift,@cursor]爆炸水晶;献祭之油
/cast 巨熊形态
```
**说明**
- 非战状态点击：装备「闪电钉」
- 战斗状态点击：使用「闪电钉」，再根据mod键情况，分别追加使用献祭之油，地精工兵，爆炸水晶
- 爆炸水晶为鼠标指向地点

#### 猫：群伤，与熊形态类似。
##### K5猫
```lua
#showtooltip [mod:alt]地精工兵炸药;[mod:shift]爆炸水晶;魂能之速
/cast [form:3]猎豹形态
/use [mod:alt]地精工兵炸药;[mod:shift,@cursor]爆炸水晶;魂能之速
/cast 猎豹形态
```

</details>

### Key 6 激活
<details><summary>包含基础版，密语版，一键高级版</summary>
<p>

#### 基础版
```lua
#showtooltip
/cancelform
/target [harm][noexists] 奶妈的名字
/cast [mod:alt,@player][]激活
/targetlastenemy
```
**说明**
- 有友善目标则对友善目标施放，没有则选择事先确定的角色名称并施放。按下alt键给自己激活。
- 以熊的视角为例，看到奶妈没蓝的时候把怪拍晕，然后直接点这个甩出。
- 这里不做指向是因为激活往往关乎一场战斗的成败，给错目标就很僵硬。

#### 密语版
```lua
#showtooltip
/cancelform
/cast [mod:alt,@player][]激活
/run local n,s=UnitName("target"),"给你激活了！暂停施法享受400%回蓝吧！" if n~=UnitName("player") then SendChatMessage(s,"whisper",nil,n) end
```

#### 高级版
(推荐有一定宏基础的朋友使用)
原理跟抢怪宏一样，方便调整快速激活目标。具体就不赘述了，<s>可以翻阅160-183楼的讨论。</s>

```lua
/run local s=UnitName("target") or "";EditMacro("激活",nil,nil,"/click [mod]ElvUI_Bar4Button8\n/stopmacro [mod]\n/cancelform\n/tar [harm][noexists]"..s.."\n/cast [mod:alt,@player][]激活")
/p 已设定>> %t <<为[激活]目标
```

#### 高级密语版
超过256字符，需要配合类似MacroToolkit一类的插件使用。
```
/run local s=UnitName("target") or "";EditMacro("K6",nil,nil,"/click [mod]ElvUI_Bar4Button8\n/stopmacro [mod]\n/cancelform\n/tar [harm][noexists]"..s.."\n/cast [mod:alt,@player][]激活\n/run local s=UnitName(\"target\")if s~=UnitName(\"player\")then SendChatMessage(\"给你激活了！暂停施法享受400%回蓝吧！\",\"whisper\",nil,s)end")
/p 已设定>> %t <<为[激活]目标
```

</p>
</details>

### Key Q 快捷功能键位
<details><summary>包含变猫/潜行/猛虎毁灭/撕毁/熊形态下嘲讽、群嘲</summary>

##### KQ
```lua
#showtooltip
/dismount
/cancelform [noform:1/3]
/cast [mod,form:1]挑战咆哮; [form:1] 低吼
/cast [form:3,nostealth,combat] 撕碎; [mod,stealth,harm,nodead]突袭; [stealth,harm,nodead]毁灭; [form:3,nocombat] 潜行; [noform:3] 猎豹形态
```

**说明**
- 人形态变猫
- 猫形态潜行，突袭，毁灭，撕碎
- 熊形态嘲讽、群嘲
- 注意：没学水栖形态的朋友，请把3全部改成2。
</details>

### Key E 快捷功能键位
<details><summary>包括变熊/冲锋/重击/猫变身回能量/大蓝/符文</summary>

#### 人、熊形态
##### KE熊
```lua
#showtooltip
/dismount
/cancelaura 强效拯救祝福
/cancelform [noform:1]
/target [@mouseover, harm, nodead]
/cast [mod:shift]自由行动药剂;[mod]强效石盾药水
/cast [form:1, @mouseover, harm, nodead] [form:1] 野性冲锋; [noform:1] 巨熊形态
/cast [form:1,combat] 重击
```

**说明**
- 连按两下可以直接冲锋，不过因为当前变身存在bug，变身后的怒气获取有延迟，一般要按2下才冲出去
- 混合了鼠标指向，指哪儿冲哪儿。
- 有朋友可能会觉得冲锋和重击有GCD放不出来的。如果你知道战士的冲锋断筋宏，就不难理解了。关键词：距离。重击0-5码，冲锋8-25码
- 将重击混编入冲锋中，缺点是图标会只显示冲锋的，因此你可能需要另外做一个重击的CD监视

#### 猫
##### KE猫
```lua
#showtooltip [mod:shift]黑暗符文;[mod:alt]特效法力药水;猎豹形态
/cast [form:3]猎豹形态
/use [mod:shift]黑暗符文;[mod:alt]特效法力药水
/cast 猎豹形态
```

**说明：**
- 这个键位是一键变身回能量
- 配合alt键，喝大蓝；配合shift键，嗑符文
- 注意： 采用 `/cast [form:3]猎豹形态` 可以避免在GCD中进入人型。但是经测试，`/cancelaura`是不接受条件判断的，也就是说加不加`[form:x]`的条件都会执行cancelaura的操作。因此，最好的办法还是尽量避免GCD中使用变形宏。

</details>

### Key R 瞬发「仇恨与生存」调整技能
<details><summary>包括回春(Rejuvenation，所以放R)，狂怒，狂暴回复，猛虎之怒，畏缩</summary>

##### KR
```lua
#showtooltip
/cancelform [noform:1/3]
/cast [mod,form:1]狂暴回复;[form:1]狂怒;[mod,form:3]畏缩;[form:3]猛虎之怒
/stopmacro [form:1]
/cast [@mouseover,help,nodead][help,nodead][@targettarget,help,nodead][]回春术
```

**说明：**
- 人形态：回春术（瞬发回血）
- 野兽形态：集成了多个瞬发的「仇恨与生存」调整技能，具体见下方表格

|                     | 巨熊形态 | 猎豹形态 |
|---------------------|----------|---------|
| 默认：增加输出/仇恨   | 狂怒     | 猛虎之怒 |
| mod键：增加生存      | 狂暴回复  | 畏缩    |

这个宏其实可以拆开。因为宏的格子不够，就强行混编了
</details>

### Key F 保命技能/跟随+观察
<details> <summary>包括树皮术，熊磕大红/糖</summary>

#### 人型
##### KF人
```lua
#showtooltip 树皮术
/target [@mouseover,help,nocombat]
/f
/ins
/cast [nohelp][combat]树皮术
```
**说明：**
- 非战斗状态指向友方目标可以进行「跟随」「观察」（看装备、荣誉等）
- 战斗状态或者按mod键，施放树皮

#### 熊
##### KF熊
```lua
#showtooltip [mod]鞭根块茎;特效治疗药水
/target [@mouseover,help,nocombat]
/ins
/f
/stopmacro [nocombat]
/cast [form:1] 巨熊形态
/use [mod]ElvUI_Bar3Button3
/click ElvUI_Bar3Button1
/cast 巨熊形态
```
**说明：**
- 非战斗状态指向友方目标可以进行「跟随」「观察」（看装备、荣誉等）
- 默认磕大红，按mod键再追加使用糖、开闪避（三个一起用）
- ```/click ElvUI_Bar3Button1``` 是方便调整使用的药水。这个位置一般放置大红。实际效果跟```/use 特效治疗药水``` 是等价的。
- ```/click ElvUI_Bar3Button3``` 一般放置糖或者萝卜。

#### 猫：急奔

</details>

### Key T 饰品
<details><summary>Trinket，所以放T</summary>

```lua
#showtooltip
/use [mod]13;14
```
**说明：** 13=上饰品；14=下饰品

</details>

### Key G 功能键位
<details><summary>包括缠绕根须/自然之握/交易/各类药剂</summary>

#### 人型：缠绕根须/自然之握/交易
##### KG人
```lua
#showtooltip [mod]自然之握;纠缠根须
/cancelform
/target [@mouseover,help,nocombat]
/trade
/cast [mod,outdoors]自然之握; [harm,outdoors]纠缠根须(等级 1)
```

#### 熊、猫：常用战斗药剂
##### KG熊
```lua
#showtooltip [mod:alt]滋补药剂;魂能之遁
/target [@mouseover,help,nocombat]
/trade
/stopmacro [nocombat]
/cast [form:1] 巨熊形态
/use [mod:alt]滋补药剂; [@player,mod]魂能之遁
/cast 巨熊形态
```

##### KG猫
```lua
#showtooltip [mod:alt]滋补药剂;自由行动药剂
/target [@mouseover,help,nocombat]
/trade
/stopmacro [nocombat]
/cast [form:3]猎豹形态
/use [mod:alt]滋补药剂;自由行动药剂
/cast 猎豹形态
```
**说明：**
- 非战斗状态指向友方目标可以进行「交易」
- 战斗状态服用各类功能性药剂：默认自由行动，alt键滋补

</details>

### 吃喝/旅行/变身相关
<details><summary>从这里开始的按键放在其他动作条</summary>

#### Key H 影遁吃喝
```lua
#showtooltip [combat]厚符文布绷带;[mod]嫩狼肉排;魔法晶水
/cancelform
/use [mod]黑标美味朗姆酒;[combat,nomod]厚符文布绷带
/stopmacro [combat]
/use [mod]嫩狼肉排;魔法晶水
/use 魔法苏打水
/use 魔法甜面包
/use 晨露酒
/cast [nomod]影遁
```
**说明：**
- 非战斗状态吃喝，默认只喝水，需要食物buff的shift+H，然后再按一次H可以实现隐身吃喝
- 按照大水>小水>晨露酒的优先级喝。有大水喝大水，没大水自动按优先级往下找
- 战斗状态打绷带
- 本宏适合于任何职业

#### Key Z 下马/变回人型/影遁
```lua
#showtooltip
/dismount
/cancelform
/cast [mod:shift]影遁
```

#### M3 快速变形
(M3是按下鼠标滚轮)

##### M3
```lua
#showtooltips [mod:ctrl]潜行;[mod:shift]急奔;[mod:alt]猎豹形态;巨熊形态
/dismount
/cast [form:1]巨熊形态;[form:2]水栖形态;[form:3]猎豹形态;[form:4]旅行形态
/cast [mod]猎豹形态; 巨熊形态
/cast [mod:shift]急奔
/cast [mod:ctrl]潜行
```
**说明：**
- 任何状态下进入指定状态。骑马时，可能需要按两下
- 默认变熊；按alt变猫；按shift变猫急奔；按ctrl变猫潜行

#### M5 旅行
(M5是鼠标前进键)
```lua
#showtooltip
/dismount
/cancelform
/cast [mod:shift,noswimming]XXXX缰绳; [mod:alt,noswimming]达图尔的变形魔棒; [swimming]水栖形态;旅行形态
```

</details>


### 其他杂项：锁怪/讨水/讨buff/OOM/炉石/卡稀有(杰德)
<details><summary>这些可以不绑定快捷键</summary>

#### Key Y 独家抢怪/锁人宏
**简易版**
```lua
/cleartarget
/tar 怪的名字
/cleartarget [dead]
/stopmacro [noexists]
/run if GetRaidTargetIndex("target")~=4 then SetRaidTarget("target",4) end
```
怪的名字可以只输入前几个字，比如'血色'。所有以'血色'开头的怪都可以选到。

**进阶版**

适合有一定wow lua基础的朋友，需要编辑两个宏：
1. 确定目标。仅限非战斗使用。
这里我放置在右侧右边动作栏6号位置，可以根据实际情况修改。动作条的名称请参见[《考格威尔(Cogwheel's)宏命令完全指南》](https://bbs.nga.cn/read.php?tid=1858624)

```lua
/run local m,s;m=UnitName("target");s=m and " "..m or "getenemy";EditMacro("抢",nil,nil,"/click [mod]ElvUI_Bar4Button6\n/stopmacro [mod]\n/cleartarget\n/tar"..s.."\n/run if GetRaidTargetIndex(\"target\")~=4 then SetRaidTarget(\"target\",4)end")
```

2. 用于实际锁定目标，名称“抢”。
```

```
(是的，你没看错，空的。)

**使用方法：**
1. 给2号抢怪宏绑一个快捷键，比如Y。
2. 选定一个目标，按mod+Y。这样你就可以锁定与当前目标一样名字的目标了，恭喜你习得'小德印记'技能[s:ac:上]
3. 按Y锁定目标吧！
4. 可以根据需要在“抢怪宏”的最后加上“/cast 月火术”。这里就不赘述了，懂的自然懂。

凭借这个宏，我曾经在跟一位ms两人在大概3-4个小队的人群中连续抢到赤脊山暗影宝珠的任务怪。

**突破版**
上述宏最终是受限于255字符。如果你有使用类似MacroToolkit一类的插件，可以突破255字符限制,那么不妨试试下面这款
```lua
/运行 local m,s;m=UnitName("target");s=m and " "..m or "getenemy";EditMacro("抢",nil,nil,"/click [mod]ElvUI_Bar4Button6\n/stopmacro [mod]\n/cleartarget\n/tar"..s.."\n/run if GetRaidTargetIndex(\"target\")~=4 then SetRaidTarget(\"target\",4)end")
```
增加的功能是，如果你选中了一个目标，那么就会锁定同名怪；如果当前没有目标，那就自动选中并标记最近的怪。

#### 乖巧讨水
```lua
/run local n,s,l=UnitName("target"),GetItemInfo(8079);if IsModifierKeyDown()then s="愿艾露恩与你同在！" else s=string.format("伟大的法师%s, 请给一点%s喝吧，谢谢！",n,l)end SendChatMessage(s,"whisper",nil,n)
/stopmacro [mod]
/e 正静静地看着%t
```

#### 面包+水
```lua
/run local n,s,w=UnitName("target"),GetItemInfo(8079) local _,f=GetItemInfo(8076);if IsModifierKeyDown()then s="愿艾露恩与你同在！" else s=string.format("伟大的法师%s, 请给一点%s和%s吧，谢谢！",n,w,f)end SendChatMessage(s,"whisper",nil,n)
/stopmacro [mod]
/e 正静静地看着%t
```

#### 讨buff
力量祝福和战斗怒吼带来的AP收益相当可观
```lua
/run local d,n,c,i,p={["战士"]="战斗怒吼",["圣骑士"]="力量祝福"},UnitName("target"),UnitClass("target"),UnitInRaid("player");if (i and d[c]) then p=select(3,GetRaidRosterInfo(i));SendChatMessage(string.format("伟大的%s%s, 能给%s队野德刷个%s吗，谢谢！",c,n,p,d[c]),"whisper",nil,n)end
```

#### OOM
```lua
#showtooltip
/run local c=string.format("%d", UnitPower("player")/UnitPowerMax("player")*100) SendChatMessage(c.."% 的法力剩余，需要回蓝！", "PARTY",nil, 1)
/oom
```

#### 炉石/月光林地
```lua
#showtooltip
/use [btn:1]炉石; [btn:2]传送：月光林地
```

#### 搜索稀有怪
```lua
/cleartarget
/tar 游荡的基尔罗格之眼
/tar 杰德
/cleartarget [dead]
/stopmacro [noexists]
/run if GetRaidTargetIndex("target")~=4 then SetRaidTarget("target",4)end
/p 搜索到>>%t<< 标记为{三角}
```
点评：最近打完美贡品催生了这个宏，然后跟之前的卡杰德整合在一起

#### 手雷：按一下选择再按一下取消
```lua
#showtooltip
/dismount
/cancelform
/stopcasting
/use 铁皮手雷
```

</details>

最后想说的是，宏是个非常个性化的东西。每个人找到自己的习惯就好，所以如果小伙伴有什么需求，欢迎留言。我会尽力帮忙的


#### myslot备份（个人向，导入需谨慎）

<details>

```
@ Myslot (V30)
@ Wow (V1.13.3)
@ 时间:Tue Mar  3 06:26:39 2020
@ 玩家:Vini
@ 职业:德鲁伊
@ 天赋:11/33/7
@ 等级:60
@ 
@ 问题/建议  farmer1992@gmail.com
@ --------------------
HlYEFujQx5kKBggBEAMYeQoGCAIQAxh6CgYIAxADGHwKBggEEAMYfQoGCAUQAxh+CgYIBhADGH8KBwgH
EAMYhQEKBwgIEAMYgAEKBwgJEAMYhgEKBwgKEAMYggEKBggLEAMYHgoHCAwQAxiEAQoHCBEQAhj2RwoH
CBIQAhiMaQoHCBUQAhiVaQoHCBYQAhiRaQoHCBcQAhinYQoICBgQAhjdjgEKBwglEAMYhwEKBwgmEAMY
iAEKBggnEAMYFAoGCCgQAxgPCgYIKRADGBcKBggqEAMYHQoGCCsQAxgTCgcILBADGIkBCgYILRADGA0K
BggvEAMYFgoGCDAQAxgJCgcIMRACGOlJCggIMhACGOOQAQoICDMQAhj7lgEKBwg0EAIYmUEKBwg1EAIY
onYKBwg3EAIYuGAKBwg4EAIYy2kKBwg5EAIYhBYKBgg9EAMYGAoGCD4QAxgaCgcIPxACGIIsCgcIQBAC
GMZGCgYIQRADGBAKBghCEAMYAQoICEMQARjaqgEKCAhEEAEYjKIBCgYIRRADGAoKBghGEAMYGQoGCEcQ
AxgJCgYISBADGAwKBghJEAMYeQoGCEoQAxh7CgYISxADGAQKBwhMEAEYqE0KBghNEAMYBgoGCE4QAxh/
CgcITxADGIUBCgcIUBADGIEBCgcIURADGIYBCgcIUhABGN1MCgYIUxADGB4KBghUEAMYCAoGCFUQAxh5
CgcIVhABGONMCgcIWBABGOkoCgYIWRADGAYKBghaEAMYfwoHCFsQAxiFAQoHCFwQARj2TAoHCF0QAxiG
AQoHCF4QARjdTAoGCF8QAxgeCgYIYBADGAgKBghhEAMYeQoGCGIQAxh7CgYIYxADGAQKBwhkEAEYqk0K
BghlEAMYBQoGCGYQAxh/CgcIZxADGIUBCgcIaBADGIABCgcIaRADGIYBCgYIaxADGB4KBghsEAMYBwoH
CG0QARjLMxIOCAISBAhXEAAaBAhwEAASDggDEgQIUxAAGgQIbhAAEggIBBIECHEQABIICAUSBAhvEAAS
CAgGEgQIQRAAEggIBxIECEQQABIOCAgSBAh9EAAaBAgtEAASCAgJEgQIWBAAEg4ICxIECGcQABoECBEQ
ABIICAwSBAhtEAASCAgNEgQIbBAAEggIDhIECHkQABIICBASBAh0EAASCAgREgQIZRAAEggIEhIECGkQ
ABIICBMSBAhoEAASCAgUEgQIaBABEggIFxIECGkQAhIICBgSBAhoEAISCAgZEgQIaBBrEggIGhIECDgQ
ABIICBsSBAg5EAASCAgcEgQIOhAAEggIHRIECDsQABIICB4SBAg8EAASCAgfEgQIPRAAEggIIBIECFEQ
ABIICCESBAhFEAASCAgiEgQIUhAAEggIIxIECEYQABIICCQSBAhUEAASCAglEgQIRxAAEggIKRIECAQQ
AhIICCoSBAgFEAISCAgrEgQIBhACEggILBIECAcQAhIICC0SBAgIEAISCAguEgQICRACEggILxIECAoQ
AhIICDISBAg6EAISCAgzEgQIOxACEggINBIECDwQAhIICDUSBAg9EAISCAg2EgQIPhACEggINxIECD8Q
AhIICDgSBAhAEAISCAg5EgQINxACEg4IQBIECHAQARoECH4QARIOCEESBAhuEAEaBAh/EAESDwjGARIE
CAEQABoECFMQAhIJCMcBEgQIAhAAEgkIyAESBAgDEAASCQjJARIECAQQABIJCMoBEgQISBAAEgkIywES
BAhDEAASCQjqARIECFoQABIJCOsBEgQIEBAAEgkI7AESBAgSEAASCQjuARIECEoQABIJCPABEgQIWRAA
EggIVBIECHIQABIICFUSBAhyEAESCAhWEgQIchACEggIVxIECHIQaxIICGESBAgBEAESCAhiEgQIAhAB
EggIYxIECAMQARIICGQSBAgEEAESCAhlEgQIBRABEggIaRIECFYQARIICGoSBAhWEAISCAhsEgQIXhAA
EggIcBIECFQQARIJCIYBEgQIdRAAEggIdhIECEIQABIICHkSBAgKEAASCAh6EgQICxAAEggIexIECEIQ
ARIICHUSBAhWEAASCQiDARIECFAQARIJCIQBEgQIVRAAEhwI//8DEgQISxAAehBUT0dHTEVDSEFSQUNU
RVIxEggIfRIECFAQABIICH8SBAhJEAESCQiBARIECE4QABIJCIUBEgQITBAAEgkIiAESBAhNEAASCQiT
ARIECE0QARIJCJIBEgQIfRABEgkIigESBAhPEAASCQicARIECHwQABIJCJ0BEgQIexAAEgkIngESBAhN
EAISCQigARIECF0QAhIJCKEBEgQIXBACEgkIowESBAhaEAMSCQikARIECFIQAhIKCKUBEgUIgQEQABIJ
CLwCEgQIQxABEgkIsgESBAhqEAASCQizARIECGsQABIJCLQBEgQIfhAAEgkItQESBAh/EAASCQj9ARIE
CD4QABIJCPsBEgQINxAAEgkI+gESBAhcEAASCQj3ARIECEAQABIJCPYBEgQIPxAAEgkI/gESBAhzEAAS
Hgj//wMSBAhiEAB6ElRvZ2dsZSBDaGF0IChCb3RoKRpQCgRE54K4Ej4jc2hvd3Rvb2x0aXAKL3N0b3Bj
YXN0aW5nCi91c2UgW21vZF3pk4Hnmq7miYvpm7c76Ie05a+G54K45by5ChgBIgYxMzM3MTQaGAoDRWx2
EgcvZWx2dWkKGAIiBjM5NDYxNxodCgJGRxIML2ZpZWxkZ3VpZGUKGAMiBzEwODA5MzIaagoFSzPph44S
VyNzaG93dG9vbHRpcAovc3RhcnRhdHRhY2sKL2Nhc3QgW21vZCxmb3JtOjNd5omr5Ye7O1tmb3JtOjNd
5Ye254yb5pKV5ZKsO1tmb3JtOjFd5oyl5Ye7ChgEIgYxMzQ0MDAalwIKBWs154aKEoMCI3Nob3d0b29s
dGlwIFttb2Rd5Zyw57K+5bel5YW154K46I2vO+eMruelreS5i+ayuQovZXF1aXBzbG90IDE0IOaLieWn
huaWr+eZu+eahOmXqueUtemSiQovc3RvcG1hY3JvIFtub2NvbWJhdF0KL3VzZSDmi4nlp4bmlq/nmbvn
moTpl6rnlLXpkokKL2NhbmNlbGF1cmEg5YW9576k6aKG6KKWCi9jYXN0IFtmb3JtOjFd5beo54aK5b2i
5oCBCi91c2UgW21vZF3lnLDnsr7lt6XlhbXngrjoja8KL3VzZSDnjK7npa3kuYvmsrkKL2Nhc3Qg5beo
54aK5b2i5oCBChgFIgYxMzQ3MzIasAIKBUs154yrEpwCI3Nob3d0b29sdGlwIFttb2Rd5Zyw57K+5bel
5YW154K46I2vO+eMruelreS5i+ayuQovZXF1aXBzbG90IDE0IOaLieWnhuaWr+eZu+eahOmXqueUtemS
iQovc3RvcG1hY3JvIFtub2NvbWJhdF0KL3VzZSDmi4nlp4bmlq/nmbvnmoTpl6rnlLXpkokKL2NhbmNl
bGF1cmEg5YW9576k6aKG6KKWCi9jYW5jZWxhdXJhIOeLqeeMjueqgeWHuwovY2FzdCBbZm9ybTozXeeM
juixueW9ouaAgQovdXNlIFttb2Rd5Zyw57K+5bel5YW154K46I2vCi91c2Ug54yu56Wt5LmL5rK5Ci9j
YXN0IOeMjuixueW9ouaAgQoYBiIGMTM0NzMyGrwCCgVLR+eGihKoAiNzaG93dG9vbHRpcCBbbW9kOnNo
aWZ0XeW8uuaViOefs+ebvuiNr+awtDtbbW9kOmFsdF3mu4vooaXoja/liYI76Ieq55Sx6KGM5Yqo6I2v
5YmCCi90YXJnZXQgW0Btb3VzZW92ZXIsaGVscCxub2NvbWJhdF0KL3RyYWRlCi9zdG9wbWFjcm8gW25v
Y29tYmF0XQovY2FuY2VsYXVyYSDlhb3nvqTpooboopYKL2Nhc3QgW2Zvcm06MV0g5beo54aK5b2i5oCB
Ci91c2UgW21vZDpzaGlmdF3lvLrmlYjnn7Pnm77oja/msLQ7W21vZDphbHRd5ruL6KGl6I2v5YmCO+iH
queUseihjOWKqOiNr+WJggovY2FzdCDlt6jnhorlvaLmgIEKGAciBjEzNDcxNRq7AgoFS0fnjKsSpwIj
c2hvd3Rvb2x0aXAgW21vZDpzaGlmdF3lvLrmlYjnn7Pnm77oja/msLQ7W21vZDphbHRd5ruL6KGl6I2v
5YmCO+iHqueUseihjOWKqOiNr+WJggovdGFyZ2V0IFtAbW91c2VvdmVyLGhlbHAsbm9jb21iYXRdCi90
cmFkZQovc3RvcG1hY3JvIFtub2NvbWJhdF0KL2NhbmNlbGF1cmEg5YW9576k6aKG6KKWCi9jYXN0IFtm
b3JtOjNd54yO6LG55b2i5oCBCi91c2UgW21vZDpzaGlmdF3lvLrmlYjnn7Pnm77oja/msLQ7W21vZDph
bHRd5ruL6KGl6I2v5YmCO+iHqueUseihjOWKqOiNr+WJggovY2FzdCDnjI7osbnlvaLmgIEKGAgiBjEz
NDcxNRqZAQoFbWFjcm8ShQEvcnVuIGlmIElzTW9kaWZpZXJLZXlEb3duKCkgdGhlbiBSZXNldEluc3Rh
bmNlcygpU2VuZENoYXRNZXNzYWdlKEdldFpvbmVUZXh0KCkuLiIg5bey6KKr6YeN572uIiwicGFydHki
KSBlbmQKL3N0b3BtYWNybyBbbW9kXQovbWFjcm8KGAkiBjEzNTczNhrAAQoDT09NEq4BI3Nob3d0b29s
dGlwCi9ydW4gbG9jYWwgYz1zdHJpbmcuZm9ybWF0KCIlZCIsIFVuaXRQb3dlcigicGxheWVyIikvIFVu
aXRQb3dlck1heCgicGxheWVyIikqMTAwKSBTZW5kQ2hhdE1lc3NhZ2UoYy4uIiUg55qE5rOV5Yqb5Ymp
5L2Z77yM6ZyA6KaB5Zue6JOd77yBIiwgIlBBUlRZIixuaWwsIDEpCi9vb20KGAoiBjEzNjIwOBpgCgbk
uJPkuJoSTCNzaG93dG9vbHRpcAovY2FzdCBbbW9kLGJ0bjoyXSDng7nppao7W21vZF0g5oCl5pWRO1ti
dG46Ml0g54aU54K8O+W3peeoi+WtpgoYCyIGMTM2MjQzGmcKC+S4k+S4ml92aW5pEk4jc2hvd3Rvb2x0
aXAKL2Nhc3QgW21vZCxidG46Ml0g54O56aWqO1ttb2RdIOaApeaVkTtbYnRuOjJd54K86YeR5pyvO+W3
peeoi+WtpgoYDCIGMTM2MjQzGuEBCgblhoXlrrkSzAEvY2xpY2sgW2J0bjoyXSBFbHZVSV9CYXI0QnV0
dG9uMTIKLzQg6buR5LiL5a6d55+z6ZifIOaJk+S5jOa0m+WFiyDmnaVmcyAg5aSp56m66IW/5Yqb6YeP
5omL57qi5pyo5oyH546ve+aWueWdl30KLzUg6buR5LiL5a6d55+z6ZifIOaJk+S5jOa0m+WFiyDmnaVm
cyDlpKnnqbrohb/lipvph4/miYvnuqLmnKjmjIfnjq8gIHvmlrnlnZd9IAojIOS5jOa0m+WFiwoYDSIG
MTM0MTczGiYKBeWIh0FCEhMvc3dhcGFjdGlvbmJhciAxIDIKGA4iBjEzNTk3NhqtAgoG5Y+j5ri0EpgC
L3J1biBsb2NhbCBuLHMsdz1Vbml0TmFtZSgidGFyZ2V0IiksR2V0SXRlbUluZm8oODA3OSkgbG9jYWwg
XyxmPUdldEl0ZW1JbmZvKDgwNzYpO2lmIElzTW9kaWZpZXJLZXlEb3duKCl0aGVuIHM9IuaEv+iJvumc
suaBqeS4juS9oOWQjOWcqO+8gSIgZWxzZSBzPXN0cmluZy5mb3JtYXQoIuS8n+Wkp+eahOazleW4iCVz
LCDor7fnu5nkuIDngrklc+WSjCVz5ZCn77yM6LCi6LCi77yBIixuLHcsZillbmQgU2VuZENoYXRNZXNz
YWdlKHMsIndoaXNwZXIiLG5pbCxuKQovc3RvcG1hY3JvIFttb2RdChgPIgYxMzU5OTkargIKBuWQg+WW
nRKZAiNzaG93dG9vbHRpcCBbY29tYmF0XeWOmuespuaWh+W4g+e7t+W4pjtbbW9kXeWrqeeLvOiCieaO
kjvprZTms5XmmbbmsLQKL2NhbmNlbGZvcm0KL3VzZSBbbW9kXem7keagh+e+juWRs+acl+WnhumFkjtb
Y29tYmF0LG5vbW9kXeWOmuespuaWh+W4g+e7t+W4pgovc3RvcG1hY3JvIFtjb21iYXRdCi91c2UgW21v
ZF3lq6nni7zogonmjpI76a2U5rOV5pm25rC0Ci91c2Ug6a2U5rOV6IuP5omT5rC0Ci91c2Ug6a2U5rOV
55Sc6Z2i5YyFCi91c2Ug5pmo6Zyy6YWSCi9jYXN0IFtub21vZF3lvbHpgYEKGBAiBjEzNDQwMBpcCgbm
iYvpm7cSSCNzaG93dG9vbHRpcAovc3RvcGNhc3RpbmcKL3VzZSBbbW9kXVtub2NvbWJhdF3liqPotKjn
grjoja876ZOB55qu5omL6Zu3ChgRIgYxMzQ0MDAasAEKBuaJjeaAqhKaAS9jYXN0IOW3peeoi+Wtpgov
cnVuIGZvciBpPTEsR2V0TnVtVHJhZGVTa2lsbHMoKSBkbyBpZiBHZXRUcmFkZVNraWxsSW5mbyhpKT09
IumTgeearuaJi+mbtyIgdGhlbiBEb1RyYWRlU2tpbGwoaSwoc2VsZWN0KDMsR2V0VHJhZGVTa2lsbElu
Zm8oaSkpKSkgZW5kIGVuZAoYEiIHMTAyOTcxOBqwAQoD5oqiEp4BL2NsaWNrIFttb2RdRWx2VUlfQmFy
NEJ1dHRvbjYKL3N0b3BtYWNybyBbbW9kXQovY2xlYXJ0YXJnZXQKL3RhciDnlq/ni4LnmoTnoo7pvb/n
hooKL3J1biBpZiBHZXRSYWlkVGFyZ2V0SW5kZXgoInRhcmdldCIpfj00IHRoZW4gU2V0UmFpZFRhcmdl
dCgidGFyZ2V0Iiw0KWVuZAoYEyIGMTMyMjEyGrMBCgbml4XooYwSngEjc2hvd3Rvb2x0aXAKL2NhbmNl
bGZvcm0KL2Nhc3QgW21vZDpzaGlmdCxub3N3aW1taW5nXei/heaNt+mbt+WIg+ixuee8sOe7szsgW21v
ZDphbHQsbm9zd2ltbWluZ13ovr7lm77lsJTnmoTlj5jlvaLprZTmo5I7IFtzd2ltbWluZ13msLTmoJbl
vaLmgIE75peF6KGM5b2i5oCBChgUIgYxMzIxNDQahAEKDOayu+eWl+mjn+eJqRJqL3NlbGVjdCDng63n
i7zmjpIs6JyY6Jub6IKJ6IKgLOWknOmznumxvOaxpCzomozogonlpKfppJAs5aup54u86IKJ5o6SLOa1
t+m+n+axpAovY2xpY2sgW2J0bjoyXVMwMjFNO1MwMjFBChgVIgYxMzQwMDMaUgoG54KJ55+zEj4jc2hv
d3Rvb2x0aXAKL3VzZSBbYnRuOjFd54KJ55+zOyBbYnRuOjJd5Lyg6YCB77ya5pyI5YWJ5p6X5ZywChgW
IgYxMzQ0MTQajwIKBueogOaciRL6AS9jbGVhcnRhcmdldAovdGFyIOa4uOiNoeeahOWfuuWwlOe9l+ag
vOS5i+ecvAovdGFyIOadsOW+twovdGFyIOefs+iEigovdGFyIOe6s+WFi+iQqOeOm+aWr+S5i+ecvAov
Y2xlYXJ0YXJnZXQgW2RlYWRdCi9zdG9wbWFjcm8gW25vZXhpc3RzXQovcnVuIGlmIEdldFJhaWRUYXJn
ZXRJbmRleCgidGFyZ2V0Iil+PTQgdGhlbiBTZXRSYWlkVGFyZ2V0KCJ0YXJnZXQiLDQpZW5kCi9wIOaQ
nOe0ouWIsD4+JXQ8PCDmoIforrDkuLp75LiJ6KeSfQoYFyIGMTM0MTcwGowBCgPnuqISey9zZWxlY3Qg
6LaF5by65rK755aX6I2v5rC0LOeJueaViOayu+eWl+iNr+awtCzlvLrmlYjmsrvnlpfoja/msLQs5rK7
55aX6I2v5rC0LOasoee6p+ayu+eWl+iNr+awtAovY2xpY2sgW2J0bjoyXVMwMjRNO1MwMjRBChgYIgYx
MzQ4MzQajgEKBuiNhuajmBJ6I3Nob3d0b29sdGlwIOiNhuajmOacrwovZXEg5aGe57qz6YeM5aWl5oqk
6IW/Ci9lcSDloZ7nurPph4zlpaXlpLTnm5QKL2VxIOWhnue6s+mHjOWlpemVv+mdtAovdXNlIFtidG46
MixAcGxheWVyXeiNhuajmOacrwoYGSIGMTM2MTA0GqABCgPok50SjgEvc2VsZWN0IOi2heW8uuazleWK
m+iNr+awtCznibnmlYjms5Xlipvoja/msLQs5by65pWI5rOV5Yqb6I2v5rC0LOazleWKm+iNr+awtCzm
rKHnuqfms5Xlipvoja/msLQs5Yid57qn5rOV5Yqb6I2v5rC0Ci9jbGljayBbYnRuOjJdUzAyNk07UzAy
NkEKGBoiBjEzNDg1MxpcCgbooaXotKcSSCNzaG93dG9vbHRpcCDnjovogIXljbDorrAKL2J1eWVtIOeO
i+iAheWNsOiusCAyMDAKL2J1eWVtIOelnuWco+espuWNsCA1ChgbIgYxMzQ0MDAaGwoG6Lez6IieEgcv
ZGFuY2UKGBwiBjEzNjE0NBqIAgoD6ZSBEvYBL3J1biBsb2NhbCBtLHM7bT1Vbml0TmFtZSgidGFyZ2V0
Iik7cz1tIGFuZCAiICIuLm0gb3IgImdldGVuZW15IjtFZGl0TWFjcm8oIuaKoiIsbmlsLG5pbCwiL2Ns
aWNrIFttb2RdRWx2VUlfQmFyNEJ1dHRvbjZcbi9zdG9wbWFjcm8gW21vZF1cbi9jbGVhcnRhcmdldFxu
L3RhciIuLnMuLiJcbi9ydW4gaWYgR2V0UmFpZFRhcmdldEluZGV4KFwidGFyZ2V0XCIpfj00IHRoZW4g
U2V0UmFpZFRhcmdldChcInRhcmdldFwiLDQpZW5kIikKGB0iBjEzMzg4NBoxCgbppbDlk4ESHSNzaG93
dG9vbHRpcAovdXNlIFttb2RdMTM7MTQKGB4iBjEzNDA4NBq5AgoCSzESqAIjc2hvd3Rvb2x0aXAKL2Nh
bmNlbGZvcm0gW0Btb3VzZW92ZXIsaGVscCxub2NvbWJhdF1bbm9leGlzdHMsbm9jb21iYXRdW21vZCxo
YXJtXQov5pa95pS+IFtidG46Ml3muIXmmbDpooTlhYY7W0Btb3VzZW92ZXIsZm9ybToxLzMsaGFybV1b
Zm9ybToxLzMsaGFybV3nsr7ngbXkuYvngavvvIjph47mgKfvvIk7W21vZCxoYXJtLG5vZGVhZF3mnIjn
gavmnK87W2hhcm0sbm9kZWFkXeeyvueBteS5i+eBqztbbW9kLEBtb3VzZW92ZXIsaGVscF1bbW9kXeiN
huajmOacrztbQG1vdXNlb3ZlcixoZWxwXVtd6YeO5oCn5Y2w6K6wChh5IgYxMzYwNzgagwIKAksyEvIB
I3Nob3d0b29sdGlwCi9kaXNtb3VudAovc3RhbmQKL3N0b3BjYXN0aW5nCi9jYXN0IFtAbW91c2VvdmVy
LG1vZCxoZWxwLG5vZGVhZF1bbW9kLGhlbHAsbm9kZWFkXVttb2QsQHRhcmdldHRhcmdldCxoZWxwLG5v
ZGVhZF1bbW9kXeayu+eWl+S5i+inpijnrYnnuqcgNyk7W0Btb3VzZW92ZXIsaGVscCxub2RlYWRdW2hl
bHAsbm9kZWFkXVtAdGFyZ2V0dGFyZ2V0LGhlbHAsbm9kZWFkXVtd5rK755aX5LmL6KemKOetiee6pyA0
KQoYeiIGMTM2MDQxGvABCgVLMumHjhLcASNzaG93dG9vbHRpcCBbbW9kXeaJi+WKqOaDqeaIkuWZqDtb
Zm9ybTozXeeIquWHuztbZm9ybToxXeanjOWHuwovY2FuY2VsYXVyYSBbZm9ybToxXeW8uuaViOaLr+aV
keelneemjwovY2xpY2sgW21vZF1FbHZVSV9CYXIyQnV0dG9uMQovc3RhcnRhdHRhY2sKL3VzZSBbZm9y
bTozXeeIquWHuztbZm9ybToxXeanjOWHuwovY2FzdCBbZm9ybToxXeeyvueBteS5i+eBq++8iOmHjuaA
p++8iQoYeyIGMTM0NDAwGogBCgVLM+S6uhJ1I3Nob3d0b29sdGlwCi9kaXNtb3VudAovc3RhbmQKL3N0
b3BjYXN0aW5nCi9jYW5jZWxmb3JtCi9jYXN0IFtAbW91c2VvdmVyLGhlbHBdIFtoZWxwXSBbQHRhcmdl
dHRhcmdldCxoZWxwXSBbXSDmhIjlkIgKGHwiBjEzNjA4NRp8CgVLNOS6uhJpI3Nob3d0b29sdGlwCi9z
dGFuZAovc3RvcGNhc3RpbmcgW25vY2hhbm5lbGluZ10KL2Nhc3QgW21vZDphbHRd5a6B6Z2ZO1ttb2Q6
c2hpZnRd6aOT6aOOO+mjk+mjjijnrYnnuqcgMSkKGH0iBjEzNjAxOBqAAgoFSzXkuroS7AEjc2hvd3Rv
b2x0aXAKL2Nhc3QgW21vZCxAbW91c2VvdmVyLGhhcm0sbm9kZWFkXeWuieaKmuWKqOeJqTsgW0Btb3Vz
ZW92ZXIsaGFybSxub2RlYWRd5LyR55ygO1tAbW91c2VvdmVyLGhlbHAsZGVhZF1baGVscCxkZWFkXVto
ZWxwLG1vZDpzaGlmdF3lpI3nlJ87IFttb2QsQG1vdXNlb3ZlcixoZWxwLG5vZGVhZF1bbW9kOmFsdF3p
qbHmr5LmnK87IFtAbW91c2VvdmVyLGhlbHAsbm9kZWFkXVtd6Kej6Zmk6K+F5ZKSChh+IgYxMzU5NTIa
mgIKAks2EokCL2NsaWNrIFttb2RdRWx2VUlfQmFyNEJ1dHRvbjgKL3N0b3BtYWNybyBbbW9kXQovY2Fu
Y2VsZm9ybQovdGFyIFtoYXJtXVtub2V4aXN0c10KL2Nhc3QgW21vZDphbHQsQHBsYXllcl1bXea/gOa0
uwovcnVuIGxvY2FsIHM9VW5pdE5hbWUoInRhcmdldCIpaWYgbn49VW5pdE5hbWUoInBsYXllciIpdGhl
biBTZW5kQ2hhdE1lc3NhZ2UoIue7meS9oOa/gOa0u+S6hu+8geaaguWBnOaWveazleS6q+WPlzQwMCXl
m57ok53lkKfvvIEiLCJ3aGlzcGVyIixuaWwsIiIpZW5kChh/IgYxMzYwNDga+gEKBUtF54aKEuUBI3No
b3d0b29sdGlwCi9kaXNtb3VudAovY2FuY2VsYXVyYSDlvLrmlYjmi6/mlZHnpZ3npo8KL2NhbmNlbGZv
cm0gW25vZm9ybToxXQovdGFyZ2V0IFtAbW91c2VvdmVyLCBoYXJtLCBub2RlYWRdCi9jYXN0IFtmb3Jt
OjEsIEBtb3VzZW92ZXIsIGhhcm0sIG5vZGVhZF0gW2Zvcm06MV0g6YeO5oCn5Yay6ZSLOyBbbm9mb3Jt
OjFdIOW3qOeGiuW9ouaAgQovY2FzdCBbZm9ybToxLGNvbWJhdF0g6YeN5Ye7ChiAASIGMTMyMjc2Gv0B
CgVLReeMqxLoASNzaG93dG9vbHRpcCAgW21vZDpzaGlmdF3pu5HmmpfnrKbmloc7W21vZDphbHRd54m5
5pWI5rOV5Yqb6I2v5rC0O+eMjuixueW9ouaAgQovY2FuY2VsYXVyYSDlhb3nvqTpooboopYKL2NhbmNl
bGF1cmEg54up54yO56qB5Ye7Ci9jYXN0IFtmb3JtOjNd54yO6LG55b2i5oCBCi91c2UgW21vZDpzaGlm
dF3pu5HmmpfnrKbmloc7W21vZDphbHRd54m55pWI5rOV5Yqb6I2v5rC0Ci9jYXN0IOeMjuixueW9ouaA
gQoYgQEiBjEzMjExNRpzCgVLRuS6uhJfI3Nob3d0b29sdGlwIOagkeearuacrwovdGFyZ2V0IFtAbW91
c2VvdmVyLGhlbHAsbm9jb21iYXRdCi9mCi9pbnMKL2Nhc3QgW2NvbWJhdF1bbW9kXeagkeearuacrwoY
ggEiBjEzNjA5NxqDAgoFS0fnhooS7gEjc2hvd3Rvb2x0aXAgW21vZF3nibnmlYjmsrvnlpfnn7M754m5
5pWI5rK755aX6I2v5rC0Ci9jYW5jZWxhdXJhIOWFvee+pOmihuiilgovY2FuY2VsYXVyYSDni6nnjI7n
qoHlh7sKL2NhbmNlbGZvcm0gW2Zvcm06MV0g5beo54aK5b2i5oCBCi91c2UgW0BwbGF5ZXIsbW9kXemt
guiDveS5i+mBgQovdXNlIFttb2Rd54m55pWI5rK755aX55+zCi9jbGljayBFbHZVSV9CYXIzQnV0dG9u
MQovY2FzdCDlt6jnhorlvaLmgIEKGIMBIgYxMzQ4MzQavwEKBUtH57ygEqoBI3Nob3d0b29sdGlwIFtt
b2Rd6Ieq54S25LmL5o+hO+e6oOe8oOaguemhuwovY2FuY2VsZm9ybQovdGFyZ2V0IFtAbW91c2VvdmVy
LGhlbHAsbm9jb21iYXRdCi90cmFkZQovY2FzdCBbbW9kLG91dGRvb3JzXeiHqueEtuS5i+aPoTsgW2hh
cm0sb3V0ZG9vcnNd57qg57yg5qC56aG7KOetiee6pyAxKQoYhAEiBjEzNjEwMBqKAgoCS1ES+AEjc2hv
d3Rvb2x0aXAKL2Rpc21vdW50Ci9jYW5jZWxmb3JtIFtub2Zvcm06MS8zXQovY2FzdCBbbW9kLGZvcm06
MV3mjJHmiJjlkoblk647IFtmb3JtOjFdIOS9juWQvAovY2FzdCBbZm9ybTozLG5vc3RlYWx0aCxjb21i
YXRdIOaSleeijjsgW21vZCxzdGVhbHRoLGhhcm0sbm9kZWFkXeeqgeiirTsgW3N0ZWFsdGgsaGFybSxu
b2RlYWRd5q+B54GtOyBbZm9ybTozLG5vY29tYmF0XSDmvZzooYw7IFtub2Zvcm06M10g54yO6LG55b2i
5oCBChiFASIGMTMyMTE1GvQBCgJLUhLiASNzaG93dG9vbHRpcAovY2FuY2VsZm9ybSBbbm9mb3JtOjEv
M10KL2Nhc3QgW21vZCxmb3JtOjFd54uC5pq05Zue5aSNO1tmb3JtOjFd54uC5oCSO1ttb2QsZm9ybToz
XeeVj+e8qTtbZm9ybTozXeeMm+iZjuS5i+aAkgovc3RvcG1hY3JvIFtmb3JtOjFdCi9jYXN0IFtAbW91
c2VvdmVyLGhlbHAsbm9kZWFkXVtoZWxwLG5vZGVhZF1bQHRhcmdldHRhcmdldCxoZWxwLG5vZGVhZF1b
XeWbnuaYpeacrwoYhgEiBjEzNjA4MRpPCgblj5jkuroSOiNzaG93dG9vbHRpcAovZGlzbW91bnQKL2Nh
bmNlbGZvcm0KL3VzZSBbbW9kOnNoaWZ0XeW9semBgQoYhwEiBjIzNjQ0ORqRAgoG5Y+Y5b2iEvsBI3No
b3d0b29sdGlwcwovZGlzbW91bnQKIy9jYW5jZWxhdXJhIOWFvee+pOmihuiilgojL2NhbmNlbGF1cmEg
54up54yO56qB5Ye7Ci9jYXN0IFtmb3JtOjFd5beo54aK5b2i5oCBO1tmb3JtOjJd5rC05qCW5b2i5oCB
O1tmb3JtOjNd54yO6LG55b2i5oCBO1tmb3JtOjRd5peF6KGM5b2i5oCBCi9jYXN0IFttb2Rd54yO6LG5
5b2i5oCBOyDlt6jnhorlvaLmgIEKL2Nhc3QgW21vZDpzaGlmdF3mgKXlpZQKL2Nhc3QgW21vZDpjdHJs
Xea9nOihjAoYiAEiBjEzMjI3NhqiAQoM5r+A5rS755uu5qCHEoYBL2NsaWNrIFtidG46MV1NVFNCMTIx
IExlZnRCdXR0b247W2J0bjoyXU1UU0IxMjEgUmlnaHRCdXR0b247W2J0bjozXU1UU0IxMjEgTWlkZGxl
QnV0dG9uO1tidG46NF1NVFNCMTIxIEJ1dHRvbjQ7W2J0bjo1XU1UU0IxMjEgQnV0dG9uNQoYiQEiBjEz
NTk3N3AeegRWaW5p

```

</details>

#### WA备份（个人向，导入需谨慎）

<details>
BUFF组
```
!TVz6UTUXva4NMcK8JRdxfPaslGKTuScSLCeLV3KIlOnL4ijgtrQqs5TFyGIgKgee0LuKnKaeG2IIu02Kae0)uK2NMA7(y0ZmdjfxgkrjVu3BnGHf5WrZ25mNZ35Wr686901811e2GxEdjDTj6AM4)Gsh55EIUw3wV22Wn9D9mrE1ngCKPN7uDT62wNFUHN5fh2Z11oWck60odh6Jc0BZPRDw01v4WnKLzVZMIGgBROwAtxBxpOxAZJRFBbY)fj)xcxyGUg09AtngGW3QzmiWY1XNmAdm8cGlGQy5yfE1q4s)XKRH7c8Sgnc55t7GEXfGV0e1F2WH0XZ2n2zVM7Vd8CYTgZ8meGoykY2ULPpTL9N1hDmYjqd(wwNQRDWM106DGwVADHgBgEaOn124mOXJR6EEisv12RXoqJtkd6mKHDWyDnhJji)Or6mN5dTaArdCTNnXz(u3Yja55yy)uycbRbWIfiNM5J2XAc059HHTT1ihDTnB0UxJUK1hsdILdWiQlAu4kh022UgezlmfhG)CYmq2fnwgyB47NRuFRZrzlekUFOQqsbjprqYteK8ebj3gY4kB4ynXiaPxhAUbg205fvrOLdrpj(EYeYzWyxVMEWcf5F6AnSpE)whu3WdQNhzcrfGMNbRMwdav1ztJAbn8aUnwo6c6jAoUoqf9mmTM5dfZXfvVgMJGhO9oZm8qxCyZz22xC4ZgBfGIga75AHLB96S3onA2dlyCG1wNGMGYimN16wBRw7RHvudmcisM42os9xcRufaTvNPbZLcbUdoosyYZlYjcczyx31V3huF)MnPByEMLjOS0wguTXlbGgSrGbDRW8vh6IGwJDASzVMDRTBdysJShgoWJh1dTgr74z4UX)P1CN0(1Re4HNPEd2b5mc3vI49Q2eLkC3cFptRedAFQcPqK0ep6tSBmCleD12e2iHRWb0c9r4gZh3ktmSCkFTJ3vxU6t1IJ30pYgmG1N(z0KKpPXjUms6ODqdatAMUN4ODI1uIsBubevM(3MwJ8qGfx8cp22tKLbSu(YF4VF1h)(x)vF)1FX)e3irtADn4HJqoipRbAJDpPduIp5ZndhKzTkbDbSOB5msxJlP1NImxfx)dCNIGofRQ)tiwCoG0W1dTq2gVZSTSaxv6ONuOLz0eGxrwIJm9tzBDHwt9rnofwB1OgGX90mNqRNW2i3cmEhwdnyV5a0R001BYRud6n6qgHBWdMpGRJNGg2AzNb46MQwP9cGFC6vDsdnPt8s0R(JP1A(YDFAbWo3bhrMl(OUG4Uol7(W(kgkgICf0ZRRcawtlLMKpR1HiXC5LCls(ZqQUiXy0S4Id3ZZDKhY3)IdFjY39LZUaNtwQD1h(BU69)Sl)O37YF73WsMYwJpJswoXkRDeV6kiC1mT8F7zoGrJJjoxoJAb5yupA1211efc9W0z)ri00Ayx2bDXsoQlYBUn4cQH2uyrhrS4B5zyB4yoDMTpkvRVo2MbPUVra(5OiRYlgEGp0i1CcMqZNOtHD0JnaTK3mHPCsX4)PR9Je2yAQ6vcCtATN79S2(96e5F4TY2nV9m)aRHNn3LbHba1J07T70Ur0Qcm8PdjYxJ2AXdA(WIhKDzOPQSKkhNQcNKu1Qcvf0h(ezr8iUzLQcI8QCv4eRijXjlJFICMzXqx8e4F9d)Hl)MV)Qp(7U8V(PPwmYnBo2Y3QVnzhsIHzgNIXTmDBBN97TtlY8mQCk3fFLOfTCYMCRLeTIXiRrJdOk6r4P4DwuA06lJv1h2wcdDTT6UFRTkh6kwZRPh6DMHCgCgMrvqMjtgUE0jB)zbbUoDGkaMudFWyRbh5awNiIrCjjNVwGApXong9WcQMEB10KRKAWGLBZUnA0on1wcLYiHXju6q8Aww8WblFp15UUtidZiUgSE7ww(gGsGjX6c2oy4WxlgyNWOsbsyr1AypDSr8QrsLSKrgsqqFQ7y5jvE9kVDTxdBYdVWJcnIo3SqFSLiQhaWE9alQSrkpzA0SiAexpkqIi3QrGG3CWVi56AH0D9p7VD17(vKqBzJyTmV6jCnVQqDdCN0h0djEAin82WUoKFqoNFmXny6Vg3kBA7IvU7NHvGHl)fIpukEszr5QK4pWxPG1P14LuRkIN13xiGPG7YJ)Lc7kfEqsOR7acHS2FyJhuKd)0o2xgEqs39fGkKcpOu969lEWJWbmGdky2uKl)IHeYItuk4GCOjV4ahWaFpRJo2juirAeMNCHawCeP5mkbcaXn8Zo1zOMZlDCx)JwakswV5Z9ZN0VErOeXSglGPG6xmxEAYs2Ka6Hb(rsIPeifSriyGuTkufIjPkyM37BmHrwnK))jWWcKypAO)ookWv3q)c8ySu79ZDs8IvuGZTcxscM1l7WF5V)6p5tV6l)2vn1WjIuiDieL6nzv6OikiaNvnocgHbiWjiwHega(kXcsWyUakwy4hpqIEir4DztTyUqYUzXqWireR0B0GT7Zy3VLG)ybjWGHV9BqclO7uwu2jYIDqqJg69gdpYyRDQIFfAjWjwiL0BMIhQ84esjXjkXI3)LZJrkJpRxQmw2REk0Ku6mtKYcvXMIw2RyATsVbR3StwJoSSwjQaQ4bSoGbjTDCFyakLxICgFs4xiNTNqJspM2IsK2IhHxFmlf)Vl8AjWvlrYmwHxZrAIzINxJoJrDp)0X98fZ7BU4CrCdY)WL)Qp7Y)XV76)YF8Qp5xKoC(BLmqWawA1s3ZQGsihQ75DWzXWnHYiVdon3BJzPKe(tn8oQBYd4KpwiclYZ8OarR0ubRoCWG1slJXYyFJKNJWMQvubdnQ8CsYkIvQWhAXjQ9blsQIII8CYsY8kQQsHpxsVPIGQGGKuLQ8sckIIC0NSU5KMA7QPN15xC4BmZWeR(CXH96fUAsxYFlYIzsRfwbOjWoAGyJqtK822vbJO3gNAVaQG7zEgtPKtBUtTD3lu0vJygksRjT1b)jUUbJJorgHKb1mXorqMiZDbFVz25JzDabeiLSroM0ER2wG9nFWHBa9(wT1ATvJ4HLUgyvOrJW1PiLmTwy0HHgdqpFtdWNLZO6gEpF)wpz(Dprd)fMVhhGdNsgN9xe4FY9R4JZi(ue6ygvbHuIR3m8BSuH)CnM6Xnzsc8yKCgwRtTzlCfJ4cpl((8obyfrHDs)fJZVSaR5fLQkL4DPfDCvlavpx0T5p5wjX1z8gkzYNZcfNf4jdmZNWtoUrGYwOIm5an(GK7KOtU36ZCsCuUBV3PfsT(l1PFTSE1Y6XyU2nJnv1mnHk(8NHmoch0H)Z3Z9eKh5YDrMwgpNwk()fGYMC)(b498XNNT7bi3yFQpI5EpI5weUvAGoIbT6zS)ZKDnXWsiZjQUqg20EGmof3)HeAkqJmXYZJcKM7DPeM9dYWBBltteWO2UXtJbEIQ0b(w4Hn9GutEYML(01SHC1OEiCDdFAojfeE2UXaTSJxCySv9B8(15n1M51DfbtKksv4KevvuKuMR7cUcK5fQYXjuHtqTQCmQuyW8G5NR(5)PRE)p6Yp)RV8x)Tx(bFntI4LF01tghqco)5gSszrydzQnb8NIHFo)xzqeZnojAEUtdjGD9SaNnHP(y7oDB9t70UxTDcRZPPsRilI6k69Yl2IWQzmNxdK6hom0HTf3gyfdvjrErfbza9KOtilWdQdQCcIkvvOw6QEhGpVqi572qQlzOYLg9nlxBKPbXIchTyyvIlFtEXt53TZl3A7xF9OtZrHwAKZh0zkovUntGAENFQ3YLw4v(uYZlkZr16ZNo3Si13hPjovycRYjC7XmfVmQ9hCOZpuZpSIkVAvEbor5kvROw5fkW5saiZIRTGC7MKzQiK8cyPYPIerrLL7nl9CmHCo4wMK9SjCtWPFkJZnplYC6rf7pF97(DKtGEPzltDu6xZelLaTSSHbum35kKoxL1pDUla8VaMRfLM31rj6oLrTPc45KNxsHturwUc4zl2(HIGsfjojEorvHQvvuXprkC0PaXZiuPQmhxy2UsJOMkWZ1mpU3DiQfL92BRWffVrWUjYZB9DA0UCz6D1oqh3M5YnR5tMjUT)dGe3Exsxx4XbROFPKjoJsLgUofD(T0zT4g)ZjPQQuL7RF5i3iM6B3t(1Tx2XFyFKIt(gGkmY(SEIl)H34rS97N8Dx(FzQl4qnVuQ98bhKdBpkZnyI21eHpDkUVTELmIfGDhrsZmH4zEDVKClT9(ZM0ypvKJZKqw7p8l(3F(VS0PTJD(Yxdw7CHvuUFSmfDwvlbfkJS4wwk)cFfcjswCPJujoYkMQ5SsV9gs8Ljd3KQTG4mGE5yyOjjGNt6)N
```

</details>

德鲁伊状态

<details>
```
!T31cZnoYX5)lQQRmLJwja(MB86kKAL0Q9KO0jW9156OiijijwbcWdaup2uH1Dj3dFNZLhxU47Ht5u2Etz7uXR3Y5z5ZNZFMJs7(Vi9mda4madabPO0QDdRDlrcG5zp909x3tJMvfRwPQKvvPKllMz50vL6wvQj6)WDLnBSLIEB7ovlNkRqvP6gMnvmlj34GMMg9Qkvst9rps2S5GAvmm0SvHBj33UJH5o9Svn0TG2WUQ0j70QLLID1YxdA92MQnRCspLQs7Dt3gCvdndtOSLfRwwOA5K4)Mc)30OBcTHvp5gkOhjj3WTPLSSLnTj9HQUQZ3AbF1Qd(7Wv2MQTBRyArA9kE3a91Mk173QfzWCR12A31VZwWZXxk33uojQxv002SPZ8WQFDLdv0TLGAPECvP9xTOuL9LQuCpOX6Jgas90KpbACjD5Uko1cxfOduK1a6OxJSRPcUrK2DTT2cvU(6JgA2KbFddT(D1LitDr0K0wXuxw7UWecOba5aiOwkAT21qf1hv2z3TwBD06MMAB9QsKlaQeUzbYjQ33tP9OLgndz8cnmrBG(SBFyv0L21qt2YkWDTuFKI)Bc3UUdtb9APiETueVwkIxlfwodQWY6QDLTvQwhAUgYAKzhHxytDmRI31OYq(2AnBdRmIdQTR6XkAvLmXteYYxZtakUAJ2Mg975wEj0afXXyzaCjs6g6qbnLBQ23cUTGaIx04OQsBS3MaNOPHTSnMOkGi86avt3EDGzdMns7v8MBEhjGCP2fwLlNXTlCzStJRsl12eQQTrJdDxIeftjKcw6GTud)J)3p)39UF7F4Jp7J)Vo9DExYEH7P2eT9klW4Acmna)PSTmE(lR3a2jTo6UKjP0ABT2QvwFVIBVgA8E0igJ(OM3U4Dp8URTT89vEiChlLTWdwG8DS7WuWTrD4xkTtLk7SnHlbg)nvP20swIqtbQnAo7oiKYMWEeub2NCtlfutyHQBxzv94xAVnSXR82mug8FQkTM2H3z993LS7dX66TF3OVTMkQb35ov2AZYaLRTgSQdKLMQwOTRvuogQqXvV(RjUSSzxdtu)Q3gAJ(w2gDjpUvFDSyNelo42dQr(NARb1qYj2xr)WLbkKTIfCd9MbU7pq8TguZUJI(O669Va3rZa2qafx2CFTdHVCJb1YkeSyOo)oGiNTaHjAjwakEBf7fwCqTV)GAcH2Bo)JUX51ibQOcmRI)yx2e3YbPc003qRDtsTbMVol3vvprUmlrAYvgulb6Z)Kb1YN576nhGltliaZ8V7GAIOVeJbQPIDFt9b1SarU6TxULHj0Djw41wwS1clHgcuTcEUd)HspM)9rRUw5kRThApKHwtJJ0Losf4zlXvqWiUQ70RjsgOuFNpbnNgOTCniIeKkcxplv3bIe2NMbVes)of)EwbKmX(6okSKXDV72qqWRNQSv7iBcdlfyTqcwATyu3Xx)gUZXQil5xRkRItQr0(g9uGVHK)(9VXy0(6iKagnGWDUk25OHf0nWsHyBLi7qE0fGyO3qzL1bUPvkcppuIbIFdVGcZsIYpBcfc)GsSulw6d7YdNjfMH5qLkKBUTrtO9VMOabobRiEUWjqshVpfJof8cx28EMgTnvSSGzvdvsntJi6waDZ0rToQzIgkaEs3Ya1WRBQ(Ob1EJ(Ynrk)aWKv8HuXHxg20SVvh5MuJqrNBBJft)AnykvmWvsk9O5yX7uzh3D3pGImGl3dH9UQTozeLadAqHOIO8oiLloSq9Rtgq4QrATad5g(jpRNpt68cc5ZjKoDHcjlKSARRLjfAeVEUmfsNsitYmPkuixkHcopHzwqOLp7D)4Hp(xZ0ZbMhOss2D4PuKQ4(wTXp5qyDUUgrMMBlqWxjMXLCDF)DdzrWR3VMiHbTJIA7oODFj90bVzdSeYujfffNLGsDfiJHo6WvUUPYB3xrVXji0OjZq4bDMljVAJ7bn8jRB17BBBOVdOCbOEopOJAJd0HTLyomA4OONUfGbcEsEYv0Ce0WOvrRdG1d96qGGIRPJbGIcy5sJ2yx3P8LCegbx)idJU4g9iaE89mLbS43Z7Bhrq6Mk1O1f0oNBQAjdSwnr13BdgbtkQVK8SpaHX90p(XN9z)owiTJh38Q7T2AL5AAkg4CXCBAuF7BFWMLsJekI0yJ50BmE5xhOO0RiIp1Ep0QgAoac6vCr1JTYWDYIAs0mQKRDnUAGIjevKWTXHj1fydg9ulnddZe9mocMqDuBzBT4F6uJKjCyl9nbBX6yB3Z66RSYrYTnww1yf71ALRXEIn3yfXXaHXPLRkbtIBdZyJ9DUr9GOBcW(fhfy8yfVsBCtqU0zSQ1rqsNw1SwHPMD9S5YlMVGysHuzYwiB(SifvzXk3c5jPc9jxTurVEUKPffYlMltQ8auEYOmfrTD6C5sLfmcjD6SjffYnsTD(uPYkKlDwH0PYNlx6CXuTDqfN81chU(AFuhVwiw6Tdcpig6TZmsVnc9krnTduwmG)d0rYaRpo16oyILU5E3b5wgwT8JANYauPCHQ3FSMbPDK8jGXF9vChIyPKOrhLPm47H5wklqvk8DkfP7dDLPr(C)oQakCjB1UGwUOnRa3bug(898AdwBtCmcyx8O2PiG5hnoWIVEbhBRBiBVFxzDzpl)XnqIVdX6IVZscGgIACRvddlBCT2qXwcTmGR5QWDtKlB(frg3JlsuAIC79vCBqp9rHyNeRHIUe1O07HwsXTjsBcwFcTDAn6O04aknxSM6gQrx(SYIrJLt)G56Gnfpep2oeznVMgxBXeDrKngCO(HEnLy)8qOfgOOOG)5h(mFpuWXjh(WX5blKXcuYotYAc1wuuhJoBbG1)qztve2qmFpM3(qznypRusm)qhz92kJAjYZkHTpThABkJItBkNQpovNHbpfZNuIhU0DhbYYdOlsoPFSP(bFtJJfJfTIvfH2IhCRgRzmclADUMHZcRpaStoqt9J(mv1kJWA6NHBkWi6JDXL3lkPXSYlJu2ySoiL4ll0sULYiHHDLpobxbIdQDTXj0dxQGsndxI5cd)j)0t)I)Lt)N(Tlqj5KJetVX4kSIlJLCXaYedrxIpPIukazD9um9QweoGAAD40uH)DoYwEiBtYdzlFNlbZSCPYNmvoaCxQ85ZKltgkKTIfsNlFMKaYwraKBeoK6B)dpE4t(3p9F8Pd)nF(yW3o5(Lkg4Ctfko3rWPdGV1fklagfFKIuatTakNR)A1qhCcseh(l(CyDSG0IAfemem2ZXaCg)yJU1LD9IEqy0OI4oMDhwG6sHja7mxSjC0XpbasUkBUDq8p(STjly0hxTP06Ud3DBHc8Yp0akqstk6JHp5Jg(()kpLkXcJZiuEuWvcZdz7u)2VDBHED2kJadQe)oKzYoSQ4Igmimqm(WB4bhu8Cah0pIm)yKstJr68JjIpfIIUmIAnTo8I)UTq2dqVpHA3w8k9ODBXQ8b8Kf)ds687EQKlB9Y85afCZ6LQJIiH2I3WY(866iNJzLZYMaF6KZQO4Y9MItklBHKPeZlKviv20PfiqwYWLsYZ1Otdtd7AGqy8sC4rMympXLF0)cwYPbduigqYEss0iKbufPtNhGsMmt2m5aqhaPp9ig6XT0Wf4H)ZSoe7GJlqKq0V92V5TVxHsLFJtkwjOHWC8qsC1PtdrG27OEi(uTv6cZyqzrZQLlamZoq4OUDPqpZtEaadZHObXV5cNWd3HFnHHHdbgGBqRuIZP09x9Rp9h(Pd)YFvCS931m02k6kMQnK6yC0oan2c(Si2nTJXTareWjSnzPrbWIZmBqTDD0anOwI1q07UWZhudwRSx0NdbDwvqpcDT33llMn6iAHXE6WJTMyyDDuKiMXd3GBHyAqdT(nvqbWdcQKZ8Omke6O4(cq2q3e2ucaSWXtOfN(NzUWzCUJUlrp8vmgYglbgncosrUhXHsSKBU(H3F00GroIUavw2bwrhp26S2Sj0XdQTQrF0fCDN)eeMq4UEeDmOdN9O)LcZ1vaRPVGou3a4r71VBxfnftNaVoSq(BvtfqRdwuvIf2ajWIuEuyUTGV2aDpDvn0tOkzfLUWAITYc(JjUGHxNV276sk27CeWkK4EgMAnXdcuJxS8Q3AN92hPeKUr5u7n1r0ldZtqlkjwGWBGgMIzxK3aW11Be(BS33GjuGNJ08HFyBfBq6vDzTe(PfiHEBP0YwuCHfV(gk2ORPwhywpinhF6p65UrzOQEZeOYIObp7D(8Hp9BqbSz0HQj9uzbHf4eAMAwkH1jN(V9ZMSEavXR3g4OtGRlQnwyrEbqjddqm5gULAtfENzJ7aGQjOoah)cE5DKA(9aAWTmB4JxYvyKFEQA34gJIF2icCuIpvPxdcVSTKzE8O4jLsZG)tMIsZdwKbipyT34oBU72aMN9LUxXD3F9nlVjiU7MG97e5IeB38RYWkw6ksXvZSZlbb6dSex1MoQXLetLUqAI9I2Wq3IvG62Qww4iknEESFCcqx7yWOzjIi)GbezC9knZHZXkq3Xv1Bz0wTbLB0DAaoCSUpchy3gMi2bY1jFRfDcbC37K6TCwSd7Oa56hMyDgvuhYhLhz4fnoB82BK8(wD1SrrJJ7PYq7MljyZX(DLBOSVy6OdyPmxShz0SlANnv6IcPzc7R7onez(5F4FZPVZVC4N80N9KNsCaiAJJV4nESyyO2761avLeIansauv49ueSxjfa7MWfZflaQgJA46rhgWmYl4gOaCr8I3tT4y2ac4h0K8gPsdF8NC2N9pt5DA3bSpmz0WbH5XoJIOHBejKDW2jcon4I9u6ITlD8bUnx670HcLA1mRGVfPCPZprbjECi(8y)(EXNS7JTGHRPu0wC4NC7YbnwPNY6NeU8mUUOKJReMfNjqyEDShqJvCLTUBFq9B4EUmUNtWf5zqk439L9Efnm2JVZ5E(x)fp7jpoAxSDUpUqHzKNY4g4BNJWC7s7G547aE)hOG)tHGJdXc6xTjectW3rXy4EnoodmmNw55LRiofnSm2vVP)aGNMDHcJg2XHIp4EpWwy7t2(2fzcDCxqwSom1VZmJcOv2z75ofNyXj2qMUyu3kWhvflSSaVhzeDZzskuiALH1dOmm63VRqGX5Q3noQ2XUndz8cRkBwv7Ud9ZdEkwijxXHrrMVVqqrD6F9F)P)WVy4N(bd)hEYlTyPEbDCVEGQS6PAkRbg52ddSAgCmWZbtnhm1RaGP4acIv9)Xr(w3XlGVFG)Wdo1RVwstlHh0Od)ysIowE8aXmBHjrlefbwkga9I9BONFKM8CYvPjniA4dYDsWIL7YjoPNHr7ZS1oAFI8NBl9lXI)VmELWtg3xjCHxHe)tj6LvS)vrVupglLyW2s7c0K5lKnk3npMuKfla6litSQha3)z)O)Yt)Q)JH)KFkyI)yn1IRrqVQ4cBY63leJVgZIWvoJVcIqJloQrauItqxhxpBXbA35i(WPj9iiBmoBluFDnzNfhgEAHC7271l(WC97DpgaB8HGX1RHXhvw(lJiZo0P7CSAZCSAZrQDXyO()V1I8yir212loY2dQaieXyHjuNw5qioh4brKhBMT6aE(h(jd)WVoCP)uWxFbcyLffqOhoqiaFcd2A(c5t9YhQvYk2mcVAWddjUivNaitK0qQ9TQ38(psdOemya45FRP7OXkCov8hAQmAAo0mwo2GNedDa(gjFgDCIpf2cWCWyHfG1SN)fdBuu8TOiMCXXzM4OijpDQc5M1jHXONkCjyCtDLJz6XpPl6ZGQXSseI5qJnoXzS3Xp10hRumFV7NOiY5s(fVFUJ6M03iTheoMTzceWyK3NUQcf0jLGh3iC5QEsE8(rEsrhhrS5e4frNsJBe5LgoWtphyn)2)4F7W37tF(x93n8B(5p7x8(N9npzsnVoCVsedm9yyijE0Tx9Hl28whM6GGWqg)BN)KGhbOTuasOxDUibNm)njFUQP5QMEjw1ehiyJlVfsBmHptnyaSowSM0VwRtQLgugQWAWDCsIFtJzg(a7pcASOq20zMElncEidCSHkKxkcUq8NuloI1lcRpJp8ZgW)f2DmuSX(MxtTEprMA4yWCqmlXqTn3aEPY92lt9ehCC37kWfLs4j75qtI1NJyFHaS50FZx)T)(F2WN(EN97)FdKg(8bSI5L6IBWSe7eS)ebjrKgssmi(xTCJcxVvXW1hrQ78kOiTjWDJu7vtLrmZC)OmR8JId5Cw7iL5yMNJzEoM5xSUZXNn9tKHXXkmp4cnzdzHe5F9hD)MB36ka0Kt)rF0WF5hC6p(3E2x(1N9vV3Z)8)1Z(S)ZN)PFe)FJkMyuk(9FGVKFy8bMKCg6RKP1Jim)kt4LmaU21q5ExZdguZOfodqmO2rQAnhCBNSgIAtssY4pxumz2LYKmvYLYMld(BPxkFbHClviF(0O)K5VWRsyOci4f4Q6KkiCBWLCEUkoBx0cLjbOVxnvq)QApzvtReqNV4GAnnytRfBAHpVWxhLwpt4uTLC6Mqt8hSdj3St8M6TmCBcMu(HB(QaneXjAKrv3jlzW9NAnVF93iNspUVysgnLW3hNJrqaCgDPxnjBnrfqsPrFtLI41xsb5LvA81LOeitruAxg4ISsmMYzdyaGlHXfcYcj74qYmiXUIi9nlS0cDLByAe)AHlosEnUpxb2NnO2p4pJ03V1cdQT8YuK8fzP1OelX07DVlKZ7joky8LzBlf)F9hAWljO5LwBr7lNmLqtqSKWldQDHd1ZnOU48cTpvaad5ToXt1jZRTkLEPWYBE9fRCFTdwVql7Tdx5f33jLyOrJjIsIFOtofhyqi5sfokoNIuwBh0VXSKKrB5ZtIQDsdcb3FcJ5B4xKHVdklHNumFgbsKlfi9)G09nXz)hAZcd1EB)r2sSICI4eHoHM23IVP0(iONJFJc8c3MGU9y0ljSVa4j(lyEHO1uLAKclaFCsH)bWZL6I59u)kB81gmNI48Kxqrx70PW1ge0QBt)BqAHrAmHVxAY(vzAm6LZMpB6lvfZbvxn(33YO)vQlulgm6IWaJSyaiwMQ2NWXEb08FUjbZnj4sZKaFrtH)qTCIaefgSUXf(YXXNf)pV)PF5tF(p)9g((Fqi4edf2xGF5KAFR7U4dUF5JBwA9X9lN0Rea78H6Xp(aIq3WJv6Pg7gdGn6yYEQWUfb6YWZuVt7rI4HmItwL88HCJzLHl2n)zqt)lpXol0mZrWL(kTh5S7ycOOSIL2tpTKWtsNnNR6PjsLymvfox73ChIDL3HyWEG5(d7Y0FywBDWB(MvATt2c9M9(d7zFYhC6V4lW)(on3zyxOodBeLMV)Vq7RM7(RxOU)Izj6Y0JxWDoebAkjI9T6)3d
```
</details>

动作条覆盖

<details>
```
!DJvtZTrrt4FnuvYH4SFjz5dqvATLsukzjJM1ec4SsJ3DK0GxTJYo7Ah7dQGxOaQuCIQGl8Yboaffhjh4ae(1K4e(xqpZSR2DLx)fvkGIYUK3P3E6P7E6UFEKD1DDCrCxKXA61wZYfnZf5l(fKUp27a)i28nzbSiqqpD5VgYpnLFA52tBTAUXGYSiFsKD6wCr2b0tobh5VyKdJfetbrXmVdjrCkle2RUPMjCWE4aIWsOekCSgDo4M87FCN7gXYSO7(zp1YFcXfHEucoISyu7KGGfJU)uAmieh6nLfTdJgcEYMT650Aq2Uq0ticFoDzXyrtglAYyrtgl6Ii5X9hpMtIfYqyVyWD5YCumokgEa0GgstFAm8iFQ8zyvCeDYeicv23zPaXJ(K9tgp2545G7E3wD3P9UDH3lxItIWGdYNtcc64ZvwMNSp5qsymc2f9XUOHB2e5me50CaySeHdGMhGpgm(sv3jIivfTtRUGXLYGdJGdIN6IcXZi8mpnjm31IvIoUqyd5rsuio4DYUUmSeUzmKK7pplJelY70zyX6IjO0OkKfcF6dXMqHHkHCIhlecryVZW0WRU2lt0xn9fxsq90l(9F5p(5p65)2tEXt(XN)S))PF739QF4tF5381zvdzHmeDJJG8dCHHJXY6rvjvBHu1LgAZbTA1ZfbhXy6ev8RSsNqPr0L3editYZpCsW40Qs7(oo93UBR2ost4tlKgdyyzdxcNm0laZ5IkNeISKWt8Izjqhu2DNsdrcNgob6EqBny3oBTIsCrz)k7eehj9ovanjILmxAWL1Rtcyh5AlCWv64B3WCDDZnQVrnllT6MM6UJVvntrNt7AwRBTrDlJAgnAOVEdT03K1nvSSQY2upy8Gp7Oq0ruWRSZfi73HUFkKUeYVOUlrMBo7iyHDXkDKuMS4qoJjtlPe7lSPeQMJt4xsFO0ydzZjqzdKWqV1BUSTBhP3ipsz3Q9z6Al1UNvj7Ie(zyQrGwoMYgrKhLqJisR6K69NtFVkpGm1QQrhUlVcZLGtShKefhIy4uwcvKdF1t(FV6JF2PF9Zo9PF1LoNQ08TYH)ktNQowQkamR4QFmlAMkdxkXjfN3OOkit1afdvJKB3gu52nbh8CtNxJbXfVSlxfv86TIGc5t5Fqsia2CiSjVeEmBw2FDuA2LnH6bHKulw4nsnWnxCVfJu)erItIcxmk7vVV(dxmIfTyu2AJhEZfJWH(5smF4I7rc9v4ChsspQTz(qY6w6YcOkaTReDqm64Dl1R)VxOHdiK5nfZwJhi0rmKr4(DjHtGAXEqGdTfC4MdmHCeeC94bPxOnKfRckriU60(Pe6KPq0xdk2LkkBGKwMgcnq9AiTKOAPJNmFAAzSrDLkTfD4KqVJfmQmQPeEXmVuLsCsUMPbIQBE)K4ywyF42doW0xmL6Da4kCzRCrKSz0OiLbka8j)Wf1k4WD7m0ghPBlnPzzCKyYJHmfjnMZso7hafwYkjuZT2sD8pOq9XLJ32QBRnDApO52TkCgDe1EJXEK9A673pKV39j4de9V892M4tX75O0KVNIO4q0mglE6qBjsTro6IqVTOCm4N(IW(eg0YjlCfJostKOL0tfSjo9l((x8z)6Pp9to9d)YvOjgmFQkmoI6lkHeLaxpUJs(VNm2E3eJT2bHprOPOXtw)vb1RculYrsVmAf2QfIPKY76x78lejn7mE7zOnNlRIZwn)3hBHLqgfzouEC()aKhwfXY8VeIvjMffydDrKmYznueg7)ImiUaWUkr2QaTOAWTZbYPiSubWTRM25GBxj9Jxf5QsuK2wRxVrn91bo7102ydtRcS5Bu3SMUMUMPwJ6gnQlEJvE)zjiV0(kyq6q(uSFz8)uVmzFX7t1s94BWtxEfMhi1BmtCp3oIEYIrVDc2xGzSyKt5Z(k8f7lODrKiL48XPn31PFHtwvy3FxNUD6LIen8qkNcahY5mI1Lgv1PxVwdgQ((Ed6CN76Knk7mh6hae8OJpoF62Ydv9FTq3iBRfZSkQfoYCzV(GpfxK8HL25m4)1(S(kygEUezksT6AWqzvYnRIWD5CvmkZvrIouf25Q0tKWX35GU1UXdEWJWDFVkXGtb7TYzaOTw9ZNIrgZILunGW7oldp7QOCOMv(Yp)NaIhLPCC94pvKQxbEfL5MwnHLc0uYjVeFgMSg6wAN9BbScFayBhckBzi6hD)Z
```
</details>
***

9/24 更新：解决了变身丢失兽群领袖光环的问题，增加了Key1的说明

9/26 更新：调整优化了多个宏，具体看帖子内标注

9/28 更新：BUG清单和穿脱装备宏

9/29 更新：解决变猫丢AP问题

9/30 更新：过百奖励锁人宏。调整部分文字错误。

10/16更新：经过几个团本磨合之后更新了几个宏，包括下马，取消拯救等。更好地适应60级需求。

10/24更新：从nga搬迁至github，全文修订了一遍。

12/8 更新：调整优化多个宏，更适合后期游戏需要