# 基于SpringBoot+Vue的宠物健康管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向宠物医院与社区养宠服务场景的宠物健康管理系统，针对传统宠物诊疗挂号排队繁琐、病历与处方分散不透明、疫苗驱虫提醒缺失及药品库存难监管等痛点，将宠物建档、在线预约挂号、兽医接诊开方、疫苗健康提醒、健康科普与数据大盘整合于一体，构建“宠物建档—预约挂号—诊疗开方—疫苗提醒—运营监管”的完整服务闭环。

系统采用 Spring Boot + Vue 3 前后端分离架构，结合 JWT 实现宠物主人、兽医与管理员三端角色隔离与路由守卫；支持按医生时段校验挂号冲突、电子病历关联处方明细及药品库存联动，并配备 ECharts 运营看板，适合作为毕业设计、课程设计与智慧医疗信息化实践参考。

## 主要功能模块

- **统一认证与权限管理**：支持宠物主人、兽医与管理员三类角色登录注册，基于 JWT 无状态鉴权实现前后台路由与接口权限隔离
- **宠物健康档案管理**：支持主人维护爱宠基本信息、头像上传与成长状态，管理员可全量检索并规范管理平台宠物档案
- **在线预约挂号服务**：支持按科室与兽医筛选出诊医生、查看履历并按预约时段提交挂号，提供我的预约进度跟踪与取消功能
- **兽医诊疗工作台**：兽医可查看待诊队列并一键接诊，完成诊断结论、治疗方案录入及标准电子病历的在线开具
- **处方与药品管理**：诊疗过程中关联开具处方用药明细，管理员支持药品档案录入、价格维护与库存数量动态监管
- **疫苗与健康提醒**：记录宠物疫苗接种明细与接种时间，结合健康提醒机制对疫苗接种及驱虫日程进行到期自动提示
- **健康科普与公告资讯**：支持管理员发布养宠健康科普文章与系统公告，宠物主人在前台首页及专栏页面在线浏览详情
- **后台人员与排班管理**：管理员统一维护平台用户账号、兽医专家资料及启用状态，并支持对预约单据进行统筹核查与调度
- **运营统计可视化大盘**：基于 ECharts 统计平台宠物数量、预约诊疗趋势与药品消耗概况，为管理人员提供直观的运营分析视图

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3.5 + Vue Router + Pinia + Element Plus + Vite 5 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E5%AE%A0%E7%89%A9%E6%A1%A3%E6%A1%88%E7%AE%A1%E7%90%86.png" alt="宠物档案管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E9%A2%84%E7%BA%A6%E6%8C%82%E5%8F%B7%E9%A1%B5%E9%9D%A2.png" alt="预约挂号页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E5%85%BD%E5%8C%BB%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="兽医工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E8%AF%8A%E7%96%97%E7%97%85%E5%8E%86%E5%BC%80%E5%85%B7.png" alt="诊疗病历开具" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E8%8D%AF%E5%93%81%E4%BF%A1%E6%81%AF%E7%AE%A1%E7%90%86.png" alt="药品信息管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/pethealthy/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
