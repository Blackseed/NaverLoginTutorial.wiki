Table of Contents
=================

  * [Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기](#spring-mvc-를-이용하여-네이버아이디로-로그인-적용하기)
    * [Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기](#spring-mvc-를-이용하여-네이버아이디로-로그인-적용하기)
    * [요구사항](#요구사항)
    * [간단한 웹 서버 구동을 위한 사전 작업](#간단한-웹-서버-구동을-위한-사전-작업)
      * [Step 1. Eclipse 프로젝트 생성](#step-1-eclipse-프로젝트-생성)
      * [Step 2. Target Runtime 설정](#step-2-target-runtime-설정)
      * [Step 3. 프로젝트 속성을 Maven 프로젝트로 전환](#step-3-프로젝트-속성을-maven-프로젝트로-전환)
      * [Step 4. pom.xml 에 Spring MVC를 위한 Maven Dependency 추가](#step-4-pomxml-에-spring-mvc를-위한-maven-dependency-추가)
    * [프로젝트 설정](#프로젝트-설정)
      * [Step 5. Spring Configuration Bean 파일 생성](#step-5-spring-configuration-bean-파일-생성)
      * [Step 6. web.xml 설정](#step-6-webxml-설정)
      * [Step 7. 간단한 Controller Class 생성](#step-7-간단한-controller-class-생성)
      * [Step 8. 간단한 View 를 작성](#step-8-간단한-view-를-작성)
      * [Step 9. Eclipse Server 생성 및 설정](#step-9-eclipse-server-생성-및-설정)
      * [Step 10. Eclipse Server 구동](#step-10-eclipse-server-구동)
    * [네이버 아이디로 로그인 적용](#네이버-아이디로-로그인-적용)
      * [Step 11. 네이버 아이디로 로그인 적용을 위한 사전 작업](#step-11-네이버-아이디로-로그인-적용을-위한-사전-작업)
      * [Step 12. OAuth2.0 Java OpenSource Library 설정](#step-12-oauth20-java-opensource-library-설정)
      * [Step 13. Scribe Library를 이용하여 네아로 인증 버튼 적용](#step-13-scribe-library를-이용하여-네아로-인증-버튼-적용)
      * [Step 14. 네이버 아이디로 로그인 버튼 이미지 적용](#step-14-네이버-아이디로-로그인-버튼-이미지-적용)


# Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기

## Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기 (Part 1)

Spring Framework을 이용하여 간단한 웹서버를 구축하고 Java sdk를 이용하여 "네이버 아이디로 로그인"을 적용하는 방법

## 요구사항

* Tomcat 7.x 이상 [Link](http://tomcat.apache.org/)
* Eclipse IDE Luna 이상 [Link](http://www.eclipse.org/home/index.php)
* Spring 4.1.x 이상
* JDK 1.7 이상 [Link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

(본 가이드는 Tomcat 7.0, Eclipse Neon Jee, JDK 1.8 기준으로 작성이 되었습니다.)

## 간단한 웹 서버 구동을 위한 사전 작업

### Step 1. Eclipse 프로젝트 생성

Eclipse 설치 폴더로 이동하여 Eclipse 실행<br>
Window > Perspective > Open Perspective > Other > Java EE 선택<br>
File > New > Dynamic Web Project 를 선택하여 프로젝트 생성

![fig. 1](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_001.jpg)

### Step 2. Target Runtime 설정

Project name 및 runtime 을 설정하고 프로젝트 생성

![fig. 2](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_002.jpg)

### Step 3. 프로젝트 속성을 Maven 프로젝트로 전환

Window > Perspective > Open Perspective > Other > Java 선택하여 perspective 변경<br>
Project Explorer 에서 Project를 선택 후 우클릭 > Configure > Convert to Maven Project

![fig. 3](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_003.jpg)

![fig. 4](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_004.jpg)
	
### Step 4. pom.xml 에 Spring MVC를 위한 Maven Dependency 추가

Maven Project로 변경하면 Project Root 경로에 pom.xml이 생성됨<br>
pom.xml 을 열어서  "build" 항목 아래에 다음과 같이 dependency 설정 추가 

![fig. 5](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_005.jpg)

`$WORKSPACE/pom.xml`

```
<dependencies>
	<dependency>
	    <groupId>org.springframework</groupId>
	    <artifactId>spring-context</artifactId>
	    <version>4.1.1.RELEASE</version>
	</dependency>
	<dependency>
	    <groupId>org.springframework</groupId>
	    <artifactId>spring-aop</artifactId>
	    <version>4.1.1.RELEASE</version>
	</dependency>
	<dependency>
	    <groupId>org.springframework</groupId>
	    <artifactId>spring-webmvc</artifactId>
	    <version>4.1.1.RELEASE</version>
	</dependency>
	<dependency>
	    <groupId>org.springframework</groupId>
	    <artifactId>spring-web</artifactId>
	    <version>4.1.1.RELEASE</version>
	</dependency>
	<dependency>
	    <groupId>javax.servlet</groupId>
	    <artifactId>jstl</artifactId>
	    <version>1.2</version>
	</dependency>
	<dependency>
	    <groupId>commons-logging</groupId>
	    <artifactId>commons-logging</artifactId>
	    <version>1.1.3</version>
	</dependency>
	<dependency>
	    <groupId>commons-lang</groupId>
	    <artifactId>commons-lang</artifactId>
	    <version>2.3</version>
	</dependency>
</dependencies>
```





## 프로젝트 설정

### Step 5. Spring Configuration Bean 파일 생성

(참고: 파일 생성 절차)
![fig. 6](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_006.jpg)
![fig. 7](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_007.jpg)


`$WORKSPACE/WebContent/WEB-INF/naverlogintutorial-servlet.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
        http://www.springframework.org/schema/mvc 
        http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-3.2.xsd">
   <context:component-scan base-package="com.naver.naverlogintutorial.controller" />
 
   <bean id="viewResolver" class="org.springframework.web.servlet.view.UrlBasedViewResolver">
      <property name="viewClass" value="org.springframework.web.servlet.view.JstlView" />
      <property name="prefix" value="/WEB-INF/jsp/" />
      <property name="suffix" value=".jsp" />
   </bean>
   <mvc:annotation-driven />
</beans>
```


### Step 6. web.xml 설정

간단하게 네이버 로그인을 수행할 페이지와 Callback을 처리할 페이지를 설정

![fig. 10](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_010.jpg)

`$WORKSPACE/WebContent/WEB-INF/web.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://java.sun.com/xml/ns/javaee"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd"
	id="naverlogintutorial" version="3.0">

	<display-name>naverlogintutorial</display-name>
	<welcome-file-list>
		<welcome-file>index.jsp</welcome-file>
	</welcome-file-list>
	<servlet>
		<servlet-name>naverlogintutorial</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
	<servlet-mapping>
		<servlet-name>naverlogintutorial</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>
</web-app>
```

### Step 7. 간단한 Controller Class 생성

`com.naver.naverlogintutorial.controller.NaverLoginTutorial.java`

![fig. 11](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_011.jpg)

Spring Configuration 에서 명시한 Controller Package 아래에 Class를 하나 생성하고
다음과 같이 Class를 작성하여준다.<br>

> **주의**<br>
> `$WORKSPACE/WebContent/WEB-INF/naverlogintutorial-servlet.xml` <br>
> 설정파일의 아래 항목에서 설정한 package와 동일한 경로로 package 설정<br>
> `<context:component-scan base-package="com.naver.naverlogintutorial.controller" />`


![fig. 12](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_012.jpg)

```
package com.naver.naverlogintutorial.controller;
 
import org.springframework.stereotype.Controller;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;
 
@Controller
public class NaverLoginTutorial {
 
    @RequestMapping("/login")
    public ModelAndView login() {
        String message = "Simple Login Page";
        return new ModelAndView("login", "message", message);
    }
 
    @RequestMapping("/callback")
    public ModelAndView callback() {
        String message = "Simple Callback Page";
        return new ModelAndView("callback", "message", message);
    }
}
```

### Step 8. 간단한 View 를 작성

테스트를 위하여 간단한 View파일을 작성<br>

![fig. 13](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_013.jpg)


```
$WORKSPACE/WebContent/WEB-INF/jsp/login.jsp
$WORKSPACE/WebContent/WEB-INF/jsp/callback.jsp
```

View파일은 Controller에서 정의한 "message"를 간단하게 보여주는 역할

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<html>
<head>
<title>NaverLoginTest</title>
</head>
<body>
	<br>
	<div style="text-align:center">${message}</div>
</body>
</html>
```

### Step 9. Eclipse Server 생성 및 설정

Eclipse의 server 탭에서 New > Server

![fig. 14](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_014.jpg)

Tomcat 설정 추가

![fig. 15](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_015.jpg)

앞서 생성한 프로젝트를 선택하여 서버 설정으로 추가

![fig. 17](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_017.jpg)

### Step 10. Eclipse Server 구동

Eclipse의 server 탭에서 새로생성된 server를 선택 후 Start

![fig. 18](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_018.jpg)

브라우저를 띄워서 정상적으로 서버가 구동되는지 확인

`http://localhost:8080/NaverLoginTutorial/login.jsp`

![fig. 19](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_019.png)

## 네이버 아이디로 로그인 적용

### Step 11. 네이버 아이디로 로그인 적용을 위한 사전 작업

* 애플리케이션 등록
	* 네이버 개발자 센터[링크]를 통해 Application 등록
* 서버 설정에 맞게 애플리케이션 정보 수정
	![fig. 20](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_020.png)
* 권한 관리에서 네아로 권한 확인
	![fig. 21](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_021.png)
* 등록된 애플리케이션의 Client ID / Client Secret 정보 확인
	![fig. 22](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_022.png)
*  웹페이지 접근을 위한 hosts설정 (localhost에 서버를 띄워서 확인하는 경우) 

	```
	# localhost를 원하는 도메인으로 설정.
	# unix 계열의 os는 /etc/hosts 파일을 수정
	# windows 계열의 os 는 c:\Windows\System32\Drivers\etc\hosts 파일을 수정
	# 네이버 개발자센터 애플리케이션 정보 입력시 callback 및 service url로 설정한 도메인과 일치하여야함
	127.0.0.1 vanity95.com
	```

### Step 12. OAuth2.0 Java OpenSource Library 설정

네이버 아이디로 로그인을 간편하게 적용하기 위하여 OAuth2.0 프로토콜을 지원하는 Scribe OpenSource OAuth Java Library를 적용하도록 함

링크: https://github.com/scribejava/scribejava


* pom.xml에 dependency 추가 
	
	```
	<dependency>
    	<groupId>com.github.scribejava</groupId>
    	<artifactId>scribejava-core</artifactId>
    	<version>2.8.1</version>
	</dependency>
	```

* Scribe library용 Naver Login 구현체 추가 
	
	```
	package com.naver.naverlogintutorial.oauth.model;
	
	import com.github.scribejava.core.builder.api.DefaultApi20;

	public class NaverLoginApi extends DefaultApi20{

		protected NaverLoginApi(){
		}
	
		private static class InstanceHolder{
			private static final NaverLoginApi INSTANCE = new NaverLoginApi();
		}
		
		
		public static NaverLoginApi instance(){
			return InstanceHolder.INSTANCE;
		}
		
		@Override
		public String getAccessTokenEndpoint() {
			return "https://nid.naver.com/oauth2.0/token?grant_type=authorization_code";
		}					
	
		@Override
		protected String getAuthorizationBaseUrl() {
			return "https://nid.naver.com/oauth2.0/authorize";
		}	
	
	}
	```






### Step 13. Scribe Library를 이용하여 네아로 인증 버튼 적용

네아로 연동 Business logic을 처리하기 위한 BO Class 생성 

**NaverLoginBO**

```
package com.naver.naverlogintutorial.oauth.bo;

import javax.servlet.http.HttpSession;
import com.github.scribejava.core.builder.ServiceBuilder;
import com.github.scribejava.core.oauth.OAuth20Service;
import com.naver.naverlogintutorial.oauth.model.NaverLoginApi;

public class NaverLoginBO {

	private final static String CLIENT_ID = "PGmVe_L_1ijVtdum_zwf";
	private final static String CLIENT_SECRET = "trbKMpvghv";
	private final static String REDIRECT_URI = "http://127.0.0.1:8080/NaverLoginTutorial/callback";
	
	/* 네아로 인증  URL 생성  Method */
	public String getAuthorizationUrl(HttpSession session) {

		/* Scribe에서 제공하는 인증 URL 생성 기능을 이용하여 네아로 인증 URL 생성 */
		OAuth20Service oauthService = new ServiceBuilder()
				.apiKey(CLIENT_ID)
				.apiSecret(CLIENT_SECRET)
				.callback(REDIRECT_URI)
				.state("RANDOM_STRING")
				.build(NaverLoginApi.instance());

		return oauthService.getAuthorizationUrl();
	}
}

```

Controller Class에서 BO Class를 이용할 수 있도록 Bean으로 등록

**naverlogintutorial-servlet.xml**
	
```<bean id="naverLoginBO" class="com.naver.naverlogintutorial.oauth.bo.NaverLoginBO" />```	
	
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
        http://www.springframework.org/schema/mvc 
        http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-3.2.xsd">
   <context:component-scan base-package="com.naver.naverlogintutorial.controller" />
 
   <bean id="viewResolver" class="org.springframework.web.servlet.view.UrlBasedViewResolver">
      <property name="viewClass" value="org.springframework.web.servlet.view.JstlView" />
      <property name="prefix" value="/WEB-INF/jsp/" />
      <property name="suffix" value=".jsp" />
   </bean>
   <mvc:annotation-driven />
   
   <bean id="naverLoginBO" class="com.naver.naverlogintutorial.oauth.bo.NaverLoginBO" />
   <!-- NaverLoginBO Class에 대한 Bean설정 추가 -->
   
</beans>
```


**NaverLoginTutorial.java**

```
package com.naver.naverlogintutorial.controller;
 
import javax.servlet.http.HttpSession;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;
import com.naver.naverlogintutorial.oauth.bo.NaverLoginBO;
 
@Controller
public class NaverLoginTutorial {
 
	/* NaverLoginBO */
	private NaverLoginBO naverLoginBO;

	/* NaverLoginBO */
	@Autowired
	private void setNaverLoginBO(NaverLoginBO naverLoginBO){
		this.naverLoginBO = naverLoginBO;
	}
	
    @RequestMapping("/login")
    public ModelAndView login(HttpSession session) {
        /* 네아로 인증 URL을 생성하기 위하여 getAuthorizationUrl을 호출 */
        String naverAuthUrl = naverLoginBO.getAuthorizationUrl(session);
        
        /* 생성한 인증 URL을 View로 전달 */
        return new ModelAndView("login", "url", naverAuthUrl);
    }
	...
}
```

![fig. 23](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_023.png)


**login.jsp**

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<html>
<head>
<title>NaverLoginTest</title>
</head>
<body>
<br>
<div style="text-align:center">
	<a href="${url}">네이버아이디로로그인 </a>
</div>
</body>
</html>
```

![fig. 24](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_024.png)



### Step 14. 네이버 아이디로 로그인 버튼 이미지 적용 

네이버 아이디로 로그인 버튼 이용가이드 (링크: https://developers.naver.com/docs/login/bi) 를 참고하여 로그인 버튼을 적용함<br>
로그인 버튼 이용가이드의 버튼 이미지(png)를 다운로드 후 적절한 이미지를 선택하여 알맞은 이름으로 변경 <br>
Eclipse의 아래의 경로에 폴더를 생성하여 이미지를 드래그앤 드롭 

`$WORKSPACE/WebContent/WEB-INF/images/button.png`

<br><br>
Static Resource에 대한 접근을 허용하기 위하여 아래와 같이 설정 추가 

**naverlogintutorial-servlet.xml**
	
`<mvc:resources mapping="/images/**" location="/WEB-INF/images/" />`

```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="
        http://www.springframework.org/schema/beans     
        http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
        http://www.springframework.org/schema/mvc 
        http://www.springframework.org/schema/mvc/spring-mvc-3.2.xsd
        http://www.springframework.org/schema/context 
        http://www.springframework.org/schema/context/spring-context-3.2.xsd">
   <context:component-scan base-package="com.naver.naverlogintutorial.controller" />
 
   <bean id="viewResolver" class="org.springframework.web.servlet.view.UrlBasedViewResolver">
      <property name="viewClass" value="org.springframework.web.servlet.view.JstlView" />
      <property name="prefix" value="/WEB-INF/jsp/" />
      <property name="suffix" value=".jsp" />
   </bean>
   <mvc:resources mapping="/images/**" location="/WEB-INF/images/" />
   <!-- Static Resource에 대한 접근 추가 -->
   
   <mvc:annotation-driven />
   
   <bean id="naverLoginBO" class="com.naver.naverlogintutorial.oauth.bo.NaverLoginBO" />
   <!-- NaverLoginBO Class에 대한 Bean설정 추가 -->
   
</beans>
```

<br><br>
로그인 페이지에서도 버튼 이미지를 노출할 수 있도록 View 변경

**login.jsp**

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<html>
<head>
<title>NaverLoginTest</title>
</head>
<body>
<br>
<div style="text-align:center">
	<a href="${url}">
	NaverIdLogin
	</a>
</div>
</body>
</html>
```

![fig. 25](https://github.com/Blackseed/NaverLoginTutorialImages/blob/master/fig_025.png)


		
### Step 15. 네이버 아이디로 로그인 인증 결과를 처리할 Callback 페이지 생성

NaverLoginTutorial Class의 callback method를 수정하여 "네이버 아이디로 로그인" 인증 결과 callback처리를 할수 있도록 함
<br><br>


먼저 NaverLoginBO에서 Callback 처리를 위한 Method를 추가

**NaverLoginBO.java**

```
package com.naver.naverlogintutorial.oauth.bo;

import java.io.IOException;
import java.util.UUID;
import javax.servlet.http.HttpSession;
import org.apache.commons.lang.StringUtils;
import com.github.scribejava.core.builder.ServiceBuilder;
import com.github.scribejava.core.model.OAuth2AccessToken;
import com.github.scribejava.core.oauth.OAuth20Service;
import com.naver.naverlogintutorial.oauth.model.NaverLoginApi;

public class NaverLoginBO {

	private final static String CLIENT_ID = "PGmVe_L_1ijVtdum_zwf";
	private final static String CLIENT_SECRET = "trbKMpvghv";
	private final static String REDIRECT_URI = "http://127.0.0.1:8080/NaverLoginTutorial/callback";
	private final static String SESSION_STATE = "oauth_state";
	
	/* 네아로 인증  URL 생성  Method */
	public String getAuthorizationUrl(HttpSession session) {

		/* 세션 유효성 검증을 위하여 난수를 생성 */
		String state = generateRandomString();
		/* 생성한 난수 값을 session에 저장 */
		setSession(session,state);

		/* Scribe에서 제공하는 인증 URL 생성 기능을 이용하여 네아로 인증 URL 생성 */
		OAuth20Service oauthService = new ServiceBuilder()
				.apiKey(CLIENT_ID)
				.apiSecret(CLIENT_SECRET)
				.callback(REDIRECT_URI)
				.state(state) //앞서 생성한 난수값을 인증 URL생성시 사용함
				.build(NaverLoginApi.instance());

		return oauthService.getAuthorizationUrl();
	}

	/* 네아로 Callback 처리 및  AccessToken 획득 Method */
	public OAuth2AccessToken getAccessToken(HttpSession session, String code, String state) throws IOException{
		
		/* Callback으로 전달받은 세선검증용 난수값과 세션에 저장되어있는 값이 일치하는지 확인 */
		String sessionState = getSession(session);
		if(StringUtils.equals(sessionState, state)){
		
			OAuth20Service oauthService = new ServiceBuilder()
					.apiKey(CLIENT_ID)
					.apiSecret(CLIENT_SECRET)
					.callback(REDIRECT_URI)
					.state(state)
					.build(NaverLoginApi.instance());
					
			/* Scribe에서 제공하는 AccessToken 획득 기능으로 네아로 Access Token을 획득 */
			OAuth2AccessToken accessToken = oauthService.getAccessToken(code);
			return accessToken;
		}
		return null;
	}
	
	/* 세션 유효성 검증을 위한 난수 생성기 */
	private String generateRandomString() {
		return UUID.randomUUID().toString();
	}
	
	/* http session에 데이터 저장 */
	private void setSession(HttpSession session,String state){
		session.setAttribute(SESSION_STATE, state);		
	}

	/* http session에서 데이터 가져오기 */	
	private String getSession(HttpSession session){
		return (String) session.getAttribute(SESSION_STATE);
	}
	
	
}
```

callback page에서는 네아로 인증을 완료 한 후 전달받은 정보를 이용하여 access token을 발급 받음

**NaverLoginTutorial.java**

```
	@RequestMapping("/callback")
    	public ModelAndView callback(@RequestParam String code, @RequestParam String state, HttpSession session) throws IOException {
    		/* 네아로 인증이 성공적으로 완료되면 code 파라미터가 전달되며 이를 통해 access token을 발급 */
    		OAuth2AccessToken oauthToken = naverLoginBO.getAccessToken(session, code, state);
        	return new ModelAndView("callback");
    	}
```

### Step 16. Access Token을 이용하여 네이버 사용자 프로필 조회하기 

Callback  처리과정에서 성공적으로 Access Token을 발급받았다면, Access Token을 이용하여 네이버 사용자 프로필을 조회할 수 있다.


**NaverLoginBO.java**

```
	...
	private final static String PROFILE_API_URL = "https://openapi.naver.com/v1/nid/me";
	...
	/* Access Token을 이용하여 네이버 사용자 프로필 API를 호출 */
	public String getUserProfile(OAuth2AccessToken oauthToken) throws IOException{

		OAuth20Service oauthService =new ServiceBuilder()
    			.apiKey(CLIENT_ID)
    			.apiSecret(CLIENT_SECRET)
    			.callback(REDIRECT_URI).build(NaverLoginApi.instance());
    	
    		OAuthRequest request = new OAuthRequest(Verb.GET, PROFILE_API_URL, oauthService);
		oauthService.signRequest(oauthToken, request);
		Response response = request.send();
		return response.getBody();
	}
	...

```

프로필 API호출결과를 그대로 출력하도록 callback page 설정 

**NaverLoginTutorial.java**

```
	@RequestMapping("/callback")
	public ModelAndView callback(@RequestParam String code, @RequestParam String state, HttpSession session) throws IOException {
		OAuth2AccessToken oauthToken = naverLoginBO.getAccessToken(session, code, state);
		String apiResult = naverLoginBO.getUserProfile(oauthToken);
		return new ModelAndView("callback", apiResult);
	}
```

**callback.jsp**

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<html>
<head>
<title>NaverLoginTest</title>
</head>
<body>
    <br>
    <div style="text-align:center">
    API_RESULT : ${apiResult}
	</div>
</body>
</html>
```