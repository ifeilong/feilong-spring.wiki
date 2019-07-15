> 如何优雅的输出@RequestMapping 路径信息? 以便分析统计使用

## 1. 背景

有时我们需要知道整个网站到底有多少 url 地址, 这些 url 地址分别有多少是 json ,有多少是普通的请求, 又有多少是 get ,多少是 post ,以便分析用来加 缓存,或者安全权限控制等等

## 2.目标

![](http://venusdrogon.github.io/feilong-platform/mysource/spring/ContextRefreshedHandlerMethodInfoEventListener.jpg)


## 3. 实现

### 3.1 step 1 依赖 feilong-spring-all

```XML

<properties>
	...
	<version.feilong-spring>4.0.6</version.feilong-spring>
	...
</properties>


<dependencies>
	...
	<!-- feilong-spring-all -->
	<dependency>
		<groupId>com.feilong.platform.spring</groupId>
		<artifactId>feilong-spring-all</artifactId>
		<version>${version.feilong-spring}</version>
	</dependency>
	...
<dependencies>
```

### 3.2 step2 spring mvc xml 添加配置

```XML
...
<!-- 启动的时候,显示路径 method等 信息 -->
<bean id="contextRefreshedHandlerMethodInfoEventListener" class="com.feilong.spring.web.event.ContextRefreshedHandlerMethodInfoEventListener">
	<property name="annotationAndAnnotationToStringBuilderMap">
		<map>
			<entry key="com.feilong.spring.web.servlet.interceptor.clientcache.ClientCache">
				<bean class="com.feilong.spring.web.servlet.interceptor.clientcache.ClientCacheToStringBuilder" />
			</entry>
		</map>
	</property>
</bean>
...

```

## 4. 输出 cvs 格式文件
