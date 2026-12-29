# 基于 Spring Boot 的网上水果蔬菜商城系统设计与实现

> 《信息检索与科技论文写作》期末作业 —— 课程项目仓库
>
> 学生：范耀鸿　学号：202442020250　专业：软件工程　指导教师：李莹

## 项目简介

本项目是毕业设计（论文）《基于 Spring Boot 的网上水果蔬菜商城系统设计与实现》的配套工程仓库，
包含论文、答辩 PPT、软件工程文档、数据库初始化脚本、核心源代码与接口文档。

系统采用 **前后端分离** 的 B/S 架构：

- 后端：Java 17、Spring Boot 3.0、MyBatis-Plus 3.5、MySQL 8.0、JWT、BCrypt
- 前端：Vue 3、Vue Router、Pinia、Element Plus、Axios、Vite
- 功能：注册登录、商品浏览、购物车、订单（下单 / 模拟支付 / 取消 / 确认收货）、地址、收藏、评价；
  管理端提供商品管理、订单处理、用户管理与数据统计。

## 仓库结构

```
fruit-vegetable-mall/
├── README.md
├── 论文/
│   └── 202442020250范耀鸿基于Spring Boot的网上水果蔬菜商城系统设计与实现.pdf
├── 答辩PPT/
│   └── 202442020250范耀鸿-答辩PPT-基于Spring Boot的网上水果蔬菜商城系统设计与实现.pptx
├── 软件工程文档/
│   ├── 01-开题报告（文献综述）.md
│   ├── 02-需求分析文档.md
│   ├── 03-系统设计文档（总体与详细设计）.md
│   ├── 04-系统实现说明.md
│   ├── 05-系统测试报告.md
│   ├── 06-总结与展望.md
│   ├── 07-系统接口文档.md
│   └── 08-安装部署说明与用户使用手册.md
├── 数据库/
│   ├── schema.sql      -- 建库建表脚本（9 张业务表）
│   └── seed.sql        -- 演示数据
└── 源码/
    ├── backend/        -- Spring Boot 后端（pom.xml + 分层代码）
    └── frontend/       -- Vue 3 前端（package.json + 主要页面/路由）
```

## 数据库设计要点

- 9 张业务表：`t_user`、`t_address`、`t_category`、`t_product`、`t_cart`、`t_order`、`t_order_item`、`t_review`、`t_favorite`
- 订单状态：`PENDING_PAYMENT → PAID → SHIPPED → COMPLETED`，可 `CANCELLED`，退款 `REFUNDING → REFUNDED`
- 金额字段使用 `DECIMAL(10,2)`，字符集 `utf8mb4`，存储引擎 InnoDB
- 下单时采用条件更新 `UPDATE t_product SET stock = stock - #{n} WHERE id = #{id} AND stock >= #{n}` 防止超卖

## 运行方式（概要）

1. 执行 `数据库/schema.sql`、`数据库/seed.sql` 初始化 MySQL 8.0；
2. 修改 `源码/backend/src/main/resources/application.yml` 中的数据源账号密码；
3. 后端：`cd 源码/backend && mvn spring-boot:run`（默认 8080）；
4. 前端：`cd 源码/frontend && npm install && npm run dev`（默认 5173）；
5. 浏览器访问前端地址，管理员账号见 `seed.sql`（admin / 123456）。

详细步骤见 `软件工程文档/08-安装部署说明与用户使用手册.md`。

## 说明

- 本仓库为课程作业提交所用项目仓库，论文为终稿，配套文档与源码按论文设计整理。
- 文档为 Markdown 格式，可用任意 Markdown 阅读器或 VS Code 打开。
