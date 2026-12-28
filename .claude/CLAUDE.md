# passroute-frontend

Next.js, TypeScript 프런트엔드. 패키지 매니저는 pnpm이다.

## 명령
- 실행: `pnpm dev`
- 린트: `pnpm lint`
- 타입 검사: `pnpm exec tsc --noEmit`
- 빌드: `pnpm build`

## 규칙
- `next.config.mjs`의 `ignoreBuildErrors` 때문에 타입 오류가 있어도 빌드가 통과한다. 타입 검사를 따로 실행한다.
- 도메인별 API 호출은 `lib/api`에, 공용 타입은 `types`에 둔다.
- 백엔드 경로를 추가할 때는 `next.config.mjs`의 `rewrites`를 확인한다. `/api/*` 밖의 경로는 등록해야 전달된다.
- API 필드명과 응답 형태를 추측하지 않는다. 백엔드 스펙을 확인하고 맞춘다.

## 완료 기준
- 린트, 타입 검사, 빌드가 통과해야 완료다.
- 자동화된 테스트가 없으므로 위 검사만으로 동작이 그대로라고 말하지 않는다. 직접 확인하지 못한 화면은 알린다.

## CI/CD
- CI(`ci.yml`)는 `develop` 푸시와 `develop`·`main` 대상 PR에서 자동으로 실행된다.
- 운영 배포(`deploy.yml`)는 버전을 입력해 수동으로 실행한다. 사용자가 요청하지 않으면 실행하지 않는다.

## 커밋
- 형식: `타입: 요약` (feat, fix, refactor, docs, test, chore, build, ci). 요약은 한국어로 쓴다.
- 본문 없이 제목 한 줄, 50자 이내. `Co-Authored-By` 줄과 em dash(—)는 넣지 않는다.

## 이슈와 PR
- 이슈를 먼저 만들고, 브랜치 이름은 `타입/#이슈번호`로 짓는다. (예: `fix/#8`)
- `.github/`의 템플릿을 따른다. 안내 문구는 지우고, 쓸 것이 없는 "(선택)" 항목은 뺀다.
- 라벨은 `bug`, `feature`, `refactor`, `docs`, `test`, `infra` 중에서 고른다.
- 이슈에는 무엇을 왜 하는지 배경 위주로 간단히 쓴다.
- PR에는 무엇을 바꿨고 왜 그렇게 설계했는지 쓴다. base는 `develop`이고 관련 이슈는 `Closes #번호`로 연결한다.

## 보안
- 비밀값, 계정 ID, 서버 주소, 개인 경로를 코드·문서·커밋에 넣지 않는다. 이 레포는 공개되어 있다.
- 개인 설정은 git에서 제외된 `CLAUDE.local.md`와 `.claude/settings.local.json`에 둔다.
