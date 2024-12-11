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
- 机器人会监听 评论`/cla cancel` 事件，此事件可以删除CLA_YES标签，并不会删除CLA_NO标签
  - CLA_YES标签存在，作者、仓库管理员、Sig成员有此权限去删除CLA_YES标签，其他人无权限删除CLA_YES标签


### label
- 该机器人监听新建PR、PR代码更新、PR评论、Issue评论事件，给PR或Issue添加或去除标签
- 新建PR或PR代码更新时，如果PR的提交履历超过阈值，如阈值默认值为1，当前PR提交履历为2次，机器人会给PR添加`stat/needs-squash`标签
- PR代码更新时，如果PR的标签中已经包含`lgtm`、`ci_successful`等需要删除的标签，机器人会删除他们，并添加一条因为PR代码更新而删除这些标签的评论
- 机器人会监听Issue评论和PR评论事件，当评论的内容匹配下面的内容时，会添加或删除标签
  - `/kind **`，例如 `/kind bug` 添加 `kind/bug`标签，`**`可接受大小写字母、数字、中划线、下划线，对于下面的`**`规则通用
  - `/remove-kind **`，例如 `/remove-kind bug` 删除 `kind/bug`标签
  - `/priority **`，例如 `/priority high` 添加 `priority/high`标签
  - `/remove-priority **`，例如 `/remove-priority high` 删除 `priority/high`标签
  - `/sig **`，例如 `/sig AI` 添加 `sig/AI`标签
  - `/remove-sig **`，例如 `/remove-sig AI` 删除 `sig/AI`标签
  - 对于上述标签，仓库管理员、Sig成员可以直接添加，其他人使用评论添加标签，如`sig/AI`时，仓库中必须存在此标签，否则添加不上，并且机器人会添加一条因为标签不存在，所以添加不上的评论
### review
  - 该机器人监听评论内容里的特定指令进行PR合入检查、PR合入事件
  - 评论 `/lgtm`，为一个Pull Request添加lgtm标签，这个标签将用于Pull Request合入判断。仓库管理员、Sig成员有此权限。
  - 评论 `/lgtm cancel`，为一个Pull Request删除lgtm标签。作者、仓库管理员、Sig成员有此权限
  - 评论 `/approve [cancel]`，为一个Pull Request添加或者删除approved标签，这个标签将用于Pull Request合入判断。这个仓库的协作者有此权限
  - 评论 `/check-pr`，检测当前PR的标签是否满足条件，如果满足即合入PR。任何人都能在一个Pull Request上触发这种命令
  - 评论 `/rebase [cancel]`，以rebase的方式合入一个Pull Request。作者、仓库管理员、Sig成员有此权限
  - 评论 `/squash [cancel]`，以squash的方式合入一个Pull Request。作者、仓库管理员、Sig成员有此权限
  - 配置项提供了PR lgtm标签的个数设置，当该配置项大于1时，lgtm标签的内容以lgtm-user组成
  - 当PR有新的commit提交和pr重新打开时我们将会移除已存在的lgtm标签
  - PR合入
    - 自动合入：自动检测PR合入的条件，满足合入条件即自动合入
    - 手动检查触发合入：使用**/check-pr**指令可以触发机器人检查PR当前的合入条件，不满足合入条件时给与相应提示，否则PR合入
    - 合入时会检查标签的合理性，只能由机器人进行添加对应必要的标签，如lgtm、approved等
