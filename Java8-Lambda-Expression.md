# Functional Programming  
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
/**
 * @FunctionalInterface annotation은 Compiler에게 명시적으로 알려주는 역할을 하여
 * 해당 인터페이스가 함수형 인터페이스 명세를 어기면 Compile Error 발생시켜줌
 * 그러니, 왠만하면 쓰는 게 좋겠다.
**/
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
* **Lambda Expression 사용법**  
 ```java
(int a, int b) -> {return a + b} // 매개변수 -> 함수로직 (+@ 리턴)
 ```  
* 단순한 Lambda 구문의 경우, Lambda 구문에 중괄호가 없을 수 있다.  
* return이 없을 수도 있다.  
* 매개변수에는 타입을 명시하지 않아도 된다. (타입추론)  
* 람다식 문법을 Compiler가 Annonimous Class로 변환한다. 즉, Functional Interface를 Compiler가 구현하도록 위임하는 형태다.  
```java  
() -> {}                  // No parameter; result is void
() -> 42                  // No parameter, expression body  
() -> null                // No parameter, expression body
() -> { return 42; }      // No parameter, block body with return 
() -> { System.gc(); }    // No parameter, void block body

() -> {                    // Complex block body with returns
   if (true) {return 12;}
   else {return 11;}
}

(int x) -> x+1
(int x) -> {return x+1;}
(x) -> x+1
(String x) -> s.length()
(Thread t) -> {t.start();}
s -> s.length()
t -> {t.start();}
(int x, int y) -> x+y
(x,y) -> x+y
(final int x) -> x+1
(x, final y) -> x+y
(x, int y) -> x+y
```
