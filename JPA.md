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

## 1. SQL을 직접 다룰 때 발생하는 문제점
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
```java
String memberId = "myId";
Member member = jpa.find(Member.class, memberId); // Member Class가 Domain Object
```  
 
### 수정기능  
별도의 수정 메소드는 없으나, 객체를 조회해서 값을 변경하면 트랜잭션 커밋 시 DB에 적절한 Update SQL이 전달됨  
```java
Member member = jpa.find(Member.class, memberId);
member.setName("이름변경"); //수정
```  
 
### 연관된 객체 조회  
연관된 객체를 사용하는 시점에 적절한 Select SQL 실행  
```java
Member member = jpa.find(Member.class, memberId);
Team team = member.getTeam(); // 연관된 객체 조회
```  

## 2. 패러다임의 불일치
### 상속  
객체는 상속이 있지만 테이블은 상속이 없음  

* 객체 상속 모델  
<img width="1035" alt="객체 상속 모델" src="https://user-images.githubusercontent.com/39294100/44182562-7c4af200-a142-11e8-837e-0158decec987.png">  

* 테이블 설계  
<img width="1036" alt="테이블 설계" src="https://user-images.githubusercontent.com/39294100/44182608-a3092880-a142-11e8-83d1-09ec6d5f3adf.png">

* 객체 모델 코드  
```java
abstract class Item {
  Long id;
  String name;
  int price;
}
class Album extends Item {
  String artist;
}
class Movie extends Item {
  String director;
  String actor;
}
class Book extends Item {
  String author;
  String isbn;
}
```  
* SQL  
```java
-- Album 객체 저장
INSERT INTO ITEM ...
INSERT INTO ALBUM ...

-- Movie 객체 저장
INSERT INTO ITEM ...
INSERT INTO MOVIE ...
```  
* 관련 처리   
```
1. 부모 객체에서 부모 데이터만 꺼냄  
2. ITEM INSERT SQL 작성  
3. 자식 객체에서 자식 데이터만 꺼내서 ALBUM INSERT SQL 작성  
4. 조회 : ITEM과 ALBUM 테이블을 조인하여 그 결과로 다시 ALBUM 객체 생성
```  
* 컬렉션 스타일   
```java
list.add(album);
list.add(movie);

Album album = list.get(albumId);
```  

* JPA와 상속  
JPA는 상속과 관련한 패러다임의 불일치 문제를 개발자 대신 해결, 자바 컬렉션에 객체를 저장하듯이 JPA에게 객체를 저장함  

* JPA 저장  
```java
jpa.persist(album);
```  
_JPA는 아래의 SQL을 실행하여 객체를 ITEM, ALBUM 두 테이블에 저장함_
```java
INSERT INTO ITEM ...
INSERT INTO ALBUM ...
```  

* JPA 조회  
```java
String albumId = "id100";
Album album = jpa.find(Album.class, albumId);
```  
_JPA는 ITEM과 ALBUM 테이블을 조인하여 데이터 조회 후 결과 반환_
```java
SELECT I.*, A.*
  FROM ITEM I JOIN ALBUM A  
    ON I.ITEM_ID = A.ITEM_ID
```  
### 연관관계  
```
  - 객체는 참조를 사용해 다른 객체와 연관관계를 맺고, 참조에 접근해 연관된 객체 조회
  - 테이블은 외래키를 사용해 다른 테이블과 연관관계를 맺고, Join을 사용해 연관된 테이블 조회  
```  
* 객체를 테이블에 맞춘 모델링  
```
  - 관계형 데이터베이스 방식에 맞추면 Member 객체와 연관된 Team 객체를 참조를 통해 조회할 수 없음
  - 좋은 객체 모델링 힘들고, 객체지향 특징을 잃어버림  
```  
```java
class Member {
  String id;      // MEMBER_ID Column
  Long teamId;    // TEAM_ID FK Column
  String userName;
} 
class Team {
  Long id;        // TEAM_ID PK Column
}
```  
* 객체지향 모델링  
```
  - 객체지향 모델링 사용시 객체를 테이블에 저장, 조회하기가 쉽지 않음
  - 객체모델은 외래키 필요없고, 참조만 있으면 됨
  - 테이블은 참조가 필요없고, 외래키만 있으면 됨
  - 결국, 개발자가 중간에서 변환을 해줘야 함!
```  
```java
// 참조를 사용하는 객체 모델
class Member {
  String id;
  Team team; // 참조로 연관관계 맺음
  String userName;

  Team getTeam() {
    return team;
  }
}
class Team {
  Long id;
  String name;
}
```  
* JPA와 연관관계  
```java
/**
 * 연관관계와 관련한 패러다임 불일치 문제 해결함
**/
member.setTeam(team); // 회원과 팀 연관관계 설정
jpa.persist(member); // 회원과 연관관계 함께 저장

/**
 * 객체 조회 시 외래 키를 참조로 변환하는 일도 JPA가 처리함
**/
member.setTeam(team); // 회원과 팀 연관관계 설정
jpa.persist(member); // 회원과 연관관계 함께 저장
``` 