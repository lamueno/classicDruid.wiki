感谢小德区的大佬们分享了许许多多经典好用的宏，也给了我不少灵感和启发。以下是我个人在练级过程中不断修改并最终保留下来的宏，在这里与大家分享。有不对的地方也烦请各位大佬斧正。

### 变形BUG问题整理
<details><summary>目前已知存在的bug有：</summary>

1. 快速变猫(包括用宏，和快速手点)会导致'猛兽攻击'天赋的AP加成消失，变熊似乎没有这个问题。
2. 与1相同，快速变猫、快速变熊会导致'兽群领袖'buff消失。

针对1,2 感谢 @lqyeer 大佬的提点,我们可以通过在变形前主动取消这两个光环来解决。注意顺序必须在/cancelform之前。
```lua
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cancelform
```

3. '激怒'天赋获取的能量/怒气略有延迟，导致不能立刻变熊冲锋
4. '狼头之盔'变熊，会<s>错误地</s>额外获得5点怒气，一共10点。配合'激怒'天赋一共是20点。这样的话，'狼头之盔'在三大会表现得非常亮眼。

'激怒'配合'狼头之盔'人变熊
先显示5点(来自狼头之盔)，然后又跳成20点。狼头+5，激怒+10，应该变熊后15怒
<img src=https://s2.ax1x.com/2019/09/22/u9zDQU.gif></img>

对比：'激怒'无'狼头之盔'人变熊
<img src=https://s2.ax1x.com/2019/09/23/uiFu7T.gif></img>

5. '自然武器'提供的伤害加成会在给自己激活后变为白字。但这个仅是个显示bug，白字数值与天赋加成后的绿字一致。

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
#showtooltip [mod:shift]手动惩戒器;[mod:alt,form:3]扫击;[form:3]爪击;[form:1]槌击
/cancelaura [form:1]强效拯救祝福
/click [mod:shift]ElvUI_Bar2Button1
/startattack
/cast [mod:alt,form:3]扫击;[form:3]爪击;[form:1]槌击
/cast [form:1]精灵之火（野性）
```
**说明：**
- 熊形态槌击。同时绑定野火，保证卡cd施放
- 熊形态自动取消拯救祝福
- 猫形态爪击，按mod键扫击
- 按shift使用「手动惩戒器」。这里`ElvUI_Bar2Button1`是指动作条2按钮1，内容是从背包拖出来的惩戒器按钮，可以自动实现装备、使用、用尽换下一根的操作。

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
#showtooltip [mod]地精工兵炸药;献祭之油
/equipslot 14 拉姆斯登的闪电钉
/stopmacro [nocombat]
/use 拉姆斯登的闪电钉
/cancelaura 兽群领袖
/cast [form:1]巨熊形态
/use [mod]地精工兵炸药
/use 献祭之油
/cast 巨熊形态
```
**说明**
- 非战状态点击：装备「闪电钉」
- 战斗状态点击：使用「闪电钉」和献祭之油，按mod再追加使用地精工兵
- 默认显示献祭之油数量，按mod查看闪电钉冷却情况

#### 猫：群伤，与熊形态类似。
##### K5猫
```lua
#showtooltip [mod]地精工兵炸药;献祭之油
/equipslot 14 拉姆斯登的闪电钉
/stopmacro [nocombat]
/use 拉姆斯登的闪电钉
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cast [form:3]猎豹形态
/use [mod]地精工兵炸药
/use 献祭之油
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
/run local n,s=UnitName("target"),"给你激活了！ 暂停施法快速回蓝吧" if n~=UnitName("player") then SendChatMessage(s,"whisper",nil,n) end
```

#### 高级版
(推荐有一定宏基础的朋友使用)
原理跟抢怪宏一样，方便调整快速激活目标。具体就不赘述了，<s>可以翻阅160-183楼的讨论。</s>

```lua
/run local s,b=UnitName("target") or "","ElvUI_Bar4Button";EditMacro("激活",nil,nil,string.format("/click [mod]%s8\n/stopmacro [mod]\n/cancelform\n/target [harm][noexists]%s\n/cast [mod:alt,@player][]激活\n/targetlastenemy",b,s),1,1)
/p 已设定>> %t <<为[激活]目标
```

#### 高级密语版
超过256字符，需要配合类似MacroToolkit一类的插件使用。
```
/run local s,b=UnitName("target") or "","ElvUI_Bar4Button";EditMacro("激活",nil,nil,string.format("/click [mod]%s8\n/stopmacro [mod]\n/cancelform\n/target [harm][noexists]%s\n/cast [mod:alt,@player][]激活\n/run local n,s=UnitName(\"target\"),\"给你激活了！暂停施法享受400%%回蓝吧！\" if n~=UnitName(\"player\")then SendChatMessage(s,\"whisper\",nil,n)end",b,s),1,1)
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
/cancelaura 兽群领袖
/cancelaura 狩猎突击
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
/cast [combat][mod]树皮术
```
**说明：**
- 非战斗状态指向友方目标可以进行「跟随」「观察」（看装备、荣誉等）
- 战斗状态或者按mod键，施放树皮

