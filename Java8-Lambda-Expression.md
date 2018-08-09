## Functional Programming  
### Functional Programming의 조건  
***
* **Pure Function(순수 함수)**  
    * Side-effect가 없는 함수.  
    * 실행이 외부의 상태를 변경시키지 않는 함수.  
    * Multi_Thread, 병렬처리 가능.  
* **Annonymous Function(익명 함수)**  
    * 람다 대수를 이론적 근거로 프로그래밍 언어에서 '람다식'으로 표현  
* **Higher-order Function(고계 함수)**  
    * 함수를 다루는 상위의 함수  
    * 함수형 언어에서는 함수도 하나의 값으로 취급  
    * 함수의 인자로 함수를 전달할 수 있는 특성    

### Java8의 함수형 인터페이스
***
* **자바는 함수 개념이 없음**  
    * 자바의 Method는 일급함수가 아니므로, 다른 Method로 전달할 수 없음  
* **Java8의 함수형 인터페이스** 
    * 단 하나의 Method만이 선언된 인터페이스  
    * 함수형 인터페이스의 경우 람다식 표현이 가능하도록 제공함
```java
//함수형 인터페이스 O
public interface Functional1 {
  boolean accept();
}

//함수형 인터페이스 O
public interface Functional2 {
  boolean accept();
  default boolean reject() { return !accept(); }
}

//함수형 인터페이스 O
@FunctionalInterface
public interface Functional3 {
  boolean accept();
}

//함수형 인터페이스 X
public interface NotFunctional {
  boolean accept();
  boolean reject();
}
```