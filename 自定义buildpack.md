# 自定义BuildPack

---

## 说明
buildpack要求至少含有一个bin目录，bin目录下有三个文件，分别是：

  - bin/detect , 这个文件的作用是自动探测你的项目代码目录，比如是个Java项目或者是PHP项目，golang项目等。
  - bin/compile ,  这是buildpack的核心文件, 绝大部分工作都需要在这个文件中完成。 一般作用就是去拉取相应的Runtime（e.g. python2.7/ruby1.9.3）下来，做一下配置放到指定位置，拉取相应的Framework（e.g. Flask/Django）下来，做一下配置，放到指定位置, 如果代码需要编译，将代码编译为最终产品后方到指定位置。
  - bin/release , 这个文件最终要求输出一个yaml，来描述如何启动App之类的

以上三个文件要求赋予执行权限，由平台按顺序依次调用。

## 示例

### bin/detect

该脚本可以从平台接收一个参数，即项目代码文件路径，脚本成功返回则表明此项目适用于当前的buildpack，平台会继续调用 bin/compile，否则平台不再继续后续的工作。
```bash
#!/usr/bin/env bash
BUILD_DIR=$1

if [ -f $BUILD_DIR/pom.xml ]; then
   exit 0
else
  exit 1
fi
```

### bin/compile

该脚本同样从平台接收一个参数，即项目代码文件路径。同时在该脚本中要完成Runtime（e.g. python2.7/ruby1.9.3/jdk1.8）和Framwork（e.g. Flask/Django）的拉取和配置，产品代码的编译等工作。  
可参考: `https://github.com/heroku/heroku-buildpack-java`

### bin/release
输出一段`yaml`文本，描述的是如何启动一个最终的应用，包括环境变量，以及启动命令行等。这里我们建议在`Procfile`文件中定义启动的命令行，在这个文件中，依旧可以通过`config_vars`来定义启动前的环境变量配置。
```ruby
#!/usr/bin/env ruby

require 'yaml'

yml = {
'addons' => [],
'config_vars' => {},
'default_process_types' => {
'web' => './bin/catalina.sh run'
}
}.to_yaml

puts yml
```

## 替换
以`index.csphere.cn/csphere-buildpack/builder`为基础镜像，
将包含以上三个文件的目录，替换到`/tmp/buildpacks/heroku-buildpack-java`。并重新制作为`csphere-buildpack/builder`镜像,替换csphere仓库中的同名镜像即可。
