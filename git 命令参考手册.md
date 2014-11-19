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
关于branch的操作
***
* 恢复stage区的内容，未commit
```bash
$ git reset HEAD <文件名> [<文件名> <文件名>]
```
