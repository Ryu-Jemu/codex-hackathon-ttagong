# codex-hackathon-ttagong

- **한 줄 요약**: Codex 해커톤 따공 오픈소스 정제판 · 병렬 에이전트 격리 통합·타일 검증 CI 및 로컬 Codex 심사 패키지
- **수행 시기 / 형태**: `2026.11` · Codex Community Hackathon Seoul 개인 출품작 오픈소스 정제 대표 패키지 (현장 제출 동결 스냅샷: [`codex-community-hackathon`](https://github.com/Ryu-Jemu/codex-community-hackathon))
- **핵심 스택**: `React` · `TypeScript` · `Vite`

## 서비스 시연 및 실행 화면

| 홈 친절 소식 피드 | 16개 권역 인구 환산 온기지도 | 내 이야기 · 활동 배지 프로필 | 커스텀 LP 레코드 편집기 |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/home.webp" width="175" alt="따공 홈 화면" /> | <img src="docs/screenshots/warmth-map.webp" width="175" alt="16개 권역 온기지도" /> | <img src="docs/screenshots/profile.webp" width="175" alt="활동 프로필 및 배지" /> | <img src="docs/screenshots/vinyl-editor.webp" width="175" alt="커스텀 LP 편집기" /> |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg" />
  <img src="docs/diagrams/architecture.svg" alt="따공 공개 정적 모드 및 로컬 Codex 심사 분리 아키텍처" width="820" />
</picture>

## 내 역할 및 수행 작업
- **역할**: 개인 단독 기획·설계·프론트엔드/로컬 심사 미들웨어 개발 및 오픈소스 배포 정제 전 과정 수행
- **수행 작업**
  - **8개 병렬 Codex 에이전트 오케스트레이션**: 지도·피드·LP 편집기·심사 브리지·테스트 작업을 `git worktree` 독립 브랜치로 분리 조율하고 타입·단위 테스트 통과본 병합
  - **16개 광역 권역 SVG 타일·인구 환산 검증기(`scripts/krmap-tiles.py`)**: 행안부 주민등록 인구통계 매핑 및 SVG 경계·타일 코드 일치 자동 검증 CI 구성
  - **로컬 Codex CLI 서브프로세스 심사 브리지(`dev/moderate.ts`) 및 오픈소스 위생 정제**: 정적 빌드 번들과 로컬 CLI 미들웨어를 물리 분리하고 제3자 미확인 에셋을 자체 서비스 아이콘·MIT 라이선스로 패키징

## 핵심 기능
- **인구 10만 명당 환산 온기지도**: 16개 광역 권역 행정경계 SVG 데이터셋 위에서 최근 7일 친절 포인트를 주민등록 인구 10만 명당 수치로 환산해 지역 편향 없는 농도 시각화 제공
- **정적 시연 · 로컬 Codex 심사 이중 실행 모드**: 정적 배포(`dist/`)에서는 읽기 전용 이야기와 브라우저 저장형 LP 커스텀을 제공하고, 로컬 개발 서버에서는 Codex CLI 실시간 게시 심사·배지 적립 지원

## 문제 해결 과정 및 성과
- **병렬 에이전트 수정 충돌, 지도 타일 정합성 및 로컬 CLI 노출 위험 해결**
  - **문제 및 원인**: 단시간 해커톤 빌드에서 다중 에이전트 동시 파일 수정 시 병합 충돌이 발생하고, 정적 배포 번들에 로컬 CLI 호출 경로가 섞이거나 권역 코드·인구 매핑이 어긋날 위험 확인
  - **해결 과정**: `git worktree` 브랜치 격리 통합, `scripts/krmap-tiles.py --check` 자동 무결성 검사 및 `dev/moderate.ts` 개발 서버 전용 격리(입력 길이·타임아웃·파싱 폴백 경계 포함) 적용
  - **검증 및 성과**: `npm run check`·`npm test`·`npm run build`·타일 무결성 검사 전량 통과 및 클론 즉시 재현 가능한 MIT 오픈소스 패키지 완성 ([개발 기록](docs/development.md))

## 빠른 실행
```bash
npm ci
npm run check && npm test && npm run build
python3 scripts/krmap-tiles.py --check
```

## 디렉터리 구조
```text
├── src/             # 홈 · 16개 권역 온기지도 · 프로필 배지 · LP 선곡 UI 및 도메인 상태
├── dev/moderate.ts  # 로컬 개발 서버 전용 Codex CLI 서브프로세스 심사 미들웨어
├── scripts/         # 16개 광역 권역 SVG 경계·타일 및 인구 환산 무결성 검증 스크립트
└── docs/            # 다크/라이트 아키텍처 SVG · 개발 기록 · 모바일 실행 화면 캡처
```
