修改
pom.xml 里面关闭checkstyle
```
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-checkstyle-plugin</artifactId>
```

p3c 也关闭
```
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-pmd-plugin</artifactId>
```

Apache许可证检查
```
<groupId>org.apache.rat</groupId>
<artifactId>apache-rat-plugin</artifactId>
```

# 参数
```
// Main class, 启动类是这个
com.alibaba.nacos.Nacos

// VM options
-Dnacos.standalone=true
-Dserver.port=8848
-Dnacos.home=/path/nacos/home/standalone/
-Dnacos.logs.path=/path/nacos/home/standalone/logs

# nacos home, 这个就直接创建就行, 里面是空的就行, 网页 访问后这里就有数据了
# 确保目录有读写权限：
mkdir -p /path/nacos/home/standalone/logs
chmod -R 755 /path/nacos/home/standalone/
```

# 数据库配置
**console 模块**
src/main/resources/application.properties
```
spring.sql.init.platform=mysql
### Count of DB:
db.num=1

### Connect URL of DB:
db.url.0=jdbc:mysql://127.0.0.1:3306/nacos?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=GMT%2B8
db.user=root
db.password=xxx
```
这个好像默认就是这个
```
Connection pool configuration: hikariCP
db.pool.config.connectionTimeout=30000
db.pool.config.validationTimeout=10000
db.pool.config.maximumPoolSize=20
db.pool.config.minimumIdle=2
```
找到 mysql-schema.sql 这个文件 ,然后本机创建 nacos 数据库, 把这个文件执行一下

# 账号密码
**console 模块**
src/main/resources/application.properties
```
nacos.core.auth.enabled=true

# 账密我用的nacos
nacos.core.auth.server.identity.key=nacos
nacos.core.auth.server.identity.value=nacos

# nacos.core.auth.plugin.nacos.token.secret.key 自己生成可以网上找
nacos.core.auth.plugin.nacos.token.secret.key=NTZhODA0YWU5OTkyMjBkNmUyMGVhYWQ0NjI4NjMxNWIyZjU4ODQxOWE1MmI4ZjM5MWY4NmY5YmNlMGU0YzM0ZA==

```

# 单机

nacos 2.4.3 tag
使用 jdk8 编译
```
# mvn仓库指向aliyun
mvn clean compile -Dmaven.test.skip=true -DskipTests=true -Dmaven.javadoc.skip=true -DskipSpotless=true --settings ~/.m2/settings.xml.aliyun

```

找到console项目中的Nacos启动类
<img width="648" height="407" alt="image" src="https://github.com/user-attachments/assets/de228491-1564-4843-ac5d-4c69d29ecc4b" />


启动类配置VM options添加参数，设置成单机启动：
```
-Dnacos.standalone=true
```
请求 http://127.0.0.1:8848/nacos  账密都是nacos,查看控制台。
