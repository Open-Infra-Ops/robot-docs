### welcome
- welcome 机器人在用户创建issue 或 pull request的时候会添加如下提示语：
  > Welcome
  > Hey ** , Welcome to ** Community.
  > This project in ** Community are maintained by **[ , and its committers: ** ].
  > That means the developers can comment below every pull request or issue to trigger Bot Commands.
  > Please follow instructions at Here to find the details.
- 如果 Issue 或 PR 对应的仓库属于某个Sig组，会打上所属sig组标签：sig/**
- 如果 Issue 或 PR 对应的仓库属于某个Sig组，上面提到的评论中的 maintainers 和 committers 来自于 Sig 中。如果找不到对应的Sig组，maintainers 取值是仓库的管理者

### Sig 组
- 正式 https://gitcode.com/openUBMC-test/community/tree/main/sigs
- test组织 https://gitcode.com/openUBMC/community/tree/main/sigs

### lifecycle
- 该机器人监听评论内容里的特定指令关闭一个Pull Request或者Issue，重新打开Issue。
  - 评论 `/close`，用来关闭一个Pull Request或者Issue。作者、仓库管理员、Sig成员有此权限
  - 评论 `/reopen`，用来重新打开一个Issue。作者、仓库管理员、Sig成员有此权限
- 如果评论者无权限，机器人会反馈一条无权限的评论
- 在关闭一个Issue时，如果配置了Issue必须关联PR才能关闭时，若Issue没有关联PR，此时使用`/close`不能关闭Issue，并且机器人会给出需要关联PR的反馈

### CLA
- CLA，全称 Contributor License Agreement（贡献者许可协议），该协议授予著作权和专利许可给拥有该软件知识产权的公司或组织，可在今后避免诸多的法律纠纷
- 该协议以社区为单位进行签署，只需签署一次，之后对该贡献者在该社区的所有PR提交都生效
- CLA机器人检查提交PR的用户是否已经签署了对应社区的CLA，已签署CLA是PR合入的必要条件
  - CLA是通过用户的邮箱签署的，签署的邮箱必须和代码平台上提交PR的贡献者的邮箱一致
  - CLA机器人检测的CLA签署状态是以PR为单位的，签署状态呈现于PR的标签上：`社区名-cla/yes` 为签署通过，`社区名-cla/no` 为签署未通过
  - 如果PR有多个作者贡献代码，只要有一人未签署CLA，及整个PR即为CLA签署未通过
- 机器人会监听 新建PR 和 评论`/check-cla` 事件，两者都可以触发检测CLA签署状态
  - 如果未签署CLA，机器人会给PR添加CLA_NO标签，并且添加带CLA签署链接跟指导的评论
  - 如果签署CLA通过的话，机器人会给PR添加PR的作者都签完CLA的评论
  - 如果当前PR处于CLA_NO时，完成签署CLA后，需要评论`/check-cla`用来重新触发CLA检查，会删除CLA_NO标签，添加CLA_YES标签，删除未签署CLA的评论，添加签署完成的评论
  - 评论`/check-cla`，任何人都有权限触发CLA检查
- 机器人会监听 评论`/cla cancel` 事件，此事件可以删除CLA_YES标签
  - 作者、仓库管理员、Sig成员有此权限去删除CLA_YES标签
