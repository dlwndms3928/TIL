# Git 명령어 정리

## Linux CLI
| 명령어 | 의미 |
|---|---|
| `pwd` | 현재 위치 |
| `ls` / `ls -a` | 목록 / 숨김 파일 포함 (`.git` 확인) |
| `cd` / `cd ..` / `cd ~` | 이동 / 상위 / 홈 |
| `mkdir` / `touch` | 폴더 / 빈 파일 생성 |
| `cat` | 파일 내용 확인 |
| `cp` / `mv` / `rm` | 복사 / 이동·이름변경 / 삭제 |

- 경로: `.` 현재 / `..` 상위 / `~` 홈 / `/` 루트

## 작업 흐름 & 기본 명령
```
Working Directory --add--> Staging Area --commit--> Local Repo --push--> GitHub
```

| 명령어 | 의미 |
|---|---|
| `git init` | 저장소 초기화 (`.git` 생성) |
| `git status` | 상태 확인 (빨강: add 전 / 초록: add 후) |
| `git add <파일>` | 스테이징 |
| `git commit -m "메시지"` | 커밋 |
| `git commit -am "메시지"` | 추적 중인 파일 add + commit (새 파일 제외) |
| `git log --oneline` / `--stat` / `--graph` / `-p` | 한 줄 / 파일별 변경량 / 그래프 / 변경 내용 |
| `git diff` | 워킹 vs 스테이징 |
| `git diff --staged` | 스테이징 vs 마지막 커밋 (곧 커밋될 내용) |

## 되돌리기: restore / reset / revert
| 명령어 | 결과 |
|---|---|
| `git restore <파일>` | 수정 취소 (내용 사라짐, 복구 불가) |
| `git restore --staged <파일>` | add 취소 (파일 내용 유지) |
| `git reset --soft HEAD~1` | 커밋만 취소, 스테이징·파일 유지 |
| `git reset --mixed HEAD~1` | 커밋 + 스테이징 취소, 파일 유지 (기본값) |
| `git reset --hard HEAD~1` | 커밋·스테이징·파일 모두 되돌림 ⚠️ |
| `git revert HEAD` | 반대로 적용하는 새 커밋 생성, 이력 유지 |

- push 전 → `reset` / push 후 → `revert`

## 브랜치: branch / switch
- 브랜치 = 커밋을 가리키는 가벼운 포인터 (파일 복사 ❌)
- HEAD = 지금 내가 있는 브랜치

| 명령어 | 의미 |
|---|---|
| `git branch` | 브랜치 목록 (`*` = 현재) |
| `git branch <이름>` | 생성 (이동 ❌) |
| `git switch <이름>` | 이동 (예전 방식: `git checkout`) |
| `git switch -c <이름>` | 생성 + 이동 |
| `git branch -m <새이름>` | 현재 브랜치 이름 변경 |
| `git branch -d <이름>` | 병합된 브랜치 삭제 (`-D` 강제) |
| `git branch -a` / `-v` | 원격 포함 / 마지막 커밋 함께 |

## 병합: merge
- Fast-forward: main에 새 커밋이 없으면 포인터만 앞으로 이동
- 3-way merge: 양쪽에 새 커밋이 있으면 Merge Commit 생성

| 명령어 | 의미 |
|---|---|
| `git merge <브랜치>` | 현재 브랜치로 병합 (받는 쪽으로 먼저 이동!) |
| `git merge --no-ff <브랜치>` | 항상 Merge Commit 생성 |
| `git merge --squash <브랜치>` | 변경만 스테이징, 커밋은 직접 |
| `git merge --abort` | 충돌 난 병합 취소 |
| `git branch --merged` | 병합 끝난 브랜치 목록 |

```bash
git switch main
git merge feature
git log --oneline --graph --all
git branch -d feature
```

- 충돌: `<<<<<<< HEAD` ~ `>>>>>>> feature` 표시 정리 → `add` → `commit`

## 원격 저장소: remote / push / pull / fetch
- `origin` = 원격 저장소 URL의 기본 별명

