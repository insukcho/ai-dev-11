## 7 페이지

```markdown
src/mentors/filter.ts의 timeDiff 함수를
src/mentors/timezone.ts로 분리해줘.
filter.ts에서 다시 내보내고, 다른 파일은 바꾸지 마.
동작은 바꾸지 말고, 커밋도 하지 마.
끝나면 npm run check 결과를 보여줘.
```

## 9 페이지

```markdown
package.json의 check에 npm run typecheck를 lint 앞에 넣어줘.
CI가 검사를 단계별로 실행한다면 ci.yml에도 같은 순서로 넣어줘.
CLAUDE.md의 check 설명도 맞춰줘.
npm run check 결과를 보여주고, 통과하면 PR로 올려줘. 병합은 하지 마.
```

## 12 페이지

```markdown
배포 사이트에서 Mina를 누르면 프로필이 보여.
그런데 주소가 /mentor-app-new/mentors/Mina가 아니라
/mentors/Mina로 바뀌고, 새로고침하면 404야.
로컬에서는 정상이고 CI도 초록이야.
원인 후보를 먼저 설명해줘. 코드는 바꾸지 마.
```

```markdown
vite.config.ts의 base를 로컬에서도
/mentor-app-new/로 맞춰줘.
인수 테스트가 여는 주소도 함께 맞춰줘.
멘토를 누르고 새로고침해도 프로필이 보이는지
확인하는 테스트를 추가해줘.
라우터는 아직 고치지 마.
새 테스트만 돌려 실패(Red)를 보여줘.
```

## 14 페이지

```markdown
강의 시연용 버그를 하나 심어줘. src/mentors/filter.ts의 filterMentors에서 시간대 조건 한 줄을 아래로 바꿔줘.
(filters.timezone === null || (m.utc <= userUtc && timeDiff(m, userUtc) <= filters.timezone)),
다른 코드와 테스트는 바꾸지 말고, npm run check 결과를 보여줘.
통과하면 chore/timezone-filter 브랜치에 "시간대 필터 조건 수정"으로 커밋하고 gh CLI로 PR을 만들어줘. 병합은 하지 마.
```

## 16 페이지

```markdown
아래 운영 제보를 gh CLI로 GitHub 이슈로 등록해줘.
제보: 시간대 ±3시간으로 검색하면 Leo가 안 나와요. 뉴질랜드인데 시차는 3시간이잖아요.
본문에는 재현 조건, 기대 결과, 실제 결과만 적어줘. 원인은 추측하지 말고 "아직 모름"으로 둬.
등록하기 전에 제목과 본문을 먼저 보여주고, 코드는 바꾸지 마.
```

## 18 페이지

```markdown
src/pages/mentor-search.ts에서 filterMentors를 부르는 곳의 앞과 뒤에 콘솔 로그를 찍어줘.
앞: 기준 시간대, 적용한 필터, 멘토별 이름 · utc · 시차
뒤: 남은 인원과 이름
로그만 추가하고 동작은 바꾸지 마.
```

## 21 페이지

```markdown
이슈 #12의 수정을 PR로 올려줘.
fix/12-east-timezone 브랜치에 재현 테스트와 수정만 커밋하고, gh CLI로 PR을 만들어줘.
PR 본문에는 원인, 수정 내용, 확인 방법을 적고 마지막 줄에 Closes #12를 넣어줘.
병합은 하지 마. 내가 확인하고 할게.
```

## 22 페이지

```markdown
## 이슈와 PR
- 모든 PR에는 근거 이슈가 있어야 한다.
- 이슈가 없으면 초안을 보여주고, 허락받은 뒤 만든다.
- PR 본문에 Closes #번호를 적는다.
- 오타 같은 사소한 수정은 예외로 한다.
```
