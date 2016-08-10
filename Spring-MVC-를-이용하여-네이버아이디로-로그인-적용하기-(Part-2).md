Table of Contents
=================

  * [Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기](#spring-mvc-를-이용하여-네이버아이디로-로그인-적용하기)
    * [Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기 (Part 2)](#spring-mvc-를-이용하여-네이버아이디로-로그인-적용하기-part-2)
    * [요구사항](#요구사항)
    * [튜토리얼을 위한 사전 작업](#튜토리얼을-위한-사전-작업)
      * [Step 1. 튜토리얼 진행에 필요한 샘플 프로젝트 다운로드 및 설정](#step-1-튜토리얼-진행에-필요한-샘플-프로젝트-다운로드-및-설정)
      * [Step 2. 로컬 개발환경에 Mysql 설치 및 데이터베이스 설정](#step-2-로컬-개발환경에-mysql-설치-및-데이터베이스-설정)
      * [Step 3. 회원정보 데이터 베이스 구축](#step-3-회원정보-데이터-베이스-구축)
      * [Step 4. 샘플 프로젝트 구동하기](#step-4-샘플-프로젝트-구동하기)
      * [Step 5. 샘플 프로젝트 구조](#step-5-샘플-프로젝트-구조)
      * [Step 6. 간략한 로그인 Controller와 로그인 웹페이지 샘플](#step-6-간략한-로그인-controller와-로그인-웹페이지-샘플)
    * [기존 웹 사이트에 네이버 아이디로 로그인을 적용하기 위한 사전 작업](#기존-웹-사이트에-네이버-아이디로-로그인을-적용하기-위한-사전-작업)
      * [Step 7. 네이버아이디로로그인 연동정보를 저장하기 위한 데이터베이스 변경](#step-7-네이버아이디로로그인-연동정보를-저장하기-위한-데이터베이스-변경)
    * [로그인에 네이버 아이디로 로그인 적용](#로그인에-네이버-아이디로-로그인-적용)
      * [Step 8. 기존 로그인에 네이버 아이디로 로그인 적용](#step-8-기존-로그인에-네이버-아이디로-로그인-적용)
      * [Step 9. 네이버 아이디로 로그인 계정에 대한 로그인 처리](#step-9-네이버-아이디로-로그인-계정에-대한-로그인-처리)
    * [회원가입에 네이버 아이디로 로그인 적용](#회원가입에-네이버-아이디로-로그인-적용)
      * [Step 10. 네이버 아이디로 로그인을 통하여 회원가입을 진행하는 경우](#step-10-네이버-아이디로-로그인을-통하여-회원가입을-진행하는-경우)


# Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기 

## Spring MVC 를 이용하여 네이버아이디로 로그인 적용하기 (Part 2)

Spring Framework을 이용하여 작성된 간단한 웹사이트 예제에 네이버 아이디로 로그인 연동 적용하기

## 요구사항

* Tomcat 7.x 이상 [Link](http://tomcat.apache.org/)
* Eclipse IDE Luna 이상 [Link](http://www.eclipse.org/home/index.php)
* Spring 4.1.x 이상 [Link](https://spring.io/)
* JDK 1.7 이상 [Link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Bootstrap [Link](http://getbootstrap.com/)
* jQuery [Link](http://jquery.com/)
* Mysql [Link](https://dev.mysql.com/downloads/mysql/)
* Mybatis [Link](http://www.mybatis.org/mybatis-3/ko/)
* 네이버 아이디로 로그인 샘플 프로젝트 [Link](https://github.com/Blackseed/NaverLoginTutorial)

(본 가이드는 Tomcat 7.0, Eclipse Neon Jee, JDK 1.8 기준으로 작성이 되었습니다.)

## 튜토리얼을 위한 사전 작업

### Step 1. 튜토리얼 진행에 필요한 샘플 프로젝트 다운로드 및 설정 

github의 다음의 경로에서 샘플프로젝트를 다운로드 (또는 복제)

![fig. 1](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_101.png)

```
git clone https://github.com/Blackseed/NaverLoginTutorial
```

(샘플프로젝트를 다운로드하였을 경우 압축을 풀고) Eclipse에서 다음의 과정을 통하여 샘플프로젝트를 Import 함

File > Import 선택 <br>
"Select" 대화상자에서 "Existing Maven Project" 선택<br>
"Root Directory" 항목에서 앞서 다운로드 받은 샘플프로젝트의 경로를 선택<br>

![fig. 2](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_102.png)

![fig. 3](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_103.png)


Project Property > Java Build Path > Source 선택 <br>
Source folder를 /src/main/java로 설정 <br>

![fig. 4](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_104.png)

Project Property > Java Build Path > Libraries 선택 <br>
Add Library > Server Runtime > Apache Tomcat 선택 <br>

![fig. 5](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_105.png)

![fig. 6](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_106.png)

Eclipse의 server 탭에서 New > Server

![fig. 7](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_014.jpg)

Tomcat 설정 추가

![fig. 8](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_015.jpg)

앞서 생성한 프로젝트를 선택하여 서버 설정으로 추가

![fig. 9](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_016.jpg)


### Step 2. 로컬 개발환경에 Mysql 설치 및 데이터베이스 설정

로컬 개발환경에 Mysql Server 설치 <br>
설치 가이드 [Link](https://dev.mysql.com/downloads/mysql/)

Mysql Workbench 또는 Mysql Console (Command Line Client) 를 이용하여 Mysql 접속

회원정보를 저장하기 위한 데이터 베이스 생성

```
CREATE DATABASE USERS;
```


### Step 3. 회원정보 데이터 베이스 구축


앞서 생성한 데이터 베이스를 선택

```
USE USERS;
```

회원정보에 필요한 기본적인 테이블 생성 

```
CREATE  TABLE `USERS` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `username` VARCHAR(50) NULL ,
  `password` VARCHAR(50) NULL ,
  `email` VARCHAR(100) NULL ,
  `nickname` VARCHAR(50) NULL ,
  `mobile` VARCHAR(20) NULL ,
  `create_date` DATETIME NULL ,
  `modify_date` DATETIME NULL ,
  PRIMARY KEY (`id`) ,
  INDEX `idx1_username` (`username` ASC) ,
  INDEX `idx2_email` (`email` ASC) 
);
```

생성 확인

```
mysql> show tables;
+-----------------+
| Tables_in_users |
+-----------------+
| users           |
+-----------------+
1 row in set (0.00 sec)

mysql> desc USERS;
+-------------+--------------+------+-----+---------+----------------+
| Field       | Type         | Null | Key | Default | Extra          |
+-------------+--------------+------+-----+---------+----------------+
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| username    | varchar(50)  | YES  | MUL | NULL    |                |
| password    | varchar(50)  | YES  |     | NULL    |                |
| email       | varchar(100) | YES  | MUL | NULL    |                |
| nickname    | varchar(50)  | YES  |     | NULL    |                |
| mobile      | varchar(20)  | YES  |     | NULL    |                |
| create_date | datetime     | YES  |     | NULL    |                |
| modify_date | datetime     | YES  |     | NULL    |                |
+-------------+--------------+------+-----+---------+----------------+
8 rows in set (0.00 sec)
```

![fig. 10](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_107.png)

### Step 4. 샘플 프로젝트 구동하기

앞서 추가한 Server 설정을 선택하여 Start 수행

![fig. 11](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_018.jpg)

브라우저를 띄워서 정상적으로 서버가 구동되는지 확인

http://127.0.0.1:8080/NaverLoginTutorial/login

![fig. 12](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_109.png)

### Step 5. 샘플 프로젝트 구조 


```
NaverLoginTutorial
|-- WebContent
|   `-- WEB-INF
|       |-- config  		//프로젝트 설정파일 
|       |   `-- sqlmap		//Mybatis용 SQL 설정파일
|       |-- css				//view에서 사용할 CSS 파일 
|       |-- images			//view에서 사용할 IMAGE 파일
|       |-- js				//view에서 사용할 Javascript 파일 
|       `-- jsp				//view파일
`-- src
    `-- main
        `-- java
            `-- com
                `-- naver
                    `-- naverlogintutorial
                        |-- bo			// 로그인/회원가입 등을 처리할 Business Object
                        |-- captcha		// 회원가입에서 사용할 CAPTCHA(자동가입방지문자)
                        |   |-- bo
                        |   `-- dao
                        |-- controller	// main controller
                        |-- dao			// 로그인/회원가입 등을 처리할 Database Access Object
                        |-- model			
                        |-- oauth			// 네이버 아이디로 로그인용 Object
                        |   |-- bo
                        |   `-- model
                        `-- utils			// Utilities

```


### Step 6. 간략한 로그인 Controller와 로그인 웹페이지 샘플


**login.jsp**
사용자로 하여금 username 과 password를 입력받아서 submit하도록 한다.

```
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>NaverLoginTest</title>
<link rel="stylesheet"
	href="<c:url value="/bootstrap/3.3.4/dist/css/bootstrap.min.css" />">
<link rel="stylesheet" href="<c:url value="/css/login.css" />">
</head>
<body>
	<div class="container">
		<div id="loginbox" style="margin-top: 50px;"
			class="mainbox col-md-6 col-md-offset-3 col-sm-8 col-sm-offset-2">
			<div class="panel panel-info">
				<div class="panel-heading">
					<div class="panel-title">로그인</div>
				</div>

				<div style="padding-top: 30px" class="panel-body">

					<div style="display: none" id="login-alert"
						class="alert alert-danger col-sm-12"></div>

					<form id="loginform" class="form-horizontal" role="form"
						name="loginForm" method="POST" action="<c:url value="/login/submit" />">

						<div style="margin-bottom: 25px" class="input-group">
							<span class="input-group-addon"><i
								class="glyphicon glyphicon-user"></i></span> <input id="login-username"
								type="text" class="form-control" name="username" value=""
								placeholder="username or email">
						</div>

						<div style="margin-bottom: 25px" class="input-group">
							<span class="input-group-addon"><i
								class="glyphicon glyphicon-lock"></i></span> <input id="login-password"
								type="password" class="form-control" name="password"
								placeholder="password">
						</div>
						<c:if test="${null ne errorMessage}">
						<div>
							<p class="text-danger">${errorMessage}</p>
						</div>
						</c:if>

						<div class="input-group">
							<div class="checkbox">
								<label> <input id="login-remember" type="checkbox"
									name="remember" value="1" />로그인 상태유지
								</label>
							</div>
						</div>

						<div style="margin-top: 10px" class="form-group">
							<!-- Button -->

							<div class="col-sm-12 controls">
								<a id="btn-login" href="#" onclick="javascript:do_login()" class="btn btn-primary">Login </a> 

							</div>
						</div>


						<div class="form-group">
							<div class="col-md-12 control">
								<div
									style="border-top: 1px solid #888; padding-top: 15px; font-size: 85%">
									<p class="text-primary">
										아직 회원이 아니시라면? <a href="#" class="text-danger"
											onClick="$('#loginbox').hide(); $('#signupbox').show()">
											회원가입 </a>
									</p>
								</div>
							</div>
						</div>
					</form>



				</div>
			</div>
		</div>
	</div>

	<script src="<c:url value="/jquery/2.1.3/dist/jquery.min.js"/>"></script>
	<script src="<c:url value="/bootstrap/3.3.4/dist/js/bootstrap.min.js"/>"></script>
	<script type="text/javascript">
		function do_login(){
			document.loginForm.submit();
		}
	</script>
</body>
</html>

```

**NaverLoginTutorial.java**

```
    
    @RequestMapping("/login/submit")
    public ModelAndView doLogin(HttpServletRequest request, HttpSession session) {
    
    	/* 로그인 화면에서 사용자 입력을 통해 username 과 password를 가져옴 */
    	String userName = request.getParameter("username");
    	String password = request.getParameter("password");
 
 		/* 입력한 username 에 해당하는 사용자를 조회하여 비밀번호가 일치하는지 여부를 체크한다 */
    	User user = userBO.getUserByUserName(userName);
    	if( user != null &&  user.isValidPassword(password) ){
    		/* 비밀번호가 일치할 경우 현재 세션에 로그인 정보를 저장 */
    		session.setAttribute("USER",user);
    		return new ModelAndView("redirect:/account");
    	} else {
    		/* 비밀번호가 일치하지 않을 경우 로그인 페이지로 리다이렉트 */
          paramMap.put("errorMessage","아이디 또는 비밀번호가 올바르지 않습니다.");
          return new ModelAndView("login", paramMap);
    	}
    }

```


## 기존 웹 사이트에 네이버 아이디로 로그인을 적용하기 위한 사전 작업


### Step 7. 네이버아이디로로그인 연동정보를 저장하기 위한 데이터베이스 변경


네이버 아이디로 로그인 연동정보 저장을 위한 테이블 생성 

```
CREATE TABLE `SNS_INFO` (
  `id` int(11) NOT NULL,
  `sns_id` varchar(255) NOT NULL,
  `sns_type` varchar(10)  NULL,
  `sns_name` varchar(255)  NULL,
  `sns_profile` varchar(255)  NULL,
  `sns_connect_date` datetime  NULL,
  KEY `idx01_id` (`id`),
  KEY `idx02_sns_id` (`sns_id`),
  CONSTRAINT `id` FOREIGN KEY (`id`) REFERENCES `USERS` (`id`)
);
```

생성 확인

```
mysql> desc SNS_INFO;
+------------------+--------------+------+-----+---------+-------+
| Field            | Type         | Null | Key | Default | Extra |
+------------------+--------------+------+-----+---------+-------+
| id               | int(11)      | NO   | MUL | NULL    |       |
| sns_id           | varchar(255) | NO   | MUL | NULL    |       |
| sns_type         | varchar(10)  | YES  |     | NULL    |       |
| sns_name         | varchar(255) | YES  |     | NULL    |       |
| sns_profile      | varchar(255) | YES  |     | NULL    |       |
| sns_connect_date | datetime     | YES  |     | NULL    |       |
+------------------+--------------+------+-----+---------+-------+
6 rows in set (0.01 sec)

```

![fig. 13](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_108.png)


## 로그인에 네이버 아이디로 로그인 적용

### Step 8. 기존 로그인에 네이버 아이디로 로그인 적용


앞서 개발한 "네이버 아이디로 로그인" 에 대한 내용을 그대로 적용하여 기존 로그인 체계에서 네아로를 통한 로그인이 가능하도록 한다.<br>
우선적으로 로그인 페이지에 대하여 로그인 버튼을 적용하고 callback을 처리할수 있도록 callback을 등록함 

**NaverLoginTutorial.java**


```
    @RequestMapping("/login")
    public ModelAndView login(HttpSession session) {
		/* 로그인 페이지에 적용할 네이버 아이디로 로그인 버튼에 대한 링크 */
        String naverAuthorizeUrl = naverLoginBO.getAuthorizationUrl(session);
      
        Map<String,Object> paramMap = new HashMap<String,Object>();
        paramMap.put("url",naverAuthorizeUrl);
        
        return new ModelAndView("login", paramMap);
    }
```

**login.jsp**

```
<div style="margin-top: 10px" class="form-group">
    <!-- 기존 로그인 버튼영역에 네이버아이디로로그인 버튼을 추가로 적용 -->

    <div class="col-sm-12 controls">
		<a id="btn-login" href="#" onclick="javascript:do_login()" class="btn btn-primary">Login </a>
		<a href="${url}"><img src="<c:url value="/images/naverid_login_button.png" />" height=34 /></a>
    </div>
</div>
```

![fig. 14](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_110.png)



### Step 9. 네이버 아이디로 로그인 계정에 대한 로그인 처리

기존의 로그인은 /login/submit 을 통하여 로그인을 처리하였지만 네이버아이디로로그인의 경우에는 callback에서 로그인을 처리하면 된다.


**NaverLoginTutorial.java**

```
    @RequestMapping("/callback")
    public ModelAndView callback(@RequestParam String code, @RequestParam String state, HttpSession session) throws IOException {
    	/* 네이버 아이디로 로그인 인증이 끝나면 callback처리과정에서 AccessToken을 발급받을 수 있다. */
    	OAuth2AccessToken oauthToken = naverLoginBO.getAccessToken(session, code, state);
    	
    	/* 발급받은 AccessToken을 이용하여 현재 로그인한 네이버의 사용자 프로필 정보를 조회할 수 있다. */
        NaverUser naverUser = naverLoginBO.getUserProfile(oauthToken);
        
        /* 네이버 사용자 프로필 정보를 이용하여 가입되어있는 사용자를 DB에서 조회하여 가져온다. */
        SnsUser snsUser = userBO.getUserByNaverUser(naverUser);
        
        /* 만약 일치하는 사용자가 없다면 현재 로그인한 네이버 사용자 계정으로 회원가입이 가능하도록 가입페이지로 전달한다 */
        if( snsUser == null ) {
        	return new ModelAndView("redirect:/join/naver");
        }
        
        /* 만약 일치하는 사용자가 있다면 현재 세션에 사용자 로그인 정보를 저장 */
        session.setAttribute("SNS_USER",snsUser);
        return new ModelAndView("redirect:/account");
    }

```

네이버 프로필 정보의 사용자 유니크 확인값을 이용하여 현재 DB에서 사용자를 조회할수 있도록 간단히 로직 구현 

**UserBOImpl.java**

```
	@Override
	public SnsUser getUserByNaverUser(NaverUser naverUser) {
		if(naverUser != null){
			String snsId = naverUser.getId();
			return (SnsUser)userDAO.getUserBySnsId(snsId);
		}
		return null;
	}
	
```

**UserDAOImpl.java**

```
	@Override
	public User getUserBySnsId(String snsId) {
		return (User)baseDAO.selectOne(NAMESPACE + "selectSnsUserBySnsId", snsId);
	}
	
```

**sqlmap.xml**

```
	<select id="selectSnsUserBySnsId" resultMap="snsUserResultMap">
	<!-- 네이버 아이디로 로그인 사용자 유니크 식별자를 통하여 가입정보를 조회함 -->
		select 	a.username,
				a.password,
				a.email,
				a.nickname,
				a.mobile,
				a.create_date,
				a.modify_date,
				b.sns_id,
				b.sns_type,
				b.sns_name,
				b.sns_profile,
				b.sns_connect_date				 
		from 	users a,
				sns_info b
		where
				a.id = b.id
			AND b.sns_id = #{snsId}
	</select>


```

![fig. 15](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_111.png)




## 회원가입에 네이버 아이디로 로그인 적용

### Step 10. 네이버 아이디로 로그인을 통하여 회원가입을 진행하는 경우

앞서 단계에서 네아로를 통한 로그인 시점에 이미 연동한 경우가 아닌 경우 (신규로 연동을 수행하는 경우) 회원가입과 동시에 연동을 처리할 수 있다.

네이버 아이디로 로그인이 완료되었지만 연동한 계정이 없는 경우 다음과 같이 회원 가입페이지로 이동이 가능

![fig. 16](https://oss.navercorp.com/chanhee-kim/documents/blob/feat/guideDraft/images/fig_112.png)


**NaverLoginTutorial.java**

```
    @RequestMapping("/join/naver")
    public ModelAndView joinNaver(HttpServletRequest request, HttpSession session) {
		/* 네이버 아이디로 로그인 인증을 마친 사용자에 대하여 세션에서 인증정보를 가져온다 */
		NaverUser naverUser = userBO.getNaverUser(session);
    	SnsUser snsUser = new SnsUser(naverUser);
		
		/* 자동 가입을 방지하기 위하여 CAPTCHA 이미지를 노출한다 */   
		String captchaKey = captchaBO.getCaptchaKey();
    	String captchaImageUrl = captchaBO.getCaptchaImageUrl(captchaKey);
    	
    	Map<String,Object> paramMap = new HashMap<String,Object>();
    	paramMap.put("captchaKey", captchaKey);
    	paramMap.put("captchaImageUrl", captchaImageUrl);
    	paramMap.put("snsUser", snsUser);
    	
    	return new ModelAndView("join_naver", paramMap);
    }
    
	@RequestMapping("/join/naver/done")
    public ModelAndView joinNaverDone(HttpServletRequest request, HttpSession session) {
    	/* CAPTCHA 확인을 위한 입력값 */
    	String captchaInput = request.getParameter("captchaInput");
    	String captchaKey = request.getParameter("captchaKey");
    	
    	/* 현재 세션에서 앞서 저장한 네이버아이디로로그인 사용자 정보를 가져온다 */
    	SnsUser snsUser = userBO.getSnsUserSession(session);

		/* CAPTCHA 입력값이 올바르면 회원가입을 진행함 */    	
    	if(captchaBO.isValidCaptcha(captchaKey, captchaInput)){
    		SnsUser newUser = userBO.createNewUserBySnsUser(snsUser);
    		/* 현재 세션에 로그인 정보를 저장함 */
    		userBO.setUserSession(session, newUser);
    		return new ModelAndView("redirect:/account");
    	} else {
    		captchaKey = captchaBO.getCaptchaKey();
        	String captchaImageUrl = captchaBO.getCaptchaImageUrl(captchaKey);
        	Map<String,Object> paramMap = new HashMap<String,Object>();
        	paramMap.put("captchaKey", captchaKey);
        	paramMap.put("captchaImageUrl", captchaImageUrl);
        	paramMap.put("user", user);
        	paramMap.put("errorMessage", CommonErrorCode.INVALID_CAPTCHA.getErrorText());
        	
    		return new ModelAndView("join_confirm", paramMap);
    	}
    }

```






