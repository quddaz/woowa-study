 `Null Object Pattern` 은 `null`을 다루는 또 다른 우아한 방식이다. 

간단하게 말해 **"`null`을 반환하는 대신, '아무것도 하지 않는(또는 기본 동작을 하는)' 진짜 객체를 반환하자"** 는 아이디어이다. 

>  `Null Object Pattern` 은 객체지향적으로 말하면 `Empty`를 하나의 객체로 모델링하는 패턴이다.

`null`을 반환하면 호출하는 쪽에서 무조건 `if (obj != null)` 검사를 해야한다. 하지만 인터페이스를 구현하는 `가짜 객체(Null Object)`를 만들어서 던져주면, 호출하는 쪽은 그것이 진짜인지 가짜인지 신경 쓰지 안혹 그냥 매소드를 실행(다형성 활용) 된다.

---
1. 예시(장기)
 
> AS-IS ( `Null Object Pattern` 이 없을 때 : 상태 기반 분기)

보드의 특정 위치(Position)에 기물이  없으면 `null`을 반환한다고 가정해보자, 보드를 화면에 출력하거나 기물을 이동시키려 할 때마다 끔찍한 `null` 체크 지옥이 펼쳐진다. 

```java
// 클라이언트 측 로직 (AS-IS)
Place place = board.getPlace(position);

// 1. 화면에 보드 출력할 때
if (place == null) {
    System.out.print("．");
} else {
    System.out.print(place.getFormat());
}

// 2. 기물이 이동 가능한지 확인할 때
if (place != null && place.canMove(path)) {
    // 이동 로직...
} else {
    // 이동 불가 처리...
}
```



> TO-BE ( `Null Object Pattern` 사용 : 행동 기반 다형성)

빈 공간을 `null` 대신 작성한 `Empty` 객체로 채워두면, **다형성**을 통해 클라이언트는 해당 위치에 기물이 있든 없든 신경 쓰지 않고 그냥 매소드를 호출하면 된다.

``` java
// 클라이언트 측 로직 (TO-BE)
Place place = board.getPlace(position);

// 1. 화면에 보드 출력할 때 (if문 증발!)
System.out.print(place.getFormat()); 
// 기물이면 "♟", Empty면 "．"이 알아서 출력됨

// 2. 기물이 이동 가능한지 확인할 때 (if문 증발!)
if (place.canMove(path)) { 
    // Empty 객체는 무조건 false를 반환하므로 NPE 없이 안전하게 이동 불가 처리됨
}
```
```java
public class Empty implements Place {

    @Override
    public boolean isEmpty() {
        return true;
    }

    @Override
    public Optional<Side> getSide() {
        return Optional.empty();
    }
   
   ...
   
    @Override
    public boolean canMove(List<Place> path) {
        return false;
    }
}
```

---

2. 장점과 단점

- 장점
	- **안전함** : `Null-safety` 구현 가능
	- **코드 간결화** : 지저분한 중복 `null` 체크 방어 코드가 사라진다.
	- 다형성 활용 : 클라이언트 코드는 이 객체가 진짜인지 널 객체인지 알 필요 없이 일관된 로직 작성 가능 
- 단점 
	- **버그 은닉** : 때로는 `null`이 들어왔을 때 에러가 터져서 개발자가 문제를 인지해야 하는 경우가 있다. 널 객체는 에러 없이 조용히 넘어가기에 논리적 오류를 찾기 어려울 수 있다.
	- **의미 왜곡** : 이 매소드가 `존재하지 않음(Empty)` 상태에서도 도메인적으로 정의 가능한지 여부를 제대로 정의해아한다.
	- **과도한 추상화로 인한 가독성 하락과 클래스 폭발** : 단순 `null` 체크가 가독성이 좋은 경우도 많으며 섣부른 도입은 가독성 하락으로 이어질 수 있다. 또한 기본적으로 추가 클래스가 필요하므로 클래스 수가 증가한다. 