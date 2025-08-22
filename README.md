<p><h1 align="center">基于Java+springboot的超市管理系统</h1></p>

- <b>完整代码获取地址：从戎源码网 ([https://armycodes.com/](https://armycodes.com/))</b>
- <b>技术探讨、资料分享，请加QQ群：692619798</b> 
- <b>作者微信：19941326836  QQ：952045282</b> 
- <b>承接计算机毕业设计、Java毕业设计、Python毕业设计、深度学习、机器学习</b>
- <b>选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 一条龙服务</b>
- <b>所有选题地址 ([https://github.com/YuLin-Coder/AllProjectCatalog](https://github.com/YuLin-Coder/AllProjectCatalog)) </b>

## 一、系统介绍

本系统分为管理员、收银员两种角色(角色菜单可自己添加修改)

收银员角色包含以下功能：
- 登录、个人中心、密码修改、收银台、账单查询、库存查询

管理员角色包含以下功能：
- 登录、收银台、销售账单管理、库存管理、商品分类管理、供应商管理、个人中心、密码修改
- 用户管理、菜单管理、部门管理、角色管理、在线用户查询、数据监控、缓存监控

## 二、所用技术

后端技术栈：

- springboot
- mybatis
- mysql
- shiro

前端技术栈：

- thymeleaf
- bootstrap
- html


## 三、环境介绍

基础环境 :IDEA/eclipse, JDK 1.8, Mysql5.7及以上,Maven3.6

所有项目以及源代码本人均调试运行无问题 可支持远程调试运行

## 四、页面截图

![contents](./picture/picture1.png)
![contents](./picture/picture2.png)
![contents](./picture/picture3.png)
![contents](./picture/picture4.png)
![contents](./picture/picture5.png)
![contents](./picture/picture6.png)
![contents](./picture/picture7.png)
![contents](./picture/picture8.png)
![contents](./picture/picture9.png)
![contents](./picture/picture10.png)
![contents](./picture/picture11.png)
![contents](./picture/picture12.png)
![contents](./picture/picture13.png)
![contents](./picture/picture14.png)
![contents](./picture/picture15.png)
![contents](./picture/picture16.png)
![contents](./picture/picture17.png)
![contents](./picture/picture18.png)

## 五、浏览地址
前台访问地址：http://localhost:8076/

-收银员账号/密码：lisi/123456

-管理员账号/密码：admin/123456

## 六、部署教程

1. 使用Navicat或者其它工具，在mysql中创建对应名称的数据库，并执行项目的sql文件；

2. 使用IDEA/Eclipse导入supermarket项目，若为maven项目请选择maven，等待依赖下载完成；

3. 进入src/main/resources修改application-druid.yml里面的数据库配置和application.yml里面的redis配置

4. 启动后端项目



