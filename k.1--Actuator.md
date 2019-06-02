因为Spring Boot简化了配置,是整个应用的实例创建和依赖关系等信息都被离散到了各个配置类的注解上，这使得我们分析整个应用中资源和实例的各种关系变得非常的困难。

> http://blog.didispace.com/spring-boot-actuator-1/


在Spring Boot的众多Starter POMs中有一个特殊的模块，它不同于其他模块那样大多用于开发业务功能或是连接一些其他外部资源。它完全是一个用于暴露自身信息的模块，所以很明显，它的主要作用是用于监控与管理，它就是：spring-boot-starter-actuator。

我们可以实时的获取应用的各项监控指标，比如：访问/health端点，我们可以获得如下返回的应用健康信息：
```json
{
    "status": "UP"
}
```

为了安全起见,默认情况下Actuator 只开放了两个端点 /actuator/health 和 /actuator/info.

如果想看到全部的,例如`/actuator/beans`,配置文件可以配置如下

```
management.endpoints.web.exposure.include=*
```

也可以根据名字单独配置
```
management.endpoints.web.exposure.include=health,beans
```


> 参考   
> http://www.ityouknow.com/springboot/2018/02/06/spring-boot-actuator.html   
> http://blog.didispace.com/spring-boot-actuator-1/  