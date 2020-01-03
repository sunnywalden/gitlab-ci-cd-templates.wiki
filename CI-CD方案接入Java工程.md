后端工程自动化测试接入

 

# 上线规范

 

## 规范

 

单元测试框架： junit

覆盖率测试： jacoco

 

## 补充单元测试

 

责任： 开发人员

描述： 补充、完善单元测试用例

要求：

第一阶段，测试用例覆盖率展示

第二阶段，测试用例覆盖率60%以上

第三阶段，测试用例覆盖率80%以上

 

## maven依赖配置

 

责任： 开发人员

描述：微服务接入测试依赖

要求：所有微服务pom.xml完成配置

 

### 引入junit

 
```

<!-- https://mvnrepository.com/artifact/junit/junit -->

<dependency>

    <groupId>junit</groupId>

    <artifactId>junit</artifactId>

    <version>4.12</version>

    <scope>test</scope>

</dependency>

 ```

## 引入jacoco

 
```

<plugin>

<groupId>org.jacoco</groupId>

<artifactId>jacoco-maven-plugin</artifactId>

<version>0.8.4</version>

<executions>

<execution>

<id>pre-unit-test</id>

<goals>

<goal>prepare-agent</goal>

</goals>

</execution>

<execution>

<id>post-unit-test</id>

<phase>test</phase>

<goals>

<goal>report</goal>

</goals>

</execution>

</executions>

</plugin>

 
```
 

## 关闭跳过测试，设置忽略失败

 
```

<plugin>

<groupId>org.apache.maven.plugins</groupId>

<artifactId>maven-surefire-plugin</artifactId>

<configuration>

<skip>false</skip>

<testFailureIgnore>true</testFailureIgnore>

</configuration>

</plugin>

 
```
 

## gitlab CI配置

责任： 运维人员

描述： gitlab配置微服务自动测试任务

要求： 所有java、nodejs项目完成自动化测试配置，测试流程正常通过

 

 

# 预期效果



指定分支push代码触发ci执行，自动化CI流程主要包括:

 

#### 执行代码质量检查

 

#### 编译

 

#### 代码测试用例执行

 

#### 获取覆盖率报告,上传为pipeline附件,输出覆盖率到readme,并保存覆盖率信息到数据库