# Mac에서 Git 설치 확인 & 기본 설정

> 📅 2026-12-17

## 🔴 문제
수업은 Windows 기준으로 Git 설치 과정(merge 방식 선택 등)을 진행했는데, 나는 Mac이고 Git이 이미 설치되어 있었다. 설치 과정을 건너뛰어도 되는지, 설치 중에 고르는 옵션은 어떻게 맞추는지 몰랐다.

## 🟡 시도
1. 설치 여부 확인
   ```bash
   git --version   # git version 2.55.0
   which git       # /opt/homebrew/bin/git → Homebrew로 설치됨
   ```
2. pull 방식이 설정되어 있는지 확인
   ```bash
   git config --global --get pull.rebase   # 출력 없음 → 설정 안 됨
   ```

## 🟢 해결
Windows 설치 화면에서 고르는 옵션은 결국 `git config` 설정이므로, 터미널에서 직접 설정했다.
```bash
git config --global user.name "이름"
git config --global user.email "이메일"
git config --global init.defaultBranch main
git config --global pull.rebase false   # pull 시 merge 방식
```
다시 확인하니 `false`가 출력됐다.

## 💡 알게 된 것
- 설치 프로그램의 옵션 선택 = `git config` 설정. OS가 달라도 결과를 똑같이 맞출 수 있다.

| 설정 | 의미 |
|---|---|
| `pull.rebase false` | pull할 때 merge로 합침 (Windows 설치 기본값) |
| `pull.rebase true` | pull할 때 rebase로 합침 |
| `pull.ff only` | fast-forward만 허용 |

- 전체 설정 확인: `git config --global --list`