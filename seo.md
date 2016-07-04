Seo 
======================

> 网站有没有seo的功能?

# seo背景

SEO是由英文Search Engine Optimization缩写而来， 中文意译为“搜索引擎优化”。

SEO是指通过对网站内部调整优化及站外优化，使网站满足搜索引擎收录排名需求，在搜索引擎中提高关键词排名，从而把精准用户带到网站，获得免费流量，产生直接销售或品牌推广。


# 简单配置

> 所有的页面都是用同样的值, 我该怎么配置呢?

这个简单, 这可以这样


首先准备一个配置文件 

### `seo.properties`

内容如下:

```properties

##################################################################
#
#	author:feilong
#
##################################################################

#for html element: <title>xxxx</title>
#<title> 元素可定义文档的标题。
#浏览器会以特殊的方式来使用标题，并且通常把它放置在浏览器窗口的标题栏或状态栏上。同样，当把文档加入用户的链接列表或者收藏夹或书签列表时，标题将成为该文档链接的默认名称。
#<title> 标签是 <head> 标签中唯一要求包含的东西
seo.defaultSeoTitle=ESPRIT 官方购物网站

#######################################
###
###<meta> 元素可提供有关页面的元信息（meta-information），比如针对搜索引擎和更新频度的描述和关键词。
###<meta> 标签位于文档的头部，不包含任何内容。<meta> 标签的属性定义了与文档相关联的名称/值对。

###注释：<meta> 标签永远位于 head 元素内部。
###注释：元数据总是以名称/值的形式被成对传递的。
###
##########################################

##################for html element: <meta name="keywords" content="xxxx" />
##
##"keywords"为文档定义了一组关键字。某些搜索引擎在遇到这些关键字时，会用这些关键字对文档进行分类。
##
#################
seo.defaultSeoKeywords=ESPRIT 官方购物网站

#####################for html element: <meta name="description" content="xxxx" />
##
##description用于定义网页简短描述,提供的网页简短描述通常是为搜索引擎描述网页使用的；
#网页简短描述不能太长，应该保持在140-200个字符或者100个左右的汉字；
#不要给网页定义与网页描述内容无关的简短描述；
#如果滥用description(提供与网页无关的简短描述)，导致目前常用的搜索引擎降低了description的重要性。
##
######################
seo.defaultSeoDescription=ESPRIT 官方购物网站

```

### 其次,配置 spring 拦截器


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

			<bean class="com.feilong.spring.web.servlet.interceptor.seo.SeoInterceptor">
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


### jsp模板 使用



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


这样就可以显示 seo 信息了 

