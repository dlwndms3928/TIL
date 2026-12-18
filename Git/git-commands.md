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

## git pull 방식 (나와 원격이 갈라졌을 때)
| 방식 | 명령어 | 결과 |
|---|---|---|
| Merge | `git pull --no-rebase` | Merge Commit 생성, 갈라진 이력 유지 |
| Rebase | `git pull --rebase` | 내 커밋을 원격 뒤에 다시 붙임, 이력 한 줄 |
| FF-only | `git pull --ff-only` | 갈라지면 pull 중단 (가장 안전) |

```bash
git config --global pull.rebase false   # Merge로 설정
```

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

## 🔥 문제 & 해결
- **문제**: Mac은 Git이 이미 설치돼 있어 Windows 설치 과정을 따라가지 않았음
- **해결**: 설치 옵션 = `git config`이므로 터미널에서 직접 설정
  
- **문제**: `git reset --soft HEAD-1` 실행 시 오류
- **해결**: 하이픈이 아니라 물결 `HEAD~1`
  
- **문제**: `git commit -am` 했는데 새 파일이 커밋 안 됨
- **해결**: `-am`은 추적 중인 파일만 → 새 파일은 먼저 `git add`
