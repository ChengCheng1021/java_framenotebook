# 1 问题 如何保护我们的程序？

问题：

| Ø  我们的程序需不需要保护？<br>Ø  如果需要保护，如何保护？ |
| --- |

## 1.1 创建code目录

目的：后面的security工程均在此目录下学习

创建code目录，并使用idea打开

## 1.2 不使用安全框架的springboot web程序

### 1.2.1 新建子模块springboot-01-hello

![](assets/Spring_Security-1.png)

### 1.2.2 添加依赖和maven插件等

pom.xml 中部分内容如下，此处使用bootpom模板创建并粘贴

| <parent><br>        <artifactId>spring-boot-starter-parent</artifactId><br>        <groupId>org.springframework.boot</groupId><br>        <version>2.6.13</version><br>        <relativePath/> <!-- lookup parent from repository --><br>    </parent><br>    <properties><br>        <maven.compiler.source>8</maven.compiler.source><br>        <maven.compiler.target>8</maven.compiler.target><br>        <java.version>1.8</java.version><br>    </properties><br>    <dependencies><br>        <!--springboot web 程序 --><br>        <dependency><br>            <groupId>org.springframework.boot</groupId><br>            <artifactId>spring-boot-starter-web</artifactId><br>        </dependency><br>        <!--springboot 单元测试--><br>        <dependency><br>            <groupId>org.springframework.boot</groupId><br>            <artifactId>spring-boot-starter-test</artifactId><br>            <scope>test</scope><br>        </dependency><br>        <!--自动生成get、set和日志对象的lombok--><br>        <dependency><br>            <groupId>org.projectlombok</groupId><br>            <artifactId>lombok</artifactId><br>            <optional>true</optional><br>        </dependency><br>    </dependencies><br>    <build><br>        <plugins><br>            <plugin><br>                <groupId>org.springframework.boot</groupId><br>                <artifactId>spring-boot-maven-plugin</artifactId><br>            </plugin><br>        </plugins><br>    </build> |
| --- |

### 1.2.3 新建启动类

com.powernode包下新建启动类Application，可以使用bootmain模板，学员自行创建

### 1.2.4 新建三个controller

com.powernode.controller包下新建三个controller

学生

| @RestController<br>@RequestMapping("/student")<br>public class StudentController {<br>    @GetMapping("/query")<br>    public String queryInfo(){<br>        return "I am a student,My name is Eric!";<br>    }<br>} |
| --- |

教师

| @RestController<br>@RequestMapping("/teacher")<br>public class TeacherController {<br>    @GetMapping("/query")<br>    public String queryInfo(){<br>        return "I am a teacher,My name is Thomas!";<br>    }<br>} |
| --- |

管理员

| @RestController<br>@RequestMapping("/admin")<br>public class AdminController {<br>    @GetMapping("/query")<br>    public String queryInfo(){<br>        return "I am a administrator, My name is Obama!";<br>    }<br>} |
| --- |

### 1.2.5 启动程序

启动程序的快捷键：**Ctrl+Shift+F10**

### 1.2.6 访问程序

通过浏览器访问程序

