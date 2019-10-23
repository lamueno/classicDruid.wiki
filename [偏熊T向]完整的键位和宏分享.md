感谢小德区的大佬们分享了许许多多经典好用的宏，也给了我不少灵感和启发。以下是我个人在练级过程中不断修改并最终保留下来的宏，在这里与大家分享。有不对的地方也烦请各位大佬斧正。

# 变形BUG问题整理
<details><summary>目前已知存在的bug有：</summary>
<p>

1. 快速变猫(包括用宏，和快速手点)会导致'猛兽攻击'天赋的AP加成消失，变熊似乎没有这个问题。
2. 与1相同，快速变猫、快速变熊会导致'兽群领袖'buff消失。

针对1,2 感谢 @lqyeer 大佬的提点：
[quote][pid=367083028,18641531,6]Reply[/pid] [b]Post by [uid=1260473]lqyeer[/uid] (2019-09-29 09:44):[/b]

楼主我德等级过低没点猛兽攻击天赋，你帮忙试一下
[b]/cancelaura 狩猎突击[/b]
我记得中文客户端猛兽攻击提供的隐藏buff名字是这个而不是天赋名字[/quote]

我们可以通过在变形前主动取消这两个光环来解决。注意顺序必须在/cancelform之前。
[code=lua]
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cancelform
[/code]

3. '激怒'天赋获取的能量/怒气略有延迟，导致不能立刻变熊冲锋
4. '狼头之盔'变熊，会[del]错误地[/del]额外获得5点怒气，一共10点。配合'激怒'天赋一共是20点。这样的话，'狼头之盔'在三大会表现得非常亮眼。

'激怒'配合'狼头之盔'人变熊
先显示5点(来自狼头之盔)，然后又跳成20点。狼头+5，激怒+10，应该变熊后15怒
[img]https://s2.ax1x.com/2019/09/22/u9zDQU.gif[/img]

对比：'激怒'无'狼头之盔'人变熊
[img]https://s2.ax1x.com/2019/09/23/uiFu7T.gif[/img]

