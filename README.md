# Telegram 全能机器人 · 客服、群记账与频道运营怎么分工

**简体中文** · [English](languages/en.md) · [العربية](languages/ar.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [हिन्दी](languages/hi.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Português](languages/pt.md) · [Русский](languages/ru.md) · [ไทย](languages/th.md) · [Türkçe](languages/tr.md) · [Tiếng Việt](languages/vi.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md)

将客户服务、团队记账、免费抽奖、频道与运营工具集中在一个机器人中，通过 Telegram 和专属 Web 工作台管理日常业务；各模块按实际启用状态与成员权限使用。

[产品官网](https://krgbot.com/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=support_zh-CN) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [机器人总目录](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.md)

**怎样让同事接手咨询？** [在线查看客服分工与权限](https://krgbot.com/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_field_guide&utm_content=all-in-one#support-routing) · [下载速查手册，见第 4 页](https://github.com/mbotj/krgbot-telegram-bot-guides/releases/download/quickstart-zh-v1.0/KRG-BOT-Telegram-Quickstart-ZH.pdf)

[复制客服回复、跨班交接单和频道维护通知](https://github.com/mbotj/krgbot-telegram-group-templates/blob/main/team.md)

## 管理员登录后找不到工作模块

1. 所有者私聊机器人发送 `/admin`，先看当前实例是否已经启用需要的模块。
2. 按岗位核对授权范围。客服只需处理咨询时，先确认收件箱权限。频道编辑还要核对绑定的目标频道。
3. 让成员重新打开工作台，检查需要的菜单。频道只演练到预览，避免把测试内容发给订阅者。

## 客服和记账人员怎样分工？

1. 在测试实例中给两位成员分别授予客服接待和记账所需的权限。
2. 让客服在收件箱回复一条测试咨询，让记账人员打开获授权的群账本。
3. 各自重新登录，核对只可查看和操作获授权的业务。看不到模块时，先核对模块开关和个人授权。

[查看首次配置和排查步骤](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/guides/telegram-all-in-one-bot.md)

## 全能机器人客服交班前要核对什么？

交班人标出最后一条已答复消息、客户仍在等的事项和下次跟进时间。接班人用自己的授权账号打开对应会话，确认能看到记录后再接手。不要把管理密钥写进排班表。

[给客服开通接待权限](https://krgbot.com/bots/support/guide#support-routing) · [查找对应会话](https://krgbot.com/bots/support/guide#support-conversations) · [下载全能客服排班表](https://github.com/mbotj/krg-bot-support-roster)

## 功能介绍

- 客户私聊接待：接收客户发来的咨询，在关联客服群或网页收件箱跟进与回复。
- 两种客服群模式：支持普通群引用回复及固定话题会话，按业务选择接待方式。
- 网页客服工作台：集中查看会话与消息，配合快捷回复和客服工作流处理咨询。
- 启动消息与公告：配置用户进入机器人时看到的内容，以及文字、媒体和按钮消息。
- 团队记账：管理账本与成员授权，记录账目并按权限审核；账本记录不执行实际转账。
- 记账报表与导出：查询账目明细、查看统计报表并导出记录，便于日常核对。
- 免费抽奖活动：创建和管理抽奖、查看参与情况及开奖结果，按活动规则开展互动。
- 频道管理：管理已接入的频道及相关配置，频道内容可预览后发布并查看投递情况。
- 素材与效率工具：集中管理素材、消息草稿与运营工作流，供日常客服和内容管理使用。
- 团队权限与操作记录：为成员分配模块权限、查看操作记录，并管理各自的登录安全。
- Telegram 与 Web 协作：在同一机器人实例内共用业务数据与设置；不同实例的权限和数据分别管理。
- 按需启用模块：根据实际业务开启客服、记账、抽奖或频道运营功能，不要求一次配置所有模块。

## 操作指南

### 1. 日常业务操作

绑定客服群并保存群 ID、接待模式及内部前缀，检查连接与权限。话题模式需开启群话题及管理话题权限。在正确客户通知、客户话题或网页会话回复；内部讨论以已配置前缀开头，例如 //。

### 2. 消息与设置

快捷回复、回执、离线消息与排班先预览，逐项确认后保存。核对时区、星期和人员；未配置排班时人工分配，离线回复每客户每天一次。频道帖子与免费抽奖须核对目标、预览并主动发布，保存草稿不会自动发送。

### 3. 核对与权限

选择正确账本并授权成员，记账后按审核规则处理，再核对报表及导出。记账不执行转账或增加套餐余额。看不到模块时检查账号、实例与授权。开奖前检查结束时间及记录；重抽或取消需填写原因。

## 常见问题

### 客户消息在哪里回复？

可在普通客服群引用客户消息回复、在对应客户的固定话题回复，或使用网页收件箱；内部讨论使用已配置的内部消息前缀。

### 客服设置保存后没有变化怎么办？

先完成内容预览、逐项确认和确认保存，再重新读取设置。若提示版本冲突，先保留待修改内容，重新加载最新设置后修改；结果不明时先核对原操作记录。

### 频道帖子或抽奖创建后会自动发布吗？

草稿保存不等于发布。核对目标群组或频道、内容与权限后完成预览和发布，定时还需核对页面时区；以实际投递记录为准。

### 成员看不到模块怎么办？

核对登录账号和当前实例，由所有者检查模块授权。后台角色不代替 Telegram 群或频道管理权限，请勿共用所有者凭据。
