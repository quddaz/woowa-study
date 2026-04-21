
자바에서 `enum` (열거형)은 서로 연관된 상수들의 집합을 정의할 때 사용하는 특수한 클래스 타입이다.

단순 상수를 나열하는 것을 넘어, 자바의 `enum` 은 자체적인 상태와 행위를 가질 수 있는 매우 강력한 기능을 제공한다. 

---

1. `enum`이 필요해진 이유
`enum` 이 없던 시절에는 상수를 정의할 때 `public static final` 을 사용했다.

```
// 과거의 방식 
public static final int SPRING = 1;
public static final int SUMMER = 2;
public static final int AUTUMN = 3;
public static final int WINTER = 4;
```

이 방식의 문제점 :
- **타입안정성 부족** : `int` 값이면 무엇이든 들어갈 수 있기 때문에, 논리적으로 오류 있는 값이 들어가도 컴파일러 시점에서 잡아내지 못한다.
- **가독성 저하** : 출력할 때 이름이 아닌 숫자가 출력되어 디버깅이 어렵다.

`enum` 을 사용한 해결 : 

```
public enum Season {
    SPRING(1), SUMMER(2), AUTUMN(3), WINTER(4)
}
```
이제 변수 타입을 `Season`으로 강제할 수 있으며, 엉뚱한 값이 들어오는 것을 컴파일 단계에서 완벽하게 차단가능해진다.

---
2. `enum`의 핵심 장점
	-  **강력한 타입 안정성 보장** : 선언된 열거형 데이터 외에는 대입할 수 없다.
	- **가독성 향상** : 의미 있는 단어로 코드를 작성할 수 있다.
	- 싱글톤 패턴의 보장 : `enum` 의 각 상수는 JVM 내에서 하나의 인스턴스만 생성을 보장받는다.

--- 

3. `enum` 내부 코드

```
public abstract class Enum<E extends Enum<E>>
        implements Comparable<E>, Serializable {

    private final String name;
    private final int ordinal;

    protected Enum(String name, int ordinal) { ... }

    public final String name() { ... }
    public final int ordinal() { ... }

    public static <T extends Enum<T>> T valueOf(...) { ... }
}
```

위 코드를 기반으로 예를 들면
```
enum Color { RED, BLUE }
```

이런식으로 컴파일 시 진행된다. 
```
class Color extends Enum<Color> {
    public static final Color RED = new Color("RED", 0);
}
```

