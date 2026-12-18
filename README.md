# codex-hackathon-ttagong

> Codex 해커톤 따공 오픈소스 정제판 · 아키텍처 도식·타일 검증 CI 및 로컬 Codex 심사 패키지

- **수행 시기 / 형태**: `2026.11` · Codex Community Hackathon Seoul 개인 출품작의 MIT 오픈소스 정제 패키지판 (8개 병렬 Codex 에이전트 세션 오케스트레이션 · [해커톤 현장 제출본 `codex-community-hackathon`](https://github.com/Ryu-Jemu/codex-community-hackathon))
- **핵심 스택**: `React` · `TypeScript` · `Vite`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/out/architecture-dark.svg" />
  <img src="docs/diagrams/out/architecture-light.svg" alt="따공 공개 정적 모드 및 로컬 Codex 심사 분리 아키텍처" width="820" />
</picture>

## 핵심 기능
- **행정구역 인구 환산 온기지도**: 16개 시·도 실제 행정경계 기반 최근 7일 친절 포인트를 주민등록 인구 10만 명당 수치로 환산해 개나리색 농도로 시각화
- **공개 정적 시연 · 로컬 Codex 심사 이중 모드**: 정적 빌드에서는 읽기 전용 이야기·브라우저 저장형 LP 편집기를 제공하고, 로컬 개발 서버(`dev/moderate.ts`)에서는 Codex CLI 서브프로세스 기반 게시 심사·배지 적립 실행
- **오픈소스 배포 정제 및 자동 검증**: 제3자 미확인 이미지·개인 식별 이력을 자체 아이콘으로 정제하고 MIT 라이선스·아키텍처 SVG 다이어그램·타일 무결성 검증 스크립트 패키징

## 핵심 트러블슈팅 및 검증
- **인구 규모 편차에 따른 수도권 쏠림 및 지도 타일 정합성 검증**
  - **원인**: 단순 게시 건수 합산 시 수도권만 과도하게 표시되어 지역별 실제 참여 밀도 비교가 왜곡되는 문제 발생
  - **해결**: 행안부 주민등록 인구통계 기준 인구 10만 명당 환산 지표를 도입하고 `python3 scripts/krmap-tiles.py --check`로 16개 시·도 경계·타일 코드 무결성 자동 검증
- **병렬 에이전트 세션 간 파일 충돌 및 로컬 CLI 실행 경계 격리**
  - **해결**: 8개 병렬 에이전트 작업을 `git worktree` 독립 브랜치로 격리해 타입·단위 테스트 통과 후 병합하고, Codex CLI 호출을 로컬 개발 서버 미들웨어로 한정해 정적 배포 번들에서 원천 분리 ([개발 기록](docs/development.md))

## 빠른 실행
```bash
npm ci
npm run check && npm test && npm run build
python3 scripts/krmap-tiles.py --check
```

## 디렉터리 구조
```text
├── src/             # 홈·행정구역 온기지도·프로필 배지·LP 선곡 UI 및 도메인 로직
├── dev/             # 로컬 개발 서버용 Codex CLI 게시 심사 미들웨어
├── scripts/         # 행정경계·타일 데이터 및 인구 환산 무결성 검증 스크립트
└── docs/            # 다크/라이트 아키텍처 SVG 도식 · 개발 기록 · 화면 캡처
```
