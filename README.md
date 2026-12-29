# 泳装企业进销存管理系统

[99源码网 · 项目介绍与原系统资料](https://ym.maptoface.com/archives/59268)

系统为泳装企业记录商品采购、销售和退货。员工登记单据，管理员维护供应商、商品与人员信息，并按商品核对库存。

## 原系统运行截图

图片来自原项目的运行记录。公开仓库只提供空表结构，初始化后不会自动出现图中的业务数据。

**图 1　业务信息录入表单**

![业务信息录入表单](docs/1.jpg)

**图 2　后台列表与查询条件**

![后台列表与查询条件](docs/2.jpg)

**图 3　筛选结果与操作入口**

![筛选结果与操作入口](docs/3.jpg)

**图 4　业务单据状态**

![业务单据状态](docs/4.jpg)

## 架构与源码导航

src/main/java/com/hbh/controller 包含业务入口，src/main/resources 存放数据库及 Spring 配置，src/main/webapp/index.jsp 提供管理员和员工两个入口。

### 关键数据关系

ckin 和 ckretire 分别记录入库与采购退货，sale 与 cusretire 对应销售和客户退货。检查 kcxx 时应按同一商品和时间范围汇总，先确认单据状态再比较数量。

## 在本地运行

JDK 8、Spring MVC 4.3.14.RELEASE、Maven 3.8、MySQL 5.7、Tomcat 9。

### 1. 准备数据库

在 MySQL 客户端中使用独立的测试库，先将 SOURCE 后的路径替换为 [schema.sql](schema.sql) 的绝对路径。脚本共定义 11 张表。

~~~sql
CREATE DATABASE swimwear CHARACTER SET utf8mb4;
USE swimwear;
SOURCE D:/demo/swimwear-inventory-ssm/schema.sql;
SHOW TABLES;
~~~

### 2. 配置与启动

设置 Tomcat 进程的 DB_USERNAME、DB_PASSWORD，检查 src/main/resources/spring-mybatis.xml 中的数据源。运行 mvn clean package，将生成的 target/chaoshi.war 复制到 webapps，再启动 Tomcat。

### 3. 验证入口与排错

打开 http://localhost:8080/chaoshi/ 。应用名沿用 pom.xml 的 finalName。若 URL 使用仓库名会导致 404。

### 4. 业务验证建议

用同一款测试商品登记入库、销售与退货，核对每一步库存。未预置 manager 和 staff 账号，需按对应登录查询在隔离库初始化。

## 适用范围

已核对源码入口、数据库表名和配图路径。以上为本地复现步骤，未完成整套系统的编译、数据库导入与联机测试。旧依赖及原有权限逻辑需要进一步审查，仅建议在隔离环境学习。请使用虚构数据，不要开放公网访问。

## 许可

自有代码使用 [MIT](LICENSE)。保留原作者注释，第三方库、界面组件与素材按各自许可使用。
