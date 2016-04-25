# java 语言项目支持

---
## 项目规范

要求项目为`Maven`项目，遵循标准的 maven 项目结构

* 项目代码根目录下必须存在 `pom.xml` 文件

* 保证执行 `mvn package` 后在 `target` 目录下生成项目的 `war` 包，否则项目将无法部署。


* 项目代码根目录下必须存在一个普通文本文件 `Procfile`  
其中定义了程序如何启动，通常情况下只包含一行信息即可, 格式为 `服务类型`:`启动命令行`
```bash
$ cat Procfile 
web: java $JAVA_OPTS -jar target/dependency/webapp-runner.jar --port $PORT target/*.war
```

## 自定义配置

* 启动环境变量  
在项目代码根目录下增加目录`.profile.d`，在该目录下可以自定义若干启动脚本，在启动前进行环境变量的初始化工作  
比如，启动前设置`PORT`环境变量
```bash
$ cat .profile.d/mybuildpack-env 
export PORT=${PORT-9999}
```

* 自定义jdk、maven版本  
在项目代码根目录下增加文件`system.properties`，可以指定使用的`jdk`或`maven`的版本：
```bash
$ cat system.properties
java.runtime.version=1.8
maven.version=3.3.1
```
支持的版本配置如下：


| 组件 | 配置项 | 支持的版本 | 默认配置 |
|------|---------|------|------|
| JDK | java.runtime.version | 1.6, 1.7, 1.8, 1.9 | 1.8 |
| Maven | maven.version | 3.0.5, 3.1.1, 3.2.5 | 3.2.5 |


* 自定义maven配置  
在项目代码根目录下增加文件 `settings.xml`，`maven`构建的时候会自动使用这个文件来配置`maven`进行构建  
比如：使用osc的的maven仓库进行构建：
```liquid
<settings>
  <mirrors>
    <mirror>
      <id>nexus-osc</id>
      <mirrorOf>*</mirrorOf>
          <name>nexus-osc</name>
          <url>http://maven.oschina.net/content/groups/public/</url>
    </mirror>
  </mirrors>
  <profiles>
    <profile>
      <id>osc-profile</id>
      <repositories>
        <repository>
          <id>osc-repository</id>
          <url>http://maven.oschina.net/content/groups/public/</url>
          <releases>
            <enabled>true</enabled>
          </releases>
          <snapshots>
            <enabled>true</enabled>
          </snapshots>
        </repository>
      </repositories>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>osc-profile</activeProfile>
  </activeProfiles>
</settings>
```

## 示例

```liquid
.
├── pom.xml
├── Procfile
├── README.md
└── src
    └── main
        ├── java
        │   └── io
        │       └── flynn
        │           └── example
        │               └── HelloServlet.java
        └── webapp
            └── WEB-INF
                └── web.xml
```
