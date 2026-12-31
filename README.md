# practiceandstudy-code
현재상황 : {
  파이썬 날씨앱 (온도, 습토, 대전 전용)
  flutter & dart 날씨앱 (개발중)
};

## 파이썬 날씨 앱 실행

1. `python -m pip install requests python-dotenv`로 필요한 패키지를 설치합니다.
2. `.env.example`을 복사해 `weather-app.py`와 같은 폴더에 `.env` 파일을 만듭니다. 
3. [기상청 API허브](https://apihub.kma.go.kr/)에서 발급받은 인증키를 `KMA_API_KEY`에 설정합니다. 이미 환경변수를 설정했다면 그 값이 우선합니다.
4. `python weather-app.py`로 실행합니다.

실제 인증키나 `.env`는 GitHub에 올리지 마세요.
