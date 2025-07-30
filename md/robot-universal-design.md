### go-gitcode
```yaml
# 源码目录结构

├─openapi  # 封装 GotCode 的 OpenAPI，包含 Issue、PR、仓库、用户相关接口，同时提供 httpClient
│          # *_model.go 定义了 API 用的数据结构
│          # client.go 与 service.go 封装 API 的客户端
│      client.go 
│      client_test.go
│      common_model.go
│      common_test.go
│      issues.go
│      issues_comments.go
│      issues_comments_test.go
│      issues_labels.go
│      issues_labels_test.go
│      issues_model.go
│      issues_test.go
│      org_model.go
│      pull_requests.go
│      pull_requests_comments.go
│      pull_requests_comments_test.go
│      pull_requests_labels.go
│      pull_requests_labels_test.go
│      pull_requests_model.go
│      pull_requests_test.go
│      repository.go
│      repository_members.go
│      repository_members_test.go
│      repository_model.go
│      repository_test.go
│      service.go
│      service_test.go
│      user.go
│      user_model.go
│      user_test.go
│      
├─testdata  # UT的测试数据，包括 OpenAPI 请求返回结果 Body、WebHook的事件请求 Payload
│  ├─issues
│  │      issues_add_labels.json
│  │      issues_comment.json
│  │      issues_create_label.json
│  │      issues_delete_label_failed.json
│  │      issues_linking_prs.json
│  │      issues_list_labels.json
│  │      issues_update.json
│  │      
│  ├─pr
│  │      pull_requests.json
│  │      pull_requests_add_labels.json
│  │      pull_requests_closed.json
│  │      pull_requests_commits.json
│  │      pull_requests_create_comment.json
│  │      pull_requests_linking_issues.json
│  │      pull_requests_open.json
│  │      
│  ├─repos
│  │      repository_contributors.json
│  │      repository_members.json
│  │      
│  ├─user
│  │      user.json
│  │      
│  └─webhook  # WebHook的事件请求 Payload
│          issues_create.json
│          issues_note.json
│          pr_create.json
│          pr_note.json
│          push_code.json
│          
└─webhook  # auth.go 提供WebHook的事件请求的认证功能
           # accessor.go 和 *_event.go 提供解析事件请求Payload中字段，对外暴露接口返回这些字段值供业务使用
        accessor.go
        accessor_test.go
        auth.go
        auth_test.go
        issues_event.go
        note_event.go
        pull_requests_event.go
        push_event.go
```


### framework
- 作为机器人的 framework lib 包，提供以下功能
- 提供创建 http server 和 启动 http server 的功能
  - 创建时，入参一：机器人接口，其中包含 获取服务配置、注册事件处理函数、获取日志实例的接口
  - 创建时，入参二：服务启动所需的参数集合
  - 创建完后，返回 http server 的实例引用
- 提供创建日志实例的功能
- 提供请求认证的适配接口，对业务机器人暴露接口以供认证，依赖于代码平台认证接口
- 提供请求的编排功能，解析请求，提取业务使用的字段封装成通用数据结构，把此结构暴露给业务机器人供其使用
  - 同时定义获取这些字段接口方法，让代码平台实现这些接口
- 提供通用的代码平台的API接口，暴露给业务机器人
  - 封装多个代码平台接口实现
  - 使用 token 动态匹配代码平台
- 提供使用协程分发请求事件的功能

```yaml
# 源码目录结构

├─client  # 
│      auth.go  # 请求认证接口，封装多个代码平台认证调用，请求依次匹配，认证成功即返回数据
│      auth_test.go
│      gitcode_client.go  # 
│      gitcode_client_test.go
│      http_client.go
│      http_client_test.go
│      interface.go
│      model.go
│      orch.go
│      orch_test.go
│      
├─config
│      config_agent.go
│      config_agent_test.go![](./images/机器人-顶层架构.svg)
│      
├─framework
│      dispatcher.go
│      dispatcher_test.go
│      handler.go
│      logger.go
│      service.go
│      service_test.go
│      
├─testdata
│      configmap.yaml
│      configmap1.yaml
│      configmap2.yaml
│      issues_create.json
│      issues_note.json
│      pr_create.json
│      pr_note.json
│      push_code.json
│      
└─utils
        util.go
```

