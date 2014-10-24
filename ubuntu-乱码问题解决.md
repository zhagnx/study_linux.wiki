* 利用vagrant 安装Ubuntu 12.04.5 LTS，默认状态是不支持中文，日文等的输入的，此时需要在.bashrc里面添加以下两行
  

    <pre>export LC_CTYPE=en_US.UTF-8
    export LC_ALL=en_US.UTF-8</pre>

* 之后执行 (({$source ./.bashrc})) 生效