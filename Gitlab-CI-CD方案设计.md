# 效果

 

项目覆盖率正则

 
Below are examples of regex for existing tools:

Simplecov (Ruby) - \(\d+.\d+\%\) covered
pytest-cov (Python) - ^TOTAL.+?(\d+\%)$
phpunit --coverage-text --colors=never (PHP) - ^\s*Lines:\s*\d+.\d+\%
gcovr (C/C++) - ^TOTAL.*\s+(\d+\%)$
tap --coverage-report=text-summary (NodeJS) - ^Statements\s*:\s*([^%]+)
nyc npm test (NodeJS) - All files[^|]*\|[^|]*\s+([\d\.]+)
excoveralls (Elixir) - \[TOTAL\]\s+(\d+\.\d+)%
mix test --cover (Elixir) - \d+.\d+\%\s+\|\s+Total
JaCoCo (Java/Kotlin) Total.*?([0-9]{1,3})%
go test -cover (Go) coverage: \d+.\d+% of statements
 

 

单元测试覆盖率报告

 

 

 

结果展示

 

 

 

 

 

 

 

 

# CI/CD流程

 

## 流程图

 

构建   --> 单元测试  --> 静态扫描 --> 构建docker镜像  -->  部署到测试环境   --> 接口自动化测试  -->    功能自动化测试  --> 手工测试 -->   发布到预发环境  -->    发布到生产环境

 

 

## 过程

 

### 构建（视开发语言，可选）

### 单元测试

 

 

 

### 静态扫描

 

       静态代码分析是指在不运行代码的方式下，通过词法分析、语法分析、控制流、数据流分析等技术对程序代码进行扫描的技术。它的目的是验证代码是否满足规范性、安全性、可靠性、可维护性的要求。静态代码扫描处于分层自动化测试的最底层，它和单元测试同级别。为了保证公司代码的规范性、安全性、可靠性的要求，通过定制公司级的静态代码扫描规范、扫描规则和扫描实施流程保证实施高效落地。

 

 

工具功能比较

 



 

 

 

SonarQube 特征

 

支持超过25种编程语言：Java、Groovy、JavaScript、Python等。
可以集成不同的测试工具，代码分析工具，以及持续集成工具，比如gitlab、pmd-cpd、checkstyle、findbugs、Jenkins。通过不同的插件对这些结果进行再加工处理，通过量化的方式度量代码质量的变化，从而可以方便地对不同规模和种类的工程进行代码质量管理
提供重复代码、编码标准、单元测试、代码覆盖率、代码复杂度、潜在Bug、注释和软件设计报告
提供了指标历史记录、计划图（“时间机器”）和微分查看
提供了完全自动化的分析：与Maven、Ant、Gradle和持续集成工具（Atlassian Bamboo、Jenkins、Hudson等）
与Eclipse、IDEA等开发环境集成
与JIRA、Mantis、LDAP、Fortify等外部工具集
支持扩展插件
 

 

流程图

 

https://www.jianshu.com/p/376ba021fcc7

 

### 构建、发布docker镜像

### 发布到预发环境

### 发布到生产环境

 

 

 

 

 

 

三、工程

 

Demo python工程

 

https://git.tezign.com/ops/tezign-ops-django

 

Demo java工程

 

https://git.tezign.com/engineering/tezign-platform

 

 

Gitlab-ci模板工程

 

[模板](templates)

 

 

 

Gitlab SAST模板

 

https://gitlab.com/gitlab-org/gitlab/blob/master/lib/gitlab/ci/templates/Security/SAST.gitlab-ci.yml

 

 

变量定义

https://git.tezign.com/groups/ops/-/settings/ci_cd

 

 

 

gitlab-CI/CD语法

 

https://docs.gitlab.com/ee/ci/yaml/#allow_failure

 

 

 

 

 

四、CI上线

