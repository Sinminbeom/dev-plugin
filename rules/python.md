# Python 코딩 컨벤션

설계 원칙과 패턴 적용 기준은 `design-patterns.md`를 따르고, 그 문서의 전역 변수·전역 함수 지양 원칙을 채택한다.

## 클래스 래핑

함수는 모듈 레벨 전역 함수로 두지 않고 클래스에 둔다(`design-patterns.md`의 전역 함수 지양). 일반 Python 관습(`@staticmethod` 대신 모듈 함수 선호)과 다르지만 이 규칙을 우선한다.

- **상태 없음** → 유틸리티 클래스. 메서드 종류는 아래 기준을 따른다
  - 같은 클래스의 다른 멤버(상수·메서드)를 참조 → `@classmethod`. 클래스 이름을 하드코딩하지 않고 `cls`로 참조한다
  - 그 외 → `@staticmethod`
- **상태 있음**(주입 의존성·설정) → 인스턴스 헬퍼. 역할이 분명하면 관례적 역할 이름 우선 — 비즈니스 로직 `~Service`, 데이터 접근 `~Repository`, 외부 연동 `~Client`. 이런 역할에 안 들어맞는 보조 로직 묶음만 `~Helper`
  - 의존성(클라이언트·세션 등)을 메서드 인자로 받으면 메서드 개수와 무관하게 상태 있음으로 보고 생성자로 옮긴다. 요청마다 바뀌는 의존성이면 요청마다 인스턴스를 만든다 (예: `GlueCatalogClient(glue_client).list_tables(db)`)
  - 메서드는 `self`를 쓰지 않아도 인스턴스 메서드로 둔다 — 나중에 `self`가 필요해져도 메서드 종류와 `obj.method()` 호출 형태가 바뀌지 않는다
- 새 인스턴스를 만들어 반환하는 대체 생성자(`from_*`·`default`·`load` 등)는 `@classmethod`로 한다
- 오버라이드·인터페이스 구현 메서드는 위 기준 대신 부모 메서드의 종류를 따른다
- 한 클래스에서만 쓰는 헬퍼는 그 클래스의 private 메서드(`_` 접두사)로 둔다. Adapter처럼 호출 클래스와 책임이 다른 협력 객체는 한 곳에서만 써도 별도 클래스로 둔다
- 예외: 프레임워크·런타임·언어가 모듈 레벨에 요구하거나 관용적으로 두는 것(진입점 함수, 테스트·마이그레이션 코드, `app`·`router`·`logger` 등). 진입점은 얇게 두고 로직은 클래스에 위임한다. 테스트·마이그레이션 코드는 Adapter 규칙에서도 뺀다
- 기존 유틸리티 클래스가 있으면 그 이름·배치 스타일에 맞추되, 메서드 종류는 위 기준이 우선한다
- 모듈 레벨 함수 위주의 기존 파일은 그 형태를 유지하고, 클래스 전환은 제안으로 보고한다
- 클래스 종속 **상수/정책값**은 모듈 전역이 아니라 그 클래스의 클래스 상수로 둔다 (예: `GroupService.MAX_GROUP_DEPTH`)
  - 고정 정책값은 config/env로 빼지 않는다. 런타임·환경별로 달라져야 할 때만 설정으로 외부화한다

## 인터페이스

- 인터페이스는 `ABC` + `@abstractmethod`로 선언한다 — 구현 누락이 인스턴스화 시점에 `TypeError`로 드러나고, 구현 관계가 선언(`class S3Storage(IStorage)`)에 명시된다
- 인터페이스(`I~`)는 구현이 둘 이상일 때만 분리한다. 무엇을 구현으로 치는지는 `design-patterns.md`의 "적용하지 않는 경우"를 따른다
- Service·도메인 계층 시그니처에 외부 라이브러리 타입을 노출하지 않는다. 외부 타입은 어댑터 계층(`~Client`, DB는 `~Repository`)에서만 다룬다. 구현체가 항상 우리 코드이므로 `Protocol`의 구조적 타이핑이 필요 없다
  - 대상: 외부 I/O 클라이언트(AWS SDK, HTTP·DB 드라이버, SQLAlchemy `Session`·`Engine`, `sqlite3`·`smtplib` 등 표준 라이브러리 I/O 클라이언트)
  - 제외: 표준 라이브러리 값 타입(`Path`, `datetime` 등)과 스트림 타입(`IO[bytes]` 등), 프레임워크의 데이터 모델(pydantic 모델, SQLAlchemy ORM 모델 등)
- 예외: 아래 경우만 `Protocol`을 허용한다
  - `Callable[...]`로 표현할 수 없는 콜백 시그니처(키워드 인자·오버로드) — `__call__`을 가진 `Protocol`
  - 구현체가 `ABCMeta`와 호환되지 않는 metaclass를 가진 타입(SQLAlchemy ORM 모델, `Enum` 등) — 구현체는 `Protocol`을 상속하지 않고 구조적으로만 만족시킨다. `Protocol`의 metaclass도 `ABCMeta` 하위라 상속하면 같은 충돌이 난다
    - 계약 위반은 타입 대입으로 정적 검사한다 (`_: IColored = Color.RED`)

## 다중상속 정책

- 구현·상태를 가진 부모(일반 클래스, `ab~`)는 **하나만** 상속한다 — 메서드가 어느 부모 구현으로 해석되는지 선언 위치에서 보이지 않아(MRO가 결정론적이어도 코드에 드러나지 않음) 리뷰·디버깅 비용이 비대칭적으로 증가한다. "한 파일을 열었을 때 그 동작을 예측할 수 있어야 한다"
- 인터페이스(`I~`)는 개수 제한 없이 함께 상속할 수 있다 (예: `S3Storage(abStorage, IHealthCheck)`) — 구현/상태가 없으므로 가시성 문제가 없다

