## 11 페이지

```markdown
@spec.md US-2-3/AC-1의 경계 조건으로 액션 플랜 목 데이터를 만들어줘.
- 기준 시각은 2026-12-16(수) 21:30으로 고정한다.
- 경계 조건 하나당 목표를 하나 이상 만들고, 각 목표 옆에 맡은 경계 조건을 주석으로 단다.
- 경계의 바로 바깥도 넣는다. 시작일이 내일인 목표, 마감일이 어제인 목표.
- 필드는 { id, title, done, from, due }, 날짜는 'YYYY-MM-DD' 문자열로 쓴다.
- id는 '00001'부터 의미 없는 번호로 붙인다.
- 알림 설정 settings = { days: ['월', '수', '금'], time: '21:30' }도 함께 만든다.
- tests/fixtures/goals.ts에 저장하고, 어떤 목표가 나와야 하는지(기대값)는 적지 않는다.
- 경계 조건에 없는데 빠진 것 같은 경우는 데이터에 넣지 말고 목록으로 제안한다.
```

## 12 페이지
tests/fixtures/goals.ts

```js
export const goals = [
  { id: '00001', title: 'DDIA 3장', done: false, from: '2026-12-14', due: '2026-12-20' },
  { id: '00002', title: 'README 정리', done: false, from: '2026-12-10', due: '2026-12-16' },
  { id: '00003', title: '회고 발표', done: true, from: '2026-12-14', due: '2026-12-18' },
  { id: '00004', title: '알고리즘 3문제', done: false, from: '2026-12-17', due: '2026-12-23' },
  { id: '00005', title: '이력서 갱신', done: true, from: '2026-12-08', due: '2026-12-16' },
  { id: '00006', title: '리뷰 질문', done: false, from: '2026-12-16', due: '2026-12-19' },
  { id: '00007', title: '블로그 초안', done: false, from: '2026-12-09', due: '2026-12-15' }
];
export const settings = { days: ['월', '수', '금'], time: '21:30' };
```

## 13 페이지
```markdown
@spec.md US-2-3/AC-1의 경계 조건으로 isNotifyDay, isNotifyTime, isActiveOn 단위 테스트를 먼저 작성해줘.
- 기대값은 spec.md의 경계 조건과 목 데이터로만 정한다.
- 목 데이터는 tests/fixtures/goals.ts의 goals, settings를 재사용한다.
- 각 테스트 위에 근거가 된 경계 조건을 주석으로 남긴다.
- 함수는 false를 돌려주는 껍데기만 만들고, 구현은 하지 않는다.
- npm test를 돌려 결과를 보여주고 멈춘다.
```

## 18 페이지
### 1. 경계 조건 제안
```markdown
@spec.md US-2-3의 AC를 읽고 buildReminder의 경계 조건을 제안해줘.
- 조건마다 입력과 기대값을 한 줄로 적는다.
- spec.md로 정할 수 없는 것은 추측하지 말고 질문으로 남긴다.
- 테스트와 구현은 아직 만들지 않는다.
```

### 2. 테스트와 껍데기
```markdown
@spec.md US-2-3의 경계 조건으로 buildReminder 단위 테스트를 작성해줘.
- 목 데이터는 tests/fixtures/goals.ts를 재사용한다.
- 함수는 false를 돌려주는 껍데기만 만들고, 구현은 하지 않는다.
- npm test를 돌려 결과를 보여주고 멈춘다.
```

### 3. 구현
```markdown
/goal buildReminder 테스트와 기존 테스트가 모두 통과한다.
- 테스트 파일은 수정하지 않는다.
- 이미 있는 조건 함수를 조립해서 구현한다.
- 끝나면 실행한 명령과 출력을 보여준다.
```
