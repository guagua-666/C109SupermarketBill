<p><h1 align="center">109.超市账单管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于jsp+servlet的超市账单管理系统：前端 jsp，后端 servlet，角色分为管理员、普通用户；集成账单管理、供应商管理、用户管理等功能于一体的系统。


基本功能：登录、退出
账单管理：账单列表查询，按商品名称搜索，按是否付款检索，添加账单数据，修改，删除
供应商管理：供应商列表查询，按名称搜索，按供应商描述搜索，添加供应商数据，修改，删除
用户管理：用户信息列表查询，按用户名称搜索，添加用户，查看详情，修改和删除

### 访问与账号

- 访问地址：http://localhost:8080/supermarket/
- 管理员：1 123456
- 普通用户：2 123456

### 技术实现

- 前端：JSP / jQuery
- 后端：Servlet + JDBC
- 数据访问：JDBC
- 项目类型：JSP / Servlet Web 应用

### 核心代码模块

- 核心类：BillDelServlet、LoginServlet、ModifyInsertServlet、ProviderDelServlet、ProviderInsertServlet、SelectBillServlet、SelectContBillServlet、SelectContProviderServlet、SelectContUsertServlet、SelectProviderServlet、SelectUsertServlet、UserAddInsertServlet
- 页面文件：login.jsp、admin_bill_list.jsp、admin_index.jsp、admin_left.jsp、admin_top.jsp、modify.jsp、providerAdd.jsp、providerAdmin.jsp、userAdd.jsp、userAdmin.jsp

### 主要功能

- 核心处理类 / 入口：BillDelServlet、LoginServlet、ModifyInsertServlet、ProviderDelServlet、ProviderInsertServlet、SelectBillServlet、SelectContBillServlet、SelectContProviderServlet
- 页面入口：login.jsp、admin_bill_list.jsp、admin_index.jsp、admin_left.jsp、admin_top.jsp、modify.jsp、providerAdd.jsp、providerAdmin.jsp

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)