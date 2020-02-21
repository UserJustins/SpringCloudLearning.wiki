## 一、Eureka的服务端搭建
### 1、添加Eureka的场景启动器
```pom
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
        </dependency>
```
### 2、yml的简单配置
```properties
server:
  port: 8761 #服务的端口
eureka:
  instance:
    hostname: localhost #IP地址
  client:
    registerWithEureka: false #是否将自身的这个项目注册到Eureka中
    fetchRegistry: false #不从其他的注册中心取回服务地址
    serviceUrl:
      defaultZone:  http://${eureka.instance.hostname}:${server.port}

```
### 3、启动类标注@EnableEurekaServer
```Java

package com.duheng;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class MicroservicecloudEureka8761Application {

    public static void main(String[] args) {
        SpringApplication.run(MicroservicecloudEureka8761Application.class, args);
    }

}
```
### 4、测试访问
http://localhost:8761/

## 二、服务注册进Eureka
### 1.EurekaClient的相关配置
```pom
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
```
```yml
server:
  port: 8001

#项目的实例名称
spring:
  application:
    name: Service-8001
#数据库的相关配置
  datasource:
    password: root
    username: root
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost:3306/microservice-dept?serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
#mapper.xml的路径
mapper-locations: classpath:mapper/*.xml



#EurekaClient
eureka:
  client:
    serviceUrl:
     defaultZone: http://localhost:8761/eureka

```
**@EnableEurekaClient**
```java
@SpringBootApplication
@MapperScan("com.duheng.mapper")//扫描Mapper接口
@EnableEurekaClient
public class MicroservicecloudService8001Application {

    public static void main(String[] args) {
        SpringApplication.run(MicroservicecloudService8001Application.class, args);
    }

}

```
## 3、Eureka的集群
### 1、创建工程
```pom
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
        </dependency>
```
### 2、yml的简单配置还有就是启动类的@EnableEurekaServer不要忘了
127.0.0.1在host文件配置过
**127.0.0.1  eureka8761.com**
**127.0.0.1  eureka8762.com**
**127.0.0.1  eureka8763.com**
每个Eureka实例中要包含其他两个实例的地址
```yml
server:
  port: 8763 #服务的端口
eureka:
  instance:
    hostname: eureka8763.com #Eureka的实例名称
  client:
    registerWithEureka: false #是否将自身的这个项目注册到Eureka中
    fetchRegistry: false #不从其他的注册中心取回服务地址
    serviceUrl:
      defaultZone: http://eureka8762.com:8762/eureka/,http://eureka8761.com:8761/eureka/

```
## 三、Eureka中服务的信息完善,即Eureka客户端的相关配置
```yml

server:
  port: 8001

spring:
  cloud:
    client:
      ipAddress: localhost
  application:
    name: App_Dept
  datasource:
    password: root
    username: root
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost:3306/microservice-dept?serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
#Mapper的xml文件的路径
mapper-locations: classpath:mapper/*.xml
#EurekaClient的相关配置
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka #注册中心Eureka实例地址
  instance:
    #服务的实例ID是否显示IP地址
    prefer-ip-address: true
    #服务在Eureka中显示的格式IP + port
    instanceId: ${spring.cloud.client.ipAddress}:${server.port}

```






















