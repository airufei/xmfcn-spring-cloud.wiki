## 1、必须启动的项目：

   1）xmfcn-spring-cloud-eureka 作为注册中心，提供服务注册于发现，默认8081。

   2）xmfcn-spring-cloud-sys-service 作为公共服务系统，提供kafka消息生产，缓存、字典、ES存储与统计等相关功能。

## 2、可选启动项目：

   1）xmfcn-spring-cloud-zuul  作为统一网关，如果需要外部环境访问微服务系统，则需要经过网关系统zuul来分发请求，默认端口8082。例如：访 
     问job-admin,访问地址为：http://localhost:8082/job

   2）xmfcn-spring-cloud-job-admin 作为任务调度系统，定时任务管理与调度，任务调度日志的查询，任务调度报表展示，字典功能、系统日志搜索 
      与报表等功能。负责系统调度与系统监控相关的功能。

   3）xmfcn-spring-cloud-job-service 任务执行系统，经过调度系统调度的任务在此执行具体的任务，并通知任务调度中心执行任务的情况。也负责 
      kafka消息消费功能。