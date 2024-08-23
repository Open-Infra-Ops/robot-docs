## 机器人
### 社区-ci-bot
- 为一个社区的 Issue 提供分配责任人、标签添加、状态变更等功能操作
- 为一个社区的 PR 提供 review引导、标签添加、代码/License检查、PR合入、消息通知、过期清理等功能操作
### 社区-sync-bot
- 同步一个 PR 到其它分支

## 机器人的源码仓库
- 源码都在 https://github.com/opensourceways/ 上

### 公共机器人
| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-access | master / 1 | 接收平台的 webhook<br>分发请求给业务机器人或其它服务 | Gitee 中多个社区使用 | 当前部署了多个实例 |
| robot-gitee-hook-delivery | master / 4 | 收到的 webhook 放入 kafka | 开发完，未上线 | 部署了未使用 | 
| robot-hook-dispatcher | main / 1 | 从 kafka 消费信息，并向下分发给 access | 开发完，未上线 | 部署了未使用 | 
| repo-owners-cache | master / 1 |  | | | 
| sync-repository-file | main / 1 |  | | | 
| repo-file-cache | master / 1 |  | | | 
| sync-file-server | master / 1 |  | | | 

### ascend 机器人
| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-approve | master / 1 | 同意PR合入，添加 approved 标签 | | | 
| robot-gitee-assign | master / 1 | PR或Issue评论，执行分配/取消审查人、协作者 | | | 
| robot-gitee-checkpr | master / 1 | 检查 PR 是否可以合入，满足条件自动合入 | | | 
| robot-gitee-cla | master / 2 | 检查提交PR的用户是否已经签署了对应社区的CLA | | | 
| robot-gitee-label | master / 1 | 添加和移除issue与PullRequest标签 | | | 
| robot-gitee-lgtm | ascend / 2 | PR 审查通过，添加 lgtm 标签 | | | 
| robot-gitee-review-trigger | lr_ascend / 4 | 以评论的方式给PR作者进行提示，引导完成review过程，并给PR打上对应的标签 | | | 
| robot-gitee-tide | main / 2 | 检查PR是否已经具备指定的标签，如果是则自动合入PR<br>robot-review-trigger配合使用 | | | 

### mindspore 机器人
| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-assign | master / 1 | PR或Issue评论，执行分配/取消审查人、协作者 | | | 
| robot-gitee-checkpr | master / 1 | 检查 PR 是否可以合入，满足条件自动合入 | | | 
| robot-gitee-cla | master / 2 | 检查提交PR的用户是否已经签署了对应社区的CLA | | | 
| robot-gitee-label | master / 1 | 添加和移除issue与PR标签 | | |
| robot-gitee-lifecycle | master / 1 | 关闭或重新打开一个PR或者Issue | | | 
| robot-gitee-review-trigger | lr_ascend / 4 | 以评论的方式给PR作者进行提示，引导完成review过程，并给PR打上对应的标签 | | | 
| robot-gitee-tide | main / 2 | 检查PR是否已经具备指定的标签，如果是则自动合入PR<br>robot-review-trigger配合使用 | | | 
| robot-gitee-scavenger | master / 1 | 清理长期未被合入的PR | | | 
| issue_state_monitor | main / 2 |  | | | 

### openeuler 机器人
| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-assign-issue | master / 1 |  | | |
| robot-gitee-cla | openeuler / 2 | 检查提交PR的用户是否已经签署了对应社区的CLA | | |
| robot-gitee-label | master / 1 | 添加和移除issue与PR标签 | | |
| robot-gitee-lifecycle | master / 1 | 关闭或重新打开一个PR或者Issue | | |
| robot-gitee-openeuler-review | master / 3 |  | | |
| robot-gitee-openeuler-welcome | master / 2 |  | | |
| robot-gitee-synchronizer | master / 1 |  | | |
| robot-gitee-tech4dx-label | master / 1 |  | | |
| robot-gitee-repo-watcher | master / 5 |  | | |
| robot-gitee-cve-issue-suspending-check | main / 2 |  | | |

### opengauss 机器人
| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-assign-issue | master / 1 |  | | |
| robot-gitee-associate | master / 1 |  | | |
| robot-gitee-cla | openeuler / 2 | 检查提交PR的用户是否已经签署了对应社区的CLA | | |
| robot-gitee-label | master / 1 | 添加和移除issue与PR标签 | | |
| robot-gitee-lifecycle | master / 1 | 关闭或重新打开一个PR或者Issue | | |
| robot-gitee-opengauss-review | master / 3 |  | | |
| robot-gitee-opengauss-sigguide | main / 1 |  | | |
| robot-gitee-repo-watcher | master / 5 |  | | |
| robot-gitee-welcome | master / 1 |  | | |

### openlookeng 机器人
| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-approve | master / 1 | 同意PR合入，添加 approved 标签 | | | 
| robot-gitee-assign | master / 1 | PR或Issue评论，执行分配/取消审查人、协作者 | | | 
| robot-gitee-associate | master / 1 |  | | | 
| robot-gitee-checkpr | master / 1 | 检查 PR 是否可以合入，满足条件自动合入 | | | 
| robot-gitee-cla | master / 2 | 检查提交PR的用户是否已经签署了对应社区的CLA | | | 
| robot-gitee-label | master / 1 | 添加和移除issue与PullRequest标签 | | | 
| robot-gitee-lgtm | ascend / 2 | PR 审查通过，添加 lgtm 标签 | | | 
| robot-gitee-sweepstakes | master / 1 |  | | | 
| robot-gitee-synchronizer | master / 1 | | | | 


### 当前机器人架构图
![](./images/robot-curr.png)


### openeuler-ci-bot
