# LIGHT BEYOND THE WALLS — FINAL INTERACTIVE WEBSITE

본 패키지는 Kunsthaus Bregenz를 소재로 한 디지털건축설계 Vibe Coding 결과물입니다.

## 실행
1. `index.html`만 내려받아 Edge 또는 Chrome에서 열어보세요. 이 페이지는 Three.js 코드를 HTML 안에 포함해 외부 CDN에 의존하지 않습니다.
2. 페이지 왼쪽에서 모델을 보며 우측의 네 가지 메뉴를 사용합니다.
3. `EXPLORE`에서 ORIGINAL / REDESIGN / A/B를 선택합니다.
4. `EXPERIENCE`에서 관람 경로 탐색, 자동 재생, WASD(개념 동선)를 확인합니다.
5. `ENVIRONMENT`에서 시간·계절·날씨를 바꿉니다.
6. `PROCESS`에서 실제 작업의 프롬프트 요청 요약 및 수정 이유를 확인합니다.

## 특성 및 정확도
- 본관 26.57 × 26.57m, 약 30m 규모 기준.
- 전시 가벽 29개 배치 데이터를 이전 상세 버전에서 다시 반영.
- 복층 전시홀, 중간 보이드, 관람계단, 접힌 세라믹 외피, 곡선형 타공 스크린, 반투명 유리, 광장 계획을 유지.
- ORIGINAL은 원형 도면의 정확한 준공 BIM이 아니라 **교육용 개략 복원**입니다.
- 낮은 각도의 태양광은 오스트리아 브레겐츠 좌표 기반의 근사식입니다. 모델 북향은 미검증.
- 루버·에너지 제어는 개념적 시각화이며 물리 시뮬레이션 결과가 아닙니다.
- 계단·보이드 구조, 법규, 피난, 바닥판 절개의 안전성은 별도 검토가 필요합니다.

## 브라우저 검증
- 본 환경에서는 WebGL 컨텍스트 생성이 차단되어 **Canvas 2D 대체 모드**의 네 메뉴 및 버튼 동작, 페이지 스크린샷, JS 구문을 확인했습니다.
- GPU WebGL 모드의 실시간 재질과 그림자 품질은 검증하지 못했습니다.
- 로컬 file:// URL은 테스트 환경 정책으로 차단됐으므로 사용자의 PC에서 직접 열기 및 GitHub Pages 배포 후 별도 재검증이 필요합니다.

## 출처 및 작성 방식
- 원설계 Peter Zumthor, Kunsthaus Bregenz (1997).
- 건물 관련 기초 정보 출처: https://www.kunsthaus-bregenz.at/en/architecture/facts-and-figures
- 교육자료: 국립창원대학교 이세진 교수 「AI의 사용과 적용」, 실습 및 과제 안내 부분.
- AI 지원: ChatGPT. 최종 형상, 수치 및 시뮬레이션 결과의 현실 검증은 설계자의 책임입니다.

## GitHub Pages
공개 저장소에 `index.html`을 최상위 경로로 올리고 Settings → Pages → Deploy from a branch → main / (root) → Save를 선택합니다. GitHub URL은 아직 생성하지 않았습니다.

## ZIP 안의 구성
- `index.html` 웹 프로그램
- `KUB_Final_*.png` 페이지 캡처 및 비교 다이어그램
- `PRESENTATION_NOTES.md` 발표 순서 및 7장 구성 메모
- `QA_REPORT.md` 테스트 결과 및 한계
- `archive/KUB_Advanced_Original_Backup.html` 이전 상세 모델 보존본 (실행 검증 미완료)
