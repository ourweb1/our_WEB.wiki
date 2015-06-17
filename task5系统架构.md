# 系统架构图
![系统架构图](https://github.com/ourweb1/our_WEB/blob/master/%E6%9E%B6%E6%9E%84/%E6%9E%B6%E6%9E%84%E5%9B%BE.PNG)


# 架构说明
采用MVC的架构
  * 采用struts2来做Controller , 通过它的Dispatcher过滤器 ， 将相应的http请求映射到相应的Action
    同时传入的请求参数会被封装成VO对象传入到Action中！然后Action会通过调用相应的Service中的方法完成相应的
    业务逻辑，Service是专门用来处理业务逻辑，在Service中，它通过调用DAO中方法，完成与数据库的交互，DAO是直接与
    数据库交互。
  * 采用JSP做表示层
  * model则是与系统相关的实体类