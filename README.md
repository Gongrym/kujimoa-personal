# 쿠지모아 작업 폴더 사용법

쿠지모아 팀 프로젝트에서 내가 쓰는 작업 폴더다. 팀 저장소 세 개를 한곳에 모으고, 내 기획과 AI 작업 규칙을 함께 관리한다.

## 구조

```
msa5-kujimoa              내 개인 저장소 (kujimoa-personal, 공개, main)
├─ README.md              이 사용법
├─ CLAUDE.md              Claude Code가 읽는 내 규칙
├─ idea/                  내 기획. 팀이 아직 동의하지 않은 것
├─ references/            팀이 정한 것. 노션에서 내려받음 (GitHub에 안 올림)
├─ msa5-kujimoa-docs/     팀 저장소: 명세서, ERD 등 문서 (work/syj)
├─ msa5-kujimoa-api/      팀 저장소: 백엔드 (work/syj)
└─ msa5-kujimoa-client/   팀 저장소: 프론트엔드 (work/syj)
```

Git 저장소는 모두 네 개이고 서로 따로 움직인다. 바깥에서 커밋해도 팀 저장소는 커밋되지 않고, 그 반대도 마찬가지다.

## 자료가 흘러가는 순서

```
references, idea  →  docs             →  api, client
회의록, 아이디어      명세서, ERD, API      코드
```

- 회의록과 아이디어는 명세서를 만드는 재료다. 코드는 docs의 명세서를 기준으로 짠다.
- `idea`의 내용은 회의에서 정해진 다음에 명세서로 옮긴다.
- 회의에서 정해진 내용은 노션을 새로 내려받아 `references`에 반영한다.

## Claude Code를 여는 곳

| 하는 일 | 여는 폴더 | 읽히는 것 |
| --- | --- | --- |
| 문서 작업 | `msa5-kujimoa-docs` | 내 규칙 + 팀 스킬 |
| 백엔드 코드 | `msa5-kujimoa-api` | 내 규칙 + 팀 스킬 |
| 프론트엔드 코드 | `msa5-kujimoa-client` | 내 규칙 + 팀 스킬 |
| 기획 정리, 백과 프론트를 함께 볼 때 | `msa5-kujimoa` | 내 규칙만. 팀 스킬은 그 폴더의 파일을 연 뒤에 읽힘 |

- 팀 스킬은 `/git-commit`, `/git-pr`, `/review-qa` 세 개다.
- 바깥 폴더의 파일을 읽어도 되냐고 물으면 허락한다. `references`와 `idea`가 팀 저장소 바깥에 있기 때문이다.
- 규칙을 바꾸고 싶으면 “CLAUDE.md에 반영해줘”라고 말한다. 대화만으로는 파일이 바뀌지 않는다.

## 매일 하는 일

명령어는 `msa5-kujimoa`에서 Git Bash를 열고 친다.

### 시작할 때

```bash
git pull
for d in msa5-kujimoa-*/; do echo "== $d"; git -C "$d" pull; done
```

회의가 있었다면 노션을 새로 내보내 `references`에 넣는다. 옛날 폴더는 지우고 하나만 둔다.

### 끝낼 때

팀 저장소는 작업한 폴더 안에서 커밋하고 push한다. Claude Code에서 `/git-commit`을 쓰면 커밋까지만 되므로 push는 따로 한다.

내 개인 저장소는 `msa5-kujimoa`에서 올린다.

```bash
git add -A && git commit -m "docs: 무엇을 했는지" && git push
```

컴퓨터를 끄기 전에 안 올린 것이 없는지 확인한다.

```bash
for d in . msa5-kujimoa-*/; do echo "== $d"; git -C "$d" status -sb; done
```

- `ahead`가 보이면 커밋은 했지만 push를 안 한 것이다.
- `##` 줄 아래에 파일이 보이면 아직 커밋하지 않은 것이다.

## 주의할 것

1. **`references`는 GitHub에 올리지 않는다.** 이 저장소는 공개이고 회의록에는 팀원의 개인적인 이야기가 있다. 한 번 올리면 지워도 커밋 기록에 남는다.
2. **`idea`에 회의록 원문이나 팀원 이야기를 옮겨 적지 않는다.** 이 폴더는 누구나 볼 수 있다.
3. **팀 저장소에서는 `work/syj`에서만 작업한다.** 시작하기 전에 Git Bash에 `(work/syj)`가 보이는지 확인한다.
4. **push를 하고 자리를 옮긴다.** 안 올린 채로 다른 컴퓨터에서 같은 부분을 고치면 충돌이 난다.
5. **폴더 이름을 바꾸지 않는다.** `.gitignore`와 `CLAUDE.md`가 지금 이름을 기준으로 적혀 있다.
6. **팀 저장소의 `.claude`, `.agents`, `reviews`를 혼자 지우거나 고치지 않는다.** 팀이 함께 쓰는 파일이다.
7. **비밀번호, API 키, DB 접속 정보는 어느 저장소에도 적지 않는다.**

## 팀원이 한 작업 받기

`work/syj`에서 `git pull`을 하면 내 브랜치만 최신이 된다. 팀원의 작업은 `dev`에 합쳐진 뒤에 받는다. 먼저 내 작업을 커밋하고, 해당 팀 저장소 안에서 친다.

```bash
git pull --no-rebase origin dev
```

## 새 컴퓨터에 설치하기

작업 폴더(`workspace`)에서 Git Bash를 열고 순서대로 친다. `msa5-kujimoa` 폴더가 이미 있으면 먼저 이름을 `msa5-kujimoa-old`로 바꾼다.

```bash
git clone https://github.com/Gongrym/kujimoa-personal.git msa5-kujimoa && cd msa5-kujimoa
git clone -b work/syj https://github.com/msa5-kujimoa/msa5-kujimoa-docs.git
git clone -b work/syj https://github.com/msa5-kujimoa/msa5-kujimoa-api.git
git clone -b work/syj https://github.com/msa5-kujimoa/msa5-kujimoa-client.git
mkdir references
```

그다음 노션에서 내보낸 폴더를 `references`에 넣는다.

## 문제가 생겼을 때

| 상황 | 할 일 |
| --- | --- |
| push가 거절됨 (`rejected`) | GitHub에 더 새로운 내용이 있다. `git pull --no-rebase`를 하고 다시 push한다 |
| pull이 막힘 (`would be overwritten`) | 커밋하지 않은 수정이 있다. 먼저 커밋하고 다시 pull한다 |
| 충돌이 남 (`CONFLICT`) | 파일에서 `<<<<<<<`와 `>>>>>>>` 사이를 보고 남길 내용을 정한 뒤, `git add`와 `git commit`을 한다 |
| `main`에서 작업해 버림 (커밋 전) | `git switch work/syj`를 친다. 수정한 내용은 그대로 따라온다 |
| Claude Code가 회의 내용을 모름 | “references와 idea에서 무엇을 읽었는지 말해줘”라고 물어 확인한다 |
