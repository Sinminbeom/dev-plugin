---
paths:
  - "**/*.py"
  - "**/*.pyi"
  - "**/pyproject.toml"
  - "**/uv.lock"
---

# Python 컨벤션

설계 원칙과 패턴 적용 기준은 `design-patterns.md`를 따르고, 그 문서의 전역 변수·전역 함수 지양 원칙을 채택한다. 주석과 테스트 원칙은 `common.md`를 따른다.

## 도구 스택

| 목적 | 도구 |
|------|------|
| 패키지 관리 | uv |
| 린팅/포맷팅 | ruff |
| 타입체킹 | pyright |
| 테스트 (옵션) | pytest |
| 훅 자동화 (옵션) | pre-commit |

- Python 3.14+ 필수 (AWS Glue 사용 시 예외 — 아래 "AWS Glue 예외" 참조)
- 빌드 백엔드는 uv 기본값을 따른다 (별도 지정 금지). 기존 프로젝트의 빌드 백엔드는 전환하지 않고, 신규 프로젝트로 복사하지도 않는다.
- 의존성 그룹: `dev` (필수), 필요 시 `lint`/`test` 추가

## 프로젝트 구조 (src-layout)

```
project-root/
├── src/package_name/
├── tests/
├── .pre-commit-config.yaml
├── pyproject.toml
└── README.md
```

bioinformatics·인프라 프로젝트는 다음 디렉터리를 추가로 사용한다.

| 디렉터리 | 용도 |
|----------|------|
| `scripts/` | Nextflow·컨테이너에서 직접 호출되는 셸 스크립트 |
| `tools/` | 데이터 정리·빌드·배포 보조 도구 |
| `data/` | 원본·참조·메타·예제 데이터 |
| `results/` | 분석 산출물·보고서 |
| `workflows/` | Nextflow 파이프라인 정의 |
| `containers/` | 이미지별 Dockerfile (다중 컨테이너 시) |
| `src/r/` | R 분석 코드 (`renv.lock` 기반) |
| `.devcontainer/` | VS Code 개발 컨테이너 설정 |

## pyproject.toml — 기본값과 다르게 정한 값

도구 기본값과 동일한 설정은 적지 않는다.

```toml
[project]
requires-python = ">=3.14"

[dependency-groups]
dev = ["ruff", "pyright", "pytest", "pytest-cov", "pre-commit"]

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP"]
ignore = ["E501"]  # formatter가 처리

[tool.ruff.lint.pep8-naming]
ignore-names = ["ab*"]  # 추상 클래스 ab~ 접두사(타입 네이밍) — 없으면 N801

[tool.pyright]
executionEnvironments = [{ root = "src" }]

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["src"]
addopts = ["-q", "--cov=src"]
```

`pythonVersion`·`typeCheckingMode`는 지정하지 않는다.

## AWS Glue 예외 (Python 3.11 고정)

AWS Glue 5.0 런타임은 Python 3.11에 고정되어 있다. Glue 런타임에서 실행되는 코드는 3.11로 핀한다.

적용 대상:

- Glue Job 스크립트
- Glue Job에서 `--additional-python-modules` 또는 `--extra-py-files`로 로드되는 자체 wheel·zip 패키지
- 위 코드를 import하는 공용 라이브러리(런타임에 Glue worker에서 실행되는 부분)

**repo 하나 = 런타임 하나.** Glue 코드가 있는 repo는 전체를 이 버전으로 핀한다. worker에서 실행되지 않는 코드(CDK·Terraform 래퍼·로컬 CLI 등)는 섞지 말고 별도 repo에 둔다.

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
- ruff pep8-naming(`N`)과는 pyproject의 `ignore-names = ["ab*"]`로 맞춘다

## 데이터 모델 설계 원칙

| 구조 | 사용 목적 |
|------|-----------|
| `dict` | 단순 JSON·임시 데이터 (검증 없음) |
| `dataclass` | 내부 구조·DTO (`frozen=True` 권장) |
| `class` | 도메인 로직·상태 관리 |
| `pydantic` | 외부 I/O·설정·검증 (내부 로직엔 과도 사용 금지) |

- 모든 필드 타입 명시 (Pyright 검증 가능하게)
- 가능한 한 불변 구조 사용
- 검증은 `pydantic`, 내부 연산은 `dataclass`/일반 `class`로 분리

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

## 테스트 규칙

테스트 원칙(무엇을 테스트할지)은 `common.md`를 따른다.

| 항목 | 규칙 |
|------|------|
| 테스트 디렉터리 | `tests/` 루트 |
| Fixture | 반복되는 준비 코드는 `conftest.py` |
| 독립성 | 테스트 간 상태 공유 금지 |

## pre-commit (옵션)

`.pre-commit-config.yaml`에 다음 hook을 구성한다.

```yaml
repos:
  - repo: local
    hooks:
      - id: ruff
        entry: uv run ruff check --fix
        language: system
      - id: ruff-format
        entry: uv run ruff format
        language: system
      - id: pyright
        entry: uv run pyright
        language: system
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-yaml
      - id: check-toml
      - id: detect-private-key
      - id: check-merge-conflict
```
