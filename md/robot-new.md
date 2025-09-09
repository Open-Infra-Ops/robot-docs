# 机器人版本

## 仓库 # 分支 # sha

|             仓库              |      分支       |   SHA    |
| :---------------------------: | :-------------: | :------: |
| robot-universal-hook-delivery |   develop-lts   | a0c6fb9e |
|     robot-hook-dispatcher     |   develop-lts   | 91526e85 |
|    robot-universal-access     |   develop-lts   | 6dc55260 |
|    robot-universal-welcome    |   develop-lts   | 0ff37d8d |
|      robot-universal-cla      |   develop-lts   | 1da7e42d |
|    robot-universal-review     | develop-lts-tmp | eebc4443 |
|     robot-universal-label     |   develop-lts   | 164e1dc7 |
|   robot-universal-associate   |   develop-lts   | 4a35199b |
|    robot-universal-assign     |   develop-lts   | 3eaa0fb0 |
|   robot-universal-lifecycle   |   develop-lts   | 92f6ccec |
|     robot-universal-cache     |   develop-lts   | ac001305 |
| robot-universal-repo-watcher  |   develop-lts   |    -     |




## openGauss # test # prod
## <font color=green>✔</font> # <font color=red>✖</font>

------



## Welcome机器人

### 事件输入

- 社区贡献者/维护者在 **社区仓库A 新建Issue**
- 社区贡献者在 **社区仓库A 新建PR**

### 规则

- 社区角色
  - **SIG1**（管理仓库A）的 **maintainer**
  - 仓库A的 **committer**

### 功能配置

- 评论模板
  - 基于角色

### 功能输出

- Issue/PR 评论
- Issue/PR 标签

![](D:\projects\github\Open-Infra-Ops\robot-docs\images\welcome-comment.png)



------




## CLA机器人

### 事件输入

- 社区贡献者在 **社区仓库A 新建PR1**
- 社区贡献者对 **社区仓库A PR1的代码进行再次提交或更新**
- 检查 **社区仓库A PR1的CLA状态**
  - 任何人可以评论 **<font color=red>/check-cla</font>** 
- 取消 **社区仓库A PR1的CLA已签署的状态**
  - 仓库A的管理者（SIG组成员）可以评论 **<font color=red>/cla cancel</font>** 

### 功能输出

- PR评论

  - CLA签署 **通过** 的评论

  - CLA签署 **未通过** 的评论

- PR标签
  - CLA签署 **通过** 的标签： **<font color=green>社区-cla/yes</font>**
  - CLA签署 **未通过** 的标签： **<font color=red>社区-cla/no</font>**


![](D:\projects\github\Open-Infra-Ops\robot-docs\images\cla-no.png)

![](D:\projects\github\Open-Infra-Ops\robot-docs\images\cla-old.png)

![](D:\projects\github\Open-Infra-Ops\robot-docs\images\cla-yes.png)

![](D:\projects\github\Open-Infra-Ops\robot-docs\images\cla-cmd.png)



------



## Review 机器人

### 事件输入

- 社区仓库A 新建PR1 的**标签更新**

- 检查PR1 是否符合合入条件

  - 任何人可以评论 **<font color=red>/check-pr</font>** 

### 功能配置

- 合入方法，先设置个默认，按标签匹配
- 合入量化的指标，只看标签
  - 标签名称，可以一致，也可以前缀匹配
  - 标签数量
  - 合规标签操作人（添加/删除）
  - 分为白名单和黑名单

### 功能输出

- 未合入时，评论提示

  ![](D:\projects\github\Open-Infra-Ops\robot-docs\images\review-block.png)



------



## Label 机器人

### 事件输入

- 社区贡献者在 **社区仓库A 新建PR1**
- 社区贡献者对 **社区仓库A PR1的代码进行再次提交或更新**

- 

