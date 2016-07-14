# 微信聊天机器人

标签（空格分隔）： 聊天机器人 微信 wechatRobot

---

### 声明
> * 本文思路来源[Web微信与基于Node的微信机器人实现](http://reverland.org/javascript/2016/01/15/webchat-user-bot/#协议分析)
> * 在测试过程中的注释代码并未删除
> * 在开发的过程中，我的微信号在web端已经不能使用了。尚不清楚是由于刷的太多还是将信息都发给微信手机助手被封的……
> * 请善待自己的微信号！
> * 任何人请自行创建分支或于public分支上进行代码改动
> * 对于程序结构上的问题与建议，我将感激不尽


###简介
&emsp;&emsp;目前微信wechatBot.class实现的功能是与微信的信息交互。后期可能接入小黄鸡等机器人以及保存撤回记录（或者将特定群的撤回消息原样发回）。wxAdapt可能因为功能修改做出较大的结构改动。
index文件目前主要负责程序的启动
adapt负责与底层数据文件交互数据并实现功能
wechatBot负责与微信进行交互


###问题 [Todo

- [ ] 登录过程会出现各种错误
- [ ] 根据username获取普通用户与群名称会有时候出现失败
- [ ] wxAdapt可能根据后续功能的变动做出较大的改动 

### 参考文档
> * [Web 微信与基于Node的微信机器人实现](http://reverland.org/javascript/2016/01/15/webchat-user-bot/#协议分析)
> * [python版本的实现](https://github.com/lyyyuna/wechat_robot)
> * [nodejs版本的实现](https://github.com/HalfdogStudio/wechat-user-bot)

###函数说明

目前的函数应该还不需要做出特别说明，详情请参与文档或自行测试。








