# 터미널 위치 실수 & `code` 명령어 오류

> 📅 2026-12-17

## 🔴 문제 1. 폴더가 엉뚱한 곳에 생김
TIL 레포 안에 `Git` 폴더를 만들려고 `mkdir Git`을 쳤는데, 홈 폴더(`/Users/jooeun`)에 생겼다.

### 🟡 시도
```bash
pwd   # /Users/jooeun → TIL 폴더 밖이었음
```

### 🟢 해결
```bash
rmdir Git    # 빈 폴더만 삭제하는 명령어라 안전
cd TIL
pwd          # /Users/jooeun/TIL 확인
mkdir Git
```

---

## 🔴 문제 2. `code .` 명령어가 안 됨
```
zsh: command not found: code
```

### 🟢 해결
- 바로 열기: `open -a "Visual Studio Code" .`
- 영구 해결: VS Code에서 `Cmd + Shift + P` → `Shell Command: Install 'code' command in PATH` → 터미널 재시작

---

## 💡 알게 된 것
- 명령어를 치기 전에 **`pwd`로 현재 위치부터 확인**하는 습관을 들이자. 프롬프트의 `~ %`, `TIL %`도 현재 위치를 알려준다.
- Git은 **빈 폴더를 추적하지 않는다** → 파일이 있어야 GitHub에 올라간다.