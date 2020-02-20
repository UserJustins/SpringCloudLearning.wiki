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




























