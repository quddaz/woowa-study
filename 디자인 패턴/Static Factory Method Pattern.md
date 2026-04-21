## 정적 팩토리 메소드 패턴이란?

> 정적 팩토리 메소드 패턴은 개발자가 구성한 Static Method를 통해 간접적으로 생성자를 호출하는 객체를 생성하는 디자인 패턴이다.

```java
public class BlackjackResult {

    private final Map<String, Long> gamblerProfits;
    private final long dealerProfit;

		// 생성자 잠김
    private BlackjackResult(Map<String, Long> gamblerProfits, long dealerProfit) {
        this.gamblerProfits = gamblerProfits;
        this.dealerProfit = dealerProfit;
    }

		// Static 메소드를 통해 간접적으로 객체 생성
    public static BlackjackResult from(Dealer dealer, Gamblers gamblers) {
        Map<String, Long> profits = calculateGamblerProfits(dealer, gamblers);
        long dealerProfit = calculateDealerProfit(profits);
        return new BlackjackResult(profits, dealerProfit);
    }
```

## 생성자 대신 왜 정적 팩토리 메소드를 사용하는가?

> "생성자 대신 정적 팩토리 메서드를 고려하라."
> 
> — 『Effective Java』, Joshua Bloch

### 1. 생성 목적에 대한 이름 표현이 가능하다.

생성자는 메서드 이름이 클래스 이름과 동일하기 때문에 **객체 생성의 목적을 표현하기 어렵다.**

하지만 정적 팩토리 메소드를 사용하면 **의도를 명확하게 표현할 수 있다.**

```java
User user = new User("bing", true);
User user = User.createAdmin("bing");
```

---

### 2. 호출할 때마다 새로운 객체를 생성할 필요가 없다.

생성자는 호출할 때마다 항상 **새로운 객체를 생성한다.**

하지만 정적 팩토리 메서드는 **이미 생성된 객체를 반환할 수 있다.**

대표적인 예가 `Boolean` 클래스이다.

```java
Boolean a = Boolean.valueOf(true);
Boolean b = Boolean.valueOf(true);

System.out.println(a == b); // true
```

---

### 3. 반환 타입의 하위 타입 객체를 반환할 수 있다.

생성자는 **자기 클래스의 객체만 반환할 수 있다.**

하지만 정적 팩토리 메서드는 **반환 타입의 하위 클래스 객체를 반환할 수 있다.**

예를 들어 인터페이스 기반 설계에서 유용하다.

```java
List<String> list = List.of("A", "B", "C");
```

여기서 `List.of()`는 실제로 어떤 구현체를 반환하는지 알 수 없다.

하지만 상황에 따라

- `ArrayList`
- `ImmutableCollections.ListN`

같은 **다른 구현체를 반환할 수 있다.**

즉 **구현 클래스를 숨길 수 있다.**

---

### 4. 입력 매개변수에 따라 다른 객체를 반환할 수 있다.

정적 팩토리 메서드는 **매개변수 값에 따라 다른 객체를 반환할 수 있다.**

하위 자료형 객체도 가능하다.

```java
public class State {
	...
	public static State of(int score){
		if(score > 21) return new Bust();
		if(score < 21) return new Nomal();
		return new BlackJack();
	}
}
```

### 5. 객체 생성을 캡슐화할 수 있다.

정적 팩토리 메소드는 객체 생성을 **캡슐화**하는 방법 중 하나이다.

웹 어플리케이션을 개발하다보면 계층 간에 데이터 전송을 위해 DTO를 정의한다. DTO와 Entity 간에는 자유롭게 형 변환이 가능해야 하는데, 정적 팩토리 메소드가 이러한 역할을 할 수 있다.

```java
public record PlayerCardDto(
        String name,
        List<String> card,
        int score
) {
    public static PlayerCardDto from(Player player) {
        return new PlayerCardDto(player.getName(), player.cards(), player.score());
    }
}

PlayerCardDto playerCardDto = PlayerCardDto.from(player);
```

## 정적 팩토리 메소드 패턴 단점은 없는가?

### 1. 상속이 불가능하다.

정적 팩토리 메소드는 보통 생성자를 `private` 또는 `protected` 로 막는다.

```java
public class Card {

    private Card() {}

    public static Card of(Suit suit, Rank rank) {
        return new Card();
    }
}
```

이러한 경우 **외부에서 상속을 할 수 없다.**

```java
class SpecialCard extends Card { // 컴파일 에러
}
```

왜냐하면 부모 클래스의 생성자를 호출할 수 없기 때문이다.

그래서 **확장을 고려하는 클래스라면 생성자를 열어두는 것이 더 적절할 수 있다.**

다만 이 특징은 경우에 따라 **장점이 되기도 한다.**

예를 들어

- 불변 객체
- 값 객체(Value Object)

에서는 오히려 **상속을 막는 것이 더 안전한 설계**가 된다

---

### 2. 일반 생성자보다 발견하기 어렵다

생성자는 `new` 키워드를 통해 **직관적으로 객체 생성 위치를 알 수 있다.**

```java
User user=new User("bing");
```

하지만 정적 팩토리 메서드는 **어떤 메서드가 객체 생성 역할을 하는지 알기 어렵다.**

예를 들어

```java
User.of()
User.from()
User.create()
User.valueOf()
```

이런 메서드가 있을 때

**어떤 것이 객체 생성 메서드인지 바로 알기 어렵다.**

그래서 자바에서는 **정적 팩토리 메서드 네이밍 관례**를 사용한다.

대표적인 이름

- `of()` → 여러 매개변수로 생성
- `from()` → 다른 객체를 변환
- `valueOf()` → 값 기반 생성
- `getInstance()` → 인스턴스 반환
- `newInstance()` → 새로운 인스턴스 생성
--- 
### 나만의 패턴 사용 판단 기준

#### 1. 생성에 `이름(의도)` 가 필요하다.

```java
new User(true, false, true); // ❌ 의미 모름


User.ofAdmin(); // ✔️ 의도 명확
User.ofGuest();
```

#### 2. 생성 방식이 여러 개이다.

``` java
User.fromOAuth(...)
User.fromEmail(...)
User.fromToken(...)
```

#### 3. 생성 로직이 단순하지 않고 가독성이 필요하다

``` java
public static User create(...) {
    validate(...);
    encryptPassword(...);
    return new User(...);
}
```

#### 4. 구현체를 숨기고 싶다.

``` java
List<String> list = List.of("a", "b");
```