#### 熊
##### KF熊
```lua
#showtooltip 特效治疗药水
/target [@mouseover,help,nocombat]
/ins
/stopmacro [nocombat]
/cancelaura 兽群领袖
/cast [form:1] 巨熊形态
/use [@player,mod]魂能之遁
/use [mod]特效治疗石
/click ElvUI_Bar3Button1
/cast 巨熊形态
```
**说明：**
- 非战斗状态指向友方目标可以进行「跟随」「观察」（看装备、荣誉等）
- 默认磕大红，按mod键再追加使用糖、开闪避（三个一起用）
- ```/click ElvUI_Bar3Button1``` 是方便调整使用的药水。这个位置一般放置大红。实际效果跟```/use 特效治疗药水``` 是等价的。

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
<details><summary>包括缠绕根须/自然之握/交易/地精工兵炸药</summary>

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
#showtooltip [mod:shift]强效石盾药剂;[mod:alt]滋补药剂;自由行动药剂
/target [@mouseover,help,nocombat]
/trade
/stopmacro [nocombat]
/cancelaura 兽群领袖
/cast [form:1] 巨熊形态
/use [mod:shift]强效石盾药剂;[mod:alt]滋补药剂;自由行动药剂
/cast 巨熊形态
```

##### KG猫
```lua
#showtooltip [mod:shift]强效石盾药剂;[mod:alt]滋补药剂;自由行动药剂
/target [@mouseover,help,nocombat]
/trade
/stopmacro [nocombat]
/cancelaura 兽群领袖
/cast [form:3]猎豹形态
/use [mod:shift]强效石盾药剂;[mod:alt]滋补药剂;自由行动药剂
/cast 猎豹形态
```
**说明：**
- 非战斗状态指向友方目标可以进行「交易」
- 战斗状态服用各类功能性药剂：默认自由行动，alt键滋补，shift键石盾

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
/cancelaura 兽群领袖
/cancelaura 狩猎突击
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
/run EditMacro("抢",_,_,format("/click [mod]ElvUI_Bar4Button6\n/stopmacro [mod]\n/cleartarget\n/tar %s\n/cleartarget [dead]\n/stopmacro [noexists]\n/run if GetRaidTargetIndex(\"target\")~=4 then SetRaidTarget(\"target\",4)end",UnitName("target")or ""),1,1)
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
/run local s;if UnitName("target") then s="/tar "..UnitName("target") else s="/targetenemy" end;EditMacro("抢",nil,nil,string.format("/click [mod]ElvUI_Bar4Button6\n/stopmacro [mod]\n/cleartarget\n%s\n/cleartarget [dead]\n/stopmacro [noexists]\n/run if GetRaidTargetIndex(\"target\")~=4 then SetRaidTarget(\"target\",4)end",s),1,1)
```
增加的功能是，如果你选中了一个目标，那么就会锁定同名怪；如果当前没有目标，那就自动选中并标记最近的怪。

</details>


