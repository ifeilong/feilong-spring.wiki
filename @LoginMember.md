## 1.背景

某商城的代码

![](http://i.imgur.com/N9GKdI0.png)

可以看出,表达的意思是在方法体里面取到 `当前登陆会员的 id`,用于后续操作

## 2.问题

作为一个非处女座的"处女座"程序员,看到上述代码,会感到很别扭

1.	代码不优雅
1.	可不可以直接在方法里面写memberId参数呢?

## 3.简单配置

使用 `feilong-spring-web`项目

### 3.1 maven 依赖

```XML

	<project>
	
		....
		<properties>
			<version.feilong-platform>1.10.4</version.feilong-platform>
			....
		</properties>
		
		....
		<repositories>
			<repository>
				<id>feilong-repository</id>
				<url>https://raw.github.com/venusdrogon/feilong-platform/repository</url>
			</repository>
		</repositories>
		
		....
		<dependencies>
			....
			<dependency>
				<groupId>com.feilong.platform.spring</groupId>
				<artifactId>feilong-spring-web</artifactId>
				<version>${version.feilong-platform}</version>
			</dependency>
			....
		</dependencies>
		
		....
		
	</project>
```

### 3.2 spring mvc 配置

spring mvc 配置  `com.feilong.spring.web.servlet.mvc.method.annotation.LoginMemberHandlerMethodArgumentResolver`

![](http://i.imgur.com/Ylvy58b.png)

### 3.3 参数说明

属性名称 | 描述 | 类型
:---- 	| :---------| :---------
sessionKey  | 在session中保存的标识用户session对象的key | String
sessionMemberClass  | session 里面存放的 用户对象类型 | Class
sessionMemberIdName  | 对象的主键名称 | String

## 4.使用

现在你可以这么写

![](http://i.imgur.com/VhmQHTJ.png)

## 5.内部原理

1. 如果session中的 `sessionKey` 是 null,那么直接返回null; 
1. 如果标识的是session对象本身 `sessionMemberClass`,那么直接获取返回; 
1. 如果标识的是session对象中的某个字段 `sessionMemberIdName`,那么提取该字段返回; 
1. 如果没有配置 `sessionMemberIdName`,那么返回null. 

--完

