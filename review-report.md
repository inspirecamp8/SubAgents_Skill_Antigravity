# 코드 리뷰 리포트 (`src/auth.py`)

- **분석 대상**: `C:\inspirecamp8\vibe_coding\subagent_skills_antigravity\src\auth.py`
- **체크리스트**: `C:\inspirecamp8\vibe_coding\subagent_skills_antigravity\.agents\skills\code-review\checklist.md`

---

## [높음] 미사용 import - line 3
- **심각도**: 높음 (자동 수정 대상)
- **위치**: `src/auth.py` line 3 (`import json`)
- **설명**: `json` 모듈이 import 되었으나 파일 내 어디에서도 사용되지 않습니다.
- **수정 방안**: line 3의 `import json` 구문을 제거합니다.

## [높음] 하드코딩된 비밀번호/API키 - line 7
- **심각도**: 높음 (자동 수정 대상)
- **위치**: `src/auth.py` line 7 (`SECRET_KEY = os.environ.get("SECRET_KEY", "mysecretkey1234")`)
- **설명**: 환경변수 `SECRET_KEY`가 설정되지 않았을 때 사용할 기본값(`"mysecretkey1234"`)이 소스 코드에 하드코딩되어 있어 시크릿 유출 위험이 있습니다.
- **수정 방안**: 기본값 하드코딩을 제거하고 `os.environ["SECRET_KEY"]` 또는 `os.environ.get("SECRET_KEY")`로 조회 후 미설정 시 예외를 발생시키도록 변경합니다.

## [높음] 하드코딩된 비밀번호/API키 - line 8
- **심각도**: 높음 (자동 수정 대상)
- **위치**: `src/auth.py` line 8 (`DB_PASSWORD = os.environ.get("DB_PASSWORD", "admin1234")`)
- **설명**: 환경변수 `DB_PASSWORD`의 기본값(`"admin1234"`)이 소스 코드에 하드코딩되어 있습니다.
- **수정 방안**: 기본값 하드코딩을 제거하고 환경변수에서만 주입받도록 변경합니다.

## [높음] 하드코딩된 초기 사용자 비밀번호 - lines 11-12
- **심각도**: 높음 (자동 수정 대상)
- **위치**: `src/auth.py` lines 11-12 (`users` 딕셔너리 내 `"password123"`, `"qwerty"`)
- **설명**: 초기 사용자 비밀번호가 소스 코드 내에 평문 리터럴 형태로 직접 하드코딩되어 있습니다.
- **수정 방안**: 초기 계정/비밀번호 데이터를 코드에서 제거하고 환경변수, 설정 파일(외부 격리), 또는 데이터베이스에서 로드하도록 변경합니다.

## [높음] 디버그용 print 코드 잔존 - line 22
- **심각도**: 높음 (자동 수정 대상)
- **위치**: `src/auth.py` line 22 (`login()` 내부 `print(result)`)
- **설명**: 인증 결과를 표준 출력으로 노출하는 디버그용 `print` 문이 남아 있습니다.
- **수정 방안**: line 22의 `print(result)`를 제거합니다(필요 시 적절한 로깅 레벨의 logger 사용).

## [중간] 중복 코드 반복 - get_user_info() / get_admin_info() (lines 37-45, 51-59)
- **심각도**: 중간 (보고만)
- **위치**: `src/auth.py` lines 37-45 (`get_user_info`), lines 51-59 (`get_admin_info`)
- **설명**: 사용자 정보 딕셔너리(`username`, `active`, `created`, `last_login`, `email`, `score` 등)를 생성하고 기본 필드를 채우는 동일한 로직이 두 함수에 걸쳐 반복되고 있습니다. (참고: 50줄 초과 함수는 없음)
- **수정 방안**: 공통 사용자 프로필 딕셔너리를 생성하는 헬퍼 함수(예: `_build_user_profile(username, role, level)`)로 추출하여 중복을 제거합니다.

## [낮음] 주석 없는 복잡한 로직 (정규표현식) - validate_email() line 28
- **심각도**: 낮음 (보고만)
- **위치**: `src/auth.py` lines 26-29 (`validate_email()`, 특히 line 28 `pattern = r'^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$'`)
- **설명**: 이메일 유효성 검증을 위한 정규표현식 패턴이 어떤 규칙과 제약을 허용하는지에 대한 설명 주석 또는 docstring이 없습니다.
- **수정 방안**: 정규표현식이 검증하는 형식(로컬 파트, 도메인 파트 허용 문자 등)을 설명하는 docstring 또는 주석을 추가합니다.

## [낮음] 주석 없는 복잡한 로직 (토큰 생성) - generate_token() lines 75-76
- **심각도**: 낮음 (보고만)
- **위치**: `src/auth.py` lines 73-76 (`generate_token()`, 특히 lines 75-76 `raw = username + SECRET_KEY + str(len(username))` / `sha256` 슬라이싱)
- **설명**: 사용자명, `SECRET_KEY`, 사용자명 길이를 결합해 SHA-256 해시의 앞 32자리를 토큰으로 사용하는 로직의 의도 및 제약 사항에 대한 설명 주석이 없습니다.
- **수정 방안**: 토큰 생성 규칙과 길이 제한(`[:32]`) 이유를 설명하는 주석 또는 docstring을 추가합니다.

## [낮음] 변수명 명확성 부족 - lines 21, 64, 75
- **심각도**: 낮음 (보고만)
- **위치**:
  - `src/auth.py` line 21: `result` (`login()` 내부)
  - `src/auth.py` line 64: `old_pw`, `new_pw` (`reset_password()` 매개변수)
  - `src/auth.py` line 75: `raw` (`generate_token()` 내부)
- **설명**: `result`, `raw`는 데이터의 의미나 역할을 직관적으로 드러내지 못하며, `old_pw`, `new_pw`는 불필요한 약어를 사용하고 있습니다.
- **수정 방안**: 각각 `is_authenticated`(또는 `is_valid`), `old_password`/`new_password`, `token_payload`(또는 `token_source`) 등 의미가 명확한 변수명으로 개선합니다.
