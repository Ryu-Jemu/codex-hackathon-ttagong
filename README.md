# codex-hackathon-ttagong

> Codex 해커톤 · 동네 친절 이야기 공유 및 행정구역 인구 환산 온기지도

- **수행 시기 / 형태**: `2026.11` · Codex Community Hackathon Seoul 출품작 (2시간 30분 제한 빌드 · [라이브 시연](https://daily-warming.vercel.app/))
- **핵심 스택**: `React` · `TypeScript` · `Vite`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.png">
  <img src="docs/diagrams/architecture.png" alt="따공 공개 정적 빌드 및 로컬 Codex CLI 게시 심사 아키텍처">
</picture>

## 핵심 기능
- **주민등록 인구 환산 행정구역 온기지도**: 16개 시·도 실제 행정경계 타일 위 최근 7일 친절 이야기 포인트를 인구 10만 명당 수치로 환산·시각화 및 관심 지역 저장
- **로컬 Codex CLI 연동 게시 심사**: 새 이야기·선곡 작성 시 로컬 개발 서버(`dev/moderate.ts`)가 Codex CLI로 게시 기준 심사를 수행하고 승인 시 지역 포인트(`+1P`)·배지 반영
- **이웃 선곡 및 커스텀 LP 편집기**: 추천 사유 탐색 및 브라우저 저장소 기반 LP 색상·라벨 커스터마이징

| 홈 소식 | 행정구역 온기지도 | 이야기 상세 | 프로필·배지 |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/home.webp" width="180" alt="홈 화면"> | <img src="docs/screenshots/warmth-map.webp" width="180" alt="온기지도"> | <img src="docs/screenshots/story.webp" width="180" alt="이야기 상세"> | <img src="docs/screenshots/profile.webp" width="180" alt="프로필"> |

## 핵심 트러블슈팅 및 검증
- **인구 규모 편차로 인한 수도권 지도 색상 쏠림 해소**
  - **원인**: 단순 누적 건수 표시 시 인구 밀집 지역만 강조되어 지역 간 활동 밀도 비교가 왜곡되는 문제 확인
  - **해결**: 행정안전부 주민등록 인구통계 기준 인구 10만 명당 환산 지표를 도입하고 타일 무결성 검사(`scripts/krmap-tiles.py --check`) 추가
- **8개 병렬 에이전트 세션 통합 충돌 및 모바일 뷰포트 정합성 검증**
  - **해결**: Git worktree 격리 및 공유 메시지 보드로 계약을 고정하고, iPhone 시뮬레이터 Safari와 Vercel 정적 배포본 교차 검증으로 공개(읽기 전용)·로컬(심사 활성) 이중 모드 분리 ([트러블슈팅 기록](docs/troubleshooting.md))

## 빠른 실행
```bash
npm ci
npm test
npm run build && npm run preview
```

## 디렉터리 구조
```text
├── src/ui/         # 모바일 우선 화면 및 인터랙션 컴포넌트
├── src/core/       # 게시 심사 계약·배지 규칙·브라우저 상태 관리
├── src/regions/    # 행정경계 지도 타일 및 인구 환산 포인트 계산
├── dev/moderate.ts # 로컬 Codex CLI 심사 브리지
└── docs/           # 아키텍처·개발 분담·트러블슈팅 문서 ([MIT](LICENSE) · [출처](NOTICE.md))
```
