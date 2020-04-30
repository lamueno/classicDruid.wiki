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
- 熊形态槌击。同时绑定野火，保证卡cd施放。进阶的玩家可以不绑定精灵火，以实现更好的多目标管理。
- 熊形态自动取消拯救祝福
- 猫形态爪击
- 按shift装备/使用「手动惩戒器」。这里`ElvUI_Bar2Button1`是指ElvUI的动作条2按钮1，内容是从背包拖出来的惩戒器按钮，可以自动实现装备、使用、用尽换下一根的操作。
- 如果是用暴雪默认动作条可以参考[《考格威尔(Cogwheel's)宏命令完全指南》](https://nga.178.com/read.php?tid=1858624)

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
/cast [@mouseover,help][help][@targettarget,help][]愈合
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
<details><summary>包含基础版，高级版，密语字符串</summary>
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

#### 高级版
(推荐有一定宏基础的朋友使用)
原理跟抢怪宏一样，方便调整快速激活目标。具体就不赘述了，<s>可以翻阅160-183楼的讨论。</s>

```lua
/run local s=UnitName("target") or "";EditMacro("激活",nil,nil,"/click [mod]ElvUI_Bar4Button8\n/stopmacro [mod]\n/cancelform\n/tar [harm][noexists]"..s.."\n/cast [mod:alt,@player][]激活")
/p 已设定>> %t <<为[激活]目标
```

<details><summary>WA字符串：激活后密语</summary>

```
!Tw1spUrrq4)lRuKYkfS8lEDih8Jzz9kVETCBtU12TNP8mTY4UnZ0JxVriReoWHCbqiar4H4gh4i5ucr8NzTboXFbQQ7z8ycCmYwZ0t1D9(7RAEn(yoBjNfq)XLImtKo5QvgPwLIcmC2nxTyrky4dQIBR8XThQLkCJoEdg7nIZ8164a91k21YvaVDPaVGq73sFTIEBsKHHqcz3bwhNlGwgKLiiNYz1Q82CMsSeY9FaKAMOK4QvXIBWtZYsHP(XAf0lGpNZsxbXXdqf4S9)(J3)8xIg(gmsyWAGIZmv(cJCjeCqCh9Y5cZ2z91HOnYMBfpmbwi3WzSHE97xkMLTWkEANwSXtzt60XJXCbsP3BNhk9cYJC726SeFWg)TPq51ZJdzhLiLN9WzcG5OVhBZNZ96p8Sj9TMwvw7mKaHVrUgg7eEPoa4dERAvPDWEfKOeXFiw5Pc8G6VpN9qaw1cJwFZiQStExOKlDTaSDKAejgBlY6zfwSl7rtDctbSVI5kdePa2lbvOjIpOHtW4sfXGyPqQEdAUfsLmn6nNbDWmHHmaqfJvj6WeinfXd(sxzRPfomcclPgrGmmczg1rQrSwyzqoWPin1I8vHj6Sv2kkUog9OtaBzwSrsYDFJNnridW32GXzGJ0Q7Oj96EKwdB1Vv3Edkop1jTm589DcLpcEDHMco8zjiK1(GZ8IxpP302IKgTZmgTcXhj200vJS0xlaZL4LGdKJMkqoo7pE53E7R(jh772x8P)9V9K9p7t29KVF)x)Q9)6xD7l(LDF230SA17S77(X)8l)HDF(pJNaZYSuJEjv68fXBNrC(TZU)2zFayPeeP6UcSLmfuRRGo1avi6cj)0TxS9c5IcLeQGILB)y0chu)ehp6Kt3oZebkuRzUFmqf0jsyU0Lc39K)Bk8)h2NCVTZo56ijwYtO1kz89C((0CBFbA6d1MCS4doVhosbhwgONMN2TTFuucNxQbLJC2DQDizDSyPXb6oG9TDZnhnDoadkmD7z7x1A8ovB(EC2J0OVODlMkpg2y6ktfZJb74tCKVL)B0(RlgruRwJQiEhbK5Ju)Rh)SDFXtjJOwidDbIiEvKGMKFmKYbzyE996m(SrTU0ddysoY)eg3PZiZEvB4bB6S5JoV7nuYrE2weUwgqK062aowN4URG(x3(SH9zt6PXgobYcCP7of)iW)HhF5c5snY4qGbNTweNbLtxxlsKuH4OBziRgjuHWbtAkyofvq7KEiEX)(EqIXXz1Ru7DRGLU1OUnRtbj)Fo
```

</details>
</p>
</details>

### Key Q 快捷功能键位
<details><summary>包含变猫/潜行/猛虎毁灭/撕毁/熊形态下嘲讽、群嘲</summary>

##### KQ
```lua
#showtooltip
/dismount
/cancelform [noform:1/3]
/cast [mod,form:1]挑战咆哮; [form:1]低吼
/cast [form:3,nostealth,combat]撕碎; [mod,stealth,harm,nodead]突袭; [stealth,harm,nodead]毁灭;[form:3,nocombat]潜行;[noform:3]猎豹形态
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
/cancelform [noform:1][mod]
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
- 混编了自动行动和强效石盾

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
/cancelaura 狂暴回复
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

- [2020-5-1] 在狂暴回复状态再按一下，可以手动取消`狂暴回复`，以实现更好的细节把控。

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
- 战斗状态或者目标为敌对时，施放树皮

#### 熊
##### KF熊
```lua
#showtooltip [mod]鞭根块茎;特效治疗药水
/target [@mouseover,help,nocombat]
/ins
/f
/stopmacro [nocombat]
/cast [form:1] 巨熊形态
/click [mod]ElvUI_Bar3Button3
/click ElvUI_Bar3Button1
/cast 巨熊形态
```
**说明：**
- 非战斗状态指向友方目标可以进行「跟随」「观察」（看装备、荣誉等）
- 默认磕大红，按mod键再追加使用糖、开闪避（三个一起用）
- ```/click ElvUI_Bar3Button1``` 是方便调整使用的药水。这个位置一般放置大红。实际效果跟```/use 特效治疗药水``` 是等价的。
- ```/click ElvUI_Bar3Button3``` 一般放置糖或者萝卜。
- ElvUI_Bar3Button1是ElvUI的动作条3的第一个按钮。如果是用暴雪默认动作条可以参考[《考格威尔(Cogwheel's)宏命令完全指南》](https://nga.178.com/read.php?tid=1858624)

| 代码                      | 动作条   | 
|---------------------------|----------|
| ActionButton#             | 主动作栏  |
|MultiBarBottomLeftButton#  |底部左边动作栏|
|MultiBarBottomRightButton# |底部右边动作栏|
|MultiBarRightButton#       |右侧右边动作栏|
|MultiBarLeftButton#        |右侧左边动作栏|

#替换成动作条上第几个按钮。比如MultiBarBottomLeftButton12就是底部左侧动作条第12个按钮（即最后一个）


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
ActionButton#
主动作栏
MultiBarBottomLeftButton#
底部左边动作栏
MultiBarBottomRightButton#
底部右边动作栏
MultiBarRightButton#
右侧右边动作栏
MultiBarLeftButton#
右侧左边动作栏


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
@ Wow (V1.13.4)
@ 时间:Wed Apr  8 02:27:57 2020
@ 职业:德鲁伊
@ 天赋:11/33/7
@ 等级:60
@ 
@ --------------------
HlYEFr569cEKBggBEAMYeQoGCAIQAxh6CgYIAxADGHwKBggEEAMYfgoGCAUQAxh/CgcIBhADGIABCgcI
BxADGIYBCgcICBADGIEBCgcICRADGIcBCgcIChADGIMBCgYICxADGCEKBwgMEAMYhQEKBwgREAIY9kcK
BwgSEAIYjGkKBwgVEAIYlWkKBwgWEAIYkWkKBwgXEAIYp2EKCAgYEAIY3Y4BCgcIJRADGIgBCgcIJhAD
GIkBCgYIJxADGBIKBggoEAMYDQoGCCkQAxgXCgYIKhADGCAKBggrEAMYEQoHCCwQAxiKAQoGCC0QAxgK
CgYILxADGBYKBggwEAMYBQoHCDEQAhjpSQoICDIQAhjjkAEKCAgzEAIY+5YBCgcINBACGJlBCggINxAC
GKuFAQoHCDgQAhi4YAoHCDkQAhiEFgoGCD0QAxgZCgYIPhADGBsKBgg/EAMYGAoGCEEQAxgOCgYIQhAD
GB8KBghDEAMYEwoHCEQQARi4TQoICEUQARjaqgEKBghHEAMYDAoGCEgQAxgJCgYISRADGHkKBghKEAMY
ewoGCEsQAxh9CgcITBABGKhNCgYITRADGAIKBwhOEAMYgAEKBwhPEAMYhgEKBwhQEAMYggEKBwhREAMY
hwEKBwhSEAEY3UwKBghTEAMYIQoGCFQQAxgECgYIVRADGHkKBwhWEAEY40wKBwhYEAEY6SgKBghZEAMY
AgoHCFoQAxiAAQoHCFsQAxiGAQoHCFwQARj2TAoHCF0QAxiHAQoHCF4QARjdTAoGCF8QAxghCgYIYBAD
GAQKBghhEAMYeQoGCGIQAxh7CgYIYxADGH0KBwhkEAEYqk0KBghlEAMYAQoHCGYQAxiAAQoHCGcQAxiG
AQoHCGgQAxiBAQoHCGkQAxiHAQoHCGoQAxiEAQoGCGsQAxghCgYIbBADGAMKBwhtEAEYyzMSDggCEgQI
VxAAGgQIcBAAEg4IAxIECFMQABoECG4QABIICAQSBAhxEAASCAgFEgQIbxAAEggIBhIECEEQABIICAcS
BAhEEAASDggIEgQIfRAAGgQILRAAEggICRIECFgQABIOCAsSBAhnEAAaBAgREAASCAgMEgQIbRAAEggI
DRIECGwQABIICA4SBAh5EAASCAgQEgQIdBAAEggIERIECGUQABIICBISBAhpEAASCAgTEgQIaBAAEggI
FBIECGgQARIICBcSBAhpEAISCAgYEgQIaBACEggIGRIECGgQaxIICBoSBAg4EAASCAgbEgQIORAAEggI
HBIECDoQABIICB0SBAg7EAASCAgeEgQIPBAAEggIHxIECD0QABIICCASBAhREAASCAghEgQIRRAAEggI
IhIECFIQABIICCMSBAhGEAASCAgkEgQIVBAAEggIJRIECEcQABIICCkSBAgEEAISCAgqEgQIBRACEggI
KxIECAYQAhIICCwSBAgHEAISCAgtEgQICBACEggILhIECAkQAhIICC8SBAgKEAISCAgyEgQIOhACEggI
MxIECDsQAhIICDQSBAg8EAISCAg1EgQIPRACEggINhIECD4QAhIICDcSBAg/EAISCAg4EgQIQBACEggI
ORIECDcQAhIICEASBAhwEAESCAhBEgQIbhABEg8IxgESBAgBEAAaBAhTEAISCQjHARIECAIQABIJCMgB
EgQIAxAAEgkIyQESBAgEEAASCQjKARIECEgQABIJCMsBEgQIQxAAEgkI6gESBAhaEAASCQjrARIECBAQ
ABIJCOwBEgQIEhAAEgkI7gESBAhKEAASCQjwARIECFkQABIICFQSBAhyEAASCAhVEgQIchABEggIVhIE
CHIQAhIICFcSBAhyEGsSCAhhEgQIARABEggIYhIECAIQARIICGMSBAgDEAESCAhkEgQIBBABEggIZRIE
CAUQARIICGkSBAhWEAESCAhqEgQIVhACEggIbBIECF4QABIICHASBAhUEAESCQiGARIECHUQABIICHYS
BAhCEAASCAh5EgQIChAAEggIehIECAsQABIICHsSBAhCEAESCAh1EgQIVhAAEgkIgwESBAhQEAESCQiE
ARIECFUQABIcCP//AxIECEsQAHoQVE9HR0xFQ0hBUkFDVEVSMRIJCIIBEgQISRAAEggIfRIECFAQABII
CH8SBAhJEAESCQiBARIECE4QABIJCIUBEgQITBAAEgkIiAESBAhNEAASCQiTARIECE0QARIJCJIBEgQI
fRABEgkIigESBAhPEAASCQicARIECHwQABIJCJ0BEgQIexAAEgkIngESBAhNEAISCQigARIECF0QAhIJ
CKEBEgQIXBACEgoIpQESBQiBARAAEgkIsgESBAhqEAASCQizARIECGsQABIJCLQBEgQIfhAAEgkItQES
BAh/EAASCQj9ARIECD4QABIJCPsBEgQINxAAEgkI+gESBAhcEAASCQj3ARIECEAQABIJCPYBEgQIPxAA
EgkI/gESBAhzEAASHgj//wMSBAhiEAB6ElRvZ2dsZSBDaGF0IChCb3RoKRq5AgoFazXnhooSpQIjc2hv
d3Rvb2x0aXAgW21vZDphbHRd5Zyw57K+5bel5YW154K46I2vO1ttb2Q6c2hpZnRd54iG54K45rC05pm2
O+eMruelreS5i+ayuQovZXF1aXBzbG90IDE0IOaLieWnhuaWr+eZu+eahOmXqueUtemSiQovc3RvcG1h
Y3JvIFtub2NvbWJhdF0KL3VzZSDmi4nlp4bmlq/nmbvnmoTpl6rnlLXpkokKL2Nhc3QgW2Zvcm06MV3l
t6jnhorlvaLmgIEKL3VzZSBbbW9kOmFsdF3lnLDnsr7lt6XlhbXngrjoja87W21vZDpzaGlmdCxAY3Vy
c29yXeeIhueCuOawtOaZtjvnjK7npa3kuYvmsrkKL2Nhc3Qg5beo54aK5b2i5oCBChgBIgYxMzQ3MzIa
rwEKBUs154yrEpsBI3Nob3d0b29sdGlwIFttb2Q6YWx0XeWcsOeyvuW3peWFteeCuOiNrzvniIbngrjm
sLTmmbYKL2Nhc3QgW2Zvcm06M13njI7osbnlvaLmgIEKL3VzZSBbbW9kOmFsdF3lnLDnsr7lt6XlhbXn
grjoja87W0BjdXJzb3Jd54iG54K45rC05pm2Ci9jYXN0IOeMjuixueW9ouaAgQoYAiIGMTM0MTE2GuUB
CgVLR+eGihLRASNzaG93dG9vbHRpcCBbbW9kOmFsdF3mu4vooaXoja/liYI76a2C6IO95LmL6YGBCi90
YXJnZXQgW0Btb3VzZW92ZXIsaGVscCxub2NvbWJhdF0KL3RyYWRlCi9zdG9wbWFjcm8gW25vY29tYmF0
XQovY2FzdCBbZm9ybToxXSDlt6jnhorlvaLmgIEKL3VzZSBbbW9kOmFsdF3mu4vooaXoja/liYI7IFtA
cGxheWVyXemtguiDveS5i+mBgQovY2FzdCDlt6jnhorlvaLmgIEKGAMiBjEzNDMxORrmAQoFS0fnjKsS
0gEjc2hvd3Rvb2x0aXAgW21vZDphbHRd5ruL6KGl6I2v5YmCO+iHqueUseihjOWKqOiNr+WJggovdGFy
Z2V0IFtAbW91c2VvdmVyLGhlbHAsbm9jb21iYXRdCi90cmFkZQovc3RvcG1hY3JvIFtub2NvbWJhdF0K
L2Nhc3QgW2Zvcm06M13njI7osbnlvaLmgIEKL3VzZSBbbW9kOmFsdF3mu4vooaXoja/liYI76Ieq55Sx
6KGM5Yqo6I2v5YmCCi9jYXN0IOeMjuixueW9ouaAgQoYBCIGMTM0NzE1GpkBCgVtYWNybxKFAS9ydW4g
aWYgSXNNb2RpZmllcktleURvd24oKSB0aGVuIFJlc2V0SW5zdGFuY2VzKClTZW5kQ2hhdE1lc3NhZ2Uo
R2V0Wm9uZVRleHQoKS4uIiDlt7Looqvph43nva4iLCJwYXJ0eSIpIGVuZAovc3RvcG1hY3JvIFttb2Rd
Ci9tYWNybwoYBSIGMTM1NzM2GsABCgNPT00SrgEjc2hvd3Rvb2x0aXAKL3J1biBsb2NhbCBjPXN0cmlu
Zy5mb3JtYXQoIiVkIiwgVW5pdFBvd2VyKCJwbGF5ZXIiKS8gVW5pdFBvd2VyTWF4KCJwbGF5ZXIiKSox
MDApIFNlbmRDaGF0TWVzc2FnZShjLi4iJSDnmoTms5XlipvliankvZnvvIzpnIDopoHlm57ok53vvIEi
LCAiUEFSVFkiLG5pbCwgMSkKL29vbQoYBiIGMTM2MjA4GjQKBHRlc3QSIi9jYW5jZWxhdXJhIOmHjuaA
p+S5i+W/g+eGiuaViOaenAoYByIGMTM0NDAwGmAKBuS4k+S4mhJMI3Nob3d0b29sdGlwCi9jYXN0IFtt
b2QsYnRuOjJdIOeDuemlqjtbbW9kXSDmgKXmlZE7W2J0bjoyXSDnhpTngrw75bel56iL5a2mChgIIgYx
MzYyNDMaZwoL5LiT5LiaX3ZpbmkSTiNzaG93dG9vbHRpcAovY2FzdCBbbW9kLGJ0bjoyXSDng7nppao7
W21vZF0g5oCl5pWRO1tidG46Ml3lt6XnqIvlraY754K86YeR5pyvChgJIgYxMzYyNDAa4QEKBuWGheWu
uRLMAS9jbGljayBbYnRuOjJdIEVsdlVJX0JhcjRCdXR0b24xMgovNCDpu5HkuIvlrp3nn7PpmJ8g5omT
5LmM5rSb5YWLIOadpWZzICDlpKnnqbrohb/lipvph4/miYvnuqLmnKjmjIfnjq975pa55Z2XfQovNSDp
u5HkuIvlrp3nn7PpmJ8g5omT5LmM5rSb5YWLIOadpWZzIOWkqeepuuiFv+WKm+mHj+aJi+e6ouacqOaM
h+eOryAge+aWueWdl30gCiMg5LmM5rSb5YWLChgKIgYxMzQxNzMaJgoF5YiHQUISEy9zd2FwYWN0aW9u
YmFyIDEgMgoYCyIGMTM1OTc2GswCCgblipvph48StwIvcnVuIGxvY2FsIGQsbixjLGkscD17WyLmiJjl
o6siXT0i5oiY5paX5oCS5ZC8IixbIuWco+mqkeWjqyJdPSLlipvph4/npZ3npo8ifSxVbml0TmFtZSgi
dGFyZ2V0IiksVW5pdENsYXNzKCJ0YXJnZXQiKSxVbml0SW5SYWlkKCJwbGF5ZXIiKTtpZiAoaSBhbmQg
ZFtjXSkgdGhlbiBwPXNlbGVjdCgzLEdldFJhaWRSb3N0ZXJJbmZvKGkpKTtTZW5kQ2hhdE1lc3NhZ2Uo
c3RyaW5nLmZvcm1hdCgi5Lyf5aSn55qEJXMlcywg6IO957uZJXPpmJ/ph47lvrfliLfkuKolc+WQl++8
jOiwouiwou+8gSIsYyxuLHAsZFtjXSksIndoaXNwZXIiLG5pbCxuKWVuZBgMIgYxMzU5MDYarQIKBuWP
o+a4tBKYAi9ydW4gbG9jYWwgbixzLHc9VW5pdE5hbWUoInRhcmdldCIpLEdldEl0ZW1JbmZvKDgwNzkp
IGxvY2FsIF8sZj1HZXRJdGVtSW5mbyg4MDc2KTtpZiBJc01vZGlmaWVyS2V5RG93bigpdGhlbiBzPSLm
hL/oib7pnLLmgankuI7kvaDlkIzlnKjvvIEiIGVsc2Ugcz1zdHJpbmcuZm9ybWF0KCLkvJ/lpKfnmoTm
s5XluIglcywg6K+357uZ5LiA54K5JXPlkowlc+WQp++8jOiwouiwou+8gSIsbix3LGYpZW5kIFNlbmRD
aGF0TWVzc2FnZShzLCJ3aGlzcGVyIixuaWwsbikKL3N0b3BtYWNybyBbbW9kXQoYDSIGMTM1OTk5Gq4C
CgblkIPllp0SmQIjc2hvd3Rvb2x0aXAgW2NvbWJhdF3ljprnrKbmlofluIPnu7fluKY7W21vZF3lq6nn
i7zogonmjpI76a2U5rOV5pm25rC0Ci9jYW5jZWxmb3JtCi91c2UgW21vZF3pu5HmoIfnvo7lkbPmnJfl
p4bphZI7W2NvbWJhdCxub21vZF3ljprnrKbmlofluIPnu7fluKYKL3N0b3BtYWNybyBbY29tYmF0XQov
dXNlIFttb2Rd5aup54u86IKJ5o6SO+mtlOazleaZtuawtAovdXNlIOmtlOazleiLj+aJk+awtAovdXNl
IOmtlOazleeUnOmdouWMhQovdXNlIOaZqOmcsumFkgovY2FzdCBbbm9tb2Rd5b2x6YGBChgOIgYxMzQ0
MDAaXAoG5omL6Zu3Ekgjc2hvd3Rvb2x0aXAKL3N0b3BjYXN0aW5nCi91c2UgW21vZF1bbm9jb21iYXRd
5Yqj6LSo54K46I2vO+a0u+WKqOWBh+S6ugoYDyIGMTM0NDAwGrABCgbmiY3mgKoSmgEvY2FzdCDlt6Xn
qIvlraYKL3J1biBmb3IgaT0xLEdldE51bVRyYWRlU2tpbGxzKCkgZG8gaWYgR2V0VHJhZGVTa2lsbElu
Zm8oaSk9PSLpk4Hnmq7miYvpm7ciIHRoZW4gRG9UcmFkZVNraWxsKGksKHNlbGVjdCgzLEdldFRyYWRl
U2tpbGxJbmZvKGkpKSkpIGVuZCBlbmQKGBAiBzEwMjk3MTgarQEKA+aKohKbAS9jbGljayBbbW9kXUVs
dlVJX0JhcjRCdXR0b242Ci9zdG9wbWFjcm8gW21vZF0KL2NsZWFydGFyZ2V0Ci90YXIg6buR6Imy5bGg
5oiu6ICFCi9ydW4gaWYgR2V0UmFpZFRhcmdldEluZGV4KCJ0YXJnZXQiKX49NCB0aGVuIFNldFJhaWRU
YXJnZXQoInRhcmdldCIsNCllbmQKGBEiBjEzMjIxMhqzAQoG5peF6KGMEp4BI3Nob3d0b29sdGlwCi9j
YW5jZWxmb3JtCi9jYXN0IFttb2Q6c2hpZnQsbm9zd2ltbWluZ13ov4Xmjbfpm7fliIPosbnnvLDnu7M7
IFttb2Q6YWx0LG5vc3dpbW1pbmdd6L6+5Zu+5bCU55qE5Y+Y5b2i6a2U5qOSOyBbc3dpbW1pbmdd5rC0
5qCW5b2i5oCBO+aXheihjOW9ouaAgQoYEiIGMTMyMTQ0GmsKBuaymea8jxJXI3Nob3d0b29sdGlwCi9j
YW5jZWxmb3JtIFtmb3JtOjFdIOW3qOeGiuW9ouaAgQovdXNlIFtAcGxheWVyXeaymea8jwovY2FzdCDl
t6jnhorlvaLmgIEKGBMiBjEzMzg0ORqEAQoM5rK755aX6aOf54mpEmovc2VsZWN0IOeDreeLvOaOkizo
nJjom5vogonogqAs5aSc6bOe6bG85rGkLOiajOiCieWkp+mkkCzlq6nni7zogonmjpIs5rW36b6f5rGk
Ci9jbGljayBbYnRuOjJdUzAyME07UzAyMEEKGBQiBjEzNDAwMxrwAQoI5r+A5rS7Y2QS2QEjc2hvd3Rv
b2x0aXAg5aSN55SfCi9ydW4gbG9jYWwgYSx5PSLlpI3nlJ8iO2xvY2FsIHMsZD1HZXRTcGVsbENvb2xk
b3duKGEpO2lmIHM+MCBhbmQgZD4wIHRoZW4geT1hLi5zdHJpbmcuZm9ybWF0KCJDROS4re+8jOi/mOWJ
qSUuMWbliIbpkp/vvIEiLChzK2QtR2V0VGltZSgpKS82MCllbHNlIHk9YS4uIuW3suWwsee7quOAgiIg
ZW5kO1NlbmRDaGF0TWVzc2FnZSh5LCJ5ZWxsIikKGBUiBjEzNjA4MBpSCgbngonnn7MSPiNzaG93dG9v
bHRpcAovdXNlIFtidG46MV3ngonnn7M7IFtidG46Ml3kvKDpgIHvvJrmnIjlhYnmnpflnLAKGBYiBjEz
NDQxNBqPAgoG56iA5pyJEvoBL2NsZWFydGFyZ2V0Ci90YXIg5ri46I2h55qE5Z+65bCU572X5qC85LmL
55y8Ci90YXIg5p2w5b63Ci90YXIg55+z6ISKCi90YXIg57qz5YWL6JCo546b5pav5LmL55y8Ci9jbGVh
cnRhcmdldCBbZGVhZF0KL3N0b3BtYWNybyBbbm9leGlzdHNdCi9ydW4gaWYgR2V0UmFpZFRhcmdldElu
ZGV4KCJ0YXJnZXQiKX49NCB0aGVuIFNldFJhaWRUYXJnZXQoInRhcmdldCIsNCllbmQKL3Ag5pCc57Si
5YiwPj4ldDw8IOagh+iusOS4unvkuInop5J9ChgXIgYxMzQxNzAaUAoD57OWEj8vc2VsZWN0IOeJueaV
iOayu+eWl+efsyzpnq3moLnlnZfojI4KL2NsaWNrIFtidG46Ml1TMDI0TTtTMDI0QQoYGCIGMTM0MDEx
GqABCgPnuqISjgEvc2VsZWN0IOi2heW8uuayu+eWl+iNr+awtCznibnmlYjmsrvnlpfoja/msLQs5by6
5pWI5rK755aX6I2v5rC0LOayu+eWl+iNr+awtCzmrKHnuqfmsrvnlpfoja/msLQs5Yid57qn5rK755aX
6I2v5rC0Ci9jbGljayBbYnRuOjJdUzAyNU07UzAyNUEKGBkiBjEzNDgzNBqOAQoG6I2G5qOYEnojc2hv
d3Rvb2x0aXAg6I2G5qOY5pyvCi9lcSDloZ7nurPph4zlpaXmiqTohb8KL2VxIOWhnue6s+mHjOWlpeWk
tOeblAovZXEg5aGe57qz6YeM5aWl6ZW/6Z20Ci91c2UgW2J0bjoyLEBwbGF5ZXJd6I2G5qOY5pyvChga
IgYxMzYxMDQaoAEKA+iTnRKOAS9zZWxlY3Qg6LaF5by65rOV5Yqb6I2v5rC0LOeJueaViOazleWKm+iN
r+awtCzlvLrmlYjms5Xlipvoja/msLQs5rOV5Yqb6I2v5rC0LOasoee6p+azleWKm+iNr+awtCzliJ3n
uqfms5Xlipvoja/msLQKL2NsaWNrIFtidG46Ml1TMDI3TTtTMDI3QQoYGyIGMTM0ODUzGlwKBuihpei0
pxJII3Nob3d0b29sdGlwIOeOi+iAheWNsOiusAovYnV5ZW0g546L6ICF5Y2w6K6wIDIwMAovYnV5ZW0g
56We5Zyj56ym5Y2wIDUKGBwiBjEzNDQwMBobCgbot7PoiJ4SBy9kYW5jZQoYHSIGMTM2MTQ0Gk4KBui/
h+a7pBI6L2NvbnNvbGUgU0VUIHBvcnRhbCAiVFciCi9jb25zb2xlIFNFVCBwcm9mYW5pdHlGaWx0ZXIg
IjAiChgeIgYxMzQ0MDAaQAoG6ZOB55quEiwjc2hvd3Rvb2x0aXAKL3N0b3BjYXN0aW5nCi91c2Ug6ZOB
55qu5omL6Zu3ChgfIgYxMzM3MTYaiAIKA+mUgRL2AS9ydW4gbG9jYWwgbSxzO209VW5pdE5hbWUoInRh
cmdldCIpO3M9bSBhbmQgIiAiLi5tIG9yICJnZXRlbmVteSI7RWRpdE1hY3JvKCLmiqIiLG5pbCxuaWws
Ii9jbGljayBbbW9kXUVsdlVJX0JhcjRCdXR0b242XG4vc3RvcG1hY3JvIFttb2RdXG4vY2xlYXJ0YXJn
ZXRcbi90YXIiLi5zLi4iXG4vcnVuIGlmIEdldFJhaWRUYXJnZXRJbmRleChcInRhcmdldFwiKX49NCB0
aGVuIFNldFJhaWRUYXJnZXQoXCJ0YXJnZXRcIiw0KWVuZCIpChggIgYxMzM4ODQaMQoG6aWw5ZOBEh0j
c2hvd3Rvb2x0aXAKL3VzZSBbbW9kXTEzOzE0ChghIgYxMzM0NDIauQIKAksxEqgCI3Nob3d0b29sdGlw
Ci9jYW5jZWxmb3JtIFtAbW91c2VvdmVyLGhlbHAsbm9jb21iYXRdW25vZXhpc3RzLG5vY29tYmF0XVtt
b2QsaGFybV0KL+aWveaUviBbYnRuOjJd5riF5pmw6aKE5YWGO1tAbW91c2VvdmVyLGZvcm06MS8zLGhh
cm1dW2Zvcm06MS8zLGhhcm1d57K+54G15LmL54Gr77yI6YeO5oCn77yJO1ttb2QsaGFybSxub2RlYWRd
5pyI54Gr5pyvO1toYXJtLG5vZGVhZF3nsr7ngbXkuYvngas7W21vZCxAbW91c2VvdmVyLGhlbHBdW21v
ZF3ojYbmo5jmnK87W0Btb3VzZW92ZXIsaGVscF1bXemHjuaAp+WNsOiusAoYeSIGMTM2MDc4GpsCCgJL
MhKKAiNzaG93dG9vbHRpcAovZGlzbW91bnQKL3N0YW5kCi9zdG9wY2FzdGluZwovY2FzdCBbbW9kXeiH
queEtui/heaNtwovY2FzdCBbQG1vdXNlb3Zlcixtb2QsaGVscCxub2RlYWRdW21vZCxoZWxwLG5vZGVh
ZF1bbW9kLEB0YXJnZXR0YXJnZXQsaGVscCxub2RlYWRdW21vZF3msrvnlpfkuYvop6Yo562J57qnIDcp
O1tAbW91c2VvdmVyLGhlbHAsbm9kZWFkXVtoZWxwLG5vZGVhZF1bQHRhcmdldHRhcmdldCxoZWxwLG5v
ZGVhZF1bXeayu+eWl+S5i+inpijnrYnnuqcgNCkKGHoiBjEzNjA0MRqyAgoFSzLph44SngIjc2hvd3Rv
b2x0aXAgW21vZF3miYvliqjmg6nmiJLlmag7W2Zvcm06M13niKrlh7s7W2Zvcm06MV3mp4zlh7sKL2Nh
bmNlbGF1cmEgW2Zvcm06MV3lvLrmlYjmi6/mlZHnpZ3npo8KL2NhbmNlbGF1cmEgW2Zvcm06MV3npZ7l
nKPkuYvngbUKL2NhbmNlbGF1cmEgW2Zvcm06MV3mmbrmhafnpZ3npo8KL2NsaWNrIFttb2RdRWx2VUlf
QmFyMkJ1dHRvbjEKL3N0YXJ0YXR0YWNrCi91c2UgW2Zvcm06M13niKrlh7s7W2Zvcm06MV3mp4zlh7sK
L2Nhc3QgW2Zvcm06MV3nsr7ngbXkuYvngavvvIjph47mgKfvvIkKGHsiBjEzMjEzNhqkAQoFSzPkuroS
kAEjc2hvd3Rvb2x0aXAKL2Rpc21vdW50Ci9zdGFuZAovc3RvcGNhc3RpbmcgW25vY2hhbm5lbGluZ10K
L2NhbmNlbGZvcm0KL2Nhc3QgW21vZF3lroHpnZk7W0Btb3VzZW92ZXIsaGVscF0gW2hlbHBdIFtAdGFy
Z2V0dGFyZ2V0LGhlbHBdIFtdIOaEiOWQiAoYfCIGMTM2MDg1GmoKBUsz6YeOElcjc2hvd3Rvb2x0aXAK
L3N0YXJ0YXR0YWNrCi9jYXN0IFttb2QsZm9ybTozXeaJq+WHuztbZm9ybTozXeWHtueMm+aSleWSrDtb
Zm9ybToxXeaMpeWHuwoYfSIGMTM0Mjk2GnMKBUs05Lq6EmAjc2hvd3Rvb2x0aXAKL3N0YW5kCi9zdG9w
Y2FzdGluZyBbbm9jaGFubmVsaW5nXQovY2FzdCBbbW9kOnNoaWZ0Xemjk+mjjijnrYnnuqcgMSk76aOT
6aOOO+iZq+e+pAoYfiIGMTM2MDE4GokCCgVLNeS6uhL1ASNzaG93dG9vbHRpcAovY2FzdCBbbW9kLEBt
b3VzZW92ZXIsaGFybSxub2RlYWRd5a6J5oqa5Yqo54mpOyBbQG1vdXNlb3ZlcixoYXJtLG5vZGVhZF1b
aGFybSxub2RlYWRd5LyR55ygO1tAbW91c2VvdmVyLGhlbHAsZGVhZF1baGVscCxkZWFkXVtoZWxwLG1v
ZDpzaGlmdF3lpI3nlJ87IFttb2QsQG1vdXNlb3ZlcixoZWxwLG5vZGVhZF1bbW9kXempseavkuacrzsg
W0Btb3VzZW92ZXIsaGVscCxub2RlYWRdW13op6PpmaTor4XlkpIKGH8iBjEzNTk1MhqUAQoCSzYSggEv
Y2xpY2sgW21vZDpzaGlmdF0gRWx2VUlfQmFyNEJ1dHRvbjgKL3N0b3BtYWNybyBbbW9kOnNoaWZ0XQov
Y2FuY2VsZm9ybQovdGFyIFtoYXJtXVtub2V4aXN0c11WaW5pCi9jYXN0IFttb2Q6YWx0LEBwbGF5ZXJd
W13mv4DmtLsKGIABIgYxMzYwNDgauwIKBUtF54aKEqYCI3Nob3d0b29sdGlwCi9kaXNtb3VudAovY2Fu
Y2VsYXVyYSDlvLrmlYjmi6/mlZHnpZ3npo8KL2NhbmNlbGZvcm0gW25vZm9ybToxXVttb2RdCi90YXJn
ZXQgW0Btb3VzZW92ZXIsIGhhcm0sIG5vZGVhZF0KL2Nhc3QgW21vZDpzaGlmdF3oh6rnlLHooYzliqjo
ja/liYI7W21vZF3lvLrmlYjnn7Pnm77oja/msLQKL2Nhc3QgW2Zvcm06MSwgQG1vdXNlb3ZlciwgaGFy
bSwgbm9kZWFkXSBbZm9ybToxXSDph47mgKflhrLplIs7IFtub2Zvcm06MV0g5beo54aK5b2i5oCBCi9j
YXN0IFtmb3JtOjEsY29tYmF0XSDph43lh7sKGIEBIgYxMzIxODMaywEKBUtF54yrErYBI3Nob3d0b29s
dGlwICBbbW9kOnNoaWZ0Xem7keaal+espuaWhztbbW9kOmFsdF3nibnmlYjms5Xlipvoja/msLQ754yO
6LG55b2i5oCBCi9jYXN0IFtmb3JtOjNd54yO6LG55b2i5oCBCi91c2UgW21vZDpzaGlmdF3pu5Hmmpfn
rKbmloc7W21vZDphbHRd54m55pWI5rOV5Yqb6I2v5rC0Ci9jYXN0IOeMjuixueW9ouaAgQoYggEiBjEz
MjExNRp2CgVLRuS6uhJiI3Nob3d0b29sdGlwIOagkeearuacrwovdGFyZ2V0IFtAbW91c2VvdmVyLGhl
bHAsbm9jb21iYXRdCi9mCi9pbnMKL2Nhc3QgW25vaGVscF1bY29tYmF0XeagkeearuacrwoYgwEiBjEz
NjA5NxrsAQoFS0bnhooS1wEjc2hvd3Rvb2x0aXAgW21vZF3pnq3moLnlnZfojI4754m55pWI5rK755aX
6I2v5rC0Ci90YXJnZXQgW0Btb3VzZW92ZXIsaGVscCxub2NvbWJhdF0KL2lucwovZgovc3RvcG1hY3Jv
IFtub2NvbWJhdF0KL2Nhc3QgW2Zvcm06MV0g5beo54aK5b2i5oCBCi91c2UgW21vZF1FbHZVSV9CYXIz
QnV0dG9uMwovY2xpY2sgRWx2VUlfQmFyM0J1dHRvbjEKL2Nhc3Qg5beo54aK5b2i5oCBChiEASIGMTM0
ODM0Gr8BCgVLR+e8oBKqASNzaG93dG9vbHRpcCBbbW9kXeiHqueEtuS5i+aPoTvnuqDnvKDmoLnpobsK
L2NhbmNlbGZvcm0KL3RhcmdldCBbQG1vdXNlb3ZlcixoZWxwLG5vY29tYmF0XQovdHJhZGUKL2Nhc3Qg
W21vZCxvdXRkb29yc13oh6rnhLbkuYvmj6E7IFtoYXJtLG91dGRvb3JzXee6oOe8oOaguemhuyjnrYnn
uqcgMSkKGIUBIgYxMzYxMDAaigIKAktREvgBI3Nob3d0b29sdGlwCi9kaXNtb3VudAovY2FuY2VsZm9y
bSBbbm9mb3JtOjEvM10KL2Nhc3QgW21vZCxmb3JtOjFd5oyR5oiY5ZKG5ZOuOyBbZm9ybToxXSDkvY7l
kLwKL2Nhc3QgW2Zvcm06Myxub3N0ZWFsdGgsY29tYmF0XSDmkpXnoo47IFttb2Qsc3RlYWx0aCxoYXJt
LG5vZGVhZF3nqoHooq07IFtzdGVhbHRoLGhhcm0sbm9kZWFkXeavgeeBrTsgW2Zvcm06Myxub2NvbWJh
dF0g5r2c6KGMOyBbbm9mb3JtOjNdIOeMjuixueW9ouaAgQoYhgEiBjEzMjI3MBr0AQoCS1IS4gEjc2hv
d3Rvb2x0aXAKL2NhbmNlbGZvcm0gW25vZm9ybToxLzNdCi9jYXN0IFttb2QsZm9ybToxXeeLguaatOWb
nuWkjTtbZm9ybToxXeeLguaAkjtbbW9kLGZvcm06M13nlY/nvKk7W2Zvcm06M13njJvomY7kuYvmgJIK
L3N0b3BtYWNybyBbZm9ybToxXQovY2FzdCBbQG1vdXNlb3ZlcixoZWxwLG5vZGVhZF1baGVscCxub2Rl
YWRdW0B0YXJnZXR0YXJnZXQsaGVscCxub2RlYWRdW13lm57mmKXmnK8KGIcBIgYxMzIxMjYaTwoG5Y+Y
5Lq6Ejojc2hvd3Rvb2x0aXAKL2Rpc21vdW50Ci9jYW5jZWxmb3JtCi91c2UgW21vZDpzaGlmdF3lvbHp
gYEKGIgBIgYyMzY0NDkakQIKBuWPmOW9ohL7ASNzaG93dG9vbHRpcHMKL2Rpc21vdW50CiMvY2FuY2Vs
YXVyYSDlhb3nvqTpooboopYKIy9jYW5jZWxhdXJhIOeLqeeMjueqgeWHuwovY2FzdCBbZm9ybToxXeW3
qOeGiuW9ouaAgTtbZm9ybToyXeawtOagluW9ouaAgTtbZm9ybTozXeeMjuixueW9ouaAgTtbZm9ybTo0
XeaXheihjOW9ouaAgQovY2FzdCBbbW9kXeeMjuixueW9ouaAgTsg5beo54aK5b2i5oCBCi9jYXN0IFtt
b2Q6c2hpZnRd5oCl5aWUCi9jYXN0IFttb2Q6Y3RybF3mvZzooYwKGIkBIgYxMzYxMTYaigIKDOa/gOa0
u+ebruaghxLuAS9ydW4gbG9jYWwgcz1Vbml0TmFtZSgidGFyZ2V0Iikgb3IgIiI7RWRpdE1hY3JvKCJL
NiIsbmlsLG5pbCwiL2NsaWNrIFttb2Q6c2hpZnRdRWx2VUlfQmFyNEJ1dHRvbjhcbi9zdG9wbWFjcm8g
W21vZDpzaGlmdF1cbi9jYW5jZWxmb3JtXG4vdGFyIFtoYXJtXVtub2V4aXN0c10iLi5zLi4iXG4vY2Fz
dCBbbW9kOmFsdCxAcGxheWVyXVtd5r+A5rS7IikKL3Ag5bey6K6+5a6aPj4gJXQgPDzkuLpb5r+A5rS7
XeebruaghwoYigEiBjEzNTk3N3AeegRWaW5p
```

</details>

#### WA备份（个人向，导入需谨慎）

<details>
BUFF组
```
!TZvAVnU1v7FnfyYhghUtkG2cizlLrdKLCeLNjPyGSPiVsIXsKkKu2YZhmqAcYBqAqxsXBwqcqaAlksrBwac6hkqt)1e7j5Frp3fkUisjk5LXPXadKPOU8UEoNNNZZ9YPlF3oD197QlSfVYwkD1h3v3c)p4Ud8CpPR(l1U(oD1756zH8QyyEKLN7KU6vgz)0NA4zD2HDCDhfyd3AwR(99rbDBY1v)0WRLeX1JTvNtNG6Q3E)WAAB3rUEqJ0Khx(McKpfjFkHVzqxDO11NyyIWFv3WmW21XN0zdm8cGlGIy7yZUQpCP)qY1W3c8Shma55tBGoZVb(sluVP97t7ppOAJ9QTFd43jF1yQNHa0atqJgv3YNwZ(t7Hog5eOdpL9SU6hSDz9ohO3PCBOYMI7a6tgzCku56ogJrSNI8iqdGmgfmmQs2ZdrQe99Q2ObUCtDI6Ab0oVP7OPJDIg6Egw2t9H5ioyI1WXESbEQi(mbR7746aFAbdcCboGEtFKPRdmwGkESHTtXl98z0IvE4jmgzpWPR(2vB2PABsVJmWW2dW4VnAaBfek6ixdIjgmvBI)74PGnu4QN5idF)fURV9trPVjC7EmtY4gu8edkEIbfpXGIBlzspKm7H6wj0mSUdXkfML9nngrNVP)s3EHxv1Aams1F9PgEOZoS20rJo7Whp0gQgDpYyIAlzDkS8BBcontNe(O64(CtSjLlSqXMcN6JAypgSB6H7qMdD9Q5bgoKp6QxD0X7x)GkgE8H)6EU2ytPoT2Rr1ADW2hoWuRtqnWNagY6TlVt991X(lbuld8eoT9N7fITTdG6Q1KGOfHaxZJbNeYJWZlYbLYg89F2B)Uv2VwnWca3JaxhJadYed2p(X2wG9Ct5eDD6eGE1gv3UtT2L3Tk2WyuFwhVsRoDATlTVpf3a(pQS74MpujWdrgn9Thq7qgEMnqodWnGOcmigrMMWng2kZowx3N6DiGdbeG8Cmg9OWrIGcXgAUR)PXclLycn0o1ecGz5EIJ(j2tiMgH3GSWdls2qRJV)YIQ4HGaNICroiD1XZyihKNTP(q3tAb3XN83TzvF6OhqvaoO2od6QJh8XcMawmvNbR260at4(cjgvtSfttzbUsKYCqYMRc9MrvBLyTXbUtqqhfB)8ZPb(i1OTfB0PZRklXrJqXILbwqURiCiRKHJWZoCpp3bEiF)Zo8EKo)lKt8xpioP(8HK(fV3F4I35Jo)9F7Z)JFjDuenERKoaDIy3WaSv0i7xqFyY8mB6amNnpIujfnKSULT)Rn1baGog3ooNsrJog1HwSDDTGvH7ZZrrKw0Cu)ieAszCOUG2yBdQJ)LpoEoLqFcmJJioj2EgJmCSMmDKpkrTVrX3Tq(gb4FN4vmHT0cZFM20XQuQa9mVe0SGd8hAaweVsmFrYTXF0v)NnjrPka3aAPJIXuE)oTcDVF10nYRn1pWU)PrE8KiLOoK2UzRMvdNcGopTdrEmATnVlZZUTzAGMAAYsACCAQCssLkjusOB)7llI7X1ukjiYRXPWjQijXjlJ)f5uJI(U4bW39V)lN)LFZf))F95FXhMyYyHrZXWKDVre)GyDZuX0MxZu)Sw73PrDY4m8(uKjELWjTfwzwyUKycmezpyi8vbPimCSxffYUYQa09HipqxxFN27Jjvwe894qSKaXanJjdPasZwi0EC4OTBxTAZ1L54tDDhtRpC0Uk5ds(zFZZ(K)tewb2yAhBFdyLXc7DKg78ekUjEEloIhbp8rUdLhR8qLxR8lH7y4MJS8MbKT5sz5WtlssOYWEiz1jYJHzPGxl72Pqv8niqQchnGEigiEg88p9p)Sp4dV4t)kQvXI4y)YvJ3gdligAl3kq1saPB6oUNTdIe0N0apa8iq(bzcIkWjiQqOPGVsKHLVio9cO54kE7rqezF88wsy8EzsiifmDcqXmHCzfxhOsAIEXAUEJFXYqXPTgcx7jbDtcrhJ1XsGMJXHzrG5eKFUoHM5Vdy(oG5RFG58GBZhGoNPLcHphrd4hRaZlcgvy0xkwWvd6BFVxU)rg70Oeo)0vH(Mp06ArZiaBesK)WW7iwk1q(d6dg5Ecji0IT9krFj1v7eAaaHtXYr4yTChxM4i4fXdkapGmcAMXszpJ4A8vtJVKKQgaAijYlkQQXC4aNuzrfTsLubasnbfooXiNuvvoobvbyvNtwKttH9lH9JKr9WtDBV6opzwIov(QKjPBgNfCVJA93BAqGRtlWmdq(y)WqBZJaOEFQquJDDdggM4mlT1Yw4yLilK1UaetVKEFyuEy6MgyykwufWbRA15UtBje5qHBp95sDf5XIVF8arXDtInN9kSFmfrVe2EuQr0a)PzacdLOfQE5GkJlXRKWC)hFqYzb3gFX6a8cwi577aI)FtGySHCdBmj(MAmNKkJqowmpKD2jTVTXmStrgGEKNf)B5H4rAkM2P8CfkFos8EFBCxHkolPrkqm01lJAsT(a2ScwH0nk7VN9g)ZlERpBZt9lzMiXY8llPpLfLlrYAdFLkE4RZlPvAE(BH5qMFUGlFtJ2GuatKpxQC9YkBW0zm(ClfWf04ozwGzNQxY0bJN)9LljqSxsnp0Rpf5yEkbzuoV8LYL2kr9hQ1iZ222YcbDUMvFeoGsOih5WbvvG9yDcbRRJXa7ByIEY2gqyyNbvm8EY(1VF03UVoX9NYxDgkaf0Zu0QQqeF1Ej5C76zdZPSjTh0QD9FvRMDk3y5myXtovc37lYMgDTZqnCU6h3upZjH7FkX0mpyP54wxj8oxeKBt5HEjXGYmc(MUzF5acPikWVe8U8XEYaoiHcMRRyJR4aqClu2Xu68MeXj5(Q(Cq0XILEtEjSKmXKvLEt80vYjvNeP3uOw9U0BUzsVzjzLSEP3KEldluEnlKC1MKEtMeUYl)MIK6btgJStbjwIhrPJKvMofGQXAkE2cz5KwPJnLZxCADfuJRymnXeg)HV4x)9V53(D)RFZp8gVr2jCMMQA(s2MbF3yImfJnkHQ6JN50x35Eh32)ORioPY4v8nH75n4EtUjKdYn90Co9nPsxA92usrvW7nFMfRvMOfyNjx(ER(8IJqckrf)udLGf3ZZDK82n)G72rY7ykClyhjtdSLHybX2AW1JurH3RYF3hD(3(NE2)4VEXh8)viMhrjhNlombD1O1qu7NoByhFXK5nhBtmNLm16CXzZj)D4bvyRBEhC6CoiSa9EhmJCRmp4)fxeiF8WJrmAZO2DTPCKIg4KQXZjjRkQOWZ8wdRFWBwtuuKNtwsMxvttAUkr1uf0eeKKukXljOkc8bj)YMUPLu)(AE2p9SdF5Pgwy75ZoStNviYKDaAmq9gi8qWHJ)1MLGaqxfh)EMqqp2ZycL9X2nkV7ESLUYex4qRMRmXN6LkjdFaSkG(96n1RVt1f1NAtzFh6BdeSMq6N9kQ4vr5pewaHm3j1vU4NryLiJOkZBL4EXRVEyr1iW2cXQXvOtwcIGzPGLOujPc)UWSOeolEc3Y5DTzTjyMfVT8ps3GXgZqM8sjCRuthIn5EBoFncGYUDE96iTk3RvVYPfSnn2rmEbc3cvdkmE(DS8Ujz5T09MEd0jkkeAgrUlBzb2Bp5XiJJW5g6)K9Cpb5rUCxKLTXtO3f)PuQ3nQC3IKS0gjMykJT98OI5SWXyHjEqw6JmFlq249BpuHf5szOZu6nOl7CT6ppQ(LEQmQQ2ErdFriePQKcNKOMQQKAKHpafiZluIJtqHtqRKCQnudh(5I38VDX78(N)XF(5)(V6839ZZuNNcRuv6Tkkh582sMgqb)xr2FJDI4I0ZY0ZDcJbC(czHlZSeNqQS0Ws96FFvV9WHMvxCBHnm0W7aRQGmq9KytilWdMdACcIQLuPHjlDnqF(2)oXEPpHFIR)j8Ja5BXloJF3wVq9h8WnJD6n8wWEPfADz7cBgCox7nFT4VijRJmRzXUMxuoR3pZBpN8NC45xCTwJO4F3UWE3UWEzyDRQXRvIxGtuwPKc9088tPDHTGhY08oEnP5ZVjVxbX59M5wJo)I4KBxJZRxmE6X1JC(jmJCQ9(7p7T(AYRTzwe1lm3YfoJsBGWsXOww00aUs2avTnxo3Lq8phoxltM3BrVCkS4hQaIkpVKkNOQSScaWfDAafuvK4K45e1ekvIEccLy9oviFgbLsYCCm1UssrnrINBOoUxFuuZt92RQ0ffVuKDJPZBLgvBwmLEZlO1L5fGPyA5Mo8zrfUT3nTWTfJD9vY)rMK9zBSKMKYv1rB8sFy6xNJ34ThY1l7nRUiNP(yKUVCKRV6uh)29l0v8Dak3m7tJex8d(WD02VzelV4)VNYsE5YwjR9ftoybA7Zp2CYBmf(KBcZvLA5I5q7oKjDMcINA7EjAl9G9NoU6EAihNXm(3V3N89F8VTWY2LTE5Bax7vE2mxVxOnZcDmvtRIBrz5N7wietS4178Ag9)ZCPmZZsE7TK4lIc3KITK8mGw5yORjrEfg6(Fp
```

</details>

德鲁伊状态

<details>
```
!T3zJZTTr2b8)x0mzoQRYsa8BME(Msktjlhjkfbk)rUjueKeKcwGamaGswUt5K0MljxsDZv30ljx6hZ160RxN2CE6C9RK0R)Zesz)FrF7IV2fybiifLSKdh7rKeFSyXBF779792flQXxRAnbJAcjxMp7YzRj0TMql0)HTkQ3Ctj1oMhuRsQSC1eAOP3ssVKyZdBPR1RMqjf5h(qr9wdQxvttXug2KyFZd003UNPSMQbugM1eoz72TnKmRv5APRj0rxUv1t6jvty3B4uGRQPOPdhBf(Av4Qvjj(VPW)nnAJqzy0tSPeAxcInDkAbdtrDtRRHSQS93AdF14a83HFzQl3PJKUHvPx1DdOV2sQr)2TTQm3S8M7S2EBc7h)tX(6IjrxvjfLnAzFFy0VH0rsQMcWzj)GAc7VArHQ7luT4UqH1hvbe6PiEcu4cQIDLSpl8Paxajrfqo6wi7OlHleHDkV5MOJRVQxvZ0QY3utPFxvbRBD(Ac6ITK7BasboOTquvURisuqkjSR(QAQWFBb3eOdyFRnAi1utfUxGcUROSA8pAxjA8oE4mevK7OwtyZYRbNKUMPv9eApr3(7k1Xt3qrteRPbs6MOp72huJCA8AQiAyeyRgYpuY)gHn3WwRKuzIhRmXJvM4XktClNbxbXcpPAnqcz12YDSBHBkQyjQTumr7xuTjOqVMo0II)tnHYkhT3A7VJDtTo(2XslQ1jqdVCZo6A975ugcOQlsX1qdAISfEgskT3rtgPyuD7DSKtWzDCnH13DJBGuNnL0vfvUnO6IfDjZIRPq7SQ5Aqxa4wuy3I3yJ9eazOCxq3RsgNROt3T0oBydv8VHBltTMh5uK88P4Gdrg6Sp83)F98)9357(2p80p8)C0B)oqto6of6RiAkIppuV27i3cziilLiX6(wO8MLxT6A7wCRYO27J9uz7JkEZI3(OBxElX7kDFylgsBIRWGS9bovvoNc1wOuA7Qv3Ell5csVsMWCI19u5wDGlm)G67i)ajfCpaCNhOOqAoU9316BQiJe5BVx1n3Ocu)AjBG6Mwv6bWbwC1x9v4xwuVRMosDwTdCU9nm16AT729vXMBsS4GBnOU1)KBpOoY(W(sQhTmCznLmGnO2kWw)j8V5G6MhiP6DUU)lWwu0aDp4Wf13x5i4lxFq9SCbpm0fFpWuZMGreLelahEhjZfwCq9F8G6CHE1S)hzHZQqcCIsWDv8R7I64soOuGu(g6z3Y6SHULhSCxz1e5YSKvrUYG6jqF(hmOE(m)q37b4NP54G78F4G68OVeJkQUKzFD1b1natTQDwUTMoC5sSWRSmF7fwcvfikf89o8hc)x(1sxTCLQL3fPHQP0s7yvHJLHEdLivH2RxlKDgH(2FcUh1qMTBA1BsOi87zPpnO31(KAZidyKk3z544gJNmhd7qVlxVxREGOoujLGMbbOv1WV)o0LfVLsH5HZNVuchK9vTViIwYcVQ7(A9KGVHS19JVUJ3hKwf4eKP3BgUrblV0si6sjsjbs)a3Ma1fl)cE(ZbXGAtPvwdoKvkcsSqVVPeNi5eUulrlZ8jnPKimUPWkmhjv1AJBP1cQCxJNZsPHHNJdLK6ve5I1CxuDXYT2Lx8HwsgqRJUTd6E6AD0Lmma5AtzR7P0O2gKaAnD5hoO(R3xSfYvfGHw1hIHDheON4(ghicDsVRtNzE7nBIn0)knPoQyqKAD0E(XlUx1TDSpCpclg4J7(Gbb52N4zYadfjz5KPY2i3s2YH(nSQq4tZQ0cuLB6hXzT8zsNNJlFoU0PluizHK1AFTmPq141YLPq6uCzsMjvHc5sXvWEpu3fwYYN9oF4WN8BOUYbUpqhPvxox3PehUpZI49Ce0K1qbBv0TeSqI4Z4iUUR)lJvJG7v)A8w6fhij35aux6KEGJOErwCInIlfPWn2DpaYQuK4Ke1tuqhk9oWIeIe3tUjQBnJiEiul88rqtXaMiKCqQW884cRenpQRAJfj0XwhEQuEUCqAq3q2qeeXTWDRrwmAekO3wqvOJT5OhQP1flY9d7feVB1DlxUcoEKiqRX6tyEVI52qRXw36WnkHUSQOkILBr7knMDdQKhdKC3rxeqLVJ73SPZ2OjUMNkjppV3jIkecMrhR7bz8iblP49q9ZhhGNdLagfPTIMMEIEAhd3ehi320yX)WZbSG(6ac7bMM9mE1vw5yXoAllRTIz525AUlFR1xHFmic2LCnb4M4wWDS2(2BOXuqpOCS4jaGuFjhNu4BEu7fHtB82WMSq3(UhfElLIm0ANQQ1N7FGm48sWuUlO)gT3y8fGaj4h5wg0U0T9DUdUwBFiG36MhAWU52M)SPO5(DfvfDPJXfqIFGLt5FWsCqdFDMNvtndt8zTUKPaIYbFMRcBnrUS5xebaJpKOuWCU6R4uGUQzXcNYrOgL6mQjfxMiLeSAcjzsZdKAEiHcjnuwOSk(GtOueTVowU0LnUpUUDeccwrHjcd)KaWW04bf4q4icEMgNwCbJWWfwlBU885lWNKlvMSfYMplYHBwSt6q2tQq3ZLluJ1YLmnpxE(CzsLhCPyvltzHFKoxUuzHWXsNoBsEUCE4h5tLklxU0z5sNkFUCPZft8JGaaSPjcN7WN0XTeIf)rqmNyWFyBTe3X8qvK3QXsKyhyHnqIV0C5vova6UCXLujinsqKLy4ipOF4mSzuWgikfb1Gh7uyql(WCcHDzhpFWraVyZiLmzyXAJjuQAuLRd)H3SzznpcLgmOY8JSqHXzzTWYYjHJuu1aLDCWb1rI6YOBtS3jShOJevapRcjX6bhiQ2rYRKS2xjCip9qotPSOz60GFzo0TGKVMinRQrpWaZack)nuoQQrH7iBk1TckLUvYNkDgRUVe4QDKuL0LBkCG2XBdDAmWFUQdkkjnue4oXkrd4lStLj8uOq5fg(UUeQ50onp0ab2EV3ak0b1l)w9L71dby53TovAhcKPcAbqPyLEfQmCqF18NoLurMof66wCsUYyfXoYUPkrsmqyS1gToSn16i3KGaZ(SzaILqvZeHJH3pqhUOnP3zLiIruNeMpkfwMuIjaehnauYL79sAgtYwizk(8Cz5aIM0CzYG2tgMilSqlzHVWnX0l(8PpBPuodmjSjqyKteMUOcXXbPZfcxurF09afzjtVpXug70xXqI2XvSUMMHfFnrOZEPJ3Ko)c(ZStmGRCPxgt6Ao9J(2Hp539D)pF0PFXNytU8A3Tt(03)WYvASt0WpeuxEWAeE3cLxJK8tGpvkUCjPZatiyC4rCS6u5vFk8DtBdNHR6I48ymgVcr4O1VZp3HcXUYoO(o2Mtbl6ypSDH9pOo0NZCXG(QrU3r7c9B3VxHpRFh3Hopc85mLYZxmCHfLiIQ(W0RoDn2JBQay9Kb4G7qbX4IXu2gFuRGJ7KSAtL(TKqdrfcM2wEFSKyplTiFYxuiAiwCNd0bwbjbPV(fT91Zktvu8vRQ1h9dM53AcPanCfjmYadjIi78AbQI(gPAmRrV(D7kPiPBplDcBCIxvxcCXInjKyH1rggSoE0yJUGVYaTnvzf0EioYQsDHMgtPf8pqQbhtwFL3RkizU9XGwqI7OPR0cxjqfEXkREZT3DFKhFYcLXzVHksEPPFcQrjXcwQiOQjF2fzvbCYGNLEdobEWnuG9JC1I3zhjZokAnevs4xwGmeUPuBtE(fw8vxxYe9BI2bQ2dRIJT8hTFNHMwwTvc0XIKbp7T)0Hp9)fnk)rp((K3klWTaJXZhCpg2fz0)6VAYUcOt8v7aA0jWNlQmqfWyMfbXuB4MqNnwjX0Pcqueez00VHwMXLH7wb9zk)67TXoBb(K2x4of3z)12OYgWbDJqDk4pdPW1ssffcpEQS4pdSb7jUUpvuhZB(vvRF9R7nxoIysmyLpxYM2Wp22Iu72BUnyBM0c6YVldJy5RiftpZ2ZGo0hydWYTSDJdifPlK2c0ZeKPg0gD3s2WaptfI18MBSgul)aaStWYdqWbAFQc9J2a)Kh9NxGFdQRP7fiysiqqR5rKZws9Mxirgg6ySF2ttEYLnUkhLyqY9l0ewBnt3CRwMN1uyBJ1fsW9mKt2TI8UX6)cjo6yR0WoQ7a6smIWo(TvtVI4SjkEeviEWyrgILqHDa4O2C4oU)C2CPqNcTSYaqSdUNo4x2P03FqXtw41mho81FR1tExJUkMR4mVsFR34w3PqPkV(jfR6pM6sHgt9O)SFZOp4Xd)8)5qcxo04I9hSnR4QBeRW)zKkCQGUbmH97k2uAF(00rEF(NwfNJEItGcEcixLw54SNjGz3eJuxQlA2pArK4epjQz85V)FXO3(xp8rp9zF1tT03TtQo5SpCsIq1lR8cCHGGYmgymMKvy1j5sNpnJC8dBWj(VjiZ30bsYCYsWmPgySjFPYaIqurWTIkm8jp60p5VNyGpDhbdMp5e(G3G7TT9MohxNvW9q3n3q13vQ7emietAogcVo60AI0EOAKYLo)enmpXryZs97hfF5EqjO3nqPOtIKFXTtB(4hle1to7iQZIb1mmtvmYrCOM7MLZr15JSY0se(8V5ZE2x9KO56M85IAetQ1XoylEWHxEgKfIu8pwMdcwhVzXreZH0WbOSS9S6nMUzqQhZegHJ)E35EMCBDYw3Qi1OteJzqlfyuaIkt0tQ0mNhjoJmrSjnoJzcNMZGWXuH8j5PzfyYGeHNIgHIbnnJMYmL4y0B)Ld)YpzSeh(C0fG0ispFNVGg0c(W5lCBgJ0fECeNHI2epjBiij0nRSEcGcDuoCf2KndVi5mM5HqnZgx65CgxyCgxepZljJ7Z8c3LioJGPRW1ZFmipMsmdlZrimdgSaXiDny8cL2h3PsHe6MDZf6eHGGmIrkEch5ysYOf0cM7LqAKXhZmhBKfAOckFhEoaZKKRWy5uMKuFewUyCC0fx0ej0Gk53hjPVuNQE0mkumibiuc6E9sCUqSUFFHKkKr)5)LJ(GpB4JFVH)vF1l)je58duXONSUOIOAREZHvMNuKRSjfjqQiMObEkuAIyp6sewJqSlmyN8yxiipW0kPETYj1n4UxZdcFABgdGRjm3jHpDoZJF8wg)f8sgjZmEeCgdac9aXqm8ajZxiBup3b(C9e9AYX5e5sJaUtp9J(th9l)Dd)I)UHp5rJpllSylcqYeXKS9Y8W7y1(9cHPzmncZhKNigKhFCmZhON5jG5kFcyCjgy4AN(bEn0e1mgUfsloiULWsAZ0pspfYTtVxR49Z1V3DOaAOwd4MOP7reqnqXv47XZgLqhIb60XeRhQsppI5lKp1vpGMN)(pA47)nZiugwZiN4bXm3B65S305(spFYpWv2zhrqNHXzQz66QnUEoTSVC(4Z008MnAD3hQaMdh3SJGadiQG9Td0gPlYDjDvzGWb1zyiMjFw5MHXlshmf9suaRfGbMoWqp9plYYzcTduVhZsEUSO1NIPDjVmyeIXwsg(ceX0j)IHyXxi5mB8c0cpgjhTIe7GWJ56S5fXdEZ84jNVKmC5kX4t2mmCkhY)V73)XdF3hp6F7B(UV(xn8PV7PF9)hPB4yoK)vVZUzAK4Wh092CHMe9Ox(gUQ88wWZF(LF(Zlp6mdGYBLfmYh59lPUXNGmet4xkvg(mZ6fXA)jyFIwSN8lPDAuMCp2HKJ7y2sfkrhfbtajzmxVQUQmS8Zh(95OfFpbTyCbZoDZEWp6Nn8x)EJ(f)2t)8V50F57(8p9F50p5)45p(NnfafRlYLi)R9W72AR2NDGcwpNc8jFXm1azS2mKjzQKEbEBVgo4)f0quPSg9IUjjF(mC(EjpmrR1dKUFITNAIKhpnpKcmtiDORjqX3hnX6Gr8eA(Lf(hRxRmmZ62DCpDLUd6WeNz(PoF2t4lLIXgUS)xFut6kYBP4V472K1tnV7kYlpp6wi(jJmUwePw72DxQrU21qlw46hoOUwB8cdZG6hlR0AWTSxJIGoW4LKN)yu1AjuN4LYMld(BPxkFbUClviF(0O)K5pX9KW3oiDs8PAVcX4uGlzVFz8ARtB06uc52QldGGY9eL1nsax8fhuVLg9QDZgg4XG51qIRe2N2s2xMqxMHORsolN6BO2wZPiOwGHCwgBqvr8YAK3PBV45W8TbK7lOOg9nnrRupx33sFvj82XROrO(cE)09mTAHrhGGuZ(6sfXTVwhiR1alFxs0Yvvr06epOQBKymhNj0Xd(juVq2cSwlUSwWGI9jImfTWsl0vSPUw8pl8HJypWxZvGUsdQ)t(JSU2V5cdQV8YeI8fPL1OLTMONrDNHbRMY45KLvF60KZE9BGnWbMfOpF17QC4AfABUv8xlOjweOpa9kEZAzE2(HJy6wcOdoKcxXwVnrypPMnRwKr)MXiu7PADrwiq2tbpc6YMNWWAA28ztp3G5CdMxygmNK3vlSwwpCi2jaO9tEIvQJy2FmzK6HNtjY5zsyG6rebsKmQHVwDoTjuJAc54FbRZrIft0C6xHSXeoFsxi7Ezht3uubjSjwU4l4XzdFV0K9Q0ym084w44JZ7eD9SzU3n6)(No6ZF6Z)hE3H)03lw4mXEcfqMtbm)sNBE7fV3DR8GwLwlwqpKmsVaXDitvZlILjg79mnZ4jeOt6ln53jD2CtA6DE2JEVr)JF2O)MF78m6ezgDOKtZtIZvHK4G6nCHMdhZd0b7fgXkIc3ihG9avuhK9jkmHygEW8ic(Exku8SwDHM)eJnp8nEJQT3oBHEZZFYzn)jzMDtGZzX00mgXEo8d)IN)(F8PF5F7P)tFmEupg(TF9O)6pGAZbEhpmlwMWPyocNlku(Jj5rBy2hCACbHIPSGfxuOpqkuynJzb70VEWz8HH4Yg3bQJHAhDT(9ijp0fLB5mZMC295dHItj1wdSR1vuL4nAT7Mkfo)sOJK(vTqQIEz65I1rsCFtorAIB0h)ZF(794ynbeceaVWT72U76hUfV4I(86sgO(e929uGpvMcCzPZMX0Lt958TZ5Bptz8261kYf2lrSiZHoLRn)Ufh9bF2OFXNo6TF8WF(3gyTCAQtncbt1uaPC5ijjXJKiMjij8LocIfNYjir6uTWVCLKK4JMCE9wQE2cRq8gMEEIxM7y6frIxiaI8bmLmvQuXh(J0zHl83vU3qQXEuNyKscm7AsjP03x)W96xWysFJPe68R9f14qf6IMfCuhHgYNKORtT))d
```
</details>

动作条覆盖

<details>
```
!DJvtZTrrt4FnuvYH4SFjz5dqvATLsukzjJM1ec4SsJ3DK0GxTJYo7Ah7dQGxOaQuCIQGl8Yboaffhjh4ae(1K4e(xqpZSR2DLx)fvkGIYUK3P3E6P7E6UFEKD1DDCrCxKXA61wZYfnZf5l(fKUp27a)i28nzbSiqqpD5VgYpnLFA52tBTAUXGYSiFsKD6wCr2b0tobh5VyKdJfetbrXmVdjrCkle2RUPMjCWE4aIWsOekCSgDo4M87FCN7gXYSO7(zp1YFcXfHEucoISyu7KGGfJU)uAmieh6nLfTdJgcEYMT650Aq2Uq0ticFoDzXyrtglAYyrtgl6Ii5X9hpMtIfYqyVyWD5YCumokgEa0GgstFAm8iFQ8zyvCeDYeicv23zPaXJ(K9tgp2545G7E3wD3P9UDH3lxItIWGdYNtcc64ZvwMNSp5qsymc2f9XUOHB2e5me50CaySeHdGMhGpgm(sv3jIivfTtRUGXLYGdJGdIN6IcXZi8mpnjm31IvIoUqyd5rsuio4DYUUmSeUzmKK7pplJelY70zyX6IjO0OkKfcF6dXMqHHkHCIhlecryVZW0WRU2lt0xn9fxsq90l(9F5p(5p65)2tEXt(XN)S))PF739QF4tF5381zvdzHmeDJJG8dCHHJXY6rvjvBHu1LgAZbTA1ZfbhXy6ev8RSsNqPr0L3editYZpCsW40Qs7(oo93UBR2ost4tlKgdyyzdxcNm0laZ5IkNeISKWt8Izjqhu2DNsdrcNgob6EqBny3oBTIsCrz)k7eehj9ovanjILmxAWL1Rtcyh5AlCWv64B3WCDDZnQVrnllT6MM6UJVvntrNt7AwRBTrDlJAgnAOVEdT03K1nvSSQY2upy8Gp7Oq0ruWRSZfi73HUFkKUeYVOUlrMBo7iyHDXkDKuMS4qoJjtlPe7lSPeQMJt4xsFO0ydzZjqzdKWqV1BUSTBhP3ipsz3Q9z6Al1UNvj7Ie(zyQrGwoMYgrKhLqJisR6K69NtFVkpGm1QQrhUlVcZLGtShKefhIy4uwcvKdF1t(FV6JF2PF9Zo9PF1LoNQ08TYH)ktNQowQkamR4QFmlAMkdxkXjfN3OOkit1afdvJKB3gu52nbh8CtNxJbXfVSlxfv86TIGc5t5Fqsia2CiSjVeEmBw2FDuA2LnH6bHKulw4nsnWnxCVfJu)erItIcxmk7vVV(dxmIfTyu2AJhEZfJWH(5smF4I7rc9v4ChsspQTz(qY6w6YcOkaTReDqm64Dl1R)VxOHdiK5nfZwJhi0rmKr4(DjHtGAXEqGdTfC4MdmHCeeC94bPxOnKfRckriU60(Pe6KPq0xdk2LkkBGKwMgcnq9AiTKOAPJNmFAAzSrDLkTfD4KqVJfmQmQPeEXmVuLsCsUMPbIQBE)K4ywyF42doW0xmL6Da4kCzRCrKSz0OiLbka8j)Wf1k4WD7m0ghPBlnPzzCKyYJHmfjnMZso7hafwYkjuZT2sD8pOq9XLJ32QBRnDApO52TkCgDe1EJXEK9A673pKV39j4de9V892M4tX75O0KVNIO4q0mglE6qBjsTro6IqVTOCm4N(IW(eg0YjlCfJostKOL0tfSjo9l((x8z)6Pp9to9d)YvOjgmFQkmoI6lkHeLaxpUJs(VNm2E3eJT2bHprOPOXtw)vb1RculYrsVmAf2QfIPKY76x78lejn7mE7zOnNlRIZwn)3hBHLqgfzouEC()aKhwfXY8VeIvjMffydDrKmYznueg7)ImiUaWUkr2QaTOAWTZbYPiSubWTRM25GBxj9Jxf5QsuK2wRxVrn91bo7102ydtRcS5Bu3SMUMUMPwJ6gnQlEJvE)zjiV0(kyq6q(uSFz8)uVmzFX7t1s94BWtxEfMhi1BmtCp3oIEYIrVDc2xGzSyKt5Z(k8f7lODrKiL48XPn31PFHtwvy3FxNUD6LIen8qkNcahY5mI1Lgv1PxVwdgQ((Ed6CN76Knk7mh6hae8OJpoF62Ydv9FTq3iBRfZSkQfoYCzV(GpfxK8HL25m4)1(S(kygEUezksT6AWqzvYnRIWD5CvmkZvrIouf25Q0tKWX35GU1UXdEWJWDFVkXGtb7TYzaOTw9ZNIrgZILunGW7oldp7QOCOMv(Yp)NaIhLPCC94pvKQxbEfL5MwnHLc0uYjVeFgMSg6wAN9BbScFayBhckBzi6hD)Z
```
</details>

计时条

<details>
```
!LNvZoUnYr43L50yKDKjPiPOwehaPzOMr2ZiPiszV2zdLOiBjrpuDRWFM)cIaYPaSNtqoSih2xGCibi5WgKNMyJK3IuD3KuKuuA0SXlGbINXYKTQU6QRQ667RABjAzAzeAzivtuTMQLXsldx6VWOtTDU2nGS6uIpjagONi7xj2N1zFkB1tOMIveimjWff0ozkwgT99E4b7a31tmje)ipyi74OfKG(RI8i4qqFzZYAA6t6UZrwgIRNmW7oKVLraAoiS59RGrNhqIxLkOH3diQPK8AEtuGzIcmtuGzII0LkI4CdkieuhmGyDbzlJ76pBwikIkMHTtQzzegzheXTVzEyVWf8NHh5JsvwG385G24lPz2a0hDrtJNnJBZxOF5GoJUe(E2R2Xb2GnhUc5731nXhegpfDdchzaZY7olJXN2YWCSHzRHGYIPlQXkF77bLNj6GaetuJb6xckNngSyiB)Ofwgy7LOWulngVX0I4dDFUTn39Loa4tSXoqqAaXJQXt17zQpewxK)SKHA330S)vxQ3bmopit5d)Z)()5V8B)x)JV5F)N)Up(h)BF8p9Dwgoe8mV5jEWaWAa3JDKn1vLO)o0r5UiJthQR3dwdhBFeteUn1fZmjrQJpcfGT9FDA4tsL5kgYsos8I2yVL20qy(iOHl4WPdoM7)drGPb(9KWbMGr05U02dF4sNLtCyYhX8hUE5Y69j2SdyXHOXo(2H0PeeJyjgo0VyzmCIjncYLGUR8WZbxKXzdh19SscfsppuAM0Opne9wS51x4EfwA47z6llPnCLDW1VXZfsA61i5vEQWxTNZezNdY5jCIdJiqPJ3GSVUf4vcRz4yJ1P5LHhFKz3tF1ObN1Yu)OVy9e6w9zGZJmozwtlMw25ennrf4pQQQkcn1Qx3A2jYk7i10j5KFuI9pKeXtdOBGcJCfXfCETgz2h8lbqXLfrrRc)YN)8BTNtQ5rE(xf(qVZnxE5DphoJ6bbnADP9Espj(dvp5bt2P127TeqQNkgNCQfQksQOiGEp9HN39D6Llbu6SoxDPjGWgffVYf(CN1k2uCiZuMfJzb6JTHOdIgHE26xUEc)hFcCUC9eN4GaDmky(9RN8I1tgb20aYTOGJpIBy0aB9TNg4HyYlT5B8MTEYXiyuy4Jg1RR54b9FJ(WXDgQ)Zhbb1JwpXg7wCf)zWuO1ohJW3udooeL(feq9cpl36shit7mF4BPzFPknQcL)I87NRSVR4wkNUJwGWBEl)(btOk(xC0r)YDlx6pjIbl6VE3cL(t4cYTmzPhA(IhxENf245i3NYustIzZbE5aMc6UvE8jz6TeXM45Oi6Zh)S1t(jhQAwfqMhGcdPNtyk5OiqfUhT7z(B2(Rq(HODpHK0WqM65E(DkByTYEV9jBz32(K9q8x7B(fYc2TGNoMQYGATMb4LhlbPVzNSHLP6sZ5oIKwAg8Py3NvHNgo48YkFPYJMVOWPSmzdqrXb40TcOgELZqsCGdAus9tNfiNRZQ1vIU0gjlwueqrROCYxYLz9Kn70QOfbuglwBVaHnWc1Vdqdn4wc1ej3I7J9VN(yPsYfRxt1aBd45MGHy0qv7r59TJQ3vbSu1UPEL7gk(qC4wypROf(gtwHGCual14NYdjSHZT)y1h3PLXKMTmWIxYhW1KHOGqjyYm8tXCljtjT3V)PI9SHRx47z573qdC((C(l3Gm5IXG)7DIOaJddGUp2zV91iY56ub1ZdOvNCeMtjQK2nvxCNac8ft5dr7Qb7U)(xyM8u7GTBeBlPCrHqmoGYaykZN2Y99ampYf5cqB0XYAcsQej6e6nz59Wcog(B2Hd(2EmjPxbLSr48Yywy2ym(O9eZ8wpIZUqtKJVXl0BQpAtBHJrS(c7rzuNMlhpnP5rwWFbYB(cG7OCdbbLMYscnAcKivfPuh1Y1P3jI1eKv0AQjxVHsvmXBZFHEcH1x6NCk5moPT9HkFjesp7SNyR2mnuiJPgD)iwVHKICtbPCZtOMKudzklAH6nLGWrwMnRZGbREJFS9XpC6C8E6mZ2F1cEZBHrEoxF)zPhBPUNLes0Ibji5BNZ5XKkFB8jPwBAZJFCODY(6cpxxeM1N5fjdDwHCAwnlQ0OL3WQQutOMy6K5zb9KGqBe6oys0ydkY2ZhOayGcqqLN7TmEGa8EZAqWmvYU0t7ZSDqF9PaqgeABBh81J6EYM3oXGoHK5rTIkUvbQJnfe00JIJXQ2e6rJ2d7E(fML6kgMZTSMW6Oj0uswqttquvrvtSzsJp57N2dtxpuM)INy)w2UHe4b1ltkPEr)HDFx)EMTUC7gqR4MyQU)5CDYURUDZ1)8Hj9MUgpi53GoNVDvrHk6xn)fBuOzrZ(dEsThEin)vesnxBv)GW1ZJeweVTiuAfmrYH8kuMSuE02kyIOiR1GJLwGqWwqXhkTdPN8vHTlJIIor5jrjt0uTU8JFrzB7y2BJZvhiQIxXpsSi26o1kdX3PHGQmfptOEdrnzjzOAGIkDf6O1egPHAtb5gsqbdADcf5YRArQaBvS4jH9xgZ9aG(Re5Fh3nBjC)2LW93CFWL4Giua8NEhwFUaOxfZRc4B90FnLvyLvIZWHzFaOj(3mQ7ya(r8jaVEWxO923ex(7fFBSRFOyMza35rQRlKdPMTpxpPTVn(6kO5SJtxfbZzLTRgu(J)1)Wh(MVLDd1BZ1r)s9tn7mS1v65j8WXL7jvVEjmBLeguY63j(k531(8rVEd280Iq2hoS8NX3H9b3RcJJAAlOpkKD(uTDcFNwF8jGG)0m3NaqFjOYkr4QcnhsLWZPecxUnO(JbSLbHVn4(cBmdRRc(hLOyWKKNMyqTzJfKB7dphY(3w8(M)Xhu))xbZvf1eLffLuQd)QcZbGSRZaZHx1A2SHKGKMKsZMmyEf6Q2rrqtvgG(fKuBa92PK8nFAb4ZHFQ(5n(5MYYhC)lFEu78tpMDuwg72qZhaKzw7RpkwCpsWYeOUO(KxEFK6Rin)v)VtcOci6kPhTxC6Y)FlNGwxxlbV)3)9F43998)FPRUj6P5ypCWO0PnhUpEATJJIiyjEC6gW4KLOoER)l
```
</details>

技能通告

<details>
```
!TV1AVnr2z4)lwcPevi4Bj4ibiz7ydgCUGhNgyRQTh7zS9qMmJZCX5sBTYUBxkG6wO72fyPWYQUq7sxT3yxPDfxk)yASt4t7FH(EoNz8CMB2Jdbkrc5i7zoZ5(5995558EMuksPILyulXeDIitnXuLywPedh6pi1QS1wMtrUvAzrzfiH5IG)lk(7y4VJxAUWtmzjniZYkC8kPmksjMuIcBUjRcxNkfLLf1eGKwF(61v51GIyM9svnVkdxd(smmRQZQW3PswDrXovwQPGgKiRuTMYklilibnt6mZvmtbZsXiSjpQdzClDhnmUJgg3rdJ7OrqDtn5AT5vufKLGeIelCCO(11G6F(wAqIQqPHCXwZ8ggvnwfnsQcscgxvhUuTj(AuDQi0ObuPKwUy)eqxYXxvVE9IB0cgiNot(fYUyE454Bz1vyHUUAlErXCCgTSQEv(28sAmqPewVet50jzkwMPyYcqLPJ6amTez3aQ8(zDbfECwzwitEOYXPbngpROwZsmsSRWRA2t1LS6AAKK2W1IIzcWuJcFdyEG07BOiRdlIQ8I1nwlsnFXIZpB(mzHUMay007QBT77)SxS1T7(xVQzLLtcxxrG5mfONatnSAS47jlRzrPsAaM0fYKzoOfQXkYJZsnzP6cnmN814vKyf)1MRErNcpfua3fnx3KewHfT0rVYzmDljlbFZbt6OmuMKOkp0gWCpu2vyfKcEU7BbeS8RHhmCcu2yIYSyVmy9Vg63v0bVeZfQAISQQUsvfzU7ir0QkAY)Sxmdx7PYL7cBkGRG(gJY6AIcOo38lwmFU5YG6jdYFg7MWjOImZkYVoCJDJepDhRb(4CYRjXSMamWtbjORQjVcQ8l2IJf5gByxAMtSdp4(laZlOcmiNiYSjPkn)TCtboirnHv45gIBJDpmZ1Osmr63PslVsvwTovYl3WPxMzRwxxcdkmgUihUtfWTsLTbpCLQSUsn(X7CMoviFeLbt4ovwETYIcQq1EIov(Dwp18ZVj0M1d9BXpnu37)H783UxOd7vU6D5Bbpoq585B17hFIzonUJkN)bQc1)Q6Ykqx9WT7urqQtLwSckQJz0ZhVtfoz3nKqDymdlpsnMaCd4gZAMyzOeAn5LCxgZpiqVY8sTNG4BpbETb3FBpcfcpHJlLXL(wufEnDfyCPPO7rU4L4Ss02nwxzwd1zfvHQGKl4JPPXCaagYhbBxaePPpDYILNL5uLx605ai5c9nyjwXgwC6sgxyyaBbt7hUUxmjEaPJ5UAZxKK4SYGtYChjsyFHqxMNVvsegKwbKBbYL0fepQXvz1qooyF26YONLvryZovoNolhcth45l6gqUjVqJMaUXuX3pb8qTpH6psu3el0KwAyampy4HzwEULe4akY5IgoSfUecYAgbv2QIWYsv7IwWaTtFXP3SoZQHxLlDjMnLbSb0JUiSgluFJsme6qpKzyXqwJR39EWUF7)OeGwI7aOzhwXwnhcXimmKXyR2OfrTdEvb9ye7xnYWIjjk7EjLHHtUSbSwklaodqllhsVDvpJz(S8b9X9e7LGXkivPDGHwa(H2y4h5g5u9WCN4u8AmONM2yHXV8AG(yLoUjpzyOFbUQv4qx5nMKrjpbUINyctinzfywCSqPNz7F(R)LN(N3953Q7vE4HMis9Ux(sV4JU3V803n0Hht9xXDeOhwe8EhB8Xp6uHP6y8yGIH0AH6(tpQ739978K)9)DR3l0qrHyG0t3KvBwsT0hZn0AnbQAEfaMVIKGifBu)QOpIfGznavSo1N8MSwQ1aTLlPWcYrxY8knKqgpL7yhTiyBaya6FCdVq7psdx4RgOrYt1yLg5HpI(TqTOXtCBrKud0D8LWXdtdVp7c5R5(gq7eACdZ698MYOLasX8QRYxM4(KvKTHAm0CokTAIGfzomDWa2pNPaxpy79uYQ56cqlGvQ5JAu79PO4(KdXd480V6s5uXRvvSiAYkLFYLZMmx(mZ4ABMwLCiB90d1ieFsxs59re0qLM7J0ixJ)rDe75y0A9HO52t1waqXfX7mOnosfBmi9xEUZjpfL5qnXBYqXcMMYifYcirtbz)LboyaU0PH1GjUIy7yrhtp9mB6jzGlDOEiP9v3(X9vESgAAyVXrrZRmsKtVzhsKHAO4Mdv343GtIAqEy0dUaz3uweRP6NdWt)wpA3V5zDV)3V7p(aGLAVsWydLJciz7N9x6E9N6baUnKN9kmOlmUzZXWGb0hv(bukRiOQInKQAF3PEav(YV109m0Oxo)iec6fsV3a4EgbIwUNh4koHEWawRlV(c1EhDUM1t4pYdrQbcOXyjazLGJr(GXKubnxIqpEMclMBghzcxNyBh86(OdyfhLFpM)2dHeKoYFPcwK)8Xs3x)RNF3Ex9(78G7UZ)8A(guWftNoddZavFe2B)ok3aoEvn7obJUtMRI3VsR(QYplOHaYBwdFWYPX7PyncwUTyncu(1CglQwkYnua4BWcPMazmf3HtOHvfWHuwTjlycEEkBxJgtVkHUeNlYLhQLXTUOPYMiCIejIKiYKXJo5XMkCKs1pYKXquxztmD4irJfnA44tLyYOrJJEYKuh)eQ(iUBV4j3A3V5(26xb58RSY9fOhf4KTaJsUyX5PAndPfjmsQnmrvveBKIV3t)xsIUAK(4VM5trgTntIyK5MhjMHuYZ7SKOocX21u2t)9hmYlnrMa5RqC69EnYTucQ5(TF697(n)qVp576(1381ZkG9bEawgGSMPqztsLGUy4CfpQxRgUwXm1L2quETSk8RQZlvBd0j7gDsQvb0tX4uNs0CIQkPmKbxvDnnzP5bklaUI8G88snq8Miav090dGgI2NU9zvdLTZ7OyOzm0Vm9pPqCVOPqTLLaOG(PKhezd3LGCxkZJCwJoY0Xs4dbmqQIpXtkcwJJa1K904EiVkSajFkJnfeiU6fsMp5m5MJQYmtj1a3BbLmf8xLyYi2EXCLtXQejfEb4y23faML122hOms77R7VQ5smN8KNStfkpUovo(XpENk78KpD7N95eg3TF8La1YrcRUZvE4ox)sD)GpCNB8vi9ZoJsLeU8NOtLtXJz6q13yocyLz7mUzaRifchnxYLD(9qn0V4Hi0JHCD2todIuOG0Lrbs1DqvLW9hNbu15wl6FIp(h2o7BJWAZfEea2(NTaoU)v99qfiJhZJDhl3K)DwO5sNz5ZCXvh3TsxJdDaz4BDOd(DMcUufNjFM0fZwi5SJ0bjNRgUthBYPrN1HPsqAvHoo3fWuDsKviTH7RhjNuYaNyYaO5Jk4G0Hm6oFXo34M9UZ3oKqEn8dGEyQyhvzNEgbZGO(mWb97vM(Z3mIAXRn9Nhue54wb4aL986sMJdnwMInFRiN9bro7b9mEjlA)vKtaCp8s7JVN(NfPv0ebjYIEr)Bl4I35l6(bxP7D(YT)5RckngOUkc)brKYGIcPDrcP8vKaP(mfjqZ2pOx8aAYENYiWcn04wBmM1wBw2em20nqPXWPSMGr(p1bAYFY5f5imvdMh3lHaEtvVFD4FECiAdtcGnLjVnYtdL5NccoA4x1qWoc)7Ria4yea4P9caE4qKmZMSqXcjr9t)aj)PhrEHh7uXhaYbThkpW3dYHm53oV87LcBiGTKbGTDKTGq0Z1(CN9ctF2z27qU(SjT1mpCIHsMXej2uHte2gimyBES)VgJ)9hmxZ3HIrE3wb9W0Ej321bVO9FaD3wVfZ1cmLOLK4Aq0s272Vx339o9UXZ69dFY2p(R6ETBgpC4d19V)z7(X3T71)xVPgZo6HG3D7Gf3Ubjz36vRZE47mlbAmAFx5dqxUhVVgwiWXteuog)J6hzgzFxq)8P4xA90RV6PNzd)4ygvcvcGFTM81wMg5h1KO)rXadJsmTzf15TG(AZQiGMiOOaq1AtwPg89Rsntph6Du4waGgAVXh8536E1p)fBDV9wafpOtX5ZBric6rxDi)Z)41ltdJgSAZF0SYkRC0KWZ9Dgc9ISsb3tmUrdm8dmEln09E4lr9Y(guE7iVL1(T7uImDMz25lMX3Dj179FyVl)rD)0Ve9FrWt3c4)Ifw9f3(A9(JxB3)Zh39p949i3uS4jMEFGBYS3T)tpf7Cf2uxAS8nME)IEkaeiW1THIgpkQ0L(Fp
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