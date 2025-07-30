## openEuler 下载 CDN

### 镜像地址
- 以文件维护镜像 metadata 信息
- https://gitee.com/openeuler/infrastructure/tree/master/mirrors 中每个 yaml 文件对应一个镜像信息

### CDN 服务
- 从 
- 启动一个 monitor
  - 每秒扫描一次配置的本地资源文件
  - 没半秒

### daemon 执行流程
- load 配置文件
- 配置 RPC，并启动
- 配置 Redis，创建生产者/订阅者的处理器
- RPC 配置持有 redis
- 配置镜像信息缓存器：
  - mCache -> 镜像更新事件
  - fiCache -> 本地文件更新事件
  - fmCache -> 镜像文件更新事件
  - fimCache -> 镜像文件更新事件
  - 创建一个 goroutine 去循环阻塞接收上面这些事件
- RPC 配置持有 Cache
- 配置 http server，处理请求
  - load GeoIP 
- 创建一个 monitor，默认开启，创建一个 goroutine 去执行这个
  - check redis 是否可用
  - 扫描本机文件
  - 同步镜像信息，以镜像 id 遍历
- 创建一个接收操作系统信号的处理器
  - 停止服务
  - 重新加载配置文件
  - 重新加载日志
  - 热更新

### 服务提供的接口
- 请求版本数据
- 


### 镜像存储的地方
- FILEMIRRORS_


### 镜像评分算法
- 检查镜像站信息是否有效合规、
  - https
  - able
  - 文件check modify 时间差
  - 1231

### monitor 流程
- 检测 redis 连接
- 先扫描一遍 scanRepository
- 获取 redis 中所有的 mirror id，做 syncMirrorList 处理
  - 更新到程序中的 map 中
- 开启 redis 集群管理
- 启动 10 个协程对镜像站进行 health check
  - 从 redis 中随机挑选文件，进行 http head 请求
- 启动 ConcurrentSync 个协程进行镜像站的扫描任务 syncLoop
  - 接收镜像站 id 的 channel 对镜像进行文件扫描
