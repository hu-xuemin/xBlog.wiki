Welcome to the xBlog wiki!

软件环境：MYSQL + spring + springmvc + html +javascript

开发工具： Eclipse + WebStorm + Tomcat +MYSQL

项目描述：个人博客网站(www.huxuemin.com)：

项目结构：web层，应用层，领域层，数据访问层。

1、应用层承担部分权限验证等功能，领域层封装业务流程.

2、数据访问层包含关系对象数据映射器、资源库及工作单元。数据查询操作通过资源库将领域层与数据映射器分离。数据提交通过工作单元批量提交更改。

3、web层使用springmvc框架提供一个rest架构API。

4、前端使用jquery访问api。
