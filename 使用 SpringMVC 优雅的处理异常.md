原创, baozun wiki 首发

你也可以在 iteye 上 以及开源中国社区 查看该文章



## 背景

小黄: 不同的  Controller 出现不同的异常,我想要做不一样的动作, 能不能优雅的实现, 简单配置下就可以实现?

比如   com.feilong.psi.controller.channel.ChannelController 



如果 出现  com.feilong.psi.exception.SignNotEqualsException 那么跳转到404 页面

如果出现  com.feilong.psi.exception.TradeStatusCanNotPayException 那么跳转到 首页



## 实现



第一步 , 项目依赖 feilong  spring



注





```XML

<project>


	....
	<properties>
		<version.feilong-spring>4.0.3</version.feilong-spring>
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
			<artifactId>feilong-spring-all</artifactId>
			<version>${version.feilong-spring}</version>
		</dependency>
		....
	</dependencies>
	....
```