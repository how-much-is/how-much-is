# 얼마남았조 (how-much-is)

> 수입과 지출을 캘린더와 차트로 한눈에 보는 가계부 웹 서비스

KB IT's Your Life 7기 미니 프로젝트로 5인 팀이 함께 만든 Vue 3 기반 가계부입니다.
날짜별 거래를 캘린더에 표시하고, 월간·카테고리별 통계를 차트로 보여줍니다.

- **개발 기간:** 2026.04.08 ~ 2026.04.13
- **팀 구성:** 5명 (프론트엔드)

<br>

## 주요 화면

### 홈: 캘린더와 일별 거래 내역
![홈 화면](docs/images/home.png)

- 거래가 있는 날짜에 점으로 표시 (지출: 빨강, 수입: 파랑), 마우스를 올리면 거래명과 금액 표시
- 날짜를 누르면 그날의 거래 내역을 보여주고, ✕ 버튼으로 바로 삭제
- 오늘 지출, 이번 주 수입·지출 요약 카드
- 오른쪽 아래 `+` 버튼으로 거래 추가 (지출/수입 선택, 자주 쓰는 항목 빠른 입력)

### 월간 리포트: 주차별 수입·지출
![월간 리포트](docs/images/monthly.png)

- 한 달을 주차로 나눠 수입과 지출을 막대 차트로 비교
- 한 달 수입·지출 합계와 평균 소비액

### 카테고리: 카테고리별 지출 비율
![카테고리](docs/images/category.png)

- 월을 넘기며 카테고리별 지출 비율을 원형 차트로 확인
- 카테고리마다 금액과 비율을 막대로 표시

### 거래 내역: 전체 거래 관리
![거래 내역](docs/images/transaction.png)

- 전체 거래를 표로 보고 카테고리별로 필터링
- 거래 수정·삭제, 페이지네이션

이 밖에 로그인·회원가입, 사용자 정보 수정(설정) 화면이 있습니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Framework | Vue 3 (Composition API, `<script setup>`) |
| 상태 관리 | Pinia |
| 라우팅 | Vue Router |
| HTTP 통신 | Axios |
| 차트 · 캘린더 | Chart.js, v-calendar |
| Mock API 서버 | json-server |
| 빌드 도구 | Vite |
| 협업 | Git, GitHub (기능별 브랜치 + Pull Request) |

<br>

## 실행 방법

Node.js 20.19 이상이 필요합니다.

```bash
# 1. 클론
git clone https://github.com/how-much-is/how-much-is.git
cd how-much-is/how-much-is

# 2. 의존성 설치
npm install

# 3. Mock API 서버 실행 (http://localhost:3000)
npx json-server@0.17.4 --watch db.json --port 3000

# 4. 새 터미널에서 개발 서버 실행 (http://localhost:5173)
npm run dev
```

처음 접속하면 로그인 화면이 나옵니다. **회원가입**으로 계정을 만든 뒤 로그인하면 홈 화면으로 이동합니다.
샘플 거래 데이터는 2026년 2월 ~ 5월에 들어 있으니, 캘린더나 카테고리 화면에서 해당 월로 이동해 확인하세요.

<br>

## 프로젝트 구조

```
how-much-is/
├── db.json                  # json-server 데이터 (users, transactions, categories ...)
└── src/
    ├── api/                 # Axios API 모듈
    │   ├── axios.js         # 공통 Axios 인스턴스
    │   ├── CalendarDetail.js# 거래·카테고리 조회 / 등록 / 삭제
    │   └── monthlyList.js   # 월별 거래 조회, 주차 계산·주간 합계
    ├── components/
    │   ├── home/            # 캘린더, 일별 거래 내역, 요약 카드
    │   ├── monthly/         # 주차별 차트, 월 수입·지출, 거래 목록
    │   ├── pie/             # 카테고리 원형 차트, 카테고리 요약
    │   ├── login/           # 로그인, 회원가입 폼
    │   ├── Header.vue
    │   ├── ModalFrame.vue
    │   └── TransactionEditForm.vue
    ├── pages/               # Home, Monthly, Category, Transaction, Settings
    ├── router/              # 라우트 정의, 로그인 확인
    └── stores/              # Pinia (로그인 상태, 선택한 월)
```

<br>

## 팀원 및 역할

| 팀원 | 주요 담당 |
|---|---|
| [@Eun-T](https://github.com/Eun-T) | 월간 리포트(주차별 수입·지출 차트), 거래 내역 화면, 월 선택 스토어, 공통 API |
| [@hyobin13](https://github.com/hyobin13) | 로그인·회원가입, 헤더 및 전체 UI 스타일 |
| [@sjk911](https://github.com/sjk911) | 카테고리별 지출 통계(원형 차트), 설정 화면, 거래 수정 모달 |
| [@jdj355](https://github.com/jdj355) | 홈 화면: 캘린더 거래 표시, 일별 거래 내역, 거래 등록·삭제 API 연동, 월 수입·지출 계산 |
| [@ehdgk6763-sudo](https://github.com/ehdgk6763-sudo) | 초기 화면 시안 |

<br>

## License

[MIT](LICENSE)
