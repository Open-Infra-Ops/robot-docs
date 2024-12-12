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
│      config_agent_test.go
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
