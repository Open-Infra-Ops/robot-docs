1. robot-universal-access
   
       http服务；接受并检查请求; 分发（http）请求

2. robot-universal-hook-delivery
   
       http 服务，接收请求并将请求发布至kafka

3. robot-hook-dispatcher
   
        http服务，从kafka获取消息，发送请求（http）至acess机器人

4. robot-universal-cache

5. robot-universal-welcome
   
   ```
   无命令
   1. 给pr或者issue添加sig组标签
   2. 通过评论输出指导文档
   ```

6. robot-universal-assign
   
       只针对issue，给issue指定/取消责任人， 需要配置文件打开开关
       1. 一个issue只能指定一个责任人
       2. 该责任人只能是组织成员

| CMD           | Object | Example                                 | Description                          | Who can use                                                                                                                                                                                                |
|:-------------:| ------ |:--------------------------------------- |:------------------------------------:| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| /assign @**   | issue  | /assign <br> /assign @opengauss-bot     | Assigns an assignee to an Issue.     | Anyone can use this command on an Issue, but the target user must be a member of the org that owns the repository. If no target user is specified, that means this Issue will be assigned to yourself.     |
| /unassign @** | issue  | /unassign  <br>/unassign @opengauss-bot | UnAssigns an assignee from an Issue. | Anyone can use this command on an Issue, but the target user must be a member of the org that owns the repository. If no target user is specified, that means this Issue will be unassigned from yourself. |

7. robot-universal-associate
   
       需要将仓库加到配置文件中
       针对issue， 需要开启里程碑检查:
       1. 创建issue事件， 打上"needs-milestone"标签
       2. 评论事件删除"needs-milestone"标签
       针对pr, 需要开启issue检查：
       1. 创建pr事件，根据配置打上"needs-issue"标签
       2. PR更新（标题、描述）事件，根据配置去除"needs-issue"标签 --> gitcode pr可以
       通过评论关联issue
       3. 评论事件增删"needs-issue"标签

| CMD              | Object | Example          | Description                                                                                                   | Who Can use |
|:----------------:|:------:|:----------------:|:-------------------------------------------------------------------------------------------------------------:| ----------- |
| /check-milestone | issue  | /check-milestone | Check issue has related mileston. if related, add "needs-milestone" label to it; else,  rm this label from it | Anyone      |
| /check-issue     | pr     | /check-issue     | check pr has related issue. if related, rm “needs-issue” label from this pr, else add it.                     | Anyone      |

8. robot-universal-cla
   
       1. pr创建或者更新事件，增删cla标签
       2. 评论事件增删cla标签

| CMD         | Object | Example     | Description                                                                  | Who can use               |
|:-----------:|:------:| ----------- | ---------------------------------------------------------------------------- | ------------------------- |
| /check-cla  | pr     | /check-cla  | Check if all commits authors sign CLA. Add cla-yes to pr if true else cla-no | Anyone                    |
| /cla cancel | pr     | /cla cancel | Cancel cla-no label                                                          | Sig members or Repo admin |

9. robot-universal-label
   
       针对pr:
       1. pr创建或者更新事件：判断打上"stat/needs-squash"标签
       2. pr更新事件：清除PR与配置文件交集的标签
       3. pr评论事件：新增|删除 标签
       针对issue:
       issue评论事件：新增|删除 标签

| CMD                | Object   | Example                               | Description                                                                     | Who can use |
| ------------------ | -------- | ------------------------------------- | ------------------------------------------------------------------------------- | ----------- |
| /[remove-]sig      | pr、issue | /sig sqlengine  /remove-sig sqlengine | add or rm sig label                                                             | Anyone      |
| /[remove-]kind     | pr、issue | /kind bug /remove-kind bug            | Applies or removes a kind label from one of the recognized types of labels.     | Anyone      |
| /[remove-]priority | pr、issue | /priority high /remove-priority high  | Applies or removes a priority label from one of the recognized types of labels. | Anyone      |

10. robot-universal-lifecycle
    
    ```
    针对pr: 评论事件关闭pr
     针对issue: 评论事件打开或者关闭pr
    ```

| CMD     | Object   | Example | Description                        | Who can use                                  |
| ------- | -------- | ------- | ---------------------------------- | -------------------------------------------- |
| /reopen | issue    | /reopen | Reopens an Issue.                  | Authors and collaborators on the repository. |
| /close  | pr、issue | /close  | Closes a Pull Request or an Issue. | Authors and collaborators on the repository. |

11. robot-universal-review
    
    ```
    仅针对pr,
    1. PR重新打开或者代码更新事件： 清理 lgtm 和 approved 标签
    2. 标签更新事件：判断能否满足合入，满足则合并pr
    3. 评论事件
    ```

| CMD             | Object | Example        | Description                                                                                                      | Who can use                                |
|:---------------:|:------:| -------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| /rebase         | pr     | /rebase        | Add  label “merge/rebase” to pr if the pr don't have label “merge/squash”, and this pr will merge by rebase way. | Sig members or Repo admin                  |
| /rebase cancel  | pr     | /rebase cancel | Remove label “merge/rebase” from pr                                                                              | Sig members or Repo admin                  |
| /squash         | pr     | /squash        | Add  label “merge/squash” to pr if the pr don't have label “merge/rebase”, and this pr will merge by rebase way. | Sig members or Repo admin                  |
| /squash cancel  | pr     | /squash cancel | Remove label “merge/squash” from pr                                                                              | Sig members or Repo admin                  |
| /lgtm           | pr     | /lgtm          | add /lgtm label                                                                                                  | Sig members or Repo admin except PR author |
| /lgtm cancel    | pr     | /lgtm cancel   | Remove /lgtm label                                                                                               | PR authors 、Sig members or Repo admin      |
| /approve        | pr     | /approve       | add /approve label                                                                                               | Sig members or Repo admin                  |
| /approve cancel | pr     | /approve       | Remove /approve label                                                                                            | Sig members or Repo admin                  |
| /check-pr       | pr     | /check-pr      | check pr could merge, if can, merge it else comment tips                                                         | Anyone                                     |

12. robot-universal-repo-watcher
    
    ```
    定时任务， 定时扫描sig仓，创建/删除 代码仓和分支
    ```

13. robot-gitee-branch-keeper
    
    ```
    针对pr
    增加branch-keeper角色,并需要版本经理审视代码
    ```
    
    | CMD    | Object | Example | Description                                                                                   | Who can use   |
    | ------ | ------ | ------- | --------------------------------------------------------------------------------------------- | ------------- |
    | /merge | pr     | /merge  | add branch-keeper role. PR can be merge only after branch keeper review and comment "/merge". | branch keeper |
    
    
    
    