| [http://localhost:8080/student/query](http://localhost:8080/student/query)<br>[http://localhost:8080/teacher/query](http://localhost:8080/teacher/query)<br>[http://localhost:8080/admin/query](http://localhost:8080/student/query) |
| --- |

通过curl访问（可以使用git bash）

| curl -X GET localhost:8080/teacher/query |
| --- |

返回效果如下：

![](assets/Spring_Security-2.png)

curl 的使用可以作为扩展学习，**不讲**

| curl 是常用的命令行工具，用来请求 Web 服务器。它的名字就是命令行（Command Line）下的 URL 工具的意思。<br>它的功能非常强大，命令行参数多达几十种。如果熟练的话，完全可以取代 Postman 这一类的图形界面工具。<br>![](assets/Spring_Security-3.png)<br>参考学习网站： |
| --- |

### 1.2.7 结论

此示例说明：

| **没有加入安全框架的****springboot web****程序，默认所有资源均不受保护。** |
| --- |

### 1.2.8 问题

| 我们的项目很多资源必须被保护起来，如何保护？**引入安全框架** |
| --- |

# 2 认证授权等基本概念

## 2.1 认证（authentication）

### 2.1.1 系统为什么要认证？

认证是为了保护系统的隐私数据与资源，用户的身份合法方可访问该系统的资源。

### 2.1.2 什么是认证（登录）？

认证 ：**用户认证就是判断一个用户的身份是否合法的过程。**

### 2.1.3 常见的用户身份认证方式

Ø  用户名密码登录

Ø  二维码登录

Ø  手机短信登录

Ø  指纹认证

Ø  人脸识别

Ø  等等...

## 2.2 会话（session）

### 2.2.1 什么是会话

用户认证通过后，为了避免用户的每次操作都进行认证可将用户的信息保存在会话中。会话就是系统为了保持当前用户的登录状态所提供的机制，**常见的有基于****session****方式、基于****token****方式**等。

### 2.2.2 基于session的认证方式

它的交互流程是，用户认证成功后，在服务端生成用户相关的数据保存在session(当前会话)中，发给客户端的sesssion\_id 存放到 cookie 中，这样用户客户端请求时带上 session\_id 就可以验证服务器端是否存在 session 数据，以此完成用户的合法校验，当用户退出系统或session过期销毁时,客户端的session\_id也就无效了。

### 2.2.3 基于token的认证方式

它的交互流程是，用户认证成功后，服务端生成一个token发给客户端，客户端可以放到 cookie 或 localStorage等存储中，每次请求时带上 token，服务端收到token通过验证后即可确认用户身份。可以使用Redis 存储用户信息（分布式中**共享****session**）。

基于session的认证方式由Servlet规范定制，服务端要存储session信息需要占用内存资源，客户端需要支持cookie；基于token的方式则一般不需要服务端存储token，并且不限制客户端的存储方式。**如今移动互联网时代更多类型的客户端需要接入系统，系统多是采用前后端分离的架构进行实现，所以基于****token****的方式更适合**。

## 2.3 授权(authorization)

### 2.3.1 为什么要授权（控制资源被访问）？

因为不同的用户可以访问的资源是不一样的。

### 2.3.2 什么是授权（给用户颁发权限）

授权： **授权是用户认证通过后，根据用户的权限来控制用户访问资源的过程。**

**拥有资源的访问权限则正常访问，没有权限则拒绝访问。**

## 2.4 RBAC（Role-Based Access Control） 基于角色的访问控制

![](assets/Spring_Security-4.png)

用户，角色，权限 本质：就是把权限打包给角色（角色拥有一组权限），分配给用户（用户拥有多个角色）。

最少包括五张表 （用户表、角色表、用户角色表、权限表、角色权限表）

# 3 java的安全框架实现

主要有三种方式：

| Ø  Shiro：轻量级的安全框架，提供认证、授权、会话管理、密码管理、缓存管理等功能<br>Ø  Spring Security：功能比Shiro强大，更复杂，权限控制细粒度更高，对OAuth2 支持更好，与Spring 框架无缝集合，使Spring Boot 集成很快捷。<br>Ø  自己写：基于过滤器（filter）和AOP来实现，难度大，没必要。 |
| --- |

# 4 Spring Security

## 4.1 什么是Spring Security

Spring Security是一个能够为基于Spring的企业应用系统提供**声明式****（注解）的安全访问控制解决方案的安全框架**。它提供了一组可以在Spring应用上下文中配置的Bean，充分利用了Spring IoC，DI（控制反转Inversion of Control ,DI:Dependency Injection 依赖注入）和AOP（面向切面编程）功能，为应用系统提供声明式的安全访问控制功能，减少了为企业系统安全控制编写大量重复代码的工作。

以上解释来源于百度百科。可以一句话来概括：

| **SpringSecurity ****是一个安全框架**。 |
| --- |

## 4.2 官方网址

| [https://spring.io/projects/spring-security](https://spring.io/projects/spring-security) |
| --- |

查看下官网

# 5 认证入门

## 5.1 安全入门项目

### 5.1.1 新建模块springsecurity-02-hello

![](assets/Spring_Security-5.png)

### 5.1.2 添加依赖和maven插件

此处可以使用bootpom 模板创建临时文件，并拷贝。

### 5.1.3 添加spring-boot-starter-security依赖

| <dependency><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-security</artifactId><br></dependency> |
| --- |

### 5.1.4 新建启动类

新建启动类Application，自行创建

### 5.1.5 新建三个controller

参照1.2.4 创建，可以直接拷贝过来

小提示：重命名快捷键（shift+F6），移动文件快捷键 F6

### 5.1.6 启动程序，并使用浏览器访问

| [http://localhost:8080/student/query](http://localhost:8080/student/query) |
| --- |

系统会跳转到登录页面

![](assets/Spring_Security-6.png)

运行结果说明：

| spring Security默认拦截了所有请求，但登录退出不拦截 |
| --- |

### 5.1.7 登录系统

使用默认用户user登录系统，密码是随机生成的UUID字符串，可以在控制台（console）上找到。

![](assets/Spring_Security-7.png)

登录系统，再次访问：

| [http://localhost:8080/student/query](http://localhost:8080/student/query)<br>[http://localhost:8080/teacher/query](http://localhost:8080/teacher/query)<br>[http://localhost:8080/admin/query](http://localhost:8080/student/query) |
| --- |

发现登录后的用户均可以正常访问

### 5.1.8 退出系统

| [http://localhost:8080/logout](http://localhost:8080/logout) |
| --- |

![](assets/Spring_Security-8.png)

单击Log Out 按钮，成功退出

![](assets/Spring_Security-9.png)

### 5.1.9 结论

| 引入spring-boot-starter-security依赖后，项目中除登录退出外所有资源都会被保护起来<br>**认证（登录）用户可以访问所有资源，不经过认证用户任何资源也访问不了。** |
| --- |

### 5.1.10 问题

所有资源均已保护，但是用户只用一个，密码是随机的，只能在开发环境使用

## 5.2 使用配置文件配置用户名和密码

### 5.2.1 新建模块springsecurity-03-configfile

模仿5.1.1 新建即可。

### 5.2.2 添加安全依赖

| <dependency><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-security</artifactId><br></dependency> |
| --- |

### 5.2.3 新建启动类

新建启动类Application，学员自行创建

### 5.2.4 新建三个controller

参照1.2.4 创建，可以直接拷贝过来

### 5.2.5 新建配置文件application.yml

添加spring security 配置信息

| spring:<br>  security:<br>    user:<br>      name: admin<br>      password: 123456 |
| --- |

### 5.2.6 启动运行并使用浏览器测试

发现使用配置文件中的用户名和密码可以正常访问。

配置文件中配置用户后，默认的user用户就没有了。

示例说明：可以通过配置文件配置用户和密码，解决了使用随机生成密码的问题。

### 5.2.7 查看源码

问题：

Ø  查看源码的快捷键是什么？

Ø  反编译生成代码和源码的区别？

Ø  如何下载源代码？

Ø  下载后的源代码存储到哪去了？

**快捷键：****ctrl+****鼠标左键**

application.yml 中将鼠标指定到name那，按住ctrl键，单击鼠标左键

![](assets/Spring_Security-10.png)

单击上图中 Download Sources，下载源码文件

![](assets/Spring_Security-11.png)

可以看到默认用户名为user，密码为使用UUID随机生成的字符串。

### 5.2.8 问题

| Spring Security配置文件中默认配置用户是单一的用户，大部分系统都有多个用户，多个用户如何配置？ |
| --- |

## 5.3 基于内存的多用户管理

### 5.3.1 新建模块springsecurity-04-inmemory

### 5.3.2 添加依赖

| <dependency><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-security</artifactId><br></dependency> |
| --- |

### 5.3.3 新建启动类

新建启动类Application，学员自行创建

### 5.3.4 新建三个controller

参照1.2.4 创建，可以直接拷贝过来

### 5.3.5 新建配置文件application.yml

参照5.2.5 ，可以直接拷贝内容

### 5.3.6 新建配置类

![](assets/Spring_Security-12.png)

com.powernode.config包下新建配置类MySecurityUserConfig，如下：

  

```java
@Configuration
  public class MySecurityUserConfig {
    @Bean
    public UserDetailsService userDetailService() {
  //        使用org.springframework.security.core.userdetails.User类来定义用户   
        //定义两个用户UserDetails user1 = User.builder().username("eric").password("123456").roles("student").build();
        UserDetails user2 = User.builder().username("thomas").password("123456").roles("teacher").build();
        //创建两个用户 InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();
        userDetailsManager.createUser(user1);
        userDetailsManager.createUser(user2);
        return userDetailsManager;
    }
  
}
```

### 5.3.7 启动程序测试

登录页面输入用户名（thomas）和密码（123456），然后单击登录后，控制台报错，如下：                                                                                                                                                                                                                                                                                                                                                                                                                               

![](assets/Spring_Security-13.png)

报错的原因如下：

**这个是因为****spring Sercurity****强制要使用密码加密，当然我们也可以不加密，但是官方要求是不管你是否加密，都必须配置一个密码编码（加密）器**

### 5.3.8 添加密码加密器bean但是不对密码加密

在MySecurityUserConfig类中加入以下bean

| /*<br> * 从 Spring5 开始，强制要求密码要加密  * 如果非不想加密，可以使用一个过期的 PasswordEncoder 的实例 NoOpPasswordEncoder，  * 但是不建议这么做，毕竟不安全。  *<br> * @return<br> */<br>@Bean<br>public PasswordEncoder passwordEncoder(){<br>    //不对密码进行加密，使用明文     return NoOpPasswordEncoder.*getInstance*();<br>} |
| --- |

重启程序再次使用thomas/123456登录测试，可以登录正常访问了。

使用admin/123456登录，登录不成功，说明：**我们只要添加了安全配置类，那么我们在****yml****里面的配置就失效了**

此处可以查看一下NoOpPasswordEncoder源码，再看一下单例模式，加密和密码对比方法

英文小提示：

明文：plaintext

密文：ciphertext

问题：

Ø  密码为什么要加密？加密的方式有哪些？ 涉及到密码加密问题

Ø  NoOpPasswordEncoder此类已经过期，而且还没有加密，如何解决？下章解决

Ø  以学生身份登录，发现不但可以访问学生的页面，还可以访问教师的页面和管理员的页面，如何解决？ 权限问题，后面解决

Ø  如果要动态的创建用户，或者修改密码等(不是把用户名和密码写死到代码中)，怎么办？ 认证信息要存储到数据库中。

下面一章讲解密码加密问题

# 6 密码处理

## 6.1 为什么要加密？

csdn 密码泄露事件

泄露事件经过：[https://www.williamlong.info/archives/2933.html](https://www.williamlong.info/archives/2933.html)

泄露数据分析：[https://blog.csdn.net/crazyhacking/article/details/10443849](https://blog.csdn.net/crazyhacking/article/details/10443849)

## 6.2加密方案

密码加密一般使用散列函数，又称散列算法，哈希函数，这些函数都是单向函数（从明文到密文，反之不行）

常用的散列算法有MD5和SHA

Spring Security提供多种密码加密方案，基本上都实现了PasswordEncoder接口，官方推荐使用BCryptPasswordEncoder

## 6.3 BCryptPasswordEncoder类初体验

拷贝springsecurity-04-inmemory工程，重命名为springsecurity-05-encode

test/java 下新建包com.powernode.password,在该包下新建测试类PasswordEncoderTest，如下

| @Slf4j<br>public class PasswordEncoderTest {<br>    @Test<br>    @DisplayName("测试加密类BCryptPasswordEncoder")<br>    void testPassword(){<br>        BCryptPasswordEncoder bCryptPasswordEncoder = new BCryptPasswordEncoder();<br>        //加密（明文到密文）         String encode1 = bCryptPasswordEncoder.encode("123456");<br>        *log*.info("encode1:"+encode1);<br>        String encode2 = bCryptPasswordEncoder.encode("123456");<br>        *log*.info("encode2:"+encode2);<br>        String encode3 = bCryptPasswordEncoder.encode("123456");<br>        *log*.info("encode3:"+encode3);<br>        //匹配方法，判断明文经过加密后是否和密文一样         boolean result1 = bCryptPasswordEncoder.matches("123456", encode1);<br>        boolean result2 = bCryptPasswordEncoder.matches("123456", encode1);<br>        boolean result3 = bCryptPasswordEncoder.matches("123456", encode1);<br>        *log*.info(result1+":"+result2+":"+result3);<br>        *assertTrue*(result1);<br>        *assertTrue*(result2);<br>        *assertTrue*(result3);<br>    }<br>} |
| --- |

查看控制台发现特点是：**相同的字符串加密之后的结果都不一样，但是比较的时候是一样的，因为加了盐（****salt****）了。**

小提示：

| Ø  **开发代码时不允许使用****main****方法测试，而是使用单元测试来测试**<br>Ø  **代码中一般不允许使用****System.out.println ****直接输出，而是使用日志输出**<br>Ø  **单元测试尽量使用断言，而不是使用****System.out.println****输出** |
| --- |

## 6.4 使用加密器并且加密

修改MySecurityUserConfig类中的加密器bean

| @Bean<br>public PasswordEncoder passwordEncoder(){<br>    //使用加密算法对密码进行加密     return new BCryptPasswordEncoder();<br>} |
| --- |

启动程序测试，发现不能正常登录

原因是输入的密码是进行加密了，但是系统中定义的用户密码没有加密

将用户密码修改成密文，如下

| @Configuration<br>public class MySecurityUserConfig {<br>    @Bean<br>    public UserDetailsService userDetailService() {<br>//        使用org.springframework.security.core.userdetails.User类来定义用户         //定义两个用户         UserDetails user1 = User.*builder*()<br>                .username("eric")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("student")<br>                .build();<br>        UserDetails user2 = User.*builder*()<br>                .username("thomas")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("teacher")<br>                .build();<br>        //创建两个用户         InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();<br>        userDetailsManager.createUser(user1);<br>        userDetailsManager.createUser(user2);<br>        return userDetailsManager;<br>    }<br>    /*<br>     * 从 Spring5 开始，强制要求密码要加密      * @return<br>     */<br>    @Bean<br>    public PasswordEncoder passwordEncoder(){<br>        //使用加密算法对密码进行加密         return new BCryptPasswordEncoder();<br>    }<br>} |
| --- |

重启程序，再次测试即可，发现登录和访问没问题了

# 7 查看当前登录用户信息及配置用户权限

复制springsecurity-05-encode ,复制后为springsecurity-06-loginuser

## 7.1 获取当前登录用户信息

新建一个controller

| @RestController<br>public class CurrentLoginUserInfoController {<br>    */**<br>**     * **从当前请求对象中获取**      ***/<br>**    *@GetMapping("/getLoginUserInfo")<br>    public Principal getLoginUserInfo(Principal principle){<br>            return principle;<br>    }<br>    */**<br>**     ***从当前请求对象中获取**      ***/<br>**    *@GetMapping("/getLoginUserInfo1")<br>    public Authentication getLoginUserInfo1(Authentication authentication){<br>        return authentication;<br>    }<br>    */**<br>**     * **从**SecurityContextHolder**获取**      *** ****@return<br>******     *****/<br>**    *@GetMapping("/getLoginUserInfo2")<br>    public Authentication getLoginUserInfo(){<br>        Authentication authentication = SecurityContextHolder.*getContext*().getAuthentication();<br>        return authentication;<br>    }<br>} |
| --- |

注意Authentication接口继承自 Principal

重启程序，访问

| [http://localhost:8080/getLoginUserInfo](http://localhost:8080/getLoginUserInfo)<br>[http://localhost:8080/getLoginUserInfo](http://localhost:8080/getLoginUserInfo)1<br>[http://localhost:8080/getLoginUserInfo2](http://localhost:8080/getLoginUserInfo2) |
| --- |

运行结果

| {<br>       "authorities": [{<br>              "authority": "ROLE_teacher"<br>       }],<br>       "details": {<br>              "remoteAddress": "0:0:0:0:0:0:0:1",<br>              "sessionId": "34E452050095348E6306CF95B2025CD9"<br>       },<br>       "authenticated": true,<br>       "principal": {<br>              "password": null,<br>              "username": "thomas",<br>              "authorities": [{<br>                     "authority": "ROLE_teacher"<br>              }],<br>              "accountNonExpired": true,<br>              "accountNonLocked": true,<br>              "credentialsNonExpired": true,<br>              "enabled": true<br>       },<br>       "credentials": null,<br>       "name": "thomas"<br>} |
| --- |

Ø  P定义认证的而用户，如果用户使用用户名和密码方式登录，principal通常就是一个UserDetails（后面再说）

Ø  Credentials：登录凭证，一般就是指密码。当用户登录成功之后，登录凭证会被自动擦除，以方式泄露。

Ø  authorities：用户被授予的权限信息。

## 7.2 配置用户权限

配置用户权限有两种方式:

Ø  配置roles

Ø  配置authorities

注意事项：

Ø  如果给一个用户同时配置roles和authorities，哪个写在后面哪个起作用

Ø  配置roles时，权限名会加上ROLE\_。

修改WebSecurityConfig代码中的

| // 注意 1 哪个写在后面哪个起作用 2 角色变成权限后会加一个ROLE_前缀，比如ROLE_teacher<br>        //        UserDetails user2 = User.builder()<br>//                .username("thomas")<br>//                .password(passwordEncoder().encode("123456"))<br>//                .authorities("teacher:add","teacher:update")<br>//                .roles("teacher")<br>//                .build();<br>        UserDetails user2 = User.*builder*()<br>                .username("thomas")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("teacher")<br>                .authorities("teacher:add","teacher:update")<br>                .build(); |
| --- |

重启程序使用thomas登录，然后查看用户认证信息

| [http://localhost:8080/getLoginUserInfo](http://localhost:8080/getLoginUserInfo) |
| --- |

可以看到authorities的情况。

从设计层面讲，角色和权限是两个完全不同的东西

从代码层面来讲，角色和权限并没有太大区别，特别是在Spring Security中

# 8 授权（对URL进行授权）

上面讲的实现了认证功能，但是受保护的资源是默认的，默认所有认证（登录）用户均可以访问所有资源，不能根据实际情况进行角色管理，要实现授权功能，需重写WebSecurityConfigureAdapter 中的一个configure方法

复制springsecurity-06-loginuser 工程，然后改名为springsecurity-07-url

新建WebSecurityConfig类，重写configure(HttpSecurity http)方法

WebSecurityConfig 完整代码如下：

| @Configuration<br>@Slf4j<br>public class WebSecurityConfig extends WebSecurityConfigurerAdapter {<br>    @Override<br>    protected void configure(HttpSecurity http) throws Exception {<br>        http.authorizeRequests()<br>                //角色student或者teacher都可以访问/student/** 这样的url<br>                .mvcMatchers("/student/*").hasAnyRole("student", "teacher")<br>                // 角色teacher 可以访问teacher/**<br>                .mvcMatchers("/teacher/**").hasRole("teacher")<br>                //权限admin:query 可以访问/admin**<br>//                .mvcMatchers("/admin/**").hasAuthority("admin:query")<br>                //角色teacher 或者权限admin:query 觉可以访问admin/**<br>                .mvcMatchers("/admin/**").access("hasRole('teacher') or hasAuthority('admin:query')")<br>                //任何请求均需要认证                 .anyRequest().authenticated();<br>        //使用表单登录         http.formLogin();<br>    }<br>} |
| --- |

使用admin登录，访问

| [http://localhost:8080/teacher/query](http://localhost:8080/teacher/query)<br>[http://localhost:8080/student/query](http://localhost:8080/student/query)<br>[http://localhost:8080/admin/query](http://localhost:8080/admin/query) |
| --- |

分别查看效果，实现权限控制

**上面是对****URL****资源进行控制，就是哪些权限可以访问哪些****URL****。**

# 9 授权（方法级别的权限控制）

上面学习的认证与授权都是基于URL的，我们也可以通过注解灵活的配置方法安全，我们先通过@EnableGlobalMethodSecurity开启基于注解的安全配置。

## 9.1 新建模块08-springsecurity-method

## 9.2 添加依赖

| <dependency><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-security</artifactId><br></dependency> |
| --- |

## 9.3 新建启动类并复制 CurrentLoginUserInfoController类

新建启动类Application，学员自行创建

## 9.4 新建service及其实现

com.powernode.service 新建教师接口

| public interface TeacherService {<br>    String add();<br>    String update();<br>    String delete();<br>    String query();<br>} |
| --- |

com.powernode.service.impl 实现接口

| @Service<br>@Slf4j<br>public class TeacherServiceImpl implements TeacherService {<br>    @Override<br>    public String add() {<br>        *log*.info("添加教师成功");<br>        return "添加教师成功";<br>    }<br>    @Override<br>    public String update() {<br>        *log*.info("修改教师成功");<br>        return "修改教师成功";<br>    }<br>    @Override<br>    public String delete() {<br>        *log*.info("删除教师成功");<br>        return "删除教师成功";<br>    }<br>    @Override<br>    public String query() {<br>        *log*.info("查询教师成功");<br>        return "查询教师成功";<br>    }<br>} |
| --- |

## 9.5 修建TeacherController

| @RestController<br>@RequestMapping("/teacher")<br>public class TeacherController {<br>    @Resource<br>    private TeacherService teacherService;<br>    @GetMapping("/query")<br>    public String queryInfo() {<br>        return teacherService.query();<br>    }<br>    @GetMapping("/add")<br>    public String addInfo() {<br>        return teacherService.add();<br>    }<br>    @GetMapping("/update")<br>    public String updateInfo() {<br>        return teacherService.update();<br>    }<br>    @GetMapping("/delete")<br>    public String deleteInfo() {<br>        return teacherService.delete();<br>    }<br>} |
| --- |

## 9.6 新建安全配置类

com.powernode.config下新建用户配置类

| @Configuration<br>public class MySecurityUserConfig {<br>    @Bean<br>    public UserDetailsService userDetailService() {<br>//        使用org.springframework.security.core.userdetails.User类来定义用户         //定义两个用户         UserDetails user1 = User.*builder*()<br>                .username("eric")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("student")<br>                .build();<br>        UserDetails user2 = User.*builder*()<br>                .username("thomas")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("teacher")<br>                .build();<br>        UserDetails user3 = User.*builder*()<br>                .username("admin")<br>                .password(passwordEncoder().encode("123456"))<br>                .authorities("teacher:add", "teacher:update")<br>                .roles("teacher")<br>                .build();<br>        //创建两个用户         InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();<br>        userDetailsManager.createUser(user1);<br>        userDetailsManager.createUser(user2);<br>        return userDetailsManager;<br>    }<br>    /*<br>     * 从 Spring5 开始，强制要求密码要加密      * @return<br>     */<br>    @Bean<br>    public PasswordEncoder passwordEncoder(){<br>        //使用加密算法对密码进行加密         return new BCryptPasswordEncoder();<br>    }<br>} |
| --- |

新建WebSecurityConfig类

| @Configuration public class WebSecurityConfig extends WebSecurityConfigurerAdapter {<br>    @Override<br>    protected void configure(HttpSecurity http) throws Exception {//任何访问均需要认证         http.authorizeRequests().anyRequest().authenticated();<br>        http.formLogin().permitAll();<br>    }<br>} |
| --- |

## 9.7 启动程序并访问

访问以下地址

| [http://localhost:8080/teacher/add](http://localhost:8080/teacher/add)<br>[http://localhost:8080/teacher/update](http://localhost:8080/teacher/update)<br>[http://localhost:8080/teacher/delete](http://localhost:8080/teacher/delete)<br>[http://localhost:8080/teacher/query](http://localhost:8080/teacher/query) |
| --- |

通过admin或thomas登录均可以访问所有资源

## 9.8 修改安全配置类WebSecurityConfig

加上启用全局方法安全注解

| @EnableGlobalMethodSecurity(prePostEnabled = true) |
| --- |

修改后，完整代码如下：

| @EnableGlobalMethodSecurity(prePostEnabled = true)<br>public class WebSecurityConfig extends WebSecurityConfigurerAdapter {<br>    @Override<br>    protected void configure(HttpSecurity http) throws Exception {<br>        //任何访问均需要认证         http.authorizeRequests().anyRequest().authenticated();<br>        //登录放行         http.formLogin().permitAll();<br>    }<br>} |
| --- |

## 9.9 修改TeacherServiceImpl

在每个方法上加上前置授权注解：@PreAuthorize

完整代码如下：

| @Service<br>@Slf4j<br>public class TeacherServiceImpl implements TeacherService {<br>    @Override<br>    @PreAuthorize("hasAuthority('teacher:add') OR hasRole('teacher')")<br>    public String add() {<br>        *log*.info("添加教师成功");<br>        return "添加教师成功";<br>    }<br>    @Override<br>    @PreAuthorize("hasAuthority('teacher:update')")<br>    public String update() {<br>        *log*.info("修改教师成功");<br>        return "修改教师成功";<br>    }<br>    @Override<br>    @PreAuthorize("hasAuthority('teacher:delete')")<br>    public String delete() {<br>        *log*.info("删除教师成功");<br>        return "删除教师成功";<br>    }<br>    @Override<br>    @PreAuthorize("hasRole('teacher')")<br>    public String query() {<br>        *log*.info("查询教师成功");<br>        return "查询教师成功";<br>    }<br>} |
| --- |

## 9.10 启动并运行

运行程序分别使用admin和teacher登录，可以查看不同效果

| [http://localhost:8080/teacher/add](http://localhost:8080/teacher/add)<br>[http://localhost:8080/teacher/update](http://localhost:8080/teacher/update)<br>[http://localhost:8080/teacher/delete](http://localhost:8080/teacher/delete)<br>[http://localhost:8080/teacher/query](http://localhost:8080/teacher/query) |
| --- |

发现thomas可以访问添加和查询，别的不能访问，amdin可以访问添加和更新，别的不能访问。

代码说明：

Ø  EnableGlobalMethodSecurity注解的属性prePostEnabled = true 解锁@PreAuthorize 和@PostAuthorize注解，@PreAuthorize 在方法执行前进行验证，@PostAuthorize 在方法执行后进行验证

Ø  EnableGlobalMethodSecurity的securedEnabled = true 解锁@Secured注解，@Secured和@PreAuthorize用法基本一样 @Secured对应的角色必须要有ROLE\_前缀

# 10 SpringSecurity 返回json

前后端分离成为企业应用开发中的主流，前后端分离通过json进行交互，登录成功和失败后不用页面跳转，而是一段json提示

## 10.1 新建模块09-springsecurity-json

## 10.2 添加依赖

| <dependency><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-security</artifactId><br></dependency> |
| --- |

## 10.3 新建三个controller和获取登录用户信息的controller

参照1.2.4 创建，可以直接拷贝过来

## 10.4 新建启动类

com.powernode下新建Application类，学员自行创建

## 10.5 创建统一响应类HttpResult

在com.powernode.vo中创建该类

| @Data<br>@AllArgsConstructor<br>@NoArgsConstructor@Builder public class HttpResult {<br>    private Integer code;<br>    private String msg;<br>    private Object data;<br>    public HttpResult(Integer code, String msg) {<br>        this.code = code;<br>        this.msg = msg;<br>    }<br>} |
| --- |

## 10.6 创建登录成功处理器

com.powernode.config 包下创建

| @Component<br>public class MyAutheticationSuccessHandle implements AuthenticationSuccessHandler {@Resource     private ObjectMapper objectMapper;<br>    @Override<br>    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws IOException, ServletException {<br>        response.setCharacterEncoding("UTF-8");<br>        response.setContentType("application/json;charset=utf-8");<br>        HttpResult httpResult = new HttpResult(200, "登录成功", authentication);<br>        String str = objectMapper.writeValueAsString(httpResult);<br>        response.getWriter().write(str);<br>        response.getWriter().flush();<br>    }<br>} |
| --- |

## 10.7 创建登录失败处理器

| */**<br>** * **登陆失败的处理器**  ***/<br>***@Component<br>public class AppAuthenticationFailureHandler implements AuthenticationFailureHandler {<br>    @Resource     private ObjectMapper objectMapper;<br>    */**<br>**     * ****@param ****request **当前的请求对象**      *** ****@param ****response **当前的响应对象**      *** ****@param ****exception **失败的原因的异常**      *** ****@throws ****IOException<br>**     * ****@throws ****ServletException<br>**     */<br>**    *@Override<br>    public void onAuthenticationFailure(HttpServletRequest request, HttpServletResponse response, AuthenticationException exception) throws IOException, ServletException {<br>        System.*err*.println("登陆失败");<br>        //设置响应编码         response.setCharacterEncoding("UTF-8");<br>        response.setContentType("application/json;charset=utf-8");<br>        //返回JSON出去         HttpResult result=new HttpResult(-1,"登陆失败");<br>        if(exception instanceof BadCredentialsException){<br>            result.setData("密码不正确");<br>        }else if(exception instanceof DisabledException){<br>            result.setData("账号被禁用");<br>        }else if(exception instanceof UsernameNotFoundException){<br>            result.setData("用户名不存在");<br>        }else if(exception instanceof CredentialsExpiredException){<br>            result.setData("密码已过期");<br>        }else if(exception instanceof AccountExpiredException){<br>            result.setData("账号已过期");<br>        }else if(exception instanceof LockedException){<br>            result.setData("账号被锁定");<br>        }else{<br>            result.setData("未知异常");<br>        }<br>        //把result转成JSON<br>        String json = objectMapper.writeValueAsString(result);<br>        //响应出去         PrintWriter out = response.getWriter();<br>        out.write(json);<br>        out.flush();<br>    }<br>} |
| --- |

## 10.8 创键无权限处理器

| */**<br>** * **无权限的处理器**  ***/<br>***@Component<br>public class AppAccessDeniedHandler implements AccessDeniedHandler {<br>    //声明一个把对象转成JSON的对象@Resource     private ObjectMapper objectMapper;<br>    @Override<br>    public void handle(HttpServletRequest request, HttpServletResponse response, AccessDeniedException accessDeniedException) throws IOException, ServletException {<br>        //设置响应编码         response.setCharacterEncoding("UTF-8");<br>        response.setContentType("application/json;charset=utf-8");<br>        //返回JSON出去         HttpResult result=new HttpResult(-1,"您没有权限访问");<br>        //把result转成JSON<br>        String json = objectMapper.writeValueAsString(result);<br>        //响应出去         PrintWriter out = response.getWriter();<br>        out.write(json);<br>        out.flush();<br>    }<br>} |
| --- |

## 10.9 创建登出（退出）处理器

| */**<br>** * **退出成功的处理器**  ***/<br>***@Component<br>public class AppLogoutSuccessHandler implements LogoutSuccessHandler {<br>    //声明一个把对象转成JSON的对象@Resource     private ObjectMapper objectMapper;<br>    */**<br>**     *<br>**     * ****@param ****request<br>**     *** ****@param ****response<br>**     *** ****@param ****authentication **当前退出的用户对象**      *** ****@throws ****IOException<br>**     * ****@throws ****ServletException<br>**     */<br>**    *@Override<br>    public void onLogoutSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws IOException, ServletException {<br>        System.*out*.println("退出成功");<br>        //设置响应编码         response.setCharacterEncoding("UTF-8");<br>        response.setContentType("application/json;charset=utf-8");<br>        //返回JSON出去         HttpResult result=new HttpResult(200,"退出成功");<br>        //把result转成JSON<br>        String json = objectMapper.writeValueAsString(result);<br>        //响应出去         PrintWriter out = response.getWriter();<br>        out.write(json);<br>        out.flush();<br>    }<br>} |
| --- |

## 10.10 创建用户配置类

| @Configuration<br>public class MySecurityUserConfig {<br>    @Bean<br>    public UserDetailsService userDetailService() {<br>//        使用org.springframework.security.core.userdetails.User类来定义用户         //定义用户         UserDetails user1 = User.*builder*()<br>                .username("eric")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("student")<br>                .build();<br>        UserDetails user2 = User.*builder*()<br>                .username("thomas")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("teacher")<br>                .build();<br>        UserDetails user3 = User.*builder*()<br>                .username("admin")<br>                .password(passwordEncoder().encode("123456"))<br>                .roles("admin")<br>                .build();<br>        //创建用户         InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();<br>        userDetailsManager.createUser(user1);<br>        userDetailsManager.createUser(user2);<br>        userDetailsManager.createUser(user3);<br>        return userDetailsManager;<br>    }<br>    /*<br>     * 从 Spring5 开始，强制要求密码要加密      * @return<br>     */<br>    @Bean<br>    public PasswordEncoder passwordEncoder(){<br>        //使用加密算法对密码进行加密         return new BCryptPasswordEncoder();<br>    }<br>} |
| --- |

## 10.11 安全配置类WebSecurityConfig

| @Configuration<br>public class WebSecurityConfig extends WebSecurityConfigurerAdapter {<br>    // 注入登陆成功的处理器     @Autowired<br>    private AutheticationSuccessHandle successHandler;<br>    // 注入登陆失败的处理器     @Autowired<br>    private AppAuthenticationFailureHandler failureHandler;<br>    // 注入没有权限的处理器     @Autowired<br>    private AppAccessDeniedHandler accessDeniedHandler;<br>    //  注入退出成功的处理器     @Autowired<br>    private AppLogoutSuccessHandler logoutSuccessHandler;<br>    @Override<br>    protected void configure(HttpSecurity http) throws Exception {<br>        http.exceptionHandling().accessDeniedHandler(accessDeniedHandler);<br>        http.formLogin().successHandler(successHandler).failureHandler(failureHandler).permitAll();<br>        http.logout().logoutSuccessHandler(logoutSuccessHandler);<br>        http.authorizeRequests().mvcMatchers("/teacher/**").hasRole("teacher").anyRequest().authenticated();<br>    }<br>} |
| --- |

## 10.12 启动程序

## 10.13 访问测试

可以使用admin用户实验登录失败、登录成功、退出和访问http://localhost:8080/teacher/query 查看无权访问的效果

# 11 使用UserDetailsService获取用户认证信息

## 11.1 新建子模块10-springsecurity-userdetailservice

## 11.2 添加依赖

| <dependency><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-security</artifactId><br></dependency> |
| --- |

## 11.3 新建启动类

com.powernode包下新建启动类Application，学员自行创建

## 11.4 新建三个controller

参照1.2.4 创建，可以直接拷贝过来

## 11.5 新建获取登录用户认证信息的controller

拷贝7.1 即可

## 11.6 新建用户信息类

com.powernode.vo包下新建SecurityUser 类，该类实现接口UserDetails接口

| public class SecurityUser implements UserDetails {<br>    @Override<br>    public Collection<? extends GrantedAuthority> getAuthorities() {<br>        return null;<br>    }<br>    @Override<br>    public String getPassword() {<br>        //明文为123456<br>        return "$2a$10$KyXAnVcsrLaHMWpd3e2xhe6JmzBi.3AgMhteFq8t8kjxmwL8olEDq";<br>    }<br>    @Override<br>    public String getUsername() {<br>        return "thomas";<br>    }<br>    @Override<br>    public boolean isAccountNonExpired() {<br>        return true;<br>    }<br>    @Override<br>    public boolean isAccountNonLocked() {<br>        return true;<br>    }<br>    @Override<br>    public boolean isCredentialsNonExpired() {<br>        return true;<br>    }<br>    @Override<br>    public boolean isEnabled() {<br>        return true;<br>    }<br>} |
| --- |

代码说明：

用户实体类需要实现UserDetails接口，并实现该接口中的7个方法， UserDetails 接口的7个方法如下图：

![](assets/Spring_Security-14.png)

## 11.7 新建类实现UserDetailService接口

com.powernode.service.impl 包下新建UserServiceImpl 实现UserDetailService

| @Service<br>public class UserServiceImpl implements UserDetailsService {<br>    @Override<br>    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {<br>        SecurityUser securityUser= new SecurityUser();<br>        if(username==null \|\| !username.equals(securityUser.getUsername())){<br>            throw new UsernameNotFoundException("该用户不存在");<br>        }<br>        return securityUser;<br>    }<br>} |
| --- |

## 11.8 新建安全配置类

com.powernode.config下新建WebSecurityConfig类，配置密码编码器

| @Configuration<br>@Slf4j<br>public class WebSecurityConfig extends WebSecurityConfigurerAdapter {     @Bean<br>    public PasswordEncoder passwordEncoder(){<br>        return new BCryptPasswordEncoder();<br>    }<br>} |
| --- |

启动程序，并使用浏览器访问程序：[http://localhost:8080/student/query](http://localhost:8080/student/query)

发现需要登录，使用thomas/123456 登录后，即可正常访问。

访问：[http://localhost:8080/getLoginUserInfo](http://localhost:8080/getLoginUserInfo)

发现该用户并没有权限信息

![](assets/Spring_Security-15.png)

## 11.9 配置用户权限信息

修改SecurityUser类中的getAuthorities 方法

| @Override<br>    public Collection<? extends GrantedAuthority> getAuthorities() {<br>       GrantedAuthority g1=()->"student:query"; //使用lambda表达式 //       GrantedAuthority g1=new SimpleGrantedAuthority("student:query");<br>       List<GrantedAuthority> grantedAuthorityList=new ArrayList<>();<br>       grantedAuthorityList.add(g1);<br>       return grantedAuthorityList;<br>    } |
| --- |

## 11.10 修改要访问controller中的方法需要哪些权限

修改WebSecurityConfig，添加全局方法拦截注解@EnableGlobalMethodSecurity(prePostEnabled = true)

注意可以去掉：@Configuration注解了

修改StudentController

添加  @PreAuthorize("hasAuthority('student:query')") 注解修改后如下：

| @RestController<br>@RequestMapping("/student")<br>public class StudentController {<br>    @GetMapping("/query")<br>    @PreAuthorize("hasAuthority('student:query')")<br>    public String queryInfo(HttpServletRequest request){<br>        return "I am a student,My name is XXX";<br>    }<br>} |
| --- |

修改TeacherController

添加  @PreAuthorize("hasAuthority(teacher:query')") 注解修改后如下：

| @RestController<br>@RequestMapping("/teacher")<br>public class TeacherController {<br>    @GetMapping("/query")<br>    @PreAuthorize("hasAuthority('teacher:query')")<br>    public String queryInfo(){<br>        return "I am a teacher,My name is Thomas";<br>    }<br>} |
| --- |

启动测试，使用thomas/123456 登录系统，发现可以访问student/query，不可以访问teacher/query

再次访问：[http://localhost:8080/getLoginUserInfo](http://localhost:8080/getLoginUserInfo) 查看用户信息

![](assets/Spring_Security-16.png)

## 11.11 为什么讲这个示例？

是为了使用数据库存储用户角色权限信息做准备，只要从数据库中取出数据存储到实现UserDetails 的接口的类中即可，比如SecurityUser 中即可。

# 12 基于数据库的认证

## 12.1 创建数据库security\_study和表

创建数据库security\_study

导入数据库脚本security\_study.sql

## 12.2 创建模块11-springsecurity-database-authentication

## 12.3 添加依赖

| <parent><br>    <groupId>org.springframework.boot</groupId><br>    <artifactId>spring-boot-starter-parent</artifactId><br>    <version>2.6.13</version><br></parent><br><properties><br>    <maven.compiler.source>8</maven.compiler.source><br>    <maven.compiler.target>8</maven.compiler.target><br>    <java.version>8</java.version><br></properties><br><dependencies><br>    <dependency><br>        <groupId>org.springframework.boot</groupId><br>        <artifactId>spring-boot-starter-web</artifactId><br>    </dependency><br>    <dependency><br>        <groupId>org.springframework.boot</groupId><br>        <artifactId>spring-boot-starter-test</artifactId><br>        <scope>test</scope><br>    </dependency><br>    <dependency><br>        <groupId>org.springframework.boot</groupId><br>        <artifactId>spring-boot-starter-security</artifactId><br>    </dependency><br>    <dependency><br>        <groupId>mysql</groupId><br>        <artifactId>mysql-connector-java</artifactId><br>        <scope>runtime</scope><br>    </dependency><br>    <dependency><br>        <groupId>org.mybatis.spring.boot</groupId><br>        <artifactId>mybatis-spring-boot-starter</artifactId><br>        <version>2.2.2</version><br>    </dependency><br>    <dependency><br>        <groupId>org.projectlombok</groupId><br>        <artifactId>lombok</artifactId><br>        <optional>true</optional><br>    </dependency><br></dependencies><br><build><br>    <plugins><br>        <plugin><br>            <groupId>org.springframework.boot</groupId><br>            <artifactId>spring-boot-maven-plugin</artifactId><br>        </plugin><br>    </plugins><br></build> |
| --- |

## 12.4 配置数据源和mybatis

新建配置文件application.yml并配置数据源和mybatis

| spring:<br>  datasource:<br>    driver-class-name: com.mysql.cj.jdbc.Driver<br>    url: jdbc:mysql://127.0.0.1:3306/security_study?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai<br>    username: root<br>    password: root<br>mybatis:<br>  type-aliases-package: com.powernode.entity<br>  configuration:<br>    map-underscore-to-camel-case: true<br>    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl<br>  mapper-locations: classpath:mapper/*.xml |
| --- |

## 12.5 新建各个包

![](assets/Spring_Security-17.png)

## 12.6 新建用户实体类

com.powernode.entity 包下新建用户实体类

| @Data<br>public class SysUser implements Serializable {<br>    private Integer userId;<br>    private String username;<br>    private String password;<br>    private String sex;<br>    private String address;<br>    private Integer enabled;<br>    private Integer accountNoExpired;<br>    private Integer credentialsNoExpired;<br>    private Integer accountNoLocked;<br>} |
| --- |

## 12.7 新建用户mapper和映射文件

com.powernode.dao下新建

| public interface SysUserDao {<br>    */**<br>**     * **根据用户名获取用户信息**      *** ****@param ****username<br>**     *** ****@return<br>******     *****/<br>**    *SysUser getByUserName(@Param("username") String username);<br>} |
| --- |

mapper下新建映射文件SysUserMapper.xml

| <?xml version="1.0" encoding="UTF-8" ?><br><!DOCTYPE mapper<br>        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"<br>        "http://mybatis.org/dtd/mybatis-3-mapper.dtd"><br><mapper namespace="com.powernode.dao.SysUserDao"><br>    <select id="getByUserName" resultType="sysUser"><br>        select user_id,username,password,sex,address,enabled,account_no_expired,credentials_no_expired,account_no_locked<br>        from sys_user where username=#{username}<br>    </select><br></mapper> |
| --- |

注意select后面不要使用\*。

## 12.8 新建启动类

com.powernode包下新建启动类

| @SpringBootApplication<br>@MapperScan("com.powernode.dao")<br>public class Application {<br>    public static void main(String[] args) {<br>        SpringApplication.*run*(Application.class,args);<br>    }<br>} |
| --- |

## 12.9 单元测试

测试dao

| @SpringBootTest<br>class SysUserDaoTest {<br>    @Resource<br>    private SysUserDao sysUserDao;<br>    @Test<br>    void getByUserName() {<br>        SysUser sysUser = sysUserDao.getByUserName("obama");<br>        *assertNotNull*(sysUser);<br>    }<br>} |
| --- |

注意单元测试要测试哪些：dao--service-controller，实体类一般不需要测试

## 12.10 新建安全用户类

com.powernode.vo包下新建类

| public class SecurityUser implements UserDetails {<br>    private  final SysUser sysUser;<br>    public SecurityUser(SysUser sysUser) {<br>        this.sysUser=sysUser;<br>    }<br>    @Override<br>    public Collection<? extends GrantedAuthority> getAuthorities() {<br>        return null;<br>    }<br>    @Override<br>    public String getPassword() {<br>        String userPassword=this.sysUser.getPassword();<br>//注意清除密码 this.sysUser.setPassword(null);<br>return userPassword;     }<br>    @Override<br>    public String getUsername() {<br>        return sysUser.getUsername();<br>    }<br>    @Override<br>    public boolean isAccountNonExpired() {<br>        return sysUser.getAccountNoExpired().equals(1);<br>    }<br>    @Override<br>    public boolean isAccountNonLocked() {<br>        return sysUser.getAccountNoLocked().equals(1);<br>    }<br>    @Override<br>    public boolean isCredentialsNonExpired() {<br>        return sysUser.getCredentialsNoExpired().equals(1);<br>    }<br>    @Override<br>    public boolean isEnabled() {<br>        return sysUser.getEnabled().equals(1);<br>    }<br>} |
| --- |

## 12.11新建UserServiceImpl 实现UserDetailService接口

| @Service<br>public class UserServiceImpl implements UserDetailsService {<br>    @Resource<br>    private SysUserDao sysUserDao;<br>    @Override<br>    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {<br>        SysUser sysUser = sysUserDao.getByUserName(username);<br>        if(null==sysUser){<br>            throw new UsernameNotFoundException("账号不存在");<br>        }<br>        return new SecurityUser(sysUser);<br>    }<br>} |
| --- |

## 12.12 新建service单元测试

| @SpringBootTest<br>class UserServiceImplTest {<br>    @Resource<br>    private UserServiceImpl userService;<br>    @Test<br>    void loadUserByUsername() {<br>        UserDetails userDetails = userService.loadUserByUsername("obama");<br>        *assertNotNull*(userDetails);<br>    }<br>} |
| --- |

## 12.13 新建两个控制器

| @RestController<br>@Slf4j<br>@RequestMapping("/student")<br>public class StudentController {<br>    @GetMapping("/query")<br>    public String queryInfo(){<br>        return "query student";<br>    }<br>    @GetMapping("/add")<br>    public String addInfo(){<br>        return "add  student!";<br>    }<br>    @GetMapping("/update")<br>    public String updateInfo(){<br>        return "update student";<br>    }<br>    @GetMapping("/delete")<br>    public String deleteInfo(){<br>        return "delete  student!";<br>    }<br>    @GetMapping("/export")<br>    public String exportInfo(){<br>        return "export  student!";<br>    }<br>} |
| --- |

| @RestController<br>@Slf4j<br>@RequestMapping("/teacher")<br>public class TeacherController {<br>    @GetMapping("/query")<br>    @PreAuthorize("hasAuthority('teacher:query')")<br>    public String queryInfo(){<br>        return "I am a teacher!";<br>    }<br>} |
| --- |

## 12.14 新建获取登录用户认证信息的controller

从7.1 中拷贝即可

## 12.15 新建web安全配置类

| @EnableGlobalMethodSecurity(prePostEnabled = true)<br>@Slf4j<br>public class WebSecurityConfig extends WebSecurityConfigurerAdapter {<br>    @Bean<br>    public PasswordEncoder passwordEncoder() {<br>        return new BCryptPasswordEncoder();<br>    }<br>    @Override<br>    protected void configure(HttpSecurity http) throws Exception {<br>        http.authorizeRequests().anyRequest().authenticated();<br>        http.formLogin();<br>    }<br>} |
| --- |

启动并进行各种测试

使用thomas和obama分别登录测试，发现student/query等能访问，teacher/query 不能访问，原因

| http://localhost:8080/getLoginUserInfo |
| --- |

![](assets/Spring_Security-18.png)

发现用户没有权限，但是/teacher/query 需要访问权限

# 13 基于数据库的方法授权

## 13.1 新建模块

复制11-springsecurity-database-authentication 改名为12-springsecurity-database\-authorization-method

注意这个工程已经有认证功能了。下面咱们看下如何设置用户的权限

## 13.2 新建菜单（权限）实体类

| @Data<br>public class SysMenu implements Serializable {<br>    private Integer id;<br>    private Integer pid;<br>    private Integer type;<br>    private String name;<br>    private String code;<br>} |
| --- |

## 13.3 新建权限mapper和映射文件

| public interface SysMenuDao {<br>   List<String> queryPermissionByUserId(@Param("userId") Integer userId);<br>} |
| --- |

映射文件SysMenuMapper.xml

| <?xml version="1.0" encoding="UTF-8" ?><br><!DOCTYPE mapper<br>        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"<br>        "http://mybatis.org/dtd/mybatis-3-mapper.dtd"><br><mapper namespace="com.powernode.dao.SysMenuDao"><br>    <select id="queryPermissionByUserId" resultType="string"><br>        SELECT distinct sm.`code` FROM `sys_role_user` sru inner join sys_role_menu srm<br>on sru.rid=srm.rid inner join sys_menu sm on srm.mid=sm.id  where sru.uid=#{userId}  and sm.delete_flag=0     </select><br></mapper> |
| --- |

## 13.4 权限dao的单元测试

| @SpringBootTest<br>class SysMenuDaoTest {<br>    @Resource<br>    private SysMenuDao sysMenuDao;<br>    @Test<br>    void queryPermissionByUserId() {<br>        List<String> menuList = sysMenuDao.queryPermissionByUserId(1);<br>        *assertTrue*(!menuList.isEmpty());<br>    }<br>} |
| --- |

## 13.5 修改SecurityUser实体类

加入一个属性

| private List<SimpleGrantedAuthority> simpleGrantedAuthorities; |
| --- |

修改方法getAuthorities

| @Override<br>public Collection<? extends GrantedAuthority> getAuthorities() {<br>    return simpleGrantedAuthorities;<br>} |
| --- |

添加一个set方法

| public void setSimpleGrantedAuthorities(List<SimpleGrantedAuthority> simpleGrantedAuthorities) {<br>    this.simpleGrantedAuthorities = simpleGrantedAuthorities;<br>} |
| --- |

## 13.6 修改UserServiceImpl

增加设置权限的步骤，修改后如下：

| @Service<br>@Slf4j<br>public class UserServiceImpl implements UserDetailsService {<br>    @Resource<br>    private SysUserDao sysUserDao;<br>    @Resource<br>    private SysMenuDao sysMenuDao;<br>    @Override<br>    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {<br>        SysUser sysUser = sysUserDao.getByUserName(username);<br>        if(null==sysUser){<br>            throw new UsernameNotFoundException("账号不存在");<br>        }<br>        List<String> strList=sysMenuDao.queryPermissionByUserId(sysUser.getUserId());//使用stream流来转换         List<SimpleGrantedAuthority> grantedAuthorities=strList.stream().map(SimpleGrantedAuthority::new).collect(*toList*());<br>        SecurityUser securityUser = new SecurityUser(sysUser);<br>        securityUser.setSimpleGrantedAuthorities(grantedAuthorities);<br>        return securityUser;<br>    }<br>} |
| --- |

启动并进行各种测试

使用thomas和obama分别登录测试，发现已经有权限功能了