| 명령어 | 의미 |
|---|---|
| `git remote add origin <URL>` | 원격 저장소 등록 |
| `git remote -v` | 등록된 원격 확인 |
| `git push` | 로컬 → 원격 업로드 (원격에 새 커밋 있으면 실패) |
| `git fetch` | 원격 → 로컬로 가져오기만 (merge ❌, 안전) |
| `git pull` | `fetch` + `merge` 한 번에 (충돌 가능) |
| `git pull --rebase` | 내 커밋을 원격 위에 다시 쌓음 (이력 한 줄) |

- 추적 브랜치(Upstream): 로컬 브랜치가 기본으로 바라보는 원격 브랜치

```bash
git push -u origin main                         # 첫 push + 추적 설정
git branch --set-upstream-to=origin/main main   # 추적만 설정
git branch -vv                                  # 추적 정보 확인
git fetch origin && git diff main origin/main   # 확인 후
git merge origin/main                           # 직접 병합
```

## 병합 충돌 (Conflict)
- 같은 파일의 **같은 줄**을 양쪽에서 다르게 고치면 발생 (에러 ❌, Git이 판단을 넘긴 것)

```
<<<<<<< HEAD
현재 브랜치 내용
=======
병합하려는 브랜치 내용
>>>>>>> feature
```

- 해결: `git status`(both modified) → 마커 지우고 내용 정리 → `git add` → `git commit`
- 포기: `git merge --abort`

| rebase 중 충돌 | 의미 |
|---|---|
| `git rebase --continue` | 해결 후(`add`) 계속 진행 |
| `git rebase --skip` | 현재 커밋 건너뜀 (주의) |
| `git rebase --abort` | rebase 전체 취소 |

- 예방: 작게 자주 커밋·병합, main 자주 pull, 기능별 파일 분리

## Pull Request & 코드 리뷰
- 흐름: 기능 브랜치 → push → PR 생성 → 리뷰 → 수정 커밋 → Approve → 머지 → 브랜치 삭제
- PR 본문: **Why**(변경 이유) / **What**(변경 내용) / **How to test**(테스트 방법)
- 수정 요청 받으면 같은 브랜치에 커밋 + push → PR에 자동 반영

| 리뷰 액션 | 의미 |
|---|---|
| Comment | 의견·질문 (머지 차단 ❌) |
| Approve | 승인, 머지 가능 |
| Request changes | 머지 전 수정 필수 |

- 좋은 코멘트: 구체적으로 + 대안 제시 + 사람 말고 코드에 집중, `nit:`(사소) / `blocking:`(필수)

| 머지 방식 | 결과 |
|---|---|
| Merge commit | PR 커밋 전부 + 병합 커밋, 분기 흔적 남음 |
| Squash and merge | PR 전체를 커밋 1개로 압축 |
| Rebase and merge | 커밋을 main 위에 한 줄로 재배치 |

```bash
git branch -d feature/add-greeting   # 로컬 브랜치 정리
git remote prune origin              # 원격에서 지워진 브랜치 정리
```

- Squash로 머지하면 `-d`가 거부될 수 있음 → 머지 확인 후 `-D`

## 🔥 문제 & 해결
🔥 문제 & 해결
- **문제** : Mac은 Git이 이미 설치돼 있어 Windows 설치 과정을 따라가지 않았음

- **해결** : 설치 옵션 = git config이므로 터미널에서 직접 설정

- **문제** : git reset --soft HEAD-1 실행 시 오류

- **해결** : 하이픈이 아니라 물결 HEAD~1

- **문제** : git commit -am 했는데 새 파일이 커밋 안 됨

- **해결** : -am은 추적 중인 파일만 → 새 파일은 먼저 git add

- **문제** : .gitignore에 추가했는데 이미 추적 중이던 파일이 계속 Git에 올라감

- **해결** : git rm --cached <파일> (폴더는 git rm -r --cached <폴더>) → 인덱스에서만 빠지고 실제 파일은 남음 → 커밋하면 .gitignore 적용