## 타입 네이밍

식별자만 보고 인터페이스/추상/구체를 구분한다. PEP 8 관습과 어긋나더라도 이 규칙을 우선한다.

| 카테고리 | 표기 | 예시 |
| --- | --- | --- |
| 일반 클래스 | `PascalCase` | `UserRepository` |
| 인터페이스 (순수 계약 `ABC`) | `I` + PascalCase | `IUserRepository` |
| 추상 클래스 (부분 구현 `ABC`, 상속 전제) | `ab`(소문자) + PascalCase | `abUserRepository` |
| 상수 | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |

- 구현체는 접두사 없이 구체적인 이름을 쓴다 (`IStorage` / `abStorage` ← `S3Storage`)
- prefix 대소문자가 비대칭인 이유: 단일 문자 `I`는 PascalCase에 자연스럽게 녹아들지만, 다중 문자 `ab`는 소문자로 두어야 prefix임이 시각적으로 명확하다

## 디자인 패턴 구현

`design-patterns.md`의 패턴을 쓸 때 다음 형태를 따른다. 표의 형태와 Adapter 계층은 클래스 래핑의 private 메서드 규칙과 기존 함수형 파일의 형태 유지 규칙보다 우선한다(한 클래스에서만 쓰거나 함수형 파일에 추가해도 표의 형태를 따른다). 표에 없는 패턴은 Python 표준 관용대로, 위 클래스 래핑·인터페이스·다중상속·네이밍 규칙 안에서 구현한다.

| 패턴 | Python 형태 |
| --- | --- |
| Singleton | `ClassVar`로 선언한 `_LOCK`(`threading.Lock`)·`_instance`로 이중 확인 잠금을 거는 `@classmethod` `instance()`로 얻고, 처음 쓸 때 만든다. 쓰는 곳에서 `Cls.instance()`로 직접 얻고(생성자로 넘기지 않아도 된다), `Cls()`로 직접 만들지 않는다. 각 Singleton이 `_LOCK`·`_instance`를 직접 선언하고 상속하지 않는다. 테스트 전용 `reset()`을 둔다. `__new__`·메타클래스 방식은 쓰지 않는다 |
| Builder | 쓰지 않는다. `dataclass` 기본값과 키워드 인자로 대신한다 |
| Strategy | 메서드 하나면 그 메서드를 `Callable`로 넘긴다 — 무상태면 유틸리티 클래스에 묶은 `Cls.method`(메서드 종류는 클래스 래핑 기준), 상태가 있으면 `obj.method`. 메서드가 둘 이상이면 `I~` |
| Command | 프로세스 안에서 끝나면(프로세스 내 큐 포함) 메서드(`Cls.method`·`obj.method`)나 `functools.partial`을 `Callable`로 넘긴다. 프로세스 경계를 넘거나 영속 저장하면(재시도·실행 기록) 직렬화 가능한 데이터만 담은 명령 `dataclass`와, 그 명령을 실행하는 실행 클래스(의존성은 생성자 주입)로 나눈다 |
| Simple Factory | 별도 팩토리 클래스에 둔다. 선택 키가 단일 이산 값이면 키 → 구현 클래스 `dict`를 그 클래스의 클래스 상수로, 범위·조건식으로 고르면 `if/elif`를 그 클래스의 생성 메서드 하나에 모은다 |
| Factory Method | `ab~`의 추상 생성 메서드를 하위 클래스가 구현한다 |
| Adapter | `~Client`, DB는 `~Repository` (외부 타입은 인터페이스 절 규칙대로 이 안에서만 다룬다) |
| Facade | `~Service` |
| Template Method | `ab~` 추상 클래스 |
| Decorator·Proxy | 함수 단위는 꾸밀 클래스가 아닌 별도 유틸리티 클래스의 메서드로 둔 데코레이터(메서드 종류는 클래스 래핑 기준, 예: `@Retry.with_backoff(...)`). 객체 단위는 같은 `I~`를 구현하는 래퍼로, 감싸는 클래스를 상속하지 않고 `I~`가 없으면 추출한다. 표준 라이브러리 데코레이터(`functools.cache`·`cached_property` 등)는 그대로 쓰고, 직접 작성하면서 캐시처럼 상태가 필요한 것만 객체 단위 래퍼의 인스턴스에 둔다 |

## 주석·docstring

**코드는 WHAT을 말하고, 주석은 WHY를 말한다.** 대부분의 클래스·함수는 docstring·설명 주석 없이 작성하고, 이름과 타입 시그니처가 의도를 드러내게 한다.

주석은 코드만 봤을 때 "왜 이렇게 했지?"라는 질문이 나올 곳에만 단다.

| 케이스 | 예시 |
| --- | --- |
| 외부 시스템·라이브러리 제약 | `# Stripe API는 amount를 cents 단위로 받음` |
| 일견 이상해 보이지만 이유가 있는 코드 | `# v1 API 호환성 위해 null도 허용` |
| 일반적 방법과 일부러 다르게 짠 부분 | `# set 대신 list — 입력 순서 보존 필요` |
| 지우면 안 되는 이유가 비자명 | `# 이 라인 제거하면 macOS에서 path 인코딩 깨짐` |

- 공개 API(라이브러리·패키지 사용자에게 노출되는 시그니처)는 docstring 권장
- WHAT을 반복하는 주석 금지 — 이름이 이미 말하는 내용을 다시 적지 않는다
