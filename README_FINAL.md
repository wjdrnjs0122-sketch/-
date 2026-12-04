# LIGHT BEYOND THE WALLS

Kunsthaus Bregenz · Interactive Architectural Redesign / Digital Architectural Design

**최종 실행 파일:** `index.html` (단일 HTML, 약 11MB)

## 실행

1. ZIP을 해제하거나 `index.html`을 다운로드한다.
2. Windows의 Edge 또는 Chrome에서 연다. `index.html`을 GitHub 저장소의 **최상위 폴더**에 업로드할 수도 있다.
3. GitHub 저장소에서 **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save**를 선택한다.
4. Pages 화면의 **Visit site**로 이동한다. GitHub에서 `index.html` 파일 자체를 클릭하면 실행 페이지가 아니라 소스 보기 화면이 열릴 수 있다.
5. 배포 후 PC 브라우저에서 **강력 새로고침(Ctrl + Shift + R)**을 한 다음 조작을 확인한다.

참고: 배포를 실제로 수행하거나 GitHub 저장소 설정을 변경하지는 않았다. 공식 주소를 반드시 실제 Pages 화면에서 확인해야 한다.

## 네 가지 메인 메뉴

- **EXPLORE:** 1997년 원형의 자료 기반 개략 모델 / 학생 리디자인 전환, 동일 카메라 A/B 캡처, 외부 / 평면 / 단면 / 관람 시점
- **EXPERIENCE:** 7단계 자동 관람, 이전·다음 장면, 일시정지·처음으로, WASD 자유 이동 (WebGL 지원 시), 관람 중 계단 상승에 따라 눈높이 변경
- **ENVIRONMENT:** 오전 / 따뜻한 오후 / 흐린 날 / 밤, 계절·외피 마감·차양 제어 및 표준·경량·고품질 렌더 설정
- **PROCESS:** 기록된 설계 요청을 바탕으로 정리한 여섯 단계 발전 과정과 문제·수정 이유

기존 상세 메뉴, 설계 ALT 1~3, 외피 ALT 1~3과 FINAL HYBRID, 외피 패널·장치별 표시 기능 및 SHADOW RIBBON PLAZA는 **ADVANCED SETTINGS**에서 접근할 수 있다.

## 설계 요소 보존 점검

| 항목 | 최종 HTML 구성 | 검증 수준 |
|---|---|---|
| 정방형 본관 | 약 26.57 × 26.57m / 약 30m | 소스 치수 대조 |
| 지하 2층 / 지상 4층 | 원본 `groups`와 기존 바닥판 배열 유지 | 코드 검토 |
| ALT 1~3 | 3개 기존 `VARIANTS` 객체 유지 | 대안 전환 코드 점검 |
| 복층홀 / 보이드 | 실제 슬래브 절개 모델 코드 보존 | 코드 검토 |
| 관람계단 | 2→3층 및 3→4층 U자형 계단 모델 보존 | 좌표·오브젝트 확인 |
| 전시 가벽 | 2F 11개 / 3F 11개 / 4F 7개, **총 29개** | 초기화 검사 |
| 접힌 세라믹 패널 | 3D 패널 리프 **320개** | 초기화 검사 |
| 곡면 타공 스크린 | 4개 층의 리본 스크린 | 초기화 검사 |
| 반투명 유리·스마트 차양 | 기존 재질 및 외피 제어 코드 유지 | UI·상태 변경 테스트 |
| 외부 광장 | 기존 `exteriorWorld`, 조경·휴식 시설 유지 | 코드·상태 확인 |

**중요:** 실제 건축의 모든 구조벽 위치, 마감, 기존 채광 경로를 준공 BIM으로 복원한 결과가 아니다. 구조 검증, 피난 검토 및 환경 성능 계산은 별도 과정이다.

## 관람자 모드 사용법

`EXPERIENCE → ▶ 자동 관람`을 클릭하면 외부 광장에서 기존 코어, 2층 전시 가벽, 중앙 보이드, 3층 계단, 4층 복층홀 순서의 개념 경로가 재생된다. 이전/다음 버튼으로 장면을 탐색하고 일시정지할 수 있다.

`WASD 직접 이동`은 WebGL이 가능한 브라우저에서만 사용된다. 마우스를 드래그하면 시점이 바뀌며, Shift를 누르면 이동폭이 증가한다. 가벽과 구조벽 충돌은 모델 좌표에 기반한 근사 판정이고, 계단은 모델의 개념 형상을 따라 카메라 높이를 보정한다. **정밀 NavMesh 기반 경로 탐색이나 법규 검증을 대체하지 않는다.**

WebGL 초기화에 실패하면 2D 대체 도면과 원형/리디자인 비교·평면·단면·과정 카드가 열린다. 이 경우 WASD 3D 이동은 사용할 수 없다.

## ZIP 파일 구성

- `index.html`: GitHub Pages에 올릴 최종 통합 HTML
- `README_FINAL.md`: 사용 및 배포 안내
- `QA_REPORT.md`: 실제 검증 결과, 제한사항 및 후속 검증 목록
- `PRESENTATION_NOTES.md`: PPT 7장 구성 및 시연 대본
- `screenshots/`: 실제 브라우저의 2D 대체 모드 캡처 및 평면 경로 다이어그램
- `backup/source_index_1.html`: 수정하지 않은 11MB 상세 원본 파일

**배포 시에는 최상위 `index.html`만 업로드해도 된다.** 백업과 PNG는 GitHub Pages 실행에 필수적인 리소스가 아니다.
