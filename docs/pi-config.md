# 모델·환경 설정

## 모델 catalog

원본은 `config/models.json`입니다. LiteLLM을 `openai-completions` 호환 provider로
등록하고 API 키는 `$LITELLM_API_KEY`를 참조합니다. 실제 키를 JSON에 넣지 않습니다.

```sh
python3 scripts/verify-models.py
./scripts/install-pi-config.sh
pi --list-models
```

installer는 catalog를 검증한 뒤 `~/.pi/agent/models.json`을 0600 권한으로 원자적으로
교체합니다. 내용이 바뀌면 기존 파일을 설정 디렉터리의 `backups/`에 보관하며, 같으면
백업을 늘리지 않습니다. `PI_CODING_AGENT_DIR`로 대상 경로를 지정할 수 있습니다.
사용자 설정의 기본 provider/model은 변경하지 않습니다.

### Claude 모델

`sonnet`과 `haiku`는 각각 `claude-sonnet-5-5`, `claude-haiku-5-5`와 같은
metadata를 사용합니다. 두 모델 모두 context 1M, output 128K, text·image 입력을
지원합니다. 가격은 Gateway의 보수적 단가를 따릅니다. 모델별 설정은
`config/models.json`, Gateway 계약은
`../internal-ai-platform/services/ai-gateway/docs/litellm-compatibility/`에서 확인합니다.

- Sonnet 5.5는 thinking off를 지원하지 않습니다. `between_tools`는 off와 다르며
  Pi에서 별도로 제공하지 않습니다.
- 두 모델의 minimal은 low effort로 처리합니다.
- Haiku의 off는 effort 생략이며, 실제 thinking 비활성화를 보장하지 않습니다.

제한된 Gateway 합성 native tool-result/cache 실패만으로 Sonnet을 catalog에서
제거하지 않습니다. 실제 Pi 소비자 검증과 Gateway 잔여 검증을 구분합니다.

### 선택 모델

`gemini-4-argon`과 `deepseek-v4.1-flash`(Preview)는 기본 모델을 바꾸지 않는
선택 모델입니다. 두 모델 모두 text·image 입력, context·최대 출력 1,048,576을
선언하며 Pi는 low/medium/high effort를 사용합니다. Off는 노출하지 않고 minimal은
low로 매핑합니다. 이는 provider의 thinking 완전 비활성화를 보장하지 않습니다.
Argon 가격은 사후 promotional credit을 뺀 정상 global 단가이고 DeepSeek 가격은
Google managed endpoint 기준입니다. Cache write 별도 단가 0은 implicit caching이
무료 입력이라는 뜻이 아닙니다. Grok과 퇴역 모델은 제공하지 않습니다.

Catalog 검증과 짧은 실제 Pi smoke는 Gateway의 장문 continuation, cache·비용
정합성을 보장하지 않습니다. 해당 잔여 검증은 Gateway compatibility register에서
별도로 관리합니다.

## 시작 모델과 기본 도구

Pi의 시작 모델 원본은 `config/pi-defaults.json`이며 `openai-codex/gpt-6.2-astra`를 사용합니다.
bootstrap과 `scripts/install-pi-tools.py`가 `settings.json`의 `defaultProvider`·`defaultModel`을
이 값으로 갱신합니다. thinking 수준·인증·다른 사용자 설정은 보존합니다.
Pi 기본 제공 모델 catalog를 사용하며 LiteLLM catalog에 복제하지 않습니다.
새 세션의 기본값이며 재개한 세션의 모델·프로젝트/CLI 재정의는 별개입니다.
자동화 앱·Swarm·`process_content`의 모델 선택은 바꾸지 않습니다.

bootstrap은 Pi 내장 Codemode를 기본 활성화합니다. 도구 결과를 코드로 필터링·집계한 뒤
필요한 출력만 모델에 전달할 수 있습니다. 별도 패키지 설치는 필요하지 않습니다.
기존 `defaultTools` 선택과 나머지 사용자 설정은 보존합니다.
Google Data Store 검색은 기본 비활성화입니다. 루트 manifest에서 검색 확장을 제외하고,
installer는 기존 pi-bootstrap Git 패키지에도 검색 진입점 제외 필터를 병합합니다.
`process_content`·Skill·다른 패키지는 유지합니다. 사용자가 별도 경로로 명시적으로
로드한 검색 확장은 자동 제거하지 않습니다.

```sh
python3 scripts/install-pi-tools.py
```

위 명령은 시작 모델과 도구 기본값을 적용하고, 대화형 Pi의 일시적 오류 재시도를 활성화해 최대 5회로 설정합니다. 기존 재시도 간격과 provider 설정은 보존합니다. 변경 전 `settings.json`을 `backups/`에 0600으로
백업하고 원자적으로 갱신하며, 재실행 시 변경이 없으면 백업을 만들지 않습니다.
`PI_CODING_AGENT_DIR`로 대상을 지정할 수 있습니다. 명시적으로 비활성화한
`builtin:codemode`나 심볼릭 링크 설정 파일은 자동으로 덮어쓰지 않습니다.
활성 세션에서는 `/reload`하거나 Pi를 새로 시작합니다.
CLI의 `--no-tools`, `--tools`, `--no-extensions` 등 실행별 선택은 별도로 확인합니다.
Codemode 활성화만으로 모델을 호출하거나 조회·전송 작업을 실행하지 않습니다.

## 비밀 주입

`LITELLM_API_KEY`는 장비의 secret loader에서 제공합니다. Firebat에서는 장비
설정 저장소가 SOPS + age와 `.envrc` 참조를 관리하므로 여기서 다시 만들지 않습니다.

다른 장비에서 direnv가 필요하면 `envrc.example`을 검토해 선택적으로 사용합니다.
부모 환경을 불러오고 이미 주입된 키를 참조할 뿐, 키를 직접 입력하는 파일이 아닙니다.

```sh
cp envrc.example .envrc
# 내용을 검토한 뒤:
direnv allow
```

bootstrap은 `.envrc`를 자동 생성하거나 승인하지 않습니다. 환경변수의 실제 값을
화면·로그·LLM 대화에 출력하지 마세요. 파일에 키가 없어도 같은 계정에서 실행되는
프로세스는 로드된 환경변수에 접근할 수 있습니다.

## 확장과 스킬

| 항목 | 관리 위치 |
|---|---|
| `process_content` | 이 저장소의 Git 패키지 |
| Google Data Store 검색 확장 | 소스 보존·기본 비활성화; 필요할 때 명시적으로 로드 |
| statusline·usage | pi의 외부 npm 패키지 |
| Herdr 상태 연동 | Herdr가 설치·관리하는 확장 |
| find-skills·herdr 스킬 | 사용자 skill 디렉터리, 이 저장소 밖 |

`pi list`는 등록된 패키지를 보여줍니다. 리소스별 활성화는 `pi config`에서 확인할 수
있습니다. package 밖의 사용자 확장·스킬도 별도로 로드될 수 있습니다.

검색 도구의 Google 인증과 source catalog는
[검색 설정](../extensions/google-data-store-search/README.md)에서 관리합니다.
pi의 로그인 정보, 사용자 설정, 대화 기록은 이 저장소에 복제하지 않습니다.
