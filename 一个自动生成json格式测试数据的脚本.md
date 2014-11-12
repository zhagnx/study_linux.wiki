 测试用数据如下
```json
callback({"staus": "0", "list":[ {"code": "0001","name": "hoge001","gander": "2"}]})
```
现在需要对每个list里面生成N多个record，用于测试(用户名随机生成，性别水机)比如
```json
callback({"staus": "0", "list":[ {"code": "0001","name": "hoge001","gander": "2"}，{"code": "0002","name": "hoge001","gander": "2"}，{"code": "0003","name": "hoge001","gander": "2"}{"code": "0004","name": "hoge001","gander": "2"}...]})
```
脚本如下
```ruby
#!/usr/bin/env ruby
require 'json'

filename = ARGV[0]
number = 10  ## how many list records for creating
gder = ["1","2"]
namechrs = [*1..9, *'A'..'Z', *'a'..'z']

unless filename && File.exist?(filename)
  puts "错误文件名。请指定文件。"
end

jsonp = ""
file = File.open(filename, "r")
file.each do |line|
   jsonp = line
end

tmp = jsonp.match(%r{\{.+\}})[0]
json = JSON.parse(tmp)

json.each do |key, value|
 if key == "list"
    number.times do
      data = value[value.size - 1].dup
      code = data["code"].to_i
      code += 1
      data["code"] = "%04d" %code
      data["name"] = namechrs.sample(5).join
      data["gander"] = gder.sample[0]
      value.push(data)
    end
  end
end

# 在同一行输出
puts "callback(" + JSON.generate(json) + ")"

# 格式化后输出
puts "callback(" + JSON.pretty_generate(json) + ")"
```
脚本的一个输出结果如下：
```shell
90201667n:study_ruby koukou.chou.ts$ ./increment_json.rb a.txt 
callback({"staus":"0","list":[{"code":"0001","name":"hoge001","gander":"2"},{"code":"0002","name":"EwifQ","gander":"2"},{"code":"0003","name":"qwWgI","gander":"1"},{"code":"0004","name":"wpPVX","gander":"1"},{"code":"0005","name":"yglGO","gander":"1"},{"code":"0006","name":"8zicD","gander":"1"},{"code":"0007","name":"rXp6i","gander":"2"},{"code":"0008","name":"H6VUQ","gander":"2"},{"code":"0009","name":"tVjMC","gander":"2"},{"code":"0010","name":"J2V8Y","gander":"2"},{"code":"0011","name":"LM7VD","gander":"1"}]})
callback({
  "staus": "0",
  "list": [
    {
      "code": "0001",
      "name": "hoge001",
      "gander": "2"
    },
    {
      "code": "0002",
      "name": "EwifQ",
      "gander": "2"
    },
    {
      "code": "0003",
      "name": "qwWgI",
      "gander": "1"
    },
    {
      "code": "0004",
      "name": "wpPVX",
      "gander": "1"
    },
    {
      "code": "0005",
      "name": "yglGO",
      "gander": "1"
    },
    {
      "code": "0006",
      "name": "8zicD",
      "gander": "1"
    },
    {
      "code": "0007",
      "name": "rXp6i",
      "gander": "2"
    },
    {
      "code": "0008",
      "name": "H6VUQ",
      "gander": "2"
    },
    {
      "code": "0009",
      "name": "tVjMC",
      "gander": "2"
    },
    {
      "code": "0010",
      "name": "J2V8Y",
      "gander": "2"
    },
    {
      "code": "0011",
      "name": "LM7VD",
      "gander": "1"
    }
  ]
})
```