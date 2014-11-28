初始设定
***
* 设定全局的git客户端用户名和邮件(以后所有从这个客户端的提交就都是这个身份)
```bash
$ git config --global user.name "koukou.chou"
$ git config --global user.email "koukou.chou@gmail.com"
```
* 设定某个仓库使用的用户名和邮件(只有该仓库有效)
```bash
$ cd  /path/to/repo
$ git config --global user.name "koukou.chou"
$ git config  user.email "koukou.chou@gmail.com"
```
* 对git命令的输出进行颜色渲染
```bash
$ git config --gloabal color.ui "auto"
```
* 初始化git仓库
```bash
$ mkdir /path/to/repo
$ cd /path/to/repo
$ git init   
Initialized empty Git repository in /path/to/repo/.git/
## 生成.git目录，说明git仓库已经建立，可以对/path/to/repo下的内容进行版本管理
$ 在这里touch，或者vi文件
$ git add <新生成的文件名>
$ git commit -m "the firsr add"
[master (root-commit) 07b6c9c] the firs add
 1 file changed, 1 insertion(+)
 create mode 100644 test
```
* clone一个仓库
```bash
$ git clone <仓库的url>
# 例如 git clone git@github.com:zhagnx/learngit.git
```
* 增加一个新的远程仓库
```bash
$ git add remote <远程仓库shortcutname> <远程仓库url地址>
# 例如 
$ git remote add pb git://github.com/paulboone/ticgit.git
$ git remote -v
origin  git://github.com/schacon/ticgit.git
pb  git://github.com/paulboone/ticgit.git
```
日常操作
***
* 文件的stage和commit
```bash
$ git add <文件名>
$ git commit -m "本次修改的comment消息"
```
* git -p 选择行的stage
```bash
$ git add  -p [<文件名1> <文件名2> <文件名3>]
```
* 对话模式进行git add
```bash
$ git add  -i [<文件名1> <文件名2> <文件名3>]
```
* 恢复工作区的修改
```bash
$ git checkout HEAD <文件名> [<文件名> <文件名>]
```
* 恢复stage区的内容，未commit
```bash
$ git reset HEAD <文件名> [<文件名> <文件名>]
```
* 修改最近commit的内容
```bash
.....修改代码，然后add.....
$ git commit -m "comment message" --amend
```
关于branch的操作
***
* 显示branch内容
```bash
$ git branch         ##只显示本地的branch内容
$ git branch -r      ##显示remote的branch内容
$ git branch -a      ##包含本地和remote的branch内容
```
* 显示branch内容
```bash
$ git branch         ##只显示本地的branch内容
$ git branch -r      ##显示remote的branch内容
$ git branch -a      ##包含本地和remote的branch内容
```
* 生成或者切换branch
```bash
$ git branch <新branchname>     ##生成新branch    
$ git checkout  <branchname>      ##切换至该branch
$ git checkout  -b <新branchname>      ##生成新branch并切换至该branch
$ git branch <新branchname> <起始点>     ## 从仓库的某个历史点开始，拉出分支，起点可以用其他分支名，也可以用 commit名，或者tag名
$ git branch -f <原branch> [<起始点>]    ##覆盖已有某个老分支
$ git branch -m <原branch名> <新branch名>  ##rename branch名(新branch还不存在)
$ git branch -M <原branch名> <新branch名>  ##rename branch名(新branch已经存在)
```
* branch merge相关
```bash
$ git merge  <branch名>    ##merge该branch的内容至当前branch    
$ git merge  -no-commit <branch名>  ##只merge不commit
$ git cherry-pick -n <commit名>
$ git merge --squash <branch名>
```
* branch的删除
```bash
$ git branch -d <要删除的branch名>   ##只有当该branch已经merge到当前的branch，才起作用      
$ git branch -D <要删除的branch名>   ##无论该branch是否已经merge到当前的branch，都直接删除该branch
```
关于git log的操作
***
* log操作相关
```bash
$ git log       ##显示所有的commit日志
$ git log -p    ##除了显示commit日志之外也显示修改的patch内容
$ git log -1    ## 只显示一条日志记录
$ git log -20 -p  ## 显示20条记录，并且也显示patch内容
$ git log --since="6 hours"  ##显示过去6小时内的commit日志
$ git log --before="2 dayes"  ##显示2天之前的commit日志
$ git log -1 HEAD~3      ##显示HEAD过去3条日志记录
$ git log -1 HEAD^^^     ##同上
$ git log -1 HEAD~1^^    ##同上
$ git log <起点>...<终点>  ##显示链两个时间点之间的commit日志，这里起始点可以是commit，branch，tag。
$ git log --pretty=oneline  ## 以一行的形式 显示每一个commit日志
$ git log --stat   ##显示每一个commit日志，并且同时显示受影响代码行数的统计信息
$ git log -name-status  ##显示每一个commit所影响到的文件的状态信息
```
* diff相关
```bash
$ git diff       ##显示工作区和stage区的区别
$ git diff --cached    ##显示stage区和git仓库的区别
$ git diff HEAD    ##显示工作区和git仓库的区别
$ git diff <起点>  ## 比较工作区和git仓库历史上的某个点之间的差分 <起点>可以是commit,tag,branch
$ git diff <起点>  <终点> ##比较git仓库历史上两个时间点之间的差分
$ git diff --stat  <起点> [<终点>] 
$ git blame <文件名>  ##显示特定文件的每个commit的修改内容
$ git blame -M <文件名>  ## 包含copy，paste，以及文件内部移动的所有信息
$ git blame -C -c  <文件名>
$ git log -C -C  -p -1 <起点>
```
关于remote repository的操作
***
* 远程仓库的clone
```bash
$ git clone <repository的url> 
$ git clone  --depth 200 <repository的url>  ##clone remote repository并且只download 过去的200个commit
```
* 添加新的remote repository
```bash
$ git remote add <新 remote repository名> <repository的url> 
```
* 显示remote branch 
```bash
$ git branch -r
```

* 从remote branch
```bash
$ 
```