

### welcome 所需平台 API 
- welcome 机器人在用户创建issue 或 pull request的时候会添加如下提示语：
  > Welcome
    Hey ** , Welcome to ** Community.
    This project in ** Community are maintained by **[ , and its committers: ** ].
    That means the developers can comment below every pull request or issue to trigger Bot Commands.
    Please follow instructions at Here to find the details.
- 如果 Issue 或 PR 对应的仓库属于某个Sig组，会打上所属sig组标签：sig/**
- 如果 Issue 或 PR 对应的仓库属于某个Sig组，上面提到的评论中的 maintainers 和 committers 来自于 Sig 中。如果找不到对应的Sig组，maintainers 取值是仓库的管理者

1. 新建PR时，如果未签署CLA，或添加CLA_NO标签，并且添加带CLA链接的评论
2. 签完CLA后，以命令行/check-cla去评论PR，会删除CLA_NO标签，添加CLA_YES标签，删除未签署CLA的评论，添加签署完成的评论
3. 命令行/cla cancel去评论PR，删除CLA_YES标签
