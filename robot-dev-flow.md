## 机器人的源码开发

### 源码仓库
- https://github.com/opensourceways/ 下的机器人仓库现为私库，不能 fork


### 开发流程
- 如果要更新仓库 A
  1. 先找人要仓库 A 的可写权限
  2. 新建开发分支，如果是长期要用的分支，名称最好见名知意；如果是临时分支，PR 合入后删除分支
- 在新建的分支上，更新代码，然后提 PR
  1. 如果涉及到依赖包 B 的更新，需要更新包版本，进行第 2 步，只是代码改动的话，跳到第 3 步
  2. 依赖包 B 不涉及单独测试，待 PR 合入后，需要仓库 B 的管理者权限发版本：① 先把仓库 B 临时改成公库，使用 git 命令打 tag，上传到 Github 上，再使用命令把包发到 proxy.golang.org 上 ② 把仓库 B 改回私库
  ```sh
  # 业务编码完成后，先用命令自动优化下依赖包
  go mod tidy
  # 使用 test 命令验证包，如果有 *_test.go 测试文件的话
  go test ./...
  # 使用 trivy 扫描 cve，需要 linux 环境，root 进入 linux
  # curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin v0.54.1
  # shell 执行下面的命令测试 当前文件夹下的所有文件，然后修复扫描出来的 cve
  trivy fs .
  # 然后提 PR 去合入代码，告知 review 代码人去合入 PR
  # PR 合入后，本地代码仓 B 切到 master 或 main 分支（合入的分支），打 tag
  git tag [tag-version] # eg. git tag v1.0.0
  # 上传 tag
  git push origin v1.0.0
  # 发包到 proxy.golang.org，注意 go env 里的 GOPROXY 是不是 proxy.golang.org
  go list -m github.com/opensourceways/{package-B}@{tag-version}
  # 检测包是否发包成功，浏览器上 https://proxy.golang.org/github.com/opensourceways/{package-B}/@v/{tag-version}.info 看信息
  
  ```
  3. 仓库 A 编码完后，依然要执行第 2 步中的【go mod tidy、go test ./...、trivy fs .】，然后进行测试，测试结果以评论的方式上传到 PR 上
- 告知 review 代码人去 review 仓库 A 的 PR
- 仓库 A 的 PR 合入后，走上线流程
  1. 若是已有的机器人服务，走 Jenkins 流水线自动发布
  2. 若是新的机器人服务，走 checklist https://3ms.huawei.com/km/blogs/details/14745506#preview_wps_14745506
