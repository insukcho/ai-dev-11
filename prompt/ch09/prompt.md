## 15 페이지

```makrdown
ESLint를 설정하고, package.json에 lint와 check를 추가해줘.
- check는 check:ac → lint → test 순서로 실행
- 검사 대상은 src/와 tests/
- 오류가 나오면 규칙을 끄지 말고 코드를 고치기
끝나면 npm run typecheck와 npm run check 결과를 보여줘.
```

## 16 페이지

```markdown
US 2-4 성장 회고의 intent.md, spec.md, plan.md를 써줘.
- 근거: userstory.md, wireframes/ 두 장, intent/_template
- 서버가 없으니 멘토에게 가는 알림은 범위 밖으로 두기
- plan.md의 첫 태스크는 인수 테스트 작성
문서까지만 쓰고 멈춰.ICATION]에 남기기
spec.md까지만 쓰고 멈춰.
```

```markdown
문서 확인했어. 커밋하고, plan.md대로 끝까지 구현해줘.
- 첫 태스크: tests/e2e/US-2-4.spec.ts만 쓰고 실패(Red) 확인 후 커밋
- AC마다 test 하나, 위에 // AC: US-2-4/AC-k 주석
- 나머지: 태스크 하나마다 typecheck와 lint 통과 후 커밋 하나
- 테스트 기대값과 린트 규칙은 바꾸지 말고 코드를 고치기
- push는 하지 마
끝나면 npm run check, npm run build 결과와 커밋 목록을 보여줘.
```

## 22 페이지

```markdown
GitHub Actions로 CI 워크플로를 만들어줘.
- 파일: .github/workflows/ci.yml
- PR과 main push 때 실행
- 로컬과 같은 순서로 (Playwright 브라우저 설치 포함)
- 통과하면 main에서만 GitHub Pages로 배포 (dist)
- vite.config.ts의 base는 빌드할 때만 /저장소이름/ 으로 (dev는 / 유지)
- .gitignore에 dist/ 추가
끝나면 만들거나 바꾼 파일만 알려줘. push는 하지 마.
```

