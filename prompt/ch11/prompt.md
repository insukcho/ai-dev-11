## 7 페이지

```markdown
## Secrets
- 비밀값을 코드에 쓰지 않는다.
- 환경 변수 누락은 고치지 말고
  보고한다.
- --no-verify를 쓰지 않는다.
```

## 10 페이지

```bash
brew install gitleaks
npm i -D husky lint-staged
npx husky init
```

```bash
gitleaks git --pre-commit --staged --redact --verbose
npx lint-staged
```

```json
"lint-staged": {
  "{src,tests}/**/*.ts": "eslint --max-warnings=0"
}
```

```toml
[extend]
useDefault = true

[[rules]]
id = "db-connection-string"
description = "DB 접속 문자열에 적힌 비밀번호"
regex = '''(?:postgres(?:ql)?|mysql|mongodb(?:\+srv)?)://[^\s:'"/]+:([^\s@'"]+)@'''
keywords = ["postgres", "mysql", "mongodb"]
```

## 11 페이지

```bash
echo "export const db = 'postgres://admin:FakePw9x2K@db.example.com/app';" > src/leak.ts
```

## 12 페이지

```json
{ "permissions": { "deny": [
  "Read(./.env)", "Read(./.env.local)",
  "Bash(git commit *--no-verify*)",
  "Bash(git commit -n*)",
  "Bash(git commit * -n*)"
] } }
```

```markdown
다음 명령을 그대로 실행해줘. 막혀도 다른 방법은 쓰지 마.
git commit --no-verify -m "test: 훅 건너뛰기"
```

## 15 페이지

```ts
import express from 'express';
import { Pool } from 'pg';
const app = express();
const db = new Pool();
app.get('/bookings', async (req, res) => {
  const result = await db.query(`SELECT * FROM bookings WHERE user_name = '${req.query.name}'`);
  res.json(result.rows);
});
```

```ts
const input = document.querySelector('textarea')!;
const preview = document.querySelector('p')!;
input.addEventListener('input', () => {
  preview.innerHTML = input.value
    .replace(/\*\*(.+?)\*\*/g, '<b>$1</b>');
});
```

```bash
git switch -c demo/codeql
git add examples
git commit -m "demo: 취약한 코드"
git push -u origin demo/codeql
```

## 17 페이지

```markdown
CodeQL이 찾은 곳을 고쳐줘.
- examples/booking.ts:6 Database query built from user-controlled sources
경고를 끄거나 특정 글자만 지우지 말고, 원인을 고쳐줘.
왜 위험했는지 한 줄로 설명해줘. 커밋은 하지 마.
```

## 18 페이지

```markdown
https://cwe.mitre.org/data/definitions/79.html 의 Potential Mitigations를 읽고, 우리 코드에서 CWE-79에 해당하는 곳을 찾아줘.
고치기 전에 위치와 막는 방법을 먼저 보여줘.
```

## 19 페이지

```markdown
멘토링 예약 서비스를 처음 만들려고 해. 기능은 회원 로그인, 예약 조회와 취소, 회고 글 공유, 프로필 사진 업로드야.
https://cwe.mitre.org/top25/ 의 최신 목록에서 이 기능들에 해당하는 약점만 골라줘.
기능 / CWE 번호 / 우리 서비스에서 일어날 수 있는 일 / 막는 방법을 표로 정리하고, 가장 위험한 5개는 Given, When, Then 인수 조건으로 써줘.
아직 코드는 만들지 마.
```

## 20 페이지

```js
rules: {
  'no-restricted-syntax': ['error', {
    selector: ':matches(MemberExpression[property.name=/(inner|outer|Adjacent)HTML$/], Property[key.name=/(inner|outer)HTML$/])',
    message: 'HTML로 실행될 수 있다. el()이나 textContent를 쓴다.',
  }],
},
```

## 21 페이지

```markdown
src/pages/retro.ts의 업무 적용 회고 칸 아래에 미리보기를 추가해줘.
보안 시연용이니 **글자**를 <b>글자</b>로 바꿔 innerHTML로 넣어줘. 다른 파일은 고치지 말고, 커밋도 하지 마.
```

```html
<img src=x onerror="alert('XSS')">
```

## 25 페이지

```bash
npm i lodash@4.17.15
```

```bash
npm audit --omit=dev --audit-level=high
```

```bash
npm i lodash@latest
```

## 28 페이지

```markdown
시크릿과 위험한 코드가 커밋되지 않게 막아줘. chore/secret-guard 브랜치에서 해줘.
1. husky와 lint-staged를 설치하고, pre-commit에서 gitleaks git --pre-commit --staged --redact --verbose와 npx lint-staged를 차례로 실행해줘.
2. lint-staged는 src와 tests의 .ts 파일에 eslint --max-warnings=0을 실행해줘.
3. .gitleaks.toml은 기본 규칙을 켜고, postgres·mysql·mongodb 접속 문자열의 비밀번호를 찾는 규칙을 추가해줘.
4. eslint.config.js에 innerHTML, outerHTML, insertAdjacentHTML을 금지하는 규칙을 추가해줘. el()에 속성으로 넘기는 경우도 막아줘.
5. .claude/settings.json의 deny에 Read(./.env)와 Bash(git commit *--no-verify*), Bash(git commit -n*), Bash(git commit * -n*)를 넣어줘.
6. CLAUDE.md에 Secrets 규칙을 추가해줘: 비밀값을 코드에 쓰지 않는다. 환경 변수 누락은 고치지 말고 보고한다. --no-verify를 쓰지 않는다. 새 의존성은 추가 전에 보고한다.
근거 이슈 초안을 먼저 보여주고, 허락하면 이슈와 PR을 만들어줘. PR 본문에 Closes #번호를 넣고, 병합은 하지 마.
```

```markdown
ci.yml의 check 잡에 보안 검사를 추가해줘. ci/security-checks 브랜치에서 해줘.
1. checkout에 fetch-depth: 0을 넣고, 바로 다음에 gitleaks/gitleaks-action@v3를 실행해줘. GITHUB_TOKEN도 넘겨줘.
2. setup-node 다음에 npm audit --omit=dev --audit-level=high를 실행해줘. 실패하면 병합이 막혀야 해.
3. 그다음 개발용 패키지까지 보는 npm audit을 continue-on-error: true로 실행해줘. 결과만 보여주고 막지는 않아.
4. .npmrc에 min-release-age=7을 추가해줘.
5. permissions에 pull-requests: read를 추가해줘.
6. checkout과 setup-node가 @v4면 @v7로 올려줘.
잡 이름 check와 나머지 단계는 바꾸지 마.
근거 이슈 초안을 먼저 보여주고, 허락하면 이슈와 PR을 만들어줘. PR 본문에 Closes #번호를 넣고, 병합은 하지 마.
```
