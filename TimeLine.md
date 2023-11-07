## 1.2
2023/8/19<br />朝月三周年生日<br />2023/2/25<br />完全关停pgr<br />2022/10/9<br />第二次更换头像<br />2022/9/1<br />封pgr图片制作
### 1.2.6：2022/8/21
1.积分指令基本完成重构，/lottery （或者/抽奖） 重新开放<br />2.新功能/lotterypic （或者/抽奖统计） 上线，显示抽奖功能上线一年来你的抽奖情况。需要抽奖次数大于10才能用哦~<br />3./b40 /b50可用，从@水鱼那里直接搬过来的，已取得使用授权。<br />8/24<br />/lottery pool (或 /碰运气)已恢复使用。<br />新增批量抽奖 /lottery <2-100> (或 /抽奖 <2-100>) 即可。<br />8/26<br />新增/mute <qq/@> <时长><m/h/d/w><br />m=分钟 h=小时 d=天 w=周<br />9/1<br />pgr查定数寄了，但是貌似可以通过绑定taptapuid直接获得存档
### 1.2.4：2022/5/1
update:pgr数据包括以前缺失的note，均已更新完毕。<br />新增bpm。<br />新增/p b19功能。支持安卓与IOS存档，在[https://s.mushin.top:2096/upload](https://s.mushin.top:2096/upload)上传存档后使用/p init即可查看自己的B19。<br />![](https://cdn.nlark.com/yuque/0/2022/webp/26070419/1660695510688-ea43697b-5640-4aca-b4fb-2a53855763ce.webp#averageHue=%23dcdcdc&clientId=u0bce7f64-88d3-4&from=paste&id=u459b03f1&originHeight=495&originWidth=770&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=u23e258e3-78eb-41d2-a1f1-fdbcbb14f18&title=)
### 1.2.0-extend：2022/2/17
公布别名投稿二维码，包含 cy2与pgr<br />下方二维码包括了实时更新的别名处理状态（不通过的后面会有我的说明）和别名收集表。<br />欢迎各位踊跃投稿。<br />![](https://cdn.nlark.com/yuque/0/2022/jpeg/26070419/1660695538900-708d4600-df49-4664-b55f-0179d403fbfe.jpeg#averageHue=%23939393&clientId=u0bce7f64-88d3-4&from=paste&id=u0822b916&originHeight=430&originWidth=430&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=u48383664-9fdc-467d-80db-3cf3aaacc6c&title=)
### 1.2.0：2022/2/1

- 第一次大版本更新，加入了大量功能

![](https://cdn.nlark.com/yuque/0/2022/webp/26070419/1660695374581-35f0957c-e9b8-4134-b0ce-07af906d01a5.webp#averageHue=%23ede5c5&clientId=u0bce7f64-88d3-4&from=paste&id=u539e7729&originHeight=200&originWidth=204&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=u8dfbba96-b275-41f6-9cce-e5a4b75bfe7&title=)![](https://cdn.nlark.com/yuque/0/2022/webp/26070419/1660695382656-4df2a3e2-87de-4b0b-97f0-f92d17496f3f.webp#averageHue=%23eee7c6&clientId=u0bce7f64-88d3-4&from=paste&id=u48372661&originHeight=207&originWidth=200&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=u0afa2087-b1af-449c-84f3-bca786ffc8a&title=)![](https://cdn.nlark.com/yuque/0/2022/webp/26070419/1660695387713-807fce07-e612-4b09-8564-b2b9d026e818.webp#averageHue=%23f0e9c8&clientId=u0bce7f64-88d3-4&from=paste&id=u4dd24349&originHeight=200&originWidth=302&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=uaa929634-6d50-44f4-8504-a7bee3fb019&title=)<br />补充1：cy2也有别名补充计划<br />补充2：五兆年后面的参数0-3是用来调背景是否透明和字是否彩色用的
## 1.1
### 1.1.18-extend：2021/10/2
1./z a b30新增Max:xxx的显示<br />代表您在不推分情况下的最高ptt，同时也可以代表您的部分真实实力。<br />2.关键词触发加入国庆关键词，@朝月 或者 直接输入 朝月 并在后面跟上国庆快乐 即可触发。<br />3.对朝月入群和加好友的提示词进行一定幅度优化。入群提示词会重复出现，暂未明白原理。
### 1.1.18：2021/9/22
1./cy calc 的优化（已经优化好了一个多月了 之前的版本更新没点出来 这里顺带提一句 增加了数据合法性的检测和对cy1&2的判断<br />2./z arc info <曲名> [难度] 难度可以不填 默认ftr（同样是咕了好久的功能 顺手做掉了<br />3.反馈系统优化 现在如果反馈被回复朝月会直接私聊提醒了（不排除没加朝月好友被吞私聊的情况，有些群可能禁止群友不加好友直接私聊<br />现在使用/fb info会发现已被回复的信息上会有 #已回复 的标志 且回复信息与原信息分离<br />（这里是写给朝月管理协助者：添加了无需登入后台直接进行反馈回复的功能）<br />4.在arc查分时曲名的获取从云端改到了本地，避免高峰时期查分曲名被吞的情况（坏处是新曲的歌名更新变为管理手动更新x<br />卫星：<br />下一个版本一定包含了改写帮助{可能是变成文档/放到网站/变成图片等)和arc制图的50%(即所有曲目数据本地化)和lottery排行至少一项更新收起
### 1.1.17：2021/8/19

- 一周年。第一个生日。

成语接龙： 输入接龙/成语接龙 后面直接跟上你想接的成语 即可<br />废话生成器：输入 生成文章 后面直接跟上你想输入的关键词 即可<br />与朝月聊天功能 在at朝月/直接输入朝月/直接输入朝月酱 后面接上特定关键词 即可触发对应回复（七夕开启 目前决定永久保留
### 1.1.16：2021/8/2

- 第一次放了卫星

1.时效性指令/奖牌 或者 /金牌 开放<br />一群通用一个奖牌数波动提醒<br />/奖牌 指令还在持续更新中……<br />2.积分系统提示词修改 /calc、/z arc系 文字量修改<br />/转账 彻底保证了安全性 避免没at到人 打错qq号却误转账<br />尽最大可能避免转账出错<br />3.删除.welcome p站top50等不常用，过老的指令<br />4.新增 /delete fb <反馈id> 删除一条反馈<br />卫星<br />1.cy12计算分离，以及目前的计算还是会有+-1个小p的误差<br />2.活动-抽奖排行榜<br />3.arc系指令制图<br />以及更多……
### 1.1.15：2021/7/29

- 朝月b站空间开张

0./z sleep <时间 单位小时><br />需要朝月酱有群管理哦~并且 一定要把朝月酱的 接受入群申请的选项关掉！（在qq自带的群管理里操作<br />不带时间自动8小时<br />祝您安梦~<br />1.抽奖池开启！/lottery pool或者/碰运气 进行每日奖池抽奖，每天只有一次哦~超大积分奖等着你！<br />2.每日利息公式更改 阶梯函数计算<br />3.cy12兼容试修 再不行只能拆开来了<br />4.转账一系列对象bug修复 尽可能避免转错人<br />5.pgr所有曲绘均已装机<br />6.所有1.1.12以后的更新和许多动态都会同步到b站的！<br />搜索朝月-Moorning<br />或者 [https://space.bilibili.com/1223349619/dynamic](https://space.bilibili.com/1223349619/dynamic) 来看看
### 1.1.14：2021/7/27
1.添加pgr/arc曲绘（无最近一个版本<br />pgr1.6.11曲目更新<br />2.添加/set welcome 群主可不申请直接使用，其他人需加群申请权限<br />/help welcome 查询欢迎词帮助<br />3.帮助触发的优化<br />4.复读回归!优化，3次即复读，概率50%<br />5.抽奖记录限时开启 每次抽奖都会被记录哦~ 并且每天首次抽奖不花积分！ 榜上有名有额外奖励！<br />榜单8月开启，拭目以待！
### 1.1.12：2021/7/16

- 进行了一次搬家，搬入了另一个服务器

图库扩充了一下 这里感谢图库提供者兼服务器金主Tomorrowgas<br />做了一点点小优化，修了/refort的一个小bug
### 1.1.11：2021/7/4
pgr更新至目前的169数据，指令全部重写<br />修一些美观的东西<br />![](https://cdn.nlark.com/yuque/0/2022/webp/26070419/1660694713198-d91880e1-d8ca-4cb2-bbf8-5559cdb551f2.webp#averageHue=%23e3e1df&clientId=u0bce7f64-88d3-4&from=paste&id=u767832f2&originHeight=640&originWidth=769&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=uc273b39c-2d83-46ce-a22e-3c1e6413099&title=)
### 1.1.10：2021/6/24
1.大幅修改/z a与/z a b30显示 看着会清爽很多<br />并且如上所见 arc系指令中所有的arc均支持直接输入a<br />2./lottery指令修改 奖励更大 来看看谁才是赌狗之王！<br />抽奖语滚动词库增大<br />3./z fortune 或 /fortune或/z f<br />今日人品朝月版（采取小野狼表情包图像<br />虽然其实朝月有内置.jrrp 不过没啥人用<br />想了想重做了一个<br />不满意结果可以使用20积分更换 /refort即可<br />4.一次多图 目前最多3张 使用/colorpic [数量] 即可<br />/colorpic仍可使用<br />5.暂时没法修的bug ：输入arc曲名查分时 <-类似字符无法识别<br />可以直接用英文字母（如o）代替或者干脆别输原名（<br />6./help可以使用简写 /?<br />ps.朝月可提供制定群定时报时服务（0/5/8/12/17/21/23点）需要的请加群问询641534274<br />pps.除了获取权限之外的一切问题除了加群问以外，还支持/feedback <想说的话> 哦！
### 1.1.9：2021/6/16

- 反馈系统上线

1.现在绑定arc账号可以使用id/名称了<br />并且在绑定时就会检测一次账号存在性<br />bug修复：以前从未用过任何查分的arc账号会检测不出来<br />2./z arc alias <曲名>新增 寻找歌曲原名&别名<br />3./luck draw现替换为/lottery并且更新了<br />bug修复：刚好剩10块无法使用<br />4.计算功能/calc修复<br />修改为百度与内置双计算器 可以自选切换<br />指令新增/calc mode 切换计算器<br />5./feedback <反馈>新增 现在可以便捷反馈了<br />6./bmi <身高> <体重> 新增bmi计算<br />7.转账现在支持直接at他人了

- 图是自带计算器的计算功能范围，百度计算请自行尝试

![](https://cdn.nlark.com/yuque/0/2022/webp/26070419/1660694469359-8d0f4c25-48a4-47e0-88aa-82f4726dcfab.webp#averageHue=%23ececec&clientId=u0bce7f64-88d3-4&from=paste&id=uf6257687&originHeight=198&originWidth=598&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=uc93575c2-fbe7-4587-9739-2cc7ff194cb&title=)
### 1.1.8：2021/5/30
1./z arc 3条指令均正常<br />2.银行系指令添加英文指令<br />添加存款排行查询<br />具体请使用/help score查询<br />3.添加/trans b <b站视频网址> 获取视频介绍<br />4.查看排行/转账时允许看见昵称
### 1.1.7：2021/5/9
修复bug一堆<br />迁移bot主体文件 也许……bot崩溃次数会变少？<br />使用转账时可以看见昵称了<br />对部分指令进行重写
### 1.1.6：2020/12/20
修复若干bug
### 1.1.5：2020/11/7

- 更换了头像，这是第一次更换头像

1.由于调用的arc数据是第三方源 其网站有不稳定现象 可能会导致数据延迟(这次的bug貌似是因为第三方源更改了存储方式)<br />2.修复/help指令残缺 b30指令私聊似乎会吞数据 原理不明
### 1.1.4：2020/10/24
1./z arc优化，/help相关指令优化，pgr153定数表更新<br />2.人数大于等于20人群主使用/复读 <on/off>/ghs <on/off>不再需要申请<br />但是未申请权限的群主在使用/ghs 系指令时会被记录下痕迹 所以请合理的使用<br />（也就是说群主使用/复读 系指令时不会有任何限制）<br />3./z arc /z arc bind <id> /z arc b30正式加入使用，arc查分bot+1<br />4.积分系统微调
### 1.1.2：2020/10/2

- 开始公布版本号
- 发出第一个兑换码

/colorpic 随机图片 国庆节内5积分/次 需要群对应开关为on<br />/<trans/translate> av <bv号> bv转av<br />/<calc/calculate> <计算式> 计算<br />/help network ping系指令（暂时）<br />/转账 <qq号> <数额><br />调整：<br />签到获得积分量及利息获得量<br />预实装：/z arc（已实装部分）
### 1.1.0：2020/9/1
公开发布使用。
## beta：2020/8/19
朝月出生。实装5大模块功能。开始内测。
