**전략 패턴**은 객체지향의 꽃이라고 불리는 패턴이다.

> 전략 패턴은 **어떤 일을 수행하는 방법이 여러 가지일 때, 이 방법들을 각각의 클래스로 캡슐화하고, 실행 중에 이리저리 교체할 수 있게 만드는 패턴**이다.

비유하자면, 게임에서 캐릭터(Context)가 싸울 때, '검'을 쥐여주면 베기를 하고, '활'을 쥐여주면 쏘기를 하는 것과 같이 캐릭터 자체를 수정하지 않고 **무기(Strategy)만 바꿔 끼워 공격 방식을 바꾸는 것**이다.

---
#### 1. 예시(캐릭터와 무기)

> AS-IS

``` java
public class Character {
    
    public void attack(String weaponName) {
        if (weaponName.equals("검")) {
            System.out.println("검으로 베기!");
        } else if (weaponName.equals("활")) {
            System.out.println("활 쏘기!");
        }
        // 문제점: 마법 지팡이가 추가되면 이 코드를 또 열어서 else if를 추가해야 합니다.
    }
}
```

> TO-BE

```java
interface Weapon { void attack(); }
class Sword implements Weapon { public void attack() { System.out.println("검으로 베기!"); } }
class Bow implements Weapon { public void attack() { System.out.println("활 쏘기!"); } }

public class Character {
    private Weapon weapon; // 구체적인 검, 활이 아닌 '껍데기'에만 의존

    public void setWeapon(Weapon weapon) {
        this.weapon = weapon; 
    }

    public void attack() {
        weapon.attack(); 
    }
}
```

---

#### 장점과 단점

> 장점
-  **OCP(개방-폐쇄 원칙) 준수** : 새로운 `Weapon`이 생겨도 `Character` 클래스는 단 한줄도 수정할 필요가 없습니다.
- **유연성과 재사용성** : 클라이언트 의존성 측면에서 추상 클래스에 의존하며 런타임에 의존성을 바꿀 수 있습니다. 

> 단점
- **클라이언트의 부담** : 이 패턴을 호출하는 클라이언트는 현재 어떤 전략들이 존재하는지에 대해 다 알아야하며 상황에 맞게 직접 주입해야 합니다.
- **클래스 증가** : 전략마다 클래스를 만들어야 하므로 파일 개수가 늘어납니다. 