### 机器人架构
- ![robot](./images/机器人-顶层架构.svg)

### hook-delivery
- 处于机器人系统的网关层，提供控制访问功能
- 该机器人接收代码托管平台的WebHook请求，校验请求数据格式、并且请求通过认证后，把生产消息给MQ

```yaml
# 源码目录结构

│  .dockerignore  # docker 打包镜像时，排除test文件
│  .gitignore
│  config.go  # MQ 配置项
│  config_test.go
│  Dockerfile
│  go.mod
│  go.sum
│  LICENSE
│  main.go
│  options.go  # 收集服务启动时配置的参数
│  options_test.go
│  README.md
│  robot.go  # http server 服务代码
│            # 调用 lib 包的认证方法，传入请求，认证不通过，返回错误；通过后，封装请求header和payload为消息，发给MQ
│  robot_test.go
│  
└─testdata  # 单元测试mock数据文件
        config.yaml
        config1.yaml
        config2.yaml
        config3.yaml
        hmac
```

### access
- 处于机器人系统的网关层，提供服务订阅、请求过滤功能
- 该机器人接收dispatcher的请求，解析请求并提取业务所需字段封装成通用结构，如果通用结构中的数据无效，返回错误结果；有效的话则通过其中的组织、仓库、事件类型字段与订阅的服务去匹配，匹配成功的话，发请求给对应的服务，请求体是通用结构数据，匹配不成功的话，流程结束
- 分发请求使用协程和开源的第三方httpclient库

```yaml
# 源码目录结构

│  .dockerignore  # docker 打包镜像时，排除test文件
│  .gitignore
│  config.go  # 服务订阅配置
│  config_test.go
│  Dockerfile
│  go.mod
│  go.sum
│  LICENSE
│  main.go
│  options.go  # 收集服务启动时配置的参数
│  options_test.go
│  README.md
│  robot.go  # http server 服务代码
│            # 解析请求并提取业务所需字段封装成通用结构
│            # 通过其中的组织、仓库、事件类型字段与订阅的服务去匹配
│  robot_test.go
│  
└─testdata  # 单元测试mock数据文件
        config.yaml
        config1.yaml
        config2.yaml
        config3.yaml
        config4.yaml
        config5.yaml
        config6.yaml
        config7.yaml
        config8.yaml
        pr_note.json
```

### welcome
- 该机器人旨在帮助Issue/PR的作者去通知maintainers或committers来处理Issue/PR
- 该机器人在用户创建issue 或 pull request的时候会添加如下提示语：
  > Welcome
  > Hey ** , Welcome to ** Community.
  > This project in ** Community are maintained by **[ , and its committers: ** ].
  > That means the developers can comment below every pull request or issue to trigger Bot Commands.
  > Please follow instructions at Here to find the details.
- 如果 Issue 或 PR 对应的仓库属于某个Sig组，会打上所属sig组标签：sig/**
- 如果 Issue 或 PR 对应的仓库属于某个Sig组，上面提到的评论中的 maintainers 和 committers 来自于 Sig 中。如果找不到对应的Sig组，maintainers 取值是仓库的管理者

```yaml
# 源码目录结构

│  .dockerignore  # docker 打包镜像时，排除test文件
│  .gitignore
│  config.go  # 组织/仓库配置项，评论模板配置项
│  config_test.go
│  Dockerfile
│  go.mod
│  go.sum
│  LICENSE
│  main.go
│  options.go  # 收集服务启动时配置的参数
│  options_test.go
│  README.md
│  robot.go
│  robot_helper.go
│  
└─testdata
        config.yaml
        config1.yaml
        config12.yaml
        token
```
