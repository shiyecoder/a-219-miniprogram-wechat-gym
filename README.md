# 基于SpringBoot+微信小程序的健身房管理系统

**项目编号** `A-219`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-219，基于SpringBoot+微信小程序的健身房管理系统」。具体材料以回复为准。

## 项目简介

会员可以通过微信小程序浏览课程与教练信息、选择排期班次预约课程并余额支付、发表评价、收藏感兴趣的内容、管理订单和余额。

管理员可以通过Web端管理教练、课程（含排期和器材关联）、场地、器材、用户（含会员等级/状态/余额充值）、订单、通知公告、评论审核、意见反馈等。

为管理员提供课程、用户、Coach、评论、公告、场馆等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**系统特点**

- **三端协同**　微信小程序（用户端）+ Web管理后台（管理员端）+ Web教练门户（教练端），一套系统服务三种角色。
- **评论资格校验**　用户完成课程后才能评价课程，完成教练的任意课程后才能评价教练，确保评价的真实性。
- **余额支付系统**　用户通过6位数字支付密码进行余额支付，支持充值和退款，所有资金变动均有流水记录。
- **课程排期管理**　一个课程可设置多个班次，每个班次关联场地和时间段，系统自动检测场地时间冲突。
- **状态驱动**　28 个字段使用枚举值表达业务状态（如 admin.role、admin.status、user.gender），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　公告标题 / 公告内容 / 类型：1-通知 2-公告 3-活动 / 封面图片 / 是否置顶：0-否 1-是 / 状态：0-草稿 1-已发布 / 浏览次数 / 发布者ID。

- **展示列**　器材名称 / 器材分类 / 器材图片 / 器材描述 / 数量 / 存放位置 / 状态：0-维修中 1-正常 2-已报废 / 购买日期。

- **展示列**　课程名称 / 教练ID / 课程分类 / 课程封面 / 课程描述 / 课程时长(分钟) / 最大人数 / 当前报名人数。

- **展示列**　微信openid / 用户名 / 密码 / 昵称 / 头像 / 手机号 / 性别：0-未知 1-男 2-女 / 生日。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

系统使用AOP切面 + 自定义注解的方式自动记录管理端操作日志，无需在每个Controller方法中手动编写日志代码。

通过唯一索引 uk_user_target (user_id, target_type, target_id) 防止重复收藏。

createOrder —— 提交申请/预约，对应接口 POST /wx/order/create。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

**微信小程序技术栈**

- **微信原生小程序框架**　使用WXML/WXSS/JS进行开发。
- **自定义TabBar**　自定义底部导航栏组件。
- **微信登录接口**　支持jscode2session微信授权登录。

## 界面截图

[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/01.jpg)
[![演示视频 00:41](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/02.jpg)

[![微信开发者工具界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/03.jpg)
[![Navicat管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/04.jpg)

[![小程序首页与课程浏览界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/05.jpg)
[![小程序课程预约详情界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/06.jpg)

[![教练端工作台概览图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/07.jpg)
[![教练课程排班管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/08.jpg)

[![教练端学员核销列表图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/09.jpg)
[![Web后台管理员数据大盘图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-219/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-219」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
