## openUMBC 机器人
- 使用平台 GitCode
- 所需**机器人**提供的功能

| 机器人  | 功能  |
| ------------ | ------------ |
| welcome  |  1. 新建PR或Issue时，自动添加欢迎的评论<br>2. 可以指派maintainer审查PR或Issue<br>3. 添加Sig标签 |
| label  | 1. 根据评论内容，增删PR、Issue标签<br>2. 检测PR的代码更新事件，增加代码阈值的标签和删除某些标签，并添加PR评论  |
| cla  | 1. 新建PR时，如果未签署CLA，或添加CLA_NO标签，并且添加带CLA链接的评论<br>2. 签完CLA后，以命令行/check-cla去评论PR，会删除CLA_NO标签，添加CLA_YES标签，删除未签署CLA的评论，添加签署完成的评论<br>3. 命令行/cla cancel去评论PR，删除CLA_YES标签  |
| review  | 1. PR代码有更新时，重置PR的审核状态、检查审核人、重跑测试用例、检查PR是否有冲突、检查PR代码中是否冻结的文件列表 <br>2. /check-pr评论PR时，先根据代码平台的输入检查PR是否可合入，再检查标签是否符合配置的合入条件，符合时自动合入  |
| lifecycle  | 关闭或重新打开一个PR或者Issue  |
| sync-pr  | https://gitee.com/openeuler/sync-bot/blob/master/docs/design.md  |


### welcome 所需平台 API 
- 创建 Pull Request 标签
- 删除 Pull Request 标签
- 指派用户审查 Pull Request
- 取消用户审查 Pull Request
- 获取某个 Pull Request 的所有标签
- 提交Pull Request评论
- 编辑评论
- 删除评论
- 获取仓库任务的所有标签
- 创建某个Issue评论
- 创建Issue标签
- 删除Issue标签
- 获取仓库所有标签
- 替换所有仓库标签
- Pull Request Commit文件列表 / pr-diff
- 获取仓库的所有成员
- 获取仓库具体路径下的内容

### label 所需平台 API 
- 获取仓库所有标签
- 替换所有仓库标签
- 获取某个 Pull Request 的所有标签
- 创建 Pull Request 标签
- 删除 Pull Request 标签
- 编辑评论
- 删除评论
- 获取仓库任务的所有标签
- 创建Issue标签
- 删除Issue标签
- 判断用户是否为仓库成员
- 创建某个Issue评论

### cla 所需平台 API 
- 获取某Pull Request的所有Commit信息  => 包含committer的邮箱
- 创建 Pull Request 标签
- 删除 Pull Request 标签
- 获取某个Pull Request的所有评论
- 编辑评论
- 删除评论

### review 所需平台 API 
- 获取单个Pull Request
- 编辑评论
- 删除评论
- 更新Pull Request信息
- 获取某个Pull Request的操作日志
- Pull Request Commit文件列表 / pr-diff
- 获取某个Pull Request的所有评论
- 合并Pull Request

### lifecycle 所需平台 API 
- 提交Pull Request评论
- 创建某个Issue评论
- 判断用户是否为仓库成员
- 更新Issue
- 更新Pull Request信息
- 获取 Pull Request 关联的 issues
- 获取 issue 关联的 Pull Requests

### sync-pr 所需平台 API 
- 提交Pull Request评论
- 创建Pull Request  +
- 获取某个Pull Request的所有评论
- 获取某Pull Request的所有Commit信息
- 获取 Pull Request 关联的 issues
- 获取所有分支
- 创建分支
- 获取仓库具体路径下的内容

### webhook 认证


### webhook 所需事件类型


### webhook 事件中所需字段
