## DAO(Data Access Object)

소프트웨어에서 데이터 접근 객체는 특정 유형의 영속성 매체에 추상 인터페이스를 제공하는 패턴이다. 애플리케이션 호출을 영속성 계층으로 매핑함으로써, DAO는 데이터베이스의 세부 사항을 노출하지 않고 데이터 작업을 제공한다.

이러한 격리는 단일 책임 원칙을 지원한다.

이 객체는 구현 방법이 다양하다.

- 각 테이블당 하나의 DAO
- 특정 DBMS의 모든 테이블당 하나의 DAO
- SELECT 쿼리가 대상 테이블로만 제한되고 JOIN, UNION, 서브쿼리 및 공통 테이블 표현식을 포함할 수 없는 경우

### 장점

- 애플리케이션의 두 부분을 분리 가능(DB와 애플리케이션의 분리)
- 단위 테스트가 용이해진다. ( 테스트를 영속성 계층으로부터 독립적으로 가능하다)

### 단점

- 추상화 누수

```jsx
 List<User> users = userDao.findAll();
```

겉보기에는 메모리에서 가져오는 느낌이 들지만 비용이 큰 작업이다. 이를 간과할 수 있다.

- 중복 코드 문제

```jsx
//전통적인 DAO구조 
UserDao
OrderDao
BoardDao
```

모든 테이블에 대해 만든다면 `insert` , `update` , `delete` , `select` 등이 전부 만들어야하며 반복된다.

## Repository

Repository는 도메인 중심으로 데이터를 다루는 추상화 계층이다.

> repository는 객체의 Collection을 저장, 검색 하는 등의 동작을 캡슐화 한다

여기서 Collection은 자바의 컬렉션 클래스가 아닌 객체의 모임이라고 생각하면 될 것이다.

```jsx
BoardRepository.get(long boardId);
```

다음과 같이 말이다.

Patterns Of Enterprise Application Architecture에 따르면, 도메인 객체에 접근하기 위해 컬렉션과 같은 인터페이스를 사용하여, 도메인과 `Data Mapping Layer` 사이를 중재하는 역할이라고 정의하고 있다.

언뜻 보면, Repository는 데이터를 다루고 내부적으로 SQL을 감추고 있다는 점에서 DAO와 같다고 생각할 수 있지만.

리포지토리는 객체의 컬렉션을 다루듯이 캡슐화, 즉 인터페이스를 제공하는 점에서 객체 중심이다.

즉, 리포지토리는 다루는 객체를 다루기 위해서 여러 테이블을 접근하며 여러 DAO를 사용할 수 있다.