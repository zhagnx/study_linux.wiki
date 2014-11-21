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
$ git branch -f <已知branch> [<起始点>]  ##把已有的老分支的某个
```
