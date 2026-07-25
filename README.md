# ship-web-product

웹 제품을 “코드는 완성됨”에서 끝내지 않고, 실제 사용자가 쓸 수 있는 출시와 초기 운영까지 책임지게 만드는 Codex Skill입니다.

보안과 최소 사고 대응, 웹 접근성, AI slop, 기술부채, 테스트, 배포와 복구를 보되 모든 프로젝트에 같은 검사 도구를 쌓지 않습니다. 현재 제품에 실제로 존재하는 위험만 골라 직접 증거로 닫습니다.

## 핵심 구조

- 상태 흐름: `SCOPE → BUILD → RELEASE_CANDIDATE → PRODUCTION → CARE`
- 단일 기록: 프로젝트의 기존 문서 또는 `PRODUCT_HEALTH.md` 하나
- 차단 게이트: `RELEASE_CANDIDATE`, `PRODUCTION` 두 개
- 판정 상태: `PASS`, `FAIL`, 근거 있는 `N/A`, 외부 결정이 필요한 `BLOCKED`
- 조건부 검증: 인증, 영속 데이터, 결제·발송, 개인정보, 고비용 기능, 파일·UGC, AI 행동, 계약상 의무가 실제로 있을 때만 추가

테스트베드는 별도 플랫폼을 뜻하지 않습니다. 독립 릴리스 빌드, 격리된 테스트 데이터, 실제 브라우저, 외부 서비스의 공식 테스트 모드, 비파괴적인 프로덕션 스모크 중 필요한 조합만 사용합니다.

## 무엇을 언제 확인하나

| 항목 | 처음 확인 | 출시 확인 |
| --- | --- | --- |
| 기능과 상태 | 첫 실제 수직 경로 연결 시 | 핵심 시나리오와 도달 가능한 상태 |
| AI slop | 대표 화면 하나에서 디자인 방향을 한 번 승인 | placeholder, 죽은 UI, 가짜 데이터·주장, 반복 채우기 콘텐츠 |
| 접근성 | 첫 핵심 상호작용과 공통 컴포넌트 | 키보드, 포커스, 이름과 레이블 |
| 보안 | 신뢰 경계와 조건부 위험을 분류할 때 | 직접 부정 요청, 활성 경계의 사고 징후 확인 위치와 containment 경로 |
| 기술부채 | 의미 있는 기능 묶음이 끝날 때 | `RELEASE_CANDIDATE` 판정 전 |
| 운영과 복구 | 배포 구조와 외부 계정을 정할 때 | 버전, 오류 확인 위치, 이전 배포·비활성화 경로 |

## 설치

저장소를 clone한 뒤 `skills/ship-web-product` 폴더를 Codex Skill 디렉터리로 복사합니다.

```bash
git clone https://github.com/hangokudao/ship-web-product.git
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
SHIP_WEB_PRODUCT_DIR="${CODEX_HOME:-$HOME/.codex}/skills/ship-web-product"
test ! -e "$SHIP_WEB_PRODUCT_DIR" || { echo "이미 설치되어 있습니다: $SHIP_WEB_PRODUCT_DIR"; exit 1; }
cp -R ship-web-product/skills/ship-web-product "$SHIP_WEB_PRODUCT_DIR"
```

이미 같은 이름의 Skill이 설치되어 있다면 덮어쓰기 전에 기존 내용을 확인하세요. 설치 후 새 Codex 작업에서 명시적으로 호출하는 방법이 가장 확실합니다.

```text
$ship-web-product를 사용해 이 웹 제품을 범위 확정부터 검증된 프로덕션 출시와 초기 운영까지 완성해줘.
```

자연어 요청으로도 발동할 수 있습니다.

```text
이 SaaS를 제로부터 실제 사용자에게 출시하고, 배포 검증과 첫 운영 확인까지 맡아줘.
```

프로토타입, 단일 버그 수정, 부분 UI 변경, 검토만 하는 요청, 이미 검증된 절차를 그대로 실행하는 일회성 배포에는 전체 생애주기를 적용하지 않습니다.

## 프로젝트에서 생성되는 것

제품 범위, 위험, 증거, 기술부채와 운영 인계를 관리하는 동등한 기존 문서가 없다면 `assets/PRODUCT_HEALTH.template.md`를 프로젝트 관례에 맞춰 `PRODUCT_HEALTH.md`로 사용합니다. 분야별 보고서나 검증 하네스를 연쇄 생성하지 않습니다.

세부 규칙은 [`SKILL.md`](skills/ship-web-product/SKILL.md), 위험과 게이트 기준은 [`gates-and-risks.md`](skills/ship-web-product/references/gates-and-risks.md)에서 확인할 수 있습니다.

## 라이선스

[MIT License](LICENSE)
