자바에서 `Optional`은 자바 8에서 최초로 도입된 명시적으로 안전한 `null` 처리를 위한 클래스이다. 

`Optional`은 존재할 수도 있지만 안할 수도 있는 객체를 의미하며 `null`이 될 수도 있는 객체를 감싸고 처리하는 일종의 래퍼 클래스이다.

즉, `NullPointerException`을 방지하기 위해 객체를 감싸는 일종의 상자이다. 

---
1. Optional

```java
public final class Optional<T> {

    private static final Optional<?> EMPTY = new Optional<>();

    private final T value;

    private Optional(T value) {
        this.value = Objects.requireNonNull(value);
    }
    
    public T get() {
        if (value == null) {
            throw new NoSuchElementException("No value present");
        }
        return value;
    }
}
```

---
2. 소스코드를 통해 알 수 있는 `Optional`의 핵심 원리 

- **결국 래퍼 클래스** : `Optional`은 대단한 것이 아니라 내부에서 필드를 가지고 유지하는 껍데기 객체이다.
- **직접 생성 불가** : 생성자가 모두 `private`이다. 반드시 팩토리 매서드를 이용해서 객체를 생성해야한다.
- **불변성** : `value`가 `final` 이므로 한 번 상자에 담긴 값을 바꿀 수 없다.
- **비용의 존재** : 데이터를 한 번 감싸기 때문에 다른 래퍼 클래스와 동일한 문제가 발생

--- 
3. `Optional`의 장단점

- 장점
	- **명시적인 의도 전달과 `null`처리 경고** : 개발자에게 이 값에서 `null` 발생이 가능하다는 경고 전달 그를 통해 더 철저한 `null` 처리
- 단점
	- **객체 생성 비용과 메모리 오버헤드**
	- **가독성 저하 가능성 존재**


