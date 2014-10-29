```Shell
# View list of connections and their states
netstat -tan | grep ':80 ' | awk '{print $6}' | sort | uniq -c
 
# List all connections and timers
ss -rota | less
```