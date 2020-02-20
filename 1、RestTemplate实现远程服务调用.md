Welcome to the SpringCloudLearning wiki!
## 一、序言
说明:该项目是为了学习SpringCloud以及SpringCloud相关组件,该文章将详细记录学习过程中项目结构的演变(单一应用-->单一应用垂直拆分--->微服务），循环渐进的学习。   
数据库：一个个微服务相当于一个独立的应用，因此也可以单独的连接不同数据库；为了在微服务集群中更好、更方便的展示负载均衡的效果，我觉的一下的操作是必要的：每个微服务将连接不同的数据库，每个数据库的名称都刻意的进行标号，每个数据库中的表中都有一个database_name字段来记录当前的表是哪个数据库的（DATABASE（）函数）。这样客户端调用了哪个服务，我们就可以用database_name的值就行判断了。     

有了上面数据结构的准备，现在就开始吧！    
## 二、单一应用
### 1.项目搭建
    构建一个maven父工程，创建一个springBoot的子项目（microservicecloud-service-8001），从持久层到业务层再到控制层写上来，实现handle的调用
```properties
server.port=8001


spring.datasource.password=root
spring.datasource.username=root
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/microservice-dept?serverTimezone=UTC

mybatis.mapper-locations=classpath:mapper/*.xml

spring.datasource.type=com.alibaba.druid.pool.DruidDataSource

```
## 三、垂直拆分
### 1.拆分
    将entity和公共模块抽取到microservice-api工程中,microservicecloud-service-8001中引入api的jar。

### 2.创建microservicecloud-web-8080用于调用远程服务microservicecloud-service-8001

    此时application.properties中什么也不用配置，只需要将RestTemplate组件添加到Spring容器中实现远程Handler方法调用
```Java
package com.duheng.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

/*************************
 Author: 杜衡
 Date: 2020/2/20
 Describe:
       RestTemplate是Spring提供的用于访问Rest服务的客户端，
 RestTemplate提供了多种便捷访问远程Http服务的方法,能够大大提高客户端的编写效率
 *************************/
@Configuration
public class RestTemplateConfig {
    @Bean
    public RestTemplate getRestTemplate(){
        return new RestTemplate();
    }
}
```
### 3.编写Controller实现远程调用
```Java
package com.duheng.controller;

import com.duheng.entity.Dept;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import java.util.List;

/*************************
 Author: 杜衡
 Date: 2020/2/20
 Describe:
 *************************/
@RestController
public class DeptController {

    public static final String URI_PREFIX = "http://localhost:8001/";

    @Autowired
    private RestTemplate restTemplate;
    @GetMapping("/gets")
    public List<Dept> getAll(){
        //URL：远程的服务的controller中requestMapping
        return restTemplate.getForObject(URI_PREFIX+"service/gets", List.class);
    }
}
```
    

    

