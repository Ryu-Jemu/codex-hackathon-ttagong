# codex-hackathon-ttagong

- **한 줄 요약**: Codex 해커톤 따공 오픈소스 정제판 · 병렬 에이전트 격리 통합·타일 검증 CI 및 로컬 Codex 심사 패키지
- **수행 시기 / 형태**: `2026.11` · Codex Community Hackathon Seoul 개인 출품작 오픈소스 정제 대표 패키지
- **연계 스냅샷**: 2시간 30분 해커톤 현장 제출 동결 스냅샷은 [`codex-community-hackathon`](https://github.com/Ryu-Jemu/codex-community-hackathon)에 별도 보존
- **핵심 스택**: `React` · `TypeScript` · `Vite`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/out/architecture-dark.svg" />
  <img src="docs/diagrams/out/architecture-light.svg" alt="따공 공개 정적 모드 및 로컬 Codex 심사 분리 아키텍처" width="820" />
</picture>

## 핵심 기능
- **16개 광역 권역 인구 환산 온기지도**: 행안부 주민등록 인구통계 매핑 기준 16개 광역 권역 행정경계 SVG 타일 데이터셋 위에서 최근 7일 친절 포인트를 인구 10만 명당 수치로 환산 시각화
- **정적 배포 · 로컬 CLI 심사 이중 격리 아키텍처**: 정적 번들(`dist/`)은 읽기 전용 이야기와 브라우저 저장형 LP 편집기만 포함하고, 게시 적합성 심사는 로컬 개발 서버(`dev/moderate.ts`)의 Codex CLI 서브프로세스로 분리
- **오픈소스 라이선스·에셋 위생 정제 및 자동 검증**: 제3자 미확인 이미지·개인 식별 이력을 자체 아이콘으로 교체하고 MIT 라이선스·다크/라이트 아키텍처 SVG·타일 정합성 검증 스크립트 패키징

## 핵심 트러블슈팅 및 검증
- **병렬 Codex 에이전트 파일 충돌, 타일 매핑 불일치 및 로컬 CLI 실행 격리**
  - **원인**: 8개 병렬 Codex 에이전트 동시 수정 충돌, SVG 타일·인구 코드 매핑 오차 가능성 및 정적 빌드 내 로컬 CLI 노출·비신뢰 입력 전달 위험 확인
  - **해결**: 에이전트별 `git worktree` 독립 브랜치 격리 개발 후 타입·단위 테스트 통과본만 병합, `scripts/krmap-tiles.py --check`로 16개 권역 코드·인구·타일 무결성 자동 검증, `dev/moderate.ts`를 개발 서버 전용으로 격리하고 입력 길이·타임아웃·파싱 실패 폴백 경계 적용 ([개발 기록](docs/development.md))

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
└── docs/            # 다크/라이트 아키텍처 SVG 도식 · 개발 기록 · 화면 캡처
```
