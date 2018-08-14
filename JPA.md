# 자바 ORM 표준 JPA(Java Persistence API) 프로그래밍 요약

## 자바를 통한 데이터 접근 방법  
* JDBC API
* iBatis(MyBatis)
* Spring jdbcTemplate : SQL Mapper

## 문제점
* CRUD의 SQL 반복
* 객체와 관계형 데이터베이스의 차이 : 자바에서 관계를 알 수가 없음  

## 객체와 관계형 데이터베이스 간의 차이를 해결
* ORM(Obecjt Relational Mapping)프레임워크 : 자바 언어에서는 Hibernate, eBean 등 

## JPA란?
JAVA 진영에서 만든 ORM 기술 표준  
Spring 진영에서 SpringFramework, "스프링 데이터 JPA"라는 기술로 적극 지원  
전자정부 표준 프레임워크의 ORM 기술도 JPA  

## JPA 장점
* CRUD SQL 작성할 필요 없음
* 조회 결과를 객체로 매핑하는 작업을 대부분 자동으로 처리함
* 데이터 저장 계층에서 작성해야 할 코드가 대폭 줆
* SQL이 아닌 객체 중심으로 개발하여 생산성/유지보수성이 좋아짐
* DataBase 변경 시 코드를 거의 수정하지 않고 손쉽게 변경

## SQL을 직접 다룰 때 발생하는 문제점
* Repeat, repeat and.. Repeat  
```
- 도메인 객체 (Domain Object)  
- DAO (Data Access Object)  
- SQL  
- JDBC API를 이용하여 SQL 실행  
- 조회 결과를 Domain Object로 매핑
```  
* SQL 의존적 개발  
_완성 후 필드를 추가 저장해달라는 요구사항 추가 시_  
```  
- Domain Object에 필드 추가  
- SQL 수정(INSERT문 수정)  
- Domain Object에 추가한 필드 값을 get하여 SQL에 전달 
- 조회 결과를 Domain Object로 매핑  
- SQL 수정(SELECT문 수정)  
- 추가된 필드 조회 결과를 Domain Object에 추가로 매핑  
- 실수로 UPDATE문 수정 안함 : 버그 발생.. 두둥~ 버그 발생 가능성 높음
```  
* 문제점 총론  
```  
- 진정한 의미의 계층 분할 어려움  
- Entity를 신뢰할 수 없음  
- SQL 의존적 개발을 피하기 힘듦 
```  
* JPA를 통한 문제해결  
개발자가 직접 SQL을 작성하는 것이 아닌, JPA가 제공하는 API를 사용함  

### 저장기능  
persist() 메소드
```
jpa.persist(DomainObject); // 저장
```  
  * JPA가 객체와 매핑정보를 보고 적절한 INSERT SQL 생성  
  * DB에 전달  
 
### 조회기능  
find() 메소드  
```
String memberId = "myId";
Member member = jpa.find(Member.class, memberId); // Member Class가 Domain Object
```  