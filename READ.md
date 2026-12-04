# 두근두근 사다리타기 게임 (Python Flask)

참여자 인원수와 이름, 결과 항목을 입력하고 사다리타기를 진행한 뒤 **최종 결정 결과 팝업창**, **팡파레 이미지**, **축하 음향 및 콘페티(폭죽) 효과**를 함께 즐길 수 있는 웹 애플리케이션입니다.

---

## 📁 프로젝트 구조

```text
ladder_game/
├── .vscode/
│   ├── launch.json          # VSCode F5 실행/디버그 설정
│   └── settings.json        # 가상환경(.venv) Python 인터프리터 자동 지정
├── static/
│   ├── css/
│   │   └── style.css        # 전체 UI 및 팝업 모달 스타일
│   ├── images/
│   │   └── fanfare.jpg      # 최종 결정 축하 팝업용 팡파레 이미지
│   └── js/
│       └── app.js           # 사다리 애니메이션, Web Audio 음향, 콘페티, 팝업 제어
├── templates/
│   └── index.html           # 메인 HTML 템플릿
├── tests/
│   └── test_app.py          # Flask 라우트 및 사다리 로직 단위 테스트
├── app.py                   # Flask 백엔드 서버 및 사다리 생성 API
├── requirements.txt         # Python 의존성 목록 (Flask)
├── README.md
└── READ.md                  # 프로젝트 안내 문서
```

---

## ✨ 주요 기능

1. **참여자 인원수 및 이름/결과 설정**
   - `2명 ~ 12명`까지 인원수 조절 가능 (`+` / `-` 버튼 또는 직접 입력)
   - 인원수에 맞춰 참여자 이름과 최종 결과(당첨/벌칙 등) 입력칸 자동 생성
   - `예시 이름`, `예시 결과`, `순서 섞기` 버튼 제공

2. **사다리타기 진행**
   - 상단 참여자 이름을 클릭해 한 명씩 사다리 이동 확인
   - `전체 결과 한 번에 타기` 버튼으로 모든 참여자 연속 실행 가능
   - `새 사다리` 버튼으로 같은 참여자/결과로 사다리 새로 생성 가능

3. **최종 결정 팝업창 & 팡파레 이미지 & 음향 효과**
   - 사다리 이동 중 경쾌한 이동 효과음 재생 (Web Audio API 기반, 별도 오디오 파일 불필요)
   - 최종 결과 결정과 동시에 **결과 팝업창** 표시
   - 팝업창 내 **팡파레 일러스트(`fanfare.jpg`)**, **콘페티 폭죽 애니메이션**, **팡파레 축하 음향** 동시 재생
   - 우측 상단 `🔊 음향 ON / 🔇 음향 OFF` 버튼으로 소리 켜기/끄기 가능

---

## 🚀 VSCode에서 실행하는 방법

### 방법 1: VSCode `F5` 실행 (권장)
1. VSCode에서 `C:\Users\user\Documents\ladder_game` 폴더를 엽니다.
2. 키보드에서 **`F5`** 를 누릅니다. (또는 좌측 **실행 및 디버그** 탭에서 `Python: 사다리타기 Flask 실행` 선택)
3. 터미널에 서버 주소가 표시되면 브라우저에서 아래 주소로 접속합니다:
   ```text
   http://127.0.0.1:5000
   ```

### 방법 2: VSCode 터미널에서 직접 실행
1. VSCode 상단 메뉴에서 **터미널 → 새 터미널**을 엽니다.
2. 아래 명령어를 실행합니다:
   ```powershell
   .\.venv\Scripts\python.exe app.py
   ```
3. 브라우저에서 `http://127.0.0.1:5000` 에 접속합니다.

> **참고:** 다른 PC/환경에서 가상환경을 새로 구성해야 할 경우 아래 명령어로 패키지를 설치하세요.
> ```powershell
> python -m venv .venv
> .\.venv\Scripts\pip.exe install -r requirements.txt
> ```

---

## 🧪 테스트 실행 방법

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```
