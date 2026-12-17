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

## 🔥 문제 & 해결
- **문제**: Mac은 Git이 이미 설치돼 있어 Windows 설치 과정을 따라가지 않았음
- **해결**: 설치 옵션 = `git config`이므로 터미널에서 직접 설정