5. '自然武器'提供的伤害加成会在给自己激活后变为白字。但这个仅是个显示bug，白字数值与天赋加成后的绿字一致。
6. 装备提供的命中bug，[url=https://us.forums.blizzard.com/en/wow/t/buff-cap-and-hidden-auras/297178/2]蓝贴已经解释了bug形成的原因[/url]。
这里摘录一段蓝贴：
[quote]Set bonuses that have the same benefit as item effects are actually overwriting the identical item effect, but only if the set bonus is gained after the matching item is equipped. An example is the Wyrmhide Spaulders, and the Devilsaur Armor Set bonus, which each have an incredible +2% chance to hit. If you equip both pieces of Devilsaur Armor, and then equip the Wyrmhide Spaulders, everything works fine. On the other hand, if you were already wearing the Wyrmhide Spaulders, and then equip the Devilsaur Armor, its set bonus will overwrite the Wyrmhide shoulders bonus. At that point the 2% hit bonus from the Spaulders is gone, and even unequipping the Devilsaur Armor won’t give it back. Only un-equipping and re-equipping the Wyrmhide Spaulders will fix the issue. We think this is actually the source of the +hit bonus issues, and we’re also working on a hotfix for this issue.[/quote]

目前的解决方法是：每次切换地图，在起buff前，脱下然后再穿上所有提供命中的装备。如果你有魔暴龙套，记得先穿魔暴龙，再穿其他命中装。
[code=lua]
/run local gear_slot={1,7,10} for _,s in pairs(gear_slot) do PickupInventoryItem(s) PutItemInBackpack() end
/eq 魔暴龙皮手套
/eq 魔暴龙皮护腿
/eq 不可宽恕者的面具
[/code]
点一次脱，再点一次穿。gear_slot里面修改为你的命中装部位即可。
附上装备部位代码：
[img]https://vignette.wikia.nocookie.net/wowwiki/images/a/ae/InventorySlots.jpg[/img]

</p>
</details>
[collapse=]

[/collapse]
========
[size=130%][b]食用指南[/b][/size]
1. 本帖希望可以起到抛砖引玉的作用，帮助大家形成适合自己的宏体系。
2. 涉及到的宏存在大量条件判断和技能、形态的混编，偏进阶向。一些宏的基础问题可能不会提及和回复，请谅解。
3. 需要删除其他所有带mod键(所谓mod键就是ctrl/alt/shift中的任意一个)的动作条快捷键，以免快捷键冲突导致宏失效。

那么我们开始吧

[size=130%][b]键位说明[/b][/size]
[collapse]
人型：
[img]https://s2.ax1x.com/2019/10/22/K39h0e.png[/img]
人型按下mod键：
[img]https://s2.ax1x.com/2019/10/22/K3926K.png[/img]
熊：
[img]https://s2.ax1x.com/2019/10/22/K39fmD.png[/img]
熊按下mod键：
[img]https://s2.ax1x.com/2019/10/22/K39gl6.png[/img]
猫：
[img]https://s2.ax1x.com/2019/10/22/K39ROO.png[/img]
猫按下mod键：
[img]https://s2.ax1x.com/2019/10/22/K394TH.png[/img]

我的思路是把大部分技能整合到一个动作条里(12格)，再配合不同形态下自动切换动作条来实现各种操作。因此，我删除了其他所有带mod键(所谓mod键就是ctrl/alt/shift中的任意一个)的动作条快捷键。
主动作条的按键依次是1、2、3、4、5、6、Q、E、R、F、T、G
再加上鼠标M3，M5
[/collapse]
[size=130%][b]Key 1 buff和远程[/b][/size]
[collapse]
[code=lua]
#showtooltip
/cancelform [@mouseover,help,nocombat][noexists,nocombat][mod,harm,nodead]
/施放 [btn:2]清晰预兆;[form:1/3,harm][@mouseover,form:1/3,harm]精灵之火(野性);[mod,harm,nodead]月火术;[harm,nodead]精灵之火;[mod,@mouseover,help][mod]荆棘术;[@mouseover,help,nodead][]野性印记
[/code]
[b]注意：[/b]这里请手动修改一下 '精灵之火(野性)'的括号，应该是中文括号。nga自动把中文括号替换成英文括号了，我试了几次都改不回来。因此需要你手工修改，否则会导致'精灵之火(野性)'放不出来
说明：

人型：
[table]
[tr]
[td][/td]
[td]鼠标指向友善目标[/td]
[td]选中敌对目标[/td][/tr]
[tr]
[td]默认[/td]
[td]爪子/鼠标右键：清晰预兆[/td]
[td]精灵之火[/td][/tr]
[tr]
[td]mod键[/td]
[td]荆棘术[/td]
[td]月火术[/td][/tr]
[/table]

变形状态下：
[table]
[tr]
[td][/td]
[td]非战斗，鼠标指向友善目标[/td]
[td]敌对目标[/td][/tr]
[tr]
[td]默认[/td]
[td]爪子[/td]
[td]精灵之火(野性)[/td][/tr]
[tr]
[td]mod键[/td]
[td]荆棘术[/td]
[td]站起来月火术[/td][/tr]
[/table]

主要是防止误触，导致战斗中站起来。而且一般战斗中也不会去补爪子和荆棘术
[/collapse]
[size=130%][b]Key 2 主要技能[/b][/size] [color=deeppink]* 10/16更新:熊形态取消拯救[/color]
[collapse]
人型： 治疗之触，默认4级触，mod键顶级触。[del]可以进一步细化，因为我主玩T，偶尔客串奶。这样基本够用了[/del]
[code=lua]
#showtooltip
/cast [@mouseover,mod,help,nodead][mod,help,nodead][mod,@targettarget,help,nodead][mod]治疗之触;[@mouseover,help,nodead][help,nodead][@targettarget,help,nodead][]治疗之触(等级 4)
[/code]

熊猫：
[code=lua]
#showtooltip
/cancelaura [form:1]强效拯救祝福
/startattack
/cast [mod,form:3]扫击; [form:3]爪击;[form:1]槌击
[/code]
熊形态取消拯救，猫不会。这样偶尔变猫挠也不冲突。
[/collapse]
[size=130%][b]Key 3 主要技能[/b][/size]
[collapse]
人：愈合，优先级为：鼠标指向>友方的目标>友方的目标目标>默认(自身)
[code=lua]
#showtooltip
/cancelform
/cast [@mouseover,help,nodead][help,nodead][@targettarget,help,nodead][] 愈合
[/code]

猫：凶猛撕咬/猛虎之怒。这个设计的考虑是能高星凶猛就凶猛，来不及就直接猛虎。
[code=lua]
#showtooltip
/startattack
/cast [mod] 猛虎之怒; 凶猛撕咬
[/code]

熊：挥击
[/collapse]
[size=130%][b]Key 4 主要技能[/b][/size]
[collapse]
人：飓风/宁静
[code=lua]
#showtooltip
/cast [mod:alt]宁静;[mod:shift]飓风;飓风(等级 1)
[/code]
这个设计是偶尔用来飓风开怪，1级就够

猫：撕扯
熊：挫志咆哮
[/collapse]
[size=130%][b]Key 5 驱散技能[/b][/size] [color=deeppink]* 10/16更新：优化解除变形的条件[/color]
[collapse]
人：解除诅咒、驱毒术，混合了指向休眠、指向安抚动物和指向复生
[code=lua]
#showtooltip
/cancelform [@mouseover,exists]
/cast [mod,@mouseover,harm,nodead]安抚动物; [@mouseover,harm,nodead]休眠;[@mouseover,help,dead][help,dead]复生; [mod,@mouseover,help,nodead][mod]驱毒术; [@mouseover,help,nodead][]解除诅咒
[/code]
10/16 优化了解除变形的条件，进一步防止熊形态误触。
[/collapse]
[size=130%][b]Key 6 激活[/b][/size] [color=deeppink]* 10/10更新[/color]
[collapse]
[code=lua]
#showtooltip
/cancelform
/target [harm][noexists] 奶妈的名字
/cast [mod:alt,@player][]激活
/targetlastenemy
[/code]
这个简单说明一下，有友善目标则对友善目标施放，没有则选择事先确定的角色名称并施放。以熊的视角为例，看到奶妈没蓝的时候把怪拍晕，然后直接点这个甩出。这里不做指向是因为激活往往关乎一场战斗的成败，给错目标就很僵硬。

[b]高级版：[/b](推荐有一定宏基础的朋友使用)
原理跟抢怪宏一样，方便调整快速激活目标。具体就不赘述了，可以翻阅160-183楼的讨论。
[code=lua]
/run local s,b=UnitName("target"),"MultiBarRightButton";EditMacro("激活",_,_,string.format("/click [mod]%s8\n/stopmacro [mod]\n/cancelform\n/target [harm][noexists]%s\n/cast [mod:alt,@player][]激活\n/targetlastenemy",b,s),1,1)
/p 已设定>> %t <<为[激活]目标
[/code]
[/collapse]
[size=130%][b]Key Q[/b][/size]
[collapse]
[code=lua]
#showtooltip
/cancelform [noform:1/3]
/cast [mod,form:1]挑战咆哮; [form:1] 低吼
/cast [form:3,nostealth,combat] 撕碎; [stealth,harm,nodead,exists]毁灭; [form:3,nocombat] 潜行; [noform:3] 猎豹形态
[/code]
集变猫，潜行，猛虎毁灭，撕毁，熊形态下嘲讽、群嘲于一身的多功能宏。基于本版一位大佬的分享，那个帖子一下子找不到了

熊形态下是低吼和挑战咆哮 [del]这个是外挂的，因为我zs的嘲讽是Q，已经习惯了。[/del]
[/collapse]
[size=130%][b]Key E 变熊/冲锋/重击[/b][/size] [color=deeppink]* 10/16更新：增加了下马和取消拯救[/color]
[collapse]
人/熊：
[code=lua]
#showtooltip
/dismount
/cancelaura [noform:1] 兽群领袖
/cancelaura 强效拯救祝福
/cancelform [noform:1]
/target [@mouseover, harm, nodead]
/cast [form:1,@mouseover, harm, nodead] [form:1] 野性冲锋;[noform:1] 巨熊形态
/cast [form:1,combat]重击
[/code]
连按两下可以直接冲锋，不过因为当前变身存在bug，变身后的怒气获取有延迟，一般要按2下才冲出去
混合了鼠标指向，指哪儿冲哪儿。

有朋友可能会觉得冲锋和重击有GCD放不出来的。如果你知道战士的冲锋断筋宏，就不难理解了。关键词：距离。
重击0-5码，冲锋8-25码

将重击混编入冲锋中，缺点是图标会只显示冲锋的，因此你可能需要另外做一个重击的CD监视

猫：发现自己猫形态下变熊会直接按鼠标滚轮 很少按E键。反而猫形态下变身骗能量是个更常见的需求，因此E键调整为骗能量。
[code=lua]
#showtooltips
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cancelform
/cast 猎豹形态
[/code]
[/collapse]
[size=130%][b]Key R 非熊形态回春/熊形态狂怒、狂暴回复[/b][/size]
[collapse=(Rejuvenation，所以放R)]
[code=lua]
#showtooltip
/cancelform [noform:1]
/cast [mod,form:1]狂暴回复;[form:1]狂怒
/stopmacro [form:1]
/cast [@mouseover,help,nodead][help,nodead][@targettarget,help,nodead][]回春术
[/code]

熊：狂怒。这样设计主要是防止误触。[del]T需要的是怒气，不是血！[/del]
这个宏其实可以拆开。因为宏的格子不够了，就强行混编了[s:ac:中枪]
[/collapse]
[size=130%][b]Key F 保命/观察[/b][/size] [color=deeppink]* 10/16更新[/color]
[collapse]
人：战斗树皮/非战斗观察
[code=lua]
#showtooltip
/target [@mouseover,help,nocombat]
/ins
/cast [combat]树皮术
[/code]

熊：无缝嗑药
[code=lua]
#showtooltip 特效治疗药水
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cast [form:1] 巨熊形态
/use 特效治疗石
/use [@player]魂能之遁
/use 特效治疗药水
/cast 巨熊形态
[/code]
这样会同时使用三个物品，请根据实际情况调整。

猫：畏缩。
[/collapse]
[size=130%][b]Key T 饰品/武器[/b][/size]
[collapse=Trinket，所以放T]
[code=lua]
#showtooltip
/use [mod]16;14
[/code]
一阶段也没什么主动饰品，可以把惩戒器编进来
13=上饰品；14=下饰品；16=主手武器
[/collapse]
[size=130%][b]Key G 打断/控制/交易[/b][/size] [color=deeppink]* 10/16更新[/color]
[collapse]
人：缠绕根须/自然之握/交易
[code=lua]
#showtooltip [mod]自然之握;纠缠根须
/cancelform
/target [@mouseover,help,nocombat]
/trade
/cast [mod,outdoors]自然之握; [harm,outdoors]纠缠根须(等级 1)
[/code]

熊：神技不解释。不是工程的可以自由安排。 加了mod和combat条件防止误触。
[code=lua]
#showtooltip 地精工兵炸药
/stopmacro [nomod][nocombat]
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cast [form:1] 巨熊形态
/use 地精工兵炸药
/cast 巨熊形态
[/code]

猫：急奔
[/collapse]
[size=130%][b]Key H 影遁吃喝[/b][/size]
[collapse]
[code=lua]
#showtooltip
/cancelform
/use [mod]嫩狼肉排;魔法晶水
/cast [nomod]影遁
[/code]
默认只喝水，需要食物buff的shift+H，然后再按一次H可以实现隐身吃喝
[/collapse]
[size=130%][b]变身旅行相关[/b][/size]
[collapse]
[b]Key Z 下马，变回人型，混合了影遁[/b]
[code=lua]
#showtooltip
/dismount
/cancelform
/cast [mod:shift]影遁
[/code]

[b]M3 变猫变熊[/b]
(M3是按下鼠标滚轮)
方便变猫版，主要练级用。直接按变猫；shift按变猫急奔；alt按变熊。
[code=lua]
#showtooltips
/dismount
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cancelform
/cast [mod:alt]巨熊形态;[mod:shift][]猎豹形态
/cast [mod:shift]急奔
[/code]

方便变熊版，满级后熊T可以调整成这个：直接按变熊；alt:变猫，shift按变猫急奔；ctrl变猫潜行。
[code=lua]
#showtooltips
/dismount
/cancelaura 兽群领袖
/cancelaura 狩猎突击
/cancelform
/cast [mod]猎豹形态; 巨熊形态
/cast [mod:shift]急奔
/cast [mod:ctrl]潜行
[/code]

骗能量，解控都很好用
[b]可以保留兽群领袖buff[/b]
感谢[@蜡烛大王]的[url=/read.php?tid=18617429]分享[/url]

[b]M5 旅行[/b]
(M5是鼠标前进键)
[code=lua]
#showtooltip
/cancelform
/cast [mod:shift,noswimming]XXXX缰绳; [mod:alt,noswimming]达图尔的变形魔棒; [swimming]水栖形态;旅行形态
[/code]
[/collapse]
[size=130%][b]其他杂项[/b][/size]
[collapse]
[b]乖巧讨水[/b] [color=deeppink]* 10/16更新[/color]
[code=lua]
/run local n,s,l=UnitName("target"),GetItemInfo(8079);if IsModifierKeyDown()then s="愿艾露恩与你同在！" else s=string.format("伟大的法师%s, 请给一点%s喝吧，谢谢！",n,l)end SendChatMessage(s,"whisper",nil,n)
/stopmacro [mod]
/e 正静静地看着%t
[/code]
10/16更新:优化结构，增加感谢语。按mod键表达感谢！更新为魔法晶水

[b]沙雕讨水[/b]
[code=lua]
/run local n=UnitName("target");SendChatMessage(string.format("伟大的法师%s, 请给一点[魔法矿泉水]喝吧，给您跳支舞！",n ),"whisper",nil,n)
/use 达图尔的变形魔棒
/dance
[/code]

[b]OOM[/b]
[code=lua]
#showtooltip
/run local c=string.format("%d", UnitPower("player")/UnitPowerMax("player")*100) SendChatMessage(c.."% 的法力剩余，需要回蓝！", "PARTY",nil, 1)
/oom
[/code]

[b]炉石[/b] [color=deeppink]* 10/16更新[/color]
[code=lua]
#showtooltip
/use [btn:1]炉石; [btn:2]传送：月光林地
[/code]

[b]搜索稀有怪[/b] [color=deeppink]* 10/22更新[/color]
[code=lua]
/cleartarget
/tar 游荡的基尔罗格之眼
/tar 杰德
/cleartarget [dead]
/stopmacro [noexists]
/run if GetRaidTargetIndex("target")~=4 then SetRaidTarget("target",4)end
/p 搜索到>>%t<< 标记为{三角}
[/code]
点评：最近打完美贡品催生了这个宏，然后跟之前的卡杰德整合在一起
[/collapse]
[size=130%][b]独家抢怪/锁人宏[/b][/size]
[collapse=回复过百奖励，全网首发]
[b]简易版[/b]
[code=lua]
/cleartarget
/tar 怪的名字
/cleartarget [dead]
/stopmacro [noexists]
/run if GetRaidTargetIndex("target")~=4 then SetRaidTarget("target",4) end
[/code]
怪的名字可以只输入前几个字，比如'血色'。所有以'血色'开头的怪都可以选到。

[b]进阶版版[/b]
适合有一定wow lua基础的朋友，需要编辑两个宏：
1. 确定目标。仅限非战斗使用。
这里我放置在右侧右边动作栏6号位置，可以根据实际情况修改。动作条的名称请参见[url=/read.php?tid=1858624]《考格威尔(Cogwheel's)宏命令完全指南》[/url]
[code=lua]
/run EditMacro("锁",_,_,format("/click [mod]ElvUI_Bar4Button7\n/stopmacro [mod]\n/cleartarget\n/tar %s\n/cleartarget [dead]\n/stopmacro [noexists]\n/run if GetRaidTargetIndex(\"target\")~=4 then SetRaidTarget(\"target\",4)end",UnitName("target")or ""),1,1)
[/code]
(几经修改，终于挤进255字符)

2. 锁定，名称“锁”。
[code=lua]

[/code]
(是的，你没看错，空的。)

[b]使用方法：[/b]
1. 给2号抢怪宏绑一个快捷键，比如Y。
2. 选定一个目标，按mod+Y。这样你就可以锁定与当前目标一样名字的目标了，恭喜你习得'小德印记'技能[s:ac:上]
3. 按Y锁定目标吧！
4. 可以根据需要在“抢怪宏”的最后加上“/cast 月火术”。这里就不赘述了，懂的自然懂。

凭借这个宏，我曾经在跟一位ms两人在大概3-4个小队的人群中连续抢到赤脊山暗影宝珠的任务怪。
[/collapse]

最后想说的是，宏是个非常个性化的东西。每个人找到自己的习惯就好，所以如果小伙伴有什么需求，欢迎留言。我会尽力帮忙的

=================
9/24 更新：解决了变身丢失兽群领袖光环的问题，增加了Key1的说明
9/26 更新：调整优化了多个宏，具体看帖子内标注
9/28 更新：BUG清单和穿脱装备宏
9/29 更新：解决变猫丢AP问题
9/30 更新：过百奖励锁人宏。调整部分文字错误。
10/16更新：经过几个团本磨合之后更新了几个宏，包括下马，取消拯救等。更好地适应60级需求。