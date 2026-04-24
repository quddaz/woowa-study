## 서론

자바 가상 머신은 자바 플랫폼의 핵심 구성 요소이다. 자바 플랫폼이 하드웨어 및 운영 체제에 독립적이며, 컴파일된 코드의 크기가 작고, 악성프로그램으로부터 사용자를 보호하는 핵심 역할을 한다. 

자바 가상 머신은 추상적인 컴퓨팅 머신이다. 실제 컴퓨터처럼 명령어 집합을 가지고 있으며 실행 시간에 다양한 메모리 영역을 조작한다.


## 자바 가상 머신의 동작 방식


자바 가상 머신은 컴파일된 .class 파일을 어떠한 처리를 거쳐 프로그램을 실행하는 과정이다.

자바 가상 머신의 역할은 자바 애플리케이션을 클래스로더를 통해 읽어 자바 API와 함께 실행하는 것이다.

1. 자바 프로그램을 실행하면 JVM은 OS로부터 메모리를 할당받는다.
2. 자바 컴파일러(javac)가 자바 소스코드(.java)를 자바 바이트 코드(.class)로 컴파일 한다.
3. `Class Loarder`는 동적 로딩을 통해 필요한 클래스들을 로딩 및 링크 하여 `Runtime Data Area`(실질적인 메모리를 할당 받아 관리하는 영역)에 올린다.
4. `Runtime Data Area`에 로딩 된 바이트 코드를 `Execution Engine`을 통해 해석한다.
5. 이 과정에서 `Execution Engine`에 의해 `Garbage Collector`의 작동과 `Thread` 동기화가 이루어진다. 
----
#### 예시
```
public class Main {
    public static void main(String[] args) {
        Person person = new Person("Kim");
        person.sayHello();
    }
}

class Person {
    private String name;

    public Person(String name) {
        this.name = name;
    }

    public void sayHello() {
        System.out.println("Hello, " + name);
    }
}
```

#### 1. JVM이 OS로부터 메모리를 할당받는다.
```
java Main
```
우리가 터미널에서 `main`을 실행하면 JVM 프로세스가 생성됩니다.

이때 운영체제는 JVM에게 메모리 공간을 할당합니다.

#### 2. javac가 `.java` -> `.class` 로 컴파일한다.
```
javac Main.java
```
그 다음 자바 파일을 javac로 컴파일 한다면 다음과 같이 변합니다.

```
System.out.println("Hello");
```
사람이 읽을 수 있는 코드를 JVM이 이해할 수 있는 바이트코드(.class)로 변환합니다.

```
Main.class
Person.class
```
JVM은 `.java`를 실행하는 것이 아닌 `.class`를 실행합니다.

#### 3. Class Loader가 필요한 클래스를 로딩한다.

`java Main` 실행 시 JVM은 먼저 `Main.class`를 찾습니다. 
그리고 코드 안에서 객체 생성을 만나면 
``` java
Person person = new Person("Kim");
```

그때 `Person.class`도 로딩됩니다. 
필요한 순간 동적으로 로딩하는 것입니다. 

이는 자바 패키지도 마찬가지입니다.
``` java
System.out.println()
//java.io.PrintStream
```

#### 4. Runtime Data Area에 올리고 Execution Engine이 실행한다

로딩된 클래스 정보는 `Method Area`
객체는 `Heap`
메서드 호출 정보는 `Stack` 

예를 들자면
``` java
Person person = new Person("Kim");
```

Heap
```
Person 객체 생성
name = "Kim"
```

Stack
```
main()
person 참조 변수
```

Execution Engine은
``` java
person.sayHello();
```
를 실제로 읽고 실행합니다. 

즉, 
```
System.out.println("Hello, Kim")
```
가 출력됩니다. 

#### 5. GC와 Thread 동기화

예를 들어
```
person = null;
```
이 되면 더 이상 `Person 객체`를 참조하는 곳이 없기 때문에

Heap에서 GC가 해당 객체를 제거합니다.

또한 멀티스레드 환경에서 `synchronized`를 만나면 `Execution Engine`이 `Thread` 간 충돌이 업도록 동기화 처리를 합니다. 


---

## 자바 가상 머신의 구조

다음은 위에서 다뤄본 JVM 동작 과정 중 **Class Loarder, Executuin Engine, Runtime Data Area** 을 좀 더 상세화한 도식이다.

![[스크린샷 2026-04-24 오후 6.30.04.png]]

이처럼 JVM은 아래와 같이 구성된다.
1. [클래스 로더(Class Loader)](obsidian://open?vault=Obsidian%20Vault&file=%EC%A0%95%EB%A6%AC%2FJVM%2FClass%20Loader)
2. [실행 엔진(Execution Engine)](obsidian://open?vault=Obsidian%20Vault&file=%EC%A0%95%EB%A6%AC%2FJVM%2FExecution%20Engine)
	1. 인터프리터(Interpreter)
	2. JIT 컴파일러(Just-in-Time)
	3. 가비지 콜렉터(GC)
3. 런타임 데이터 영역(Runtime Data Area)
	1. 메소드 영역
	2. 힙 영역
	3. PC Register
	4. 스택 영역
	5. 네이티브 메소드
4. JNI - 네이티브 메소드 인터페이스
5. 네이티브 메소드 라이브러리

---
