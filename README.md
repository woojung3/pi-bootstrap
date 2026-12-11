# pi-bootstrap

개인용 **pi 환경 복원과 검색·콘텐츠 처리 확장**을 관리합니다.
모델 설정과 설치 방법의 원본이며, 장비별 서비스나 비밀정보는 관리하지 않습니다.

## 설치 구성

| 구분 | 항목 |
|---|---|
| 자체 스킬 | `phone-notify` — 명시적으로 요청한 텍스트를 호스트의 ntfy 도구로 전송 |
| 선택 확장 | `pi-google-data-store-search` — 기본 비활성화, 필요할 때 명시적으로 로드 |
| 자체 확장 | [`process_content`](extensions/process-content/README.md) — Codemode용 격리 콘텐츠 처리 |
| 기본 도구 | Codemode 활성화 — 기존 도구 선택 보존 |
| 외부 패키지 | `@narumitw/pi-statusline`, `@narumitw/pi-usage` |
| 시작 모델·thinking | `config/pi-defaults.json` — `openai-codex/gpt-6.3-astra`, `high` |
| 모델 설정 | `config/models.json` — LiteLLM 모델 catalog, API 키는 환경변수 참조 |

Herdr 연동 확장은 Herdr가 관리합니다. `find-skills`·`herdr` 스킬도 이 저장소의
배포 대상이 아닙니다. 프롬프트·테마는 별도로 번들하지 않습니다.

## 빠른 시작

[pi 설치](docs/pi-install.md)를 마친 후 실행합니다.

```sh
git clone https://github.com/woojung3/pi-bootstrap.git
cd pi-bootstrap
./scripts/bootstrap.sh
pi list
```

bootstrap은 설정을 검증한 뒤 버전이 고정된 Git 패키지와 외부 패키지를 설치합니다.
패키지 설치가 모두 성공하면 **기존 모델 catalog를 백업하고 교체**합니다. 프로젝트 `.envrc`를 만들거나
비밀값을 저장하지 않습니다. Codemode 기본 활성화와 기존 패키지의 Google Data Store 검색
비활성화도 적용합니다. 검색 확장 코드는 보존하며 [명시적 사용법](extensions/google-data-store-search/README.md#설치)을 따릅니다.
콘텐츠 처리의 입력·모델·제한은 [process_content](extensions/process-content/README.md)를 참고하세요.

확장만 설치하려면:

```sh
pi install git:github.com/woojung3/pi-bootstrap@v0.7.2
```

## 폰으로 보내기

`skills/phone-notify/SKILL.md`는 “이 명령 폰으로 보내줘” 요청을 처리합니다.
`/skill:phone-notify`로 직접 호출할 수도 있습니다. 로컬 전송 도구·설정이 있으면 직접 실행하고,
없으면 `jwlee@minipc`에 SSH로 연결해 stdin으로 내용을 전달합니다.
SSH 이름 해석·인증·접근 권한은 사용자가 설정하며, ntfy 인증정보는 minipc에만 둡니다.
명시적으로 `report` 채널을 선택하며 전송 도구의 기존 기본값은 바꾸지 않습니다.
자동 완료 알림과는 별개이며, 전송 실패 시 다른 경로·토픽으로 재시도하지 않습니다.
호스트의 report 설정·ACL·폰 구독은 dotfiles 운영 절차로 별도 준비해야 합니다.
본문은 4096 UTF-8바이트 초과 시 `message.txt`로 첨부합니다. `--attach`는 원본 바이트를
보존하며 SSH stdin 첨부 이름은 `attachment.bin`입니다. 첨부 보관 설정은 24시간입니다.
인라인 본문은 양끝 줄바꿈을 제외하고 내부 들여쓰기와 literal `\\n`을 보존합니다.
비밀정보는 보내지 않습니다.

스킬은 루트 패키지에 포함됩니다. 설치·업데이트 후 `/reload`하거나 새 Pi를 시작합니다.

## 문서

- [설치·업데이트](docs/pi-install.md)
- [모델·환경 설정](docs/pi-config.md)
- [패키지 개발·배포](docs/pi-packages.md)
- [검색 인증·소스 설정](extensions/google-data-store-search/README.md)

## 검증

```sh
npm ci --ignore-scripts --omit=peer
npm test
npm run test:pi
```

`npm test`는 설치·콘텐츠 처리·선택적 검색 로직을 검증합니다. `test:pi`는 실제 pi를 격리 실행해
도구 등록과 오류 처리를 확인하며 외부 API를 호출하지 않습니다. 실제 모델을 사용하는
선택적 검증은 [개발·배포 문서](docs/pi-packages.md)를 참고하세요.

확장은 `extensions/<이름>/`에 독립적으로 추가하고, 루트 manifest와 lockfile을
공유합니다. 설치할 외부 패키지의 원본은 `config/packages.json`입니다.

비밀키, OAuth 인증 파일, 실제 회사 Data Store 식별자와 webhook은 Git에 넣지
않습니다. 비밀 주입은 장비의 secret loader나 별도 인증 도구가 담당합니다.
