> 网站怎么配置seo的(`title`,`keywords`,`description`)功能?

## 1.seo 简介

`SEO` 由`Search Engine Optimization`缩写而来, 中文意译为 `搜索引擎优化`。

> `SEO` 是指通过对网站内部调整优化及站外优化,使网站满足搜索引擎收录排名需求,在搜索引擎中提高关键词排名,从而把精准用户带到网站,获得免费流量,产生直接销售或品牌推广。

其中,有一项  `META标签优化` 比较重要

名称 | 作用
:---- 	| :---------
title  | 可定义文档的标题。<br>浏览器把它放置在浏览器的标题栏或状态栏上。<br>收藏夹或书签列表
keywords  | 为文档定义了一组关键字。<br>某些搜索引擎在遇到这些关键字时,会用这些关键字对文档进行分类
description  | 提供的网页简短描述,通常是为搜索引擎描述网页使用的；<br>不能太长,应该保持在140-200个字符或者100个左右的汉字；<br>不要定义与网页内容无关的简短描述；

## 2.简单配置

> 所有的页面都是用同样的值, 我该怎么配置呢?

### 2.1 第1步,准备1个配置文件  `seo.properties`

内容如下:

```properties
seo.defaultSeoTitle=ESPRIT 官方购物网站
seo.defaultSeoKeywords=ESPRIT 官方购物网站
seo.defaultSeoDescription=ESPRIT 官方购物网站
```

### 2.2 第2步,配置 spring 拦截器

```XML

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:aop="http://www.springframework.org/schema/aop" xmlns:util="http://www.springframework.org/schema/util" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
		http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd
		http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
		http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
		">

	<util:properties id="p_seo" location="classpath:config/${spring.profiles.active}/seo.properties"></util:properties>

	<!-- 自定义的拦截器 -->
	<mvc:interceptors>

		<!-- SeoInterceptor -->
		<mvc:interceptor>

			<!-- 排除掉 json请求 -->
			<mvc:mapping path="/**" />
			<mvc:exclude-mapping path="/**/*.json" />

			<bean class="com.feilong.spring.web.servlet.interceptor.seo.StandardSeoInterceptor">
				<!-- seoViewCommand在 作用域里面的名称,默认是 seoViewCommand,不建议修改 -->
				<!-- <property name="seoViewCommandRequestAttributeName" value="seoViewCommand" /> -->

				<property name="defaultSeoViewCommand">
					<bean class="com.feilong.spring.web.servlet.interceptor.seo.DefaultSeoViewCommand">
						<!-- 默认的 SeoTitle -->
						<property name="seoTitle" value="#{p_seo['seo.defaultSeoTitle']}" />

						<!-- 默认的 SeoKeywords -->
						<property name="seoKeywords" value="#{p_seo['seo.defaultSeoKeywords']}" />

						<!-- 默认的 SeoDescription -->
						<property name="seoDescription" value="#{p_seo['seo.defaultSeoDescription']}" />
					</bean>
				</property>
			</bean>
		</mvc:interceptor>
	</mvc:interceptors>
</beans>

```

### 2.3 第3步,页面中使用

```html
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8"%>

....
<!DOCTYPE html>
<html lang="zh-CN">
<head>
....
<%-- see com.feilong.spring.web.servlet.interceptor.SeoViewCommand--%>
<meta name="keywords" content="${seoViewCommand.seoKeywords}" />
<meta name="description" content="${seoViewCommand.seoDescription}" />

<title>${seoViewCommand.seoTitle}</title>

</head>
<body>
...
</body>
</html>

```

这样就可以显示 `seo` 信息了

效果

