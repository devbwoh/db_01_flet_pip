# 데이터베이스 2026

# Flet 기초 (pip 사용 방법)

https://nano5.notion.site/Flet-34fdaf211d428077aec0f5d2cff2c1a9?source=copy_link

<img width="539" height="445" alt="image" src="https://github.com/user-attachments/assets/0fe9254f-e6ff-48bf-bd79-2d7b9c95ac9e" />

---

# 🚀 db_01_flet_pip (Flet + pip)

pip를 사용하여 관리되는 Flet 프로젝트입니다. (uv 사용에 문제가 있을 때만 사용할 것)

## 📦 1. 가상 환경 설치

프로젝트 root 디렉토리에서 실행

```bash
python -m venv .venv
```

## ▶ 2. 가상 환경 활성화

터미널 (Ctrl+Shift+`) 실행하고 다음 명령어 실행

### Windows

```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.venv\Scripts\activate
```

### macOS / Linux

```bash
source .venv/bin/activate
```

가상 환경이 활성화 되면 프롬프트 앞에 다음과 같이 출력됨

```bash
(.venv)
```

가상 환경에서 빠져 나갈 때는 `deactivate` 명령 실행

## 📥 3. 종속성 설치

requirements.txt 파일에 flet이 들어있음

```bash
pip install -r requirements.txt
```

flet만 별도로 설치할 수도 있음 (권장하지 않음)
```bash
pip install flet
```

## ▶️ 4. 실행 및 핫 리로드 (Run & Hot Reload)

### 핫 리로드 실행
개발 중에 코드를 수정하면 자동으로 앱이 재시작됨
```bash
flet run main.py
```

웹 브라우저 모드로 실행
```bash
flet run --web main.py
```