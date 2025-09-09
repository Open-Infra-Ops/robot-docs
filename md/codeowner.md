## CODEOWNERS

### 功能

> CODEOWNERS文件通常用于在代码仓库中定义负责特定代码路径的所有者（个人或团队）。
> 当有人提交一个pull request（合并请求）时，系统会自动通知这些所有者进行代码审查。


### 优点

- 代码细粒度管控
- 审核人范围直观

### 文档

- [GitHub](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#about-code-owners)

- [Gitee](https://gitee.com/help/articles/4379)

- [GitCode](https://docs.gitcode.com/docs/help/home/org_project/project_manage/file_operations/code-owners/)

### 使用场景

- 一次性提交PR
- 提交PR后，再次或多次推送代码（非强推模式）
- 提交PR后，强行推送覆盖原有commit

- 提交PR后，CODEOWNER文件有改动
- CodeOwner 审核后，有新的代码推送后，同一个Owner是否需要重新审核？已审核过的是否不需要重新审核？



### 配置

- 最后一条匹配的规则生效
    - 当数量增大时，维护是否困难？是否会出错？


### 需求
- 1