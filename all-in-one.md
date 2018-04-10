使用Maven打all-in-one的包(带tests 和 sources)(多方案实现对比)
=============

## 1.痛点

[feilong-spring](https://github.com/venusdrogon/feilong-spring) 项目子项目很多

![](http://i.imgur.com/hMKzuss.png)

使用 Maven依赖的话,要写很多代码

```XML
<project>

    ....
    <properties>
        <version.feilong-platform>1.11.0</version.feilong-platform>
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
            <artifactId>feilong-spring-core</artifactId>
            <version>${version.feilong-platform}</version>
        </dependency>
        <dependency>
            <groupId>com.feilong.platform.spring</groupId>
            <artifactId>feilong-spring-aop</artifactId>
            <version>${version.feilong-platform}</version>
        </dependency>
        <dependency>
            <groupId>com.feilong.platform.spring</groupId>
            <artifactId>feilong-spring-context</artifactId>
            <version>${version.feilong-platform}</version>
        </dependency>
        <dependency>
            <groupId>com.feilong.platform.spring</groupId>
            <artifactId>feilong-spring-jdbc</artifactId>
            <version>${version.feilong-platform}</version>
        </dependency>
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

能否做个 all-in-one 的jar(such as [quartz-all](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22opensymphony%22%20AND%20a%3A%22quartz-all%22),[netty-all](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22io.netty%22%20AND%20a%3A%22netty-all%22)) ,只需要依赖这一个jar 即可?

## 2.解决方案

### 2.1 方案1:将所有的项目合并成一个项目

调整项目结构,类似于 [feilong taglib](https://github.com/venusdrogon/feilong-taglib) [issues1](https://github.com/venusdrogon/feilong-taglib/issues/1) ,但是 [feilong-spring](https://github.com/venusdrogon/feilong-spring) **不适合** ,文件太杂,维护起来很困难

![image](https://cloud.githubusercontent.com/assets/3479472/21288073/ad577f92-c4b4-11e6-9f85-64e80e645236.png)

### 2.2 方案2:使用 maven-antrun-plugin 插件

在我百思不得其解的时候,想起"咦,别人是怎么做的?",此时 github 开源的力量是无穷的,我查阅了 [quartz-all](https://github.com/quartz-scheduler/quartz/blob/quartz-1.8.x/quartz-all/pom.xml)

他使用了 [maven-antrun-plugin](http://maven.apache.org/plugins/maven-antrun-plugin/) 插件, 我借鉴并修改成以下一版 `pom.xml`

```XML
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>com.feilong.platform.spring</groupId>
		<artifactId>parent</artifactId>
		<version>1.10.0-SNAPSHOT</version>
	</parent>

	<artifactId>feilong-spring-all</artifactId>
	<packaging>jar</packaging>

	<build>
		<plugins>
			<plugin>
				<artifactId>maven-antrun-plugin</artifactId>
				<executions>
					<execution>
						<id>packing-all</id>
						<phase>process-sources</phase>
						<configuration>
							<tasks>
								<copy todir="${project.build.directory}/classes">
									<fileset dir="${basedir}/../feilong-spring-aop/target/classes" />
									<fileset dir="${basedir}/../feilong-spring-context/target/classes" />
									<fileset dir="${basedir}/../feilong-spring-core/target/classes" />
									<fileset dir="${basedir}/../feilong-spring-jdbc/target/classes" />
									<fileset dir="${basedir}/../feilong-spring-mobile/target/classes" />
									<fileset dir="${basedir}/../feilong-spring-web/target/classes" />
								</copy>
							</tasks>
						</configuration>
						<goals>
							<goal>run</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
</project>

```

#### 2.2.1 依赖结果 

随便找个项目,依赖下测试 

```XML
<dependencies>
	...
	<dependency>
		<groupId>com.feilong.platform.spring</groupId>
		<artifactId>feilong-spring-all</artifactId>
		<version>1.10.0-SNAPSHOT</version>
	</dependency>
	...
</dependencies>
```

显示:

![image](https://cloud.githubusercontent.com/assets/3479472/21287590/d16d6b5e-c4a9-11e6-965e-0b568f75d88b.png)

#### 2.2.2 缺点:
没有source 以及 test 包

![image](https://cloud.githubusercontent.com/assets/3479472/21287597/022a1c60-c4aa-11e6-9bc5-bcc2703208df.png)

不利于查看javadoc 以及学习

### 2.3 方案3: 使用 maven-assembly-plugin插件

那么我们继续寻找其他方案, 咦,发现 [shiro-all](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22org.apache.shiro%22%20AND%20a%3A%22shiro-all%22) 在仓库中有 `pom.xml`

![image](https://cloud.githubusercontent.com/assets/3479472/21287732/6dba678e-c4ad-11e6-96df-ded068ff6461.png)

他是怎么做到的呢?

查看下他的[源码](https://github.com/apache/shiro/blob/master/all/pom.xml) , 可以看到他使用了 [maven-assembly-plugin](http://maven.apache.org/plugins/maven-assembly-plugin/) 插件 

**pom.xml**

```XML
<plugins>
	<plugin>
		<artifactId>maven-assembly-plugin</artifactId>
		<executions>
			<execution>
				<id>make-bundles</id>
				<goals>
					<goal>single</goal>
				</goals>
				<phase>package</phase>
				<!---->
				<configuration>
					<descriptors>
						<descriptor>src/main/assembly/assembly.xml</descriptor>
					</descriptors>

					<!-- We _do_ want the assembly output to be the actual artifact produced for this Maven module. -->
					<!-- not append assembly id in release file name -->
					<appendAssemblyId>false</appendAssemblyId>
				</configuration>
			</execution>
		</executions>
	</plugin>
</plugins>
```

**assembly.xml**

```XML
<assembly xmlns="http://maven.apache.org/ASSEMBLY/2.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/ASSEMBLY/2.0.0 http://maven.apache.org/xsd/assembly-2.0.0.xsd">

	<id>jar</id>
	
	<formats>
		<format>jar</format>
	</formats>
	
	<includeBaseDirectory>false</includeBaseDirectory>
	
	<dependencySets>
		<dependencySet>
			<outputDirectory>/</outputDirectory>
			<useProjectArtifact>false</useProjectArtifact>
			<unpack>true</unpack>
			<useTransitiveDependencies>false</useTransitiveDependencies>
		</dependencySet>
	</dependencySets>

</assembly>
```

#### 2.3.1 缺点:

依赖 `feilong-spring-all` jar, 项目还会自动依赖 `feilong-spring-all` 所依赖的jar

![image](https://cloud.githubusercontent.com/assets/3479472/21287870/012312d0-c4b0-11e6-991d-0e91376a6950.png)

![image](https://cloud.githubusercontent.com/assets/3479472/21287882/3baac592-c4b0-11e6-89eb-a9cba7e4e125.png)

**shiro-all 1.4.0-RC2 写法也一样不行**

![image](https://cloud.githubusercontent.com/assets/3479472/21287939/5f16ac66-c4b1-11e6-9de6-6450d7afa4eb.png)

重复依赖很明显

### 2.4 方案4: 使用 maven-shade-plugin 插件

`shiro-all 1.3.2` 支持 sources
![image](https://cloud.githubusercontent.com/assets/3479472/21288522/54ba2374-c4c0-11e6-8d15-270f6fb54d6b.png)

**并且依赖之后,没有明显的重复依赖** :thumbsup: (This is what i want what i really really want)

![image](https://cloud.githubusercontent.com/assets/3479472/21287944/948bea8c-c4b1-11e6-9abe-59ec2e27a4d3.png)
 
shiro-all 1.3.2 系列使用的[maven-shade-plugin](http://maven.apache.org/plugins/maven-shade-plugin/) 插件

![image](https://cloud.githubusercontent.com/assets/3479472/21287953/bb1a7204-c4b1-11e6-9ed2-16b6b81ae509.png)

#### 2.4.1 feilong-spring-all 配置


`feilong-spring-all` `pom.xml` 配置如下 

```XML

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<parent>
		<groupId>com.feilong.platform.spring</groupId>
		<artifactId>parent</artifactId>
		<version>1.10.0-SNAPSHOT</version>
	</parent>

	<artifactId>feilong-spring-all</artifactId>
	<packaging>jar</packaging>

	<properties>
		<v.maven-shade-plugin>2.4.3</v.maven-shade-plugin>
	</properties>

	<dependencies>

		<dependency>
			<groupId>com.feilong.platform.spring</groupId>
			<artifactId>feilong-spring-aop</artifactId>
			<version>${project.version}</version>
		</dependency>

		<dependency>
			<groupId>com.feilong.platform.spring</groupId>
			<artifactId>feilong-spring-context</artifactId>
			<version>${project.version}</version>
		</dependency>

		<dependency>
			<groupId>com.feilong.platform.spring</groupId>
			<artifactId>feilong-spring-core</artifactId>
			<version>${project.version}</version>
		</dependency>

		<dependency>
			<groupId>com.feilong.platform.spring</groupId>
			<artifactId>feilong-spring-jdbc</artifactId>
			<version>${project.version}</version>
		</dependency>

		<dependency>
			<groupId>com.feilong.platform.spring</groupId>
			<artifactId>feilong-spring-mobile</artifactId>
			<version>${project.version}</version>
		</dependency>

		<dependency>
			<groupId>com.feilong.platform.spring</groupId>
			<artifactId>feilong-spring-web</artifactId>
			<version>${project.version}</version>
		</dependency>

	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-shade-plugin</artifactId>
				<version>${v.maven-shade-plugin}</version>
				<executions>
					<execution>
						<phase>package</phase>
						<goals>
							<goal>shade</goal>
						</goals>
						<configuration>
							<!-- With version 2.2 of the maven-shade-plugin, they added a "shadeTestJar" option (see MSHADE-158): http://maven.apache.org/plugins/maven-shade-plugin/shade-mojo.html#shadeTestJar -->
							<shadeTestJar>true</shadeTestJar>
							<!-- When true, it will attempt to create a sources jar as well -->
							<createSourcesJar>true</createSourcesJar>

							<artifactSet>
								<includes>
									<include>${project.groupId}:*:*</include>
								</includes>
							</artifactSet>

						</configuration>
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
</project>

```

**配置方式中增加了两个属性参数:**

- [shadeTestJar](http://maven.apache.org/plugins/maven-shade-plugin/shade-mojo.html#shadeTestJar)
- [createSourcesJar](http://maven.apache.org/plugins/maven-shade-plugin/shade-mojo.html#createSourcesJar) When true, it will attempt to create a sources jar as well

#### 2.4.2 feilong-spring-all deploy之后的情况

参见 https://github.com/venusdrogon/feilong-platform/tree/repository/com/feilong/platform/spring/feilong-spring-all/1.10.0-SNAPSHOT

![image](https://cloud.githubusercontent.com/assets/3479472/21289036/27771478-c4cd-11e6-87a5-9273314d4f95.png)

可以看到 pom.xml ,jar,sources jar,tests jar 一应齐全,棒棒哒 :clap:

#### 2.4.3 feilong-spring-all 被依赖情况

![](http://i.imgur.com/PlHjeWl.png)

很完美,做到了只依赖`feilong-spring-all`,并且不再依赖 `feilong-spring-all` 自身依赖的jar

搞定,收工~~

## 3.参考

- [maven-assembly-plugin](http://maven.apache.org/plugins/maven-assembly-plugin/) 插件
- [maven-antrun-plugin](http://maven.apache.org/plugins/maven-antrun-plugin/) 插件
- [maven-shade-plugin](http://maven.apache.org/plugins/maven-shade-plugin/) 插件
- http://stackoverflow.com/questions/5149130/how-can-i-configure-the-maven-shade-plugin-to-include-test-code-in-my-jar

----完