![](http://i.imgur.com/TjRwZ8p.png)


## 3. 定制

> 上面的全局配置我晓得了, 但是我的首页的 `title` 信息不同,我该怎么做呢?

可以在`@RequestMapping` 方法体里,定制 `seoViewCommand`,示例

![](http://i.imgur.com/pS99gNJ.png)

并将 `SeoviewCommand` 存入到 `model` 或者 `request` 作用域即可

**PS:** 不care作用域属性名字,会自动提取类型

你可以设置一个或者全部的属性,如果有属性没有设置值或者 null or empty,会使用配置文件默认的值

## 4. 国际化

> 哥 ,我的网站是 国际化网站,切换不同的语言要显示不同的seo信息,咋整啊?

### 4.1 首先修改下 xml 配置

```XML
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:aop="http://www.springframework.org/schema/aop" xmlns:util="http://www.springframework.org/schema/util" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.2.xsd
		http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-3.2.xsd
		http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.2.xsd
		http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
		">

	<!-- 自定义的拦截器 -->
	<mvc:interceptors>

		<mvc:interceptor>

			<!-- 排除掉 json请求 -->
			<mvc:mapping path="/**" />
			<mvc:exclude-mapping path="/**/*.json" />

			<bean class="com.feilong.spring.web.servlet.interceptor.seo.StandardSeoInterceptor">
				<!-- seoViewCommand在 作用域里面的名称,默认是 seoViewCommand,不建议修改 -->
				<property name="seoViewCommandRequestAttributeName" value="seoViewCommand" />

				<property name="keyNameSeoTitle" value="seo.defaultSeoTitle" />
				<property name="keyNameSeoKeywords" value="seo.defaultSeoKeywords" />
				<property name="keyNameSeoDescription" value="seo.defaultSeoDescription" />

			</bean>
		</mvc:interceptor>
	</mvc:interceptors>
</beans>
```

这里使用

```xml
<property name="keyNameSeoTitle" value="seo.defaultSeoTitle" />
<property name="keyNameSeoKeywords" value="seo.defaultSeoKeywords" />
<property name="keyNameSeoDescription" value="seo.defaultSeoDescription" />
```

来替代

```XML
<property name="defaultSeoViewCommand">
	<bean class="com.feilong.spring.web.servlet.interceptor.seo.DefaultSeoViewCommand">
		<!-- 默认的 SeoTitle -->
		<property name="seoTitle" value="#{p_seo['seo.defaultSeoTitle']}" />

		<!-- 默认的 SeoKeywords -->
		<property name="seoKeywords" value="#{p_seo['seo.defaultSeoKeywords']}" />

		<!-- 默认的 SeoDescription -->
		<property name="seoDescription" value="#{p_seo['seo.defaultSeoDescription']}" />
	</bean>
</property>
```

`keyNameSeoTitle`,`keyNameSeoKeywords`,`keyNameSeoDescription` 三个属性可以获取 i18n配置文件里面的值

此时 `i18n` 配置信息如下

### 4.2 i18N 配置文件

`seo_en.properties`

```properties
seo.defaultSeoTitle=NBAStore.hk
seo.defaultSeoKeywords=NBA Store
seo.defaultSeoDescription=NBA Store
```

`seo_zh_CN.properties`

```properties
seo.defaultSeoTitle=NBA 官方商城
seo.defaultSeoKeywords=NBA 官方商城
seo.defaultSeoDescription=NBA 官方商城
```

**PS:** 目前程序是使用  `applicationContext.getMessage(keyNameSeoDescription, null, locale)` 来加载配置文件的,所以上面的i18n文件需要被 spring messagesource 进行管理,

比如

## 4.3 `springmvc-messageSource.xml`

```XML
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
	xmlns:context="http://www.springframework.org/schema/context" xmlns:aop="http://www.springframework.org/schema/aop" xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.2.xsd
        http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.2.xsd
        http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
        ">

	<!-- 国际化的配置文件 -->
	<!-- 根据反射机制从BeanDefinitionRegistry中找出名称为“messageSource”且类型为org.springframework.context.MessageSource的Bean,将这个Bean定义的信息资源加载为容器级的国际化信息资源 -->
	<!-- 其Bean名称只能为messageSource -->

	<!-- 内部使用 org.springframework.core.io.DefaultResourceLoader 来读取 , -->
	<!-- 支持classpath: ,但是不支持 classpath*: -->
	<!-- 不支持通配符 比如 i18n/* -->
	<bean id="messageSource" class="com.feilong.spring.messagesource.PathMatchingReloadableResourceBundleMessageSource">
		<property name="basenames">
			<list>
				<!-- <value>classpath:i18n/list</value>
					<value>classpath:i18n/member</value> -->

				<value>classpath*:i18n/**/*.properties</value>
			</list>
		</property>
		<property name="useCodeAsDefaultMessage" value="true" />
		<property name="defaultEncoding" value="UTF-8" />

		<!-- 刷新资源文件的周期,以秒为单位,默认值为-1表示永不刷新,在真实的应用中,刷新周期不能太短,否则频繁的刷新将带来性能上的负面影响 -->
		<property name="cacheSeconds">
			<value>60</value>
		</property>
	</bean>
</beans>
```

`PathMatchingReloadableResourceBundleMessageSource` 是feilong自动扫描 i18n文件的组件,以后将会有专门的wiki来诠释,此处暂按不表.

## 5. 不同数据源

你可以使用 自定义 SeoViewCommandCustomBuilder

## 6. 优先级

request/model检测的SeoViewCommand  >  自定义的SeoViewCommandCustomBuilder > 默认的

### 6.1 关于默认的优先级 

`keyNameSeoTitle`,`keyNameSeoKeywords`,`keyNameSeoDescription`,这种读取国际化资源文件的方式优先级高于 `defaultSeoViewCommand`

## 7.参考

- [SEO](http://baike.baidu.com/view/1047.htm)
- https://moz.com/learn/seo/meta-description
- https://moz.com/beginners-guide-to-seo
- https://moz.com/blog/10-illustrations-on-search-engines-valuation-of-links
- http://www.wordstream.com/meta-tags