### 其他杂项：讨水/OOM/炉石/卡稀有(杰德)
<details><summary>这些可以不绑定快捷键</summary>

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
@ 时间:Thu Dec 12 12:10:14 2019
@ 玩家:Vini
@ 职业:德鲁伊
@ 天赋:11/33/7
@ 等级:60
@ 
@ 问题/建议  farmer1992@gmail.com
@ --------------------
HlYEFm+Mji4KBggBEAMYeQoGCAIQAxh6CgYIAxADGHwKBggEEAMYfQoGCAUQAxh+CgcIBhADGIgBCgcI
BxADGIQBCgYICBADGH8KBwgJEAMYhQEKBwgKEAMYgQEKBggLEAMYJwoHCAwQAxiDAQoICA0QAhifpQEK
BwgOEAIYhWkKBwgPEAIY8R0KBwgQEAIYo2EKBwgREAIY9kcKBwgSEAIYjGkKBwgTEAIYgEcKBwgVEAIY
lWkKBwgWEAIYkWkKBwgXEAIYp2EKCAgYEAIY3Y4BCgcIJRADGIYBCgcIJhADGIcBCgYIJxADGBgKBggo
EAMYEAoGCCkQAxgeCgYIKhADGCUKBggrEAMYFwoHCCwQAxiJAQoGCC0QAxgOCgYILhADGBQKBggvEAMY
GgoGCDAQAxgKCgcIMRACGOlJCgcIMhACGMtpCgcIMxACGPIVCgcINBACGIQWCgcINRACGLhgCggINhAC
GKuFAQoGCD0QAxgfCgYIPhADGCIKBwg/EAIYgiwKBwhAEAIYxkYKBghBEAMYEQoGCEIQAxgCCggIQxAB
GNqqAQoICEQQARiMogEKBghFEAMYCwoGCEcQAxghCgYISBADGA0KBghJEAMYeQoGCEoQAxh7CggISxAB
GK2yAQoHCEwQARioTQoGCE0QAxgGCgcIThADGIgBCgcITxADGIQBCgcIUBADGIABCgcIURADGIUBCgcI
UhABGN1MCgYIUxADGCcKBghUEAMYCQoGCFUQAxh5CgcIVhABGONMCgcIWBABGOkoCgYIWRADGAYKBwha
EAMYiAEKBwhbEAMYhAEKBwhcEAEY9kwKBwhdEAMYhQEKBwheEAEY3UwKBghfEAMYJwoGCGAQAxgJCgYI
YRADGHkKBghiEAMYewoHCGMQARi0TQoHCGQQARiqTQoGCGUQAxgFCgcIZhADGIgBCgcIZxADGIQBCgYI
aBADGH8KBwhpEAMYhQEKBghqEAMYBwoGCGsQAxgnCgYIbBADGAgKBwhtEAEYyzMSDggCEgQIVxAAGgQI
cBAAEg4IAxIECFMQABoECG4QABIICAQSBAhxEAASCAgFEgQIbxAAEggIBhIECEEQABIICAcSBAhEEAAS
DggIEgQIfRAAGgQILRAAEggICRIECFgQABIOCAsSBAhnEAAaBAgREAASCAgMEgQIbRAAEggIDRIECGwQ
ABIICA4SBAh5EAASCAgQEgQIdBAAEggIERIECGUQABIICBISBAhpEAASCAgTEgQIaBAAEggIFBIECGgQ
ARIICBcSBAhpEAISCAgYEgQIaBACEggIGRIECGgQaxIICBoSBAg4EAASCAgbEgQIORAAEggIHBIECDoQ
ABIICB0SBAg7EAASCAgeEgQIPBAAEggIHxIECD0QABIICCASBAhREAASCAghEgQIRRAAEggIIhIECFIQ
ABIICCMSBAhGEAASCAgkEgQIVBAAEggIJRIECEcQABIICCkSBAgEEAISCAgqEgQIBRACEggIKxIECAYQ
AhIICCwSBAgHEAISCAgtEgQICBACEggILhIECAkQAhIICC8SBAgKEAISCAgyEgQIOhACEggIMxIECDsQ
AhIICDQSBAg8EAISCAg1EgQIPRACEggINhIECD4QAhIICDcSBAg/EAISCAg4EgQIQBACEggIORIECDcQ
AhIOCEASBAhwEAEaBAh+EAESDghBEgQIbhABGgQIfxABEg8IxgESBAgBEAAaBAhTEAISCQjHARIECAIQ
ABIJCMgBEgQIAxAAEgkIyQESBAgEEAASCQjKARIECEgQABIJCMsBEgQIQxAAEgkI6gESBAhaEAASCQjr
ARIECBAQABIJCOwBEgQIEhAAEgkI7gESBAhKEAASCQjwARIECFkQABIICFQSBAhyEAASCAhVEgQIchAB
EggIVhIECHIQAhIICFcSBAhyEGsSCAhhEgQIARABEggIYhIECAIQARIICGMSBAgDEAESCAhkEgQIBBAB
EggIZRIECAUQARIICGkSBAhWEAESCAhqEgQIVhACEggIcBIECFQQARIJCIYBEgQIdRAAEggIdhIECEIQ
ABIICHgSBAgJEAASCAh5EgQIChAAEggIehIECAsQABIICHsSBAhCEAESCAh1EgQIVhAAEgkIgwESBAhQ
EAESCQiEARIECFUQABIcCP//AxIECEsQAHoQVE9HR0xFQ0hBUkFDVEVSMRIICH0SBAhQEAASCAh/EgQI
SRABEgkIgQESBAhOEAASCQiFARIECEwQABIJCIgBEgQITRAAEgkIkwESBAhNEAESCQiSARIECH0QARIJ
CIoBEgQITxAAEgkInAESBAh8EAASCQidARIECHsQABIJCJ4BEgQITRACEgkIoAESBAhdEAISCQihARIE
CFwQAhIJCKMBEgQIWhADEgkIpAESBAhSEAISCgilARIFCIEBEAASCQi8AhIECEMQARIJCLIBEgQIahAA
EgkIswESBAhrEAASCQi0ARIECH4QABIJCLUBEgQIfxAAEgkI/QESBAg+EAASCQj7ARIECDcQABIJCPoB
EgQIXBAAEgkI+QESBAg/EAASCQj3ARIECEAQABIJCP4BEgQIcxAAGqEBCglEZWN1cnNpdmUSiQEvc3Rv
cGNhc3RpbmcKL2Nhc3QgW0Btb3VzZW92ZXIsbm9tb2QsZXhpc3RzXSDmuIXmtIHmnK87ICBbQG1vdXNl
b3ZlcixleGlzdHMsbW9kOmN0cmxdIOa4hea0geacrzsgW0Btb3VzZW92ZXIsZXhpc3RzLG1vZDpzaGlm
dF0g5riF5rSB5pyvChgBIgYxMzQ0MDAaUAoEROeCuBI+I3Nob3d0b29sdGlwCi9zdG9wY2FzdGluZwov
dXNlIFttb2Rd6ZOB55qu5omL6Zu3O+iHtOWvhueCuOW8uQoYAiIGMTMzNzE0GhgKA0VsdhIHL2VsdnVp
ChgDIgYzOTQ2MTcaHQoCRkcSDC9maWVsZGd1aWRlChgEIgcxMDgwOTMyGpcCCgVrNeeGihKDAiNzaG93
dG9vbHRpcCBbbW9kXeWcsOeyvuW3peWFteeCuOiNrzvnjK7npa3kuYvmsrkKL2VxdWlwc2xvdCAxNCDm
i4nlp4bmlq/nmbvnmoTpl6rnlLXpkokKL3N0b3BtYWNybyBbbm9jb21iYXRdCi91c2Ug5ouJ5aeG5pav
55m755qE6Zeq55S16ZKJCi9jYW5jZWxhdXJhIOWFvee+pOmihuiilgovY2FzdCBbZm9ybToxXeW3qOeG
iuW9ouaAgQovdXNlIFttb2Rd5Zyw57K+5bel5YW154K46I2vCi91c2Ug54yu56Wt5LmL5rK5Ci9jYXN0
IOW3qOeGiuW9ouaAgQoYBSIGMTM0NzMyGrACCgVLNeeMqxKcAiNzaG93dG9vbHRpcCBbbW9kXeWcsOey
vuW3peWFteeCuOiNrzvnjK7npa3kuYvmsrkKL2VxdWlwc2xvdCAxNCDmi4nlp4bmlq/nmbvnmoTpl6rn
lLXpkokKL3N0b3BtYWNybyBbbm9jb21iYXRdCi91c2Ug5ouJ5aeG5pav55m755qE6Zeq55S16ZKJCi9j
YW5jZWxhdXJhIOWFvee+pOmihuiilgovY2FuY2VsYXVyYSDni6nnjI7nqoHlh7sKL2Nhc3QgW2Zvcm06
M13njI7osbnlvaLmgIEKL3VzZSBbbW9kXeWcsOeyvuW3peWFteeCuOiNrwovdXNlIOeMruelreS5i+ay
uQovY2FzdCDnjI7osbnlvaLmgIEKGAYiBjEzNDczMhqMAgoFS0bnhooS+AEjc2hvd3Rvb2x0aXAg54m5
5pWI5rK755aX6I2v5rC0Ci90YXJnZXQgW0Btb3VzZW92ZXIsaGVscCxub2NvbWJhdF0KL2lucwovc3Rv
cG1hY3JvIFtub2NvbWJhdF0KL2NhbmNlbGF1cmEg5YW9576k6aKG6KKWCi9jYXN0IFtmb3JtOjFdIOW3
qOeGiuW9ouaAgQovdXNlIFtAcGxheWVyLG1vZF3prYLog73kuYvpgYEKL3VzZSBbbW9kXeeJueaViOay
u+eWl+efswovY2xpY2sgRWx2VUlfQmFyM0J1dHRvbjEKL2Nhc3Qg5beo54aK5b2i5oCBChgHIgYxMzQ4
MzQavAIKBUtH54aKEqgCI3Nob3d0b29sdGlwIFttb2Q6c2hpZnRd5by65pWI55+z55u+6I2v5YmCO1tt
b2Q6YWx0Xea7i+ihpeiNr+WJgjvoh6rnlLHooYzliqjoja/liYIKL3RhcmdldCBbQG1vdXNlb3Zlcixo
ZWxwLG5vY29tYmF0XQovdHJhZGUKL3N0b3BtYWNybyBbbm9jb21iYXRdCi9jYW5jZWxhdXJhIOWFvee+
pOmihuiilgovY2FzdCBbZm9ybToxXSDlt6jnhorlvaLmgIEKL3VzZSBbbW9kOnNoaWZ0XeW8uuaViOef
s+ebvuiNr+WJgjtbbW9kOmFsdF3mu4vooaXoja/liYI76Ieq55Sx6KGM5Yqo6I2v5YmCCi9jYXN0IOW3
qOeGiuW9ouaAgQoYCCIGMTM0NzE1GrsCCgVLR+eMqxKnAiNzaG93dG9vbHRpcCBbbW9kOnNoaWZ0XeW8
uuaViOefs+ebvuiNr+WJgjtbbW9kOmFsdF3mu4vooaXoja/liYI76Ieq55Sx6KGM5Yqo6I2v5YmCCi90
YXJnZXQgW0Btb3VzZW92ZXIsaGVscCxub2NvbWJhdF0KL3RyYWRlCi9zdG9wbWFjcm8gW25vY29tYmF0
XQovY2FuY2VsYXVyYSDlhb3nvqTpooboopYKL2Nhc3QgW2Zvcm06M13njI7osbnlvaLmgIEKL3VzZSBb
bW9kOnNoaWZ0XeW8uuaViOefs+ebvuiNr+WJgjtbbW9kOmFsdF3mu4vooaXoja/liYI76Ieq55Sx6KGM
5Yqo6I2v5YmCCi9jYXN0IOeMjuixueW9ouaAgQoYCSIGMTM0NzE1GpkBCgVtYWNybxKFAS9ydW4gaWYg
SXNNb2RpZmllcktleURvd24oKSB0aGVuIFJlc2V0SW5zdGFuY2VzKClTZW5kQ2hhdE1lc3NhZ2UoR2V0
Wm9uZVRleHQoKS4uIiDlt7Looqvph43nva4iLCJwYXJ0eSIpIGVuZAovc3RvcG1hY3JvIFttb2RdCi9t
YWNybwoYCiIGMTM1NzM2GsABCgNPT00SrgEjc2hvd3Rvb2x0aXAKL3J1biBsb2NhbCBjPXN0cmluZy5m
b3JtYXQoIiVkIiwgVW5pdFBvd2VyKCJwbGF5ZXIiKS8gVW5pdFBvd2VyTWF4KCJwbGF5ZXIiKSoxMDAp
IFNlbmRDaGF0TWVzc2FnZShjLi4iJSDnmoTms5XlipvliankvZnvvIzpnIDopoHlm57ok53vvIEiLCAi
UEFSVFkiLG5pbCwgMSkKL29vbQoYCyIGMTM2MjA4GmAKBuS4k+S4mhJMI3Nob3d0b29sdGlwCi9jYXN0
IFttb2QsYnRuOjJdIOeDuemlqjtbbW9kXSDmgKXmlZE7W2J0bjoyXSDnhpTngrw75bel56iL5a2mChgM
IgYxMzYyNDMaZwoL5LiT5LiaX3ZpbmkSTiNzaG93dG9vbHRpcAovY2FzdCBbbW9kLGJ0bjoyXSDng7np
pao7W21vZF0g5oCl5pWRO1tidG46Ml3ngrzph5HmnK875bel56iL5a2mChgNIgYxMzYyNDMamwIKBuWG
heWuuRKGAi9jbGljayBbYnRuOjJdIEVsdlVJX0JhcjRCdXR0b24xMgovcnVuIEY9RiBvciBDcmVhdGVG
cmFtZSgiZnJhbWUiKSBGLml0ZW09R2V0SXRlbUluZm8oMTgzODcpIEY6U2V0U2NyaXB0KCJPblVwZGF0
ZSIsbmlsKSBGLm09IkRL54m16ams5pWI546H6ZifIOiAgeS4ieWJjSA0PTFUICDog73mi4kg5p2l5by6
5Yqb5Lq65aOrICIgRi5pPTMwIEYuYz17NCw1fQoj5LiN5a6M576O5Y6E6L+Q5YyX6YCa5Yi36Z2e6LSh
5ZOBIOWbveeOi+WJjSDmnaVUIOi/nOeoi2RwcwoYDiIGMTM0MTczGiYKBeWIh0FCEhMvc3dhcGFjdGlv
bmJhciAxIDIKGA8iBjEzNTk3NhqtAgoG5Y+j5ri0EpgCL3J1biBsb2NhbCBuLHMsdz1Vbml0TmFtZSgi
dGFyZ2V0IiksR2V0SXRlbUluZm8oODA3OSkgbG9jYWwgXyxmPUdldEl0ZW1JbmZvKDgwNzYpO2lmIElz
TW9kaWZpZXJLZXlEb3duKCl0aGVuIHM9IuaEv+iJvumcsuaBqeS4juS9oOWQjOWcqO+8gSIgZWxzZSBz
PXN0cmluZy5mb3JtYXQoIuS8n+Wkp+eahOazleW4iCVzLCDor7fnu5nkuIDngrklc+WSjCVz5ZCn77yM
6LCi6LCi77yBIixuLHcsZillbmQgU2VuZENoYXRNZXNzYWdlKHMsIndoaXNwZXIiLG5pbCxuKQovc3Rv
cG1hY3JvIFttb2RdChgQIgYxMzU5OTkargIKBuWQg+WWnRKZAiNzaG93dG9vbHRpcCBbY29tYmF0XeWO
muespuaWh+W4g+e7t+W4pjtbbW9kXeWrqeeLvOiCieaOkjvprZTms5XmmbbmsLQKL2NhbmNlbGZvcm0K
L3VzZSBbbW9kXem7keagh+e+juWRs+acl+WnhumFkjtbY29tYmF0LG5vbW9kXeWOmuespuaWh+W4g+e7
t+W4pgovc3RvcG1hY3JvIFtjb21iYXRdCi91c2UgW21vZF3lq6nni7zogonmjpI76a2U5rOV5pm25rC0
Ci91c2Ug6a2U5rOV6IuP5omT5rC0Ci91c2Ug6a2U5rOV55Sc6Z2i5YyFCi91c2Ug5pmo6Zyy6YWSCi9j
YXN0IFtub21vZF3lvbHpgYEKGBEiBjEzNDQwMBrAAQoG5Zyw57K+EqsBI3Nob3d0b29sdGlwIOWcsOey
vuW3peWFteeCuOiNrwovY2FuY2VsYXVyYSDlhb3nvqTpooboopYKL2NhbmNlbGF1cmEg54up54yO56qB
5Ye7Ci9jYW5jZWxmb3JtIFtmb3JtOjFdIOW3qOeGiuW9ouaAgQovdXNlIFttb2QsY29tYmF0XeWcsOey
vuW3peWFteeCuOiNrwovY2FzdCDlt6jnhorlvaLmgIEKGBIiBjEzNTgyNhoqCgblrojljasSFS90YXJn
ZXQg54OI54Sw5a6I5Y2rChgTIgcxMDI5NzE4GpECCgblub/lkYoS/AEvcnVuIGxvY2FsIEc9R2V0VGlt
ZTsgRj1GIG9yIENyZWF0ZUZyYW1lKCJmcmFtZSIpICBGLnQ9RygpLUYuaS0xIEY6U2V0U2NyaXB0KCJP
blVwZGF0ZSIsZnVuY3Rpb24oKSBpZiBHKCktRi50PkYuaSB0aGVuIGlmIEYuYyB0aGVuIGZvciBfLGMg
aW4gcGFpcnMoRi5jKSBkbyBTZW5kQ2hhdE1lc3NhZ2UoRi5tLCJjaGFubmVsIixuaWwsYykgRi50PUco
KSBlbmQgZWxzZSBTZW5kQ2hhdE1lc3NhZ2UoRi5tKSBGLnQ9RygpIGVuZCBlbmQgZW5kKQoYFCIGMTMy
MzMzGlwKBuaJi+mbtxJII3Nob3d0b29sdGlwCi9zdG9wY2FzdGluZwovdXNlIFttb2RdW25vY29tYmF0
XeWKo+i0qOeCuOiNrzvpk4Hnmq7miYvpm7cKGBUiBjEzNDQwMBqwAQoG5omN5oCqEpoBL2Nhc3Qg5bel
56iL5a2mCi9ydW4gZm9yIGk9MSxHZXROdW1UcmFkZVNraWxscygpIGRvIGlmIEdldFRyYWRlU2tpbGxJ
bmZvKGkpPT0i6ZOB55qu5omL6Zu3IiB0aGVuIERvVHJhZGVTa2lsbChpLChzZWxlY3QoMyxHZXRUcmFk
ZVNraWxsSW5mbyhpKSkpKSBlbmQgZW5kChgWIgcxMDI5NzE4GuMBCgPmiqIS0QEvY2xpY2sgW21vZF1F
bHZVSV9CYXI0QnV0dG9uNgovc3RvcG1hY3JvIFttb2RdCi9jbGVhcnRhcmdldAovdGFyIOmAmueBteWt
pumZoum7keaal+WPrOWUpOW4iAovY2xlYXJ0YXJnZXQgW2RlYWRdCi9zdG9wbWFjcm8gW25vZXhpc3Rz
XQovcnVuIGlmIEdldFJhaWRUYXJnZXRJbmRleCgidGFyZ2V0Iil+PTQgdGhlbiBTZXRSYWlkVGFyZ2V0
KCJ0YXJnZXQiLDQpZW5kChgXIgYxMzIyMTIaswEKBuaXheihjBKeASNzaG93dG9vbHRpcAovY2FuY2Vs
Zm9ybQovY2FzdCBbbW9kOnNoaWZ0LG5vc3dpbW1pbmdd6L+F5o236Zu35YiD6LG557yw57uzOyBbbW9k
OmFsdCxub3N3aW1taW5nXei+vuWbvuWwlOeahOWPmOW9oumtlOajkjsgW3N3aW1taW5nXeawtOagluW9
ouaAgTvml4XooYzlvaLmgIEKGBgiBjEzMjE0NBqEAQoM5rK755aX6aOf54mpEmovc2VsZWN0IOeDreeL
vOaOkizonJjom5vogonogqAs5aSc6bOe6bG85rGkLOiajOiCieWkp+mkkCzlq6nni7zogonmjpIs5rW3
6b6f5rGkCi9jbGljayBbYnRuOjJdUzAyNU07UzAyNUEKGBkiBjEzNDAwMxpSCgbngonnn7MSPiNzaG93
dG9vbHRpcAovdXNlIFtidG46MV3ngonnn7M7IFtidG46Ml3kvKDpgIHvvJrmnIjlhYnmnpflnLAKGBoi
BjEzNDQxNBpNCgbngrjoja8SOSNzaG93dG9vbHRpcCDng4jmgKfngrjoja8KL3N0b3BjYXN0aW5nCi91
c2Ug54OI5oCn54K46I2vChgbIgYxMzQ0MDAa1QEKBueGiuiNrxLAASNzaG93dG9vbHRpcAovY2FuY2Vs
YXVyYSDlhb3nvqTpooboopYKL2NhbmNlbGF1cmEg54up54yO56qB5Ye7Ci9jYW5jZWxmb3JtIFtmb3Jt
OjFdIOW3qOeGiuW9ouaAgQovdXNlIFttb2Q6YWx0Xea7i+ihpeiNr+WJgjvoh6rnlLHooYzliqjoja/l
iYIKL2Nhc3Qg5beo54aK5b2i5oCBCi91c2Ug5ouJ5aeG5pav55m755qE6Zeq55S16ZKJChgcIgYxMzQ3
MTUazwEKBuefs+ebvhK6ASNzaG93dG9vbHRpcCDlvLrmlYjnn7Pnm77oja/msLQKL3N0b3BtYWNybyBb
bm9tb2RdCi9jYW5jZWxhdXJhIOWFvee+pOmihuiilgovY2FuY2VsYXVyYSDni6nnjI7nqoHlh7sKL2Nh
bmNlbGZvcm0gW2Zvcm06MV0g5beo54aK5b2i5oCBCi91c2UgW2NvbWJhdF3lvLrmlYjnn7Pnm77oja/m
sLQKL2Nhc3Qg5beo54aK5b2i5oCBChgdIgYxMzQ4NDkajwIKBueogOaciRL6AS9jbGVhcnRhcmdldAov
dGFyIOa4uOiNoeeahOWfuuWwlOe9l+agvOS5i+ecvAovdGFyIOadsOW+twovdGFyIOefs+iEigovdGFy
IOe6s+WFi+iQqOeOm+aWr+S5i+ecvAovY2xlYXJ0YXJnZXQgW2RlYWRdCi9zdG9wbWFjcm8gW25vZXhp
c3RzXQovcnVuIGlmIEdldFJhaWRUYXJnZXRJbmRleCgidGFyZ2V0Iil+PTQgdGhlbiBTZXRSYWlkVGFy
Z2V0KCJ0YXJnZXQiLDQpZW5kCi9wIOaQnOe0ouWIsD4+JXQ8PCDmoIforrDkuLp75LiJ6KeSfQoYHiIG
MTM0MTcwGowBCgPnuqISey9zZWxlY3Qg6LaF5by65rK755aX6I2v5rC0LOeJueaViOayu+eWl+iNr+aw
tCzlvLrmlYjmsrvnlpfoja/msLQs5rK755aX6I2v5rC0LOasoee6p+ayu+eWl+iNr+awtAovY2xpY2sg
W2J0bjoyXVMwMzFNO1MwMzFBChgfIgYxMzQ4MzQaeQoD6ISxEmgvcnVuIGxvY2FsIGdlYXJfc2xvdD17
MSw3LDEwfSBmb3IgXyxzIGluIHBhaXJzKGdlYXJfc2xvdCkgZG8gUGlja3VwSW52ZW50b3J5SXRlbShz
KVB1dEl0ZW1JbkJhZygyMikgZW5kChggIgYxMzM3MTgajgEKBuiNhuajmBJ6I3Nob3d0b29sdGlwIOiN
huajmOacrwovZXEg5aGe57qz6YeM5aWl5oqk6IW/Ci9lcSDloZ7nurPph4zlpaXlpLTnm5QKL2VxIOWh
nue6s+mHjOWlpemVv+mdtAovdXNlIFtidG46MixAcGxheWVyXeiNhuajmOacrwoYISIGMTM2MTA0GqAB
CgPok50SjgEvc2VsZWN0IOi2heW8uuazleWKm+iNr+awtCznibnmlYjms5Xlipvoja/msLQs5by65pWI
5rOV5Yqb6I2v5rC0LOazleWKm+iNr+awtCzmrKHnuqfms5Xlipvoja/msLQs5Yid57qn5rOV5Yqb6I2v
5rC0Ci9jbGljayBbYnRuOjJdUzAzNE07UzAzNEEKGCIiBjEzNDg1MxpcCgbooaXotKcSSCNzaG93dG9v
bHRpcCDnjovogIXljbDorrAKL2J1eWVtIOeOi+iAheWNsOiusCAyMDAKL2J1eWVtIOelnuWco+espuWN
sCA1ChgjIgYxMzQ0MDAaGwoG6Lez6IieEgcvZGFuY2UKGCQiBjEzNjE0NBqNAQoD6ZSBEnwvY2xpY2sg
W2J0bjoxXU1UU0IxIExlZnRCdXR0b247W2J0bjoyXU1UU0IxIFJpZ2h0QnV0dG9uO1tidG46M11NVFNC
MSBNaWRkbGVCdXR0b247W2J0bjo0XU1UU0IxIEJ1dHRvbjQ7W2J0bjo1XU1UU0IxIEJ1dHRvbjUKGCUi
BjEzMzg4NBr8AQoM6ZmE6a2U5bm/5ZGKEuEBL2NsaWNrIFtidG46Ml0gRWx2VUlfQmFyNEJ1dHRvbjEy
Ci9ydW4gRj1GIG9yIENyZWF0ZUZyYW1lKCJmcmFtZSIpIEY6VW5yZWdpc3RlckV2ZW50KCJDSEFUX01T
R19DSEFOTkVMIikgRi5tPSJ3KO++n9CU776fKXcg57u05bC85bCP5bqXIOS7o+W3pei2heiDvS/ms7Dl
naYv57K+5pm65ZCI5YmCIOaUtuWdmuWbuueahOefs+WktDEuMi/nu4Qg6YeP5aSn55qETU1NIiBGLmk9
IDYwIEYuYz17Mn0KGCYiBjEzNjExNBoxCgbppbDlk4ESHSNzaG93dG9vbHRpcAovdXNlIFttb2RdMTM7
MTQKGCciBjEzNDA4NBq5AgoCSzESqAIjc2hvd3Rvb2x0aXAKL2NhbmNlbGZvcm0gW0Btb3VzZW92ZXIs
aGVscCxub2NvbWJhdF1bbm9leGlzdHMsbm9jb21iYXRdW21vZCxoYXJtXQov5pa95pS+IFtidG46Ml3m
uIXmmbDpooTlhYY7W0Btb3VzZW92ZXIsZm9ybToxLzMsaGFybV1bZm9ybToxLzMsaGFybV3nsr7ngbXk
uYvngavvvIjph47mgKfvvIk7W21vZCxoYXJtLG5vZGVhZF3mnIjngavmnK87W2hhcm0sbm9kZWFkXeey
vueBteS5i+eBqztbbW9kLEBtb3VzZW92ZXIsaGVscF1bbW9kXeiNhuajmOacrztbQG1vdXNlb3Zlcixo
ZWxwXVtd6YeO5oCn5Y2w6K6wChh5IgYxMzYwNzgahgIKBUsy5Lq6EvIBI3Nob3d0b29sdGlwCi9kaXNt
b3VudAovc3RhbmQKL3N0b3BjYXN0aW5nCi9jYXN0IFtAbW91c2VvdmVyLG1vZCxoZWxwLG5vZGVhZF1b
bW9kLGhlbHAsbm9kZWFkXVttb2QsQHRhcmdldHRhcmdldCxoZWxwLG5vZGVhZF1bbW9kXeayu+eWl+S5
i+inpijnrYnnuqcgNyk7W0Btb3VzZW92ZXIsaGVscCxub2RlYWRdW2hlbHAsbm9kZWFkXVtAdGFyZ2V0
dGFyZ2V0LGhlbHAsbm9kZWFkXVtd5rK755aX5LmL6KemKOetiee6pyA0KQoYeiIGMTM2MDQxGvABCgVL
MumHjhLcASNzaG93dG9vbHRpcCBbbW9kXeaJi+WKqOaDqeaIkuWZqDtbZm9ybTozXeeIquWHuztbZm9y
bToxXeanjOWHuwovY2FuY2VsYXVyYSBbZm9ybToxXeW8uuaViOaLr+aVkeelneemjwovY2xpY2sgW21v
ZF1FbHZVSV9CYXIyQnV0dG9uMQovc3RhcnRhdHRhY2sKL3VzZSBbZm9ybTozXeeIquWHuztbZm9ybTox
XeanjOWHuwovY2FzdCBbZm9ybToxXeeyvueBteS5i+eBq++8iOmHjuaAp++8iQoYeyIGMTM0NDAwGogB
CgVLM+S6uhJ1I3Nob3d0b29sdGlwCi9kaXNtb3VudAovc3RhbmQKL3N0b3BjYXN0aW5nCi9jYW5jZWxm
b3JtCi9jYXN0IFtAbW91c2VvdmVyLGhlbHBdIFtoZWxwXSBbQHRhcmdldHRhcmdldCxoZWxwXSBbXSDm
hIjlkIgKGHwiBjEzNjA4NRqGAQoFSzTkuroScyNzaG93dG9vbHRpcAovZGlzbW91bnQKL3N0YW5kCi9z
dG9wY2FzdGluZyBbbm9jaGFubmVsaW5nXQovY2FzdCBbbW9kOmFsdF3lroHpnZk7W21vZDpzaGlmdF3p
o5Ppo4476aOT6aOOKOetiee6pyAxKQoYfSIGMTM2MDE4GoACCgVLNeS6uhLsASNzaG93dG9vbHRpcAov
Y2FzdCBbbW9kLEBtb3VzZW92ZXIsaGFybSxub2RlYWRd5a6J5oqa5Yqo54mpOyBbQG1vdXNlb3Zlcixo
YXJtLG5vZGVhZF3kvJHnnKA7W0Btb3VzZW92ZXIsaGVscCxkZWFkXVtoZWxwLGRlYWRdW2hlbHAsbW9k
OnNoaWZ0XeWkjeeUnzsgW21vZCxAbW91c2VvdmVyLGhlbHAsbm9kZWFkXVttb2Q6YWx0Xempseavkuac
rzsgW0Btb3VzZW92ZXIsaGVscCxub2RlYWRdW13op6PpmaTor4XlkpIKGH4iBjEzNTk1Mhr5AQoFS0Xn
hooS5QEjc2hvd3Rvb2x0aXAKL2Rpc21vdW50Ci9jYW5jZWxhdXJhIOW8uuaViOaLr+aVkeelneemjwov
Y2FuY2VsZm9ybSBbbm9mb3JtOjFdCi90YXJnZXQgW0Btb3VzZW92ZXIsIGhhcm0sIG5vZGVhZF0KL2Nh
c3QgW2Zvcm06MSwgQG1vdXNlb3ZlciwgaGFybSwgbm9kZWFkXSBbZm9ybToxXSDph47mgKflhrLplIs7
IFtub2Zvcm06MV0g5beo54aK5b2i5oCBCi9jYXN0IFtmb3JtOjEsY29tYmF0XSDph43lh7sKGH8iBjEz
MjI3Nhr9AQoFS0XnjKsS6AEjc2hvd3Rvb2x0aXAgIFttb2Q6c2hpZnRd6buR5pqX56ym5paHO1ttb2Q6
YWx0XeeJueaViOazleWKm+iNr+awtDvnjI7osbnlvaLmgIEKL2NhbmNlbGF1cmEg5YW9576k6aKG6KKW
Ci9jYW5jZWxhdXJhIOeLqeeMjueqgeWHuwovY2FzdCBbZm9ybTozXeeMjuixueW9ouaAgQovdXNlIFtt
b2Q6c2hpZnRd6buR5pqX56ym5paHO1ttb2Q6YWx0XeeJueaViOazleWKm+iNr+awtAovY2FzdCDnjI7o
sbnlvaLmgIEKGIABIgYxMzIxMTUacwoFS0bkuroSXyNzaG93dG9vbHRpcCDmoJHnmq7mnK8KL3Rhcmdl
dCBbQG1vdXNlb3ZlcixoZWxwLG5vY29tYmF0XQovZgovaW5zCi9jYXN0IFtjb21iYXRdW21vZF3moJHn
mq7mnK8KGIEBIgYxMzYwOTcagwIKBUtH54aKEu4BI3Nob3d0b29sdGlwIFttb2Rd54m55pWI5rK755aX
55+zO+eJueaViOayu+eWl+iNr+awtAovY2FuY2VsYXVyYSDlhb3nvqTpooboopYKL2NhbmNlbGF1cmEg
54up54yO56qB5Ye7Ci9jYW5jZWxmb3JtIFtmb3JtOjFdIOW3qOeGiuW9ouaAgQovdXNlIFtAcGxheWVy
LG1vZF3prYLog73kuYvpgYEKL3VzZSBbbW9kXeeJueaViOayu+eWl+efswovY2xpY2sgRWx2VUlfQmFy
M0J1dHRvbjEKL2Nhc3Qg5beo54aK5b2i5oCBChiCASIGMTM0ODM0Gr8BCgVLR+e8oBKqASNzaG93dG9v
bHRpcCBbbW9kXeiHqueEtuS5i+aPoTvnuqDnvKDmoLnpobsKL2NhbmNlbGZvcm0KL3RhcmdldCBbQG1v
dXNlb3ZlcixoZWxwLG5vY29tYmF0XQovdHJhZGUKL2Nhc3QgW21vZCxvdXRkb29yc13oh6rnhLbkuYvm
j6E7IFtoYXJtLG91dGRvb3JzXee6oOe8oOaguemhuyjnrYnnuqcgMSkKGIMBIgYxMzYxMDAaigIKAktR
EvgBI3Nob3d0b29sdGlwCi9kaXNtb3VudAovY2FuY2VsZm9ybSBbbm9mb3JtOjEvM10KL2Nhc3QgW21v
ZCxmb3JtOjFd5oyR5oiY5ZKG5ZOuOyBbZm9ybToxXSDkvY7lkLwKL2Nhc3QgW2Zvcm06Myxub3N0ZWFs
dGgsY29tYmF0XSDmkpXnoo47IFttb2Qsc3RlYWx0aCxoYXJtLG5vZGVhZF3nqoHooq07IFtzdGVhbHRo
LGhhcm0sbm9kZWFkXeavgeeBrTsgW2Zvcm06Myxub2NvbWJhdF0g5r2c6KGMOyBbbm9mb3JtOjNdIOeM
juixueW9ouaAgQoYhAEiBjEzMjExNRr0AQoCS1IS4gEjc2hvd3Rvb2x0aXAKL2NhbmNlbGZvcm0gW25v
Zm9ybToxLzNdCi9jYXN0IFttb2QsZm9ybToxXeeLguaatOWbnuWkjTtbZm9ybToxXeeLguaAkjtbbW9k
LGZvcm06M13nlY/nvKk7W2Zvcm06M13njJvomY7kuYvmgJIKL3N0b3BtYWNybyBbZm9ybToxXQovY2Fz
dCBbQG1vdXNlb3ZlcixoZWxwLG5vZGVhZF1baGVscCxub2RlYWRdW0B0YXJnZXR0YXJnZXQsaGVscCxu
b2RlYWRdW13lm57mmKXmnK8KGIUBIgYxMzYwODEaTwoG5Y+Y5Lq6Ejojc2hvd3Rvb2x0aXAKL2Rpc21v
dW50Ci9jYW5jZWxmb3JtCi91c2UgW21vZDpzaGlmdF3lvbHpgYEKGIYBIgYyMzY0NDkajwIKBuWPmOW9
ohL5ASNzaG93dG9vbHRpcHMKL2Rpc21vdW50Ci9jYW5jZWxhdXJhIOWFvee+pOmihuiilgovY2FuY2Vs
YXVyYSDni6nnjI7nqoHlh7sKL2Nhc3QgW2Zvcm06MV3lt6jnhorlvaLmgIE7W2Zvcm06Ml3msLTmoJbl
vaLmgIE7W2Zvcm06M13njI7osbnlvaLmgIE7W2Zvcm06NF3ml4XooYzlvaLmgIEKL2Nhc3QgW21vZF3n
jI7osbnlvaLmgIE7IOW3qOeGiuW9ouaAgQovY2FzdCBbbW9kOnNoaWZ0XeaApeWllAovY2FzdCBbbW9k
OmN0cmxd5r2c6KGMChiHASIGMTMyMjc2GrUCCgbmv4DmtLsSnwIvY2xpY2sgW21vZF1FbHZVSV9CYXI0
QnV0dG9uOAovc3RvcG1hY3JvIFttb2RdCi9jYW5jZWxmb3JtCi90YXJnZXQgW2hhcm1dW25vZXhpc3Rz
XeWcqOatpOeahOW9vOaWuQovY2FzdCBbbW9kOmFsdCxAcGxheWVyXVtd5r+A5rS7Ci9ydW4gbG9jYWwg
bixzPVVuaXROYW1lKCJ0YXJnZXQiKSwi57uZ5L2g5r+A5rS75LqG77yB5pqC5YGc5pa95rOV5Lqr5Y+X
NDAwJeWbnuiTneWQp++8gSIgaWYgbn49VW5pdE5hbWUoInBsYXllciIpdGhlbiBTZW5kQ2hhdE1lc3Nh
Z2Uocywid2hpc3BlciIsbmlsLG4pZW5kChiIASIGMTM2MDQ4GqIBCgzmv4DmtLvnm67moIcShgEvY2xp
Y2sgW2J0bjoxXU1UU0IxMjEgTGVmdEJ1dHRvbjtbYnRuOjJdTVRTQjEyMSBSaWdodEJ1dHRvbjtbYnRu
OjNdTVRTQjEyMSBNaWRkbGVCdXR0b247W2J0bjo0XU1UU0IxMjEgQnV0dG9uNDtbYnRuOjVdTVRTQjEy
MSBCdXR0b241ChiJASIGMTM1OTc3cB56BFZpbmk=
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