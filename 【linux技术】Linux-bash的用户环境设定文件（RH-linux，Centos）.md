##  当以bash登陆Linux环境时，
 * 各种用户环境设定文件的读取顺序如下
   * 读取 /etc/profile   
   * 按顺序搜索~/.bash_profile, ~/.bash_login, ~/.profile这三个文件，最先找到的文 件被读取，之后的文件忽略
   * 如果存在~/.bash_profile 则有以下动作
     * 通过~/.bash_profile,读取~/.bashrc
     * 通过~/.bashrc，读取/etc/bashrc

     * Centos64的默认 ~/.bash_profile内容是
     ```shell
  [vagrant@localhost ~]$ cat  .bash_profile
  # .bash_profile
  # Get the aliases and functions
  if [ -f ~/.bashrc ]; then
    . ~/.bashrc
  fi
  # User specific environment and startup programs
  PATH=$PATH:$HOME/bin
  export PATH 
    ```
 
     * Centos64的默认~/.bashrc内容是
     ```shell
  [vagrant@localhost ~]$ cat .bashrc
  # .bashrc
  # Source global definitions
  if [ -f /etc/bashrc ]; then
     . /etc/bashrc
  fi
  # User specific aliases and functions
     ```

## 其他的bash启动方式（非用户登陆方式）
 * 读取~/.bashrc
 * 通过读取~/.bashrc,读取到~/etc/bashrc
 * 各种配置文件的一般使用方法
 <pre>
 /etc/profile：设定对所有用户都起作用的配置，只需要配置一次就永远起作用。
~/.bash_profile：针对不同用户设定不同的配置。只需要配置一次就永远起作用
~/.bashrc：    比如alias等每次需要在shell启动的时候配置的内容。
 </pre>
