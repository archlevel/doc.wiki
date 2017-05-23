# Java 工程师能力模型

## P3

[General](General#p3)

## P4
熟练使用 Java 实现业务需求。

熟悉 Java环境的搭建，会使用 Maven 简单的管理项目。

熟悉 JDK 基础库，Apache Commons，Guava 的使用。熟悉 SLF4j Log4j/Logback。熟悉Jackson处理json，熟悉JAXB处理XML

熟悉 Servlet 标准，了解 Tomcat/Jetty 的使用。

熟悉 Spring， MyBatis/JPA/Hibernate，Spring MVC，JSP/Velocity/Freemarker 的使用。

了解基本的线程安全问题。熟悉面向对象的编程方法，理解网站应用的 MVC 软件架构模式，能够在恰当的位置编写恰当的代码。编写代码遵守公司的开发规范，例如 Java 的代码风格规范。

理解 MySQL 数据库的基本使用方法，能够估算一个查询的时间复杂度。

熟练使用 git 源代码管理工具的基本操作。能够使用命令行进行代码合并等常规操作。

了解 HTML、CSS 的基本用法。熟悉 HTTP 协议，理解各项细则，例如 Method、Content-Type、Cookie、Server Side Session。

## P5

了解常用的第三方框架的原理，能够 debug 开发过程中遇到的和第三方框架有关的问题。了解AOP的原理，能够在框架中使用现有的AOP工具(第三方类库提供的缓存及事务支持等)

熟悉 Java 程序执行的生命周期，熟悉 Java 多线程编程，了解Java内存模型，能够使用多线程类库处理并发任务。了解final/volatile/synchronized等关键字的效果。了解 CAS 原理。熟悉 java.util.concurrent 包下的各个工具类及其作用

了解 JVM 的基本结构，了解GC的基本原理，了解 GC 发生时，会对整个 Java 应用造成什么影响。

作为 Web 开发工程师，还应当了解前端 JavaScript 的基本用法。

业务项目开发中，能够设计业务项目的数据表结构，包括选择合理的数据类型，设置有效的索引。能够估算数据的增长，预估瓶颈。日常工作中能够考虑程序的执行性能；考虑安全问题，对未知输入进行合理地过滤；在代码中能够对异常进行合理的处置。

编写可测试的代码。例如代码合理的解耦，方便测试。

了解公司的基本技术架构以及几个主要模块，

* LB：Nginx
* Web Cache：Varnished
* App Server：Tomcat, Jetty
* ES Cloud
* Data Cache: Memcached、Redis
* MySQL Groups
* kafka

能够通过内部工具（例如 Knowing）了解业务程序的运行情况。

## P6

了解各个业界常用的 Java 框架的优缺点，合理改进公司内部的 Java 框架。能够对 Spring/MyBatis 等第三方框架开发扩展，满足自己的业务需求。

熟悉 JVM，熟悉 GC 的原理，会使用常用的 JVM 启动参数，能够熟练的在代码中避免严重影响 GC 性能的编码方式，能够适用 jps/jstack/jmap 简单的分析JVM的情况

熟悉 Java 内存模型，了解常用的多线程优化手段，了解 java.util.concurrent 包下各个类的实现原理

熟悉 checkstyle/cobertura 等工具的使用。熟悉Maven的配置，熟练使用Maven的版本管理。能够搭建Nexus，建立Maven私有仓库

具备很强的业务设计能力，对提高网站的吞吐量有实践经验。理解异步模型对网站的重要性。熟悉 Java 与 MySQL 的性能特点，具备进行技术上横向拆分的能力。理解分布式架构，例如一个程序在多个主机中运行。

理解整个网站的技术栈，包括前端浏览器的渲染、第三方 CDN 的页面缓存、负责均衡、应用服务器、后台脚本、缓存数据、持久化等。

理解远过程调用协议，数据序列化的具体实现，例如公司内部的 APS。

## P7

改进 JAVA 的框架代码，能够考虑开发环境、测试环境与生产环境。理解分布式系统中代码的发布、回溯。

熟悉 JVM，熟悉不同的 GC 方式适用的场景，熟悉不同 GC 参数造成的影响。能够针对不同的业务场景配置适合的 JVM 参数。熟悉 jmap/jConsole/jVisualVM等工具分析JVM状况

熟悉 Java 内存模型，熟悉极端性能情况下多线程程序的优化手段和原理

运维能力达到 P4 或以上的要求，能够登录生产环境处理紧急问题。

## P8

应用熟练使用 C 语言，编写 java 扩展。

CSQTA：53220 >= 18

## P9

自己完整的设计完成一个框架并成功应用到系统中，对开发、测试、运维、架构管理提供了有力的支持