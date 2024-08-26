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
| robot-gitee-access | master / 1 | 接收平台的 webhook<br>分发请求给业务机器人或其它服务 | Gitee 中多个社区线上共用 | 当前部署了多个实例 |
| robot-gitee-hook-delivery | master / 4 | 收到的 webhook 放入 kafka | 开发完，未上线 | 部署了未使用，社区别使用 | 
| robot-hook-dispatcher | main / 1 | 从 kafka 消费信息，并向下分发给 access | 开发完，未上线 | 部署了未使用，社区别使用 | 
| repo-owners-cache | master / 1 | 提供 rpc client 给业务机器人使用，rpc server 调用 repo-file-cache 获取数据缓存起来 | 线上使用，社区的 OWNERS 文件 | 社区共用 | 
| sync-repository-file | main / 1 | 包含两个服务 1. 一个定时任务，从 Gitee 上的社区仓库中获取文件，包装成消息发给 kafka，触发使用 k8s cronjob 2. 一个 server 订阅 kafka 拉取消息，把文件信息 http 发给 repo-file-cache，存储在 MongoDB 中  | 线上使用 | 社区共用，部署了多个 trigger，一个 server | 
| repo-file-cache | master / 1 | 文件保存、获取、删除到MongoDB | 线上使用，社区的sig-info.yaml文件 | 社区共用，部署了一个实例 | 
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
| robot-gitee-review-trigger | mindspore / 4 | 以评论的方式给PR作者进行提示，引导完成review过程，并给PR打上对应的标签 | | | 
| robot-gitee-tide | main / 2 | 检查PR是否已经具备指定的标签，如果是则自动合入PR<br>robot-review-trigger配合使用 | | | 
| robot-gitee-scavenger | master / 1 | 清理长期未被合入的PR | | | 
| issue_state_monitor | main / 2 |  | | | 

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

### openeuler 机器人
- 服务于 Gitee 上的 openeuler 和 src-openeuler

| 代码仓 | 分支/分支数 | 功能 | 现状 | 备注 | 
| ------------ | ------------ | ------------ | ------------ | ------------ |
| robot-gitee-assign-issue | master / 1 | 为Issue分配或取消一个负责人 | 线上使用中 | |
| robot-gitee-cla | openeuler / 2 | 1. 新建PR时，如果未签署CLA，或添加CLA_NO标签，并且添加带CLA链接的评论<br>2. 签完CLA后，以命令行/check-cla去评论PR，会删除CLA_NO标签，添加CLA_YES标签，删除未签署CLA的评论，添加签署完成的评论<br>3. 命令行/cla cancel去评论PR，删除CLA_YES标签 | 线上使用中 | |
| robot-gitee-label | master / 1 | 1. 根据评论内容，增删PR、Issue标签<br>2. 检测PR的代码更新事件，增加代码阈值的标签和删除某些标签，并添加PR评论 | 线上使用中 | |
| robot-gitee-lifecycle | master / 1 | 关闭或重新打开一个PR或者Issue | 线上使用中 | |
| robot-gitee-openeuler-review | master / 3 | 1. PR代码有更新时，重置PR的审核状态、检查审核人、重跑测试用例、检查PR是否有冲突、检查PR代码中是否冻结的文件列表 <br>2. /check-pr评论PR时，先根据代码平台的输入检查PR是否可合入，再检查标签是否符合配置的合入条件，符合时自动合入 | 线上使用中 | |
| robot-gitee-openeuler-welcome | master / 2 | 1. 新建PR或Issue时，自动添加欢迎的评论<br>2. 可以指派maintainer审查PR或Issue<br>3. 添加Sig标签<br>4. 添加newcomer标签 | 线上使用中 | 通过 |
| robot-gitee-synchronizer | master / 1 | 同步Gitee上的Issue到Github上 | 线上未使用| |
| robot-gitee-tech4dx-label | master / 1 | 搜索并解析Issue标题中的关键词，存在通过配置文件添加对应的标签 | 线上使用中 | |
| robot-gitee-repo-watcher | master / 5 | 定时检测community下的sig信息与组织下的仓库的映射，缺失的话，建仓库 | 线上使用中，openeuler 和 src-openeuler 各一个 | |
| robot-gitee-cve-issue-suspending-check | main / 2 | 检查【CVE和安全问题】类型的Issue状态更改，在评论中记录状态更改的原因 | 线上只有src-openeuler使用中 | |
| robot-openeuler-ci-tools | main / 2 | 1. 以PR评论表格的方式给提交者、审视者、审核者展示通用的PR规则<br>2. 对特殊的仓库，例如维护SIG信息的仓库，会补充特殊的PR规则 | 线上只有 openeuler/community 和 src-openeuler/opendmarc 在使用 | |

### 当前 openEuler 机器人架构图
```mermaid
graph TD
  gitee["Gitee"]
  access("access")
  robot-A["门禁"]
  robot-B["业务机器人A"]
  robot-C["业务机器人C"]
  robot-D["各种机器人"]
  gitee-api["业务处理结果异步http发给Gitee"]

  gitee --> |webhook|access
  gitee --> |webhook|robot-A --> gitee-api
  access --> |"async http"|robot-B & robot-C & robot-D --> gitee-api

```

### 机器人配置文件
- 在 Gitee 运行的社区的机器人配置文件都在 https://github.com/opensourceways/infra-mindspore 上



