# 基于SpringBoot+Vue的基于springboot菜谱点评系统

**项目编号** `A-100`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-100，基于SpringBoot+Vue的基于springboot菜谱点评系统」。具体材料以回复为准。

## 项目简介

本系统是一个基于SpringBoot+MyBatis+Vue3+ElementPlus的菜谱点评管理系统。系统提供菜谱管理、分类管理、用户点评、收藏管理、用户管理、角色权限管理等功能，支持管理员和普通用户两种角色。

后端由 RecipeReviewController、ReviewLikeController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　拥有系统所有功能权限，可管理所有数据。
- **普通用户(user)**　可浏览菜谱、发表点评、收藏菜谱、管理个人信息。
- **角色列表**　分页展示所有角色。
- **新增角色**　添加角色（角色名称、角色标识、描述）。
- **删除角色**　删除角色（有关联用户时提示不可删除）。
- **分配菜单**　为角色分配菜单权限（树形多选）。

#### 核心功能

**首页仪表盘（管理员）**

- **用户统计卡片**　显示用户总数、本月新增用户数。
- **菜谱统计卡片**　显示菜谱总数、本月新增菜谱数。
- **点评统计卡片**　显示点评总数、本月新增点评数。
- **收藏统计卡片**　显示收藏总数、本月新增收藏数。
- **菜谱分类饼图**　按分类展示菜谱数量占比。
- **近7天点评趋势折线图**　展示近7天每天的点评数量趋势。
- **菜谱评分TOP10柱状图**　展示评分最高的前10个菜谱。
- **近6个月用户增长趋势图**　展示近6个月每月的用户注册数量。
- **点评评分分布图**　展示1-5分各评分段的点评数量。

**菜谱分类管理（管理员）**

- **分类列表**　分页展示所有菜谱分类，支持按分类名称搜索。
- **新增分类**　添加菜谱分类（分类名称、分类图片、排序号、描述、状态）。
- **删除分类**　删除菜谱分类（有关联菜谱时提示不可删除）。

**菜谱管理（管理员）**

- **菜谱列表**　分页展示所有菜谱，支持按名称、分类筛选。
- **新增菜谱**　添加菜谱（名称、分类、封面图片、食材、烹饪步骤、烹饪时间、难度、描述）。

**点评管理（管理员）**

- **点评列表**　分页展示所有点评，支持按菜谱名称、用户名、评分筛选。
- **删除点评**　管理员可删除违规点评。
- **点评回复**　管理员可对点评进行回复。

**收藏管理（管理员）**

- **收藏列表**　分页展示所有收藏记录，支持按用户名、菜谱名称筛选。
- **删除收藏**　管理员可删除收藏记录。

**用户管理（管理员）**

- **用户列表**　分页展示所有用户，支持按用户名、角色筛选。
- **新增用户**　添加用户（用户名、密码、昵称、头像、邮箱、手机号、角色）。

**菜单管理（管理员）**

- **菜单列表**　树形展示所有菜单。
- **新增菜单**　添加菜单（菜单名称、父级菜单、路由路径、组件路径、图标、排序号、状态）。
- **删除菜单**　删除菜单（有子菜单时提示不可删除）。
- **注意**　菜单管理和分配菜单界面中隐藏"菜单管理"选项。

- **菜谱详情**　查看菜谱详细信息（食材、步骤、评分等）。

- **发表点评**　对菜谱发表点评（评分1-5分、点评内容、点评图片）。

- **收藏列表**　分页展示用户收藏的所有菜谱。

**个人信息管理**

- **查看个人信息**　查看当前登录用户的个人信息。
- **修改个人信息**　修改昵称、邮箱、手机号等基本信息。
- **上传头像**　上传个人头像，上传后右上角实时同步显示。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-100/09.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
