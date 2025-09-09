### 确定哪些 commit 要改

### 下载仓库
- ```shell
  git clone <仓库A>
  ```

### 配置git用户和邮箱
- 进入仓库A的目录

- 查看 git 用户和邮箱： 
  ```shell
  git config --list
  ```
  - 每个commit对应的用户邮箱不一样，可以设置
   ```shell
   git config user.name "2414"
   git config user.email "**@123.com"
   ```
  - 再次查看设置是否正确
   ```shell
   git config --list
   ```
  
### 修改单个 Commit

- 找到需要改的 commit 的 sha 值
  - ```shell
    git rebase -i <sha>^
    # eg.
    # git rebase -i fd9ea925b9a8cc1c48a9dee20debd7b302f2372d^
    ```
  - 然后进入 vim 模式编辑
    ![](../images/rebase-step1.png)

- 更新 commit ，然后提交
  ```shell
  git commit --amend --author="2414 <**@123.com>"
  ```
  
- ```shell
  git rebase --continue
  ```

- ```shell
  git push -f
  ```

  

