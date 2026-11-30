# myPortfolio

프론트엔드 개발자 소개용 원페이지 포트폴리오입니다.
HTML/CSS/JavaScript만으로 구성되어 별도 빌드 없이 정적 호스팅에 바로 배포할 수 있습니다.

- 라이브: https://myportfolio-1.vercel.app

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 마크업, 날씨 위젯, 프로젝트 상세 모달 |
| `main.js` | 소개 문구 롤링, 프로젝트 상세 모달, 현재 위치 기반 날씨 표시 |
| `style.css` | 스타일 |
| `tailwind.config.js` | Tailwind 설정 |

## 날씨 위젯 API 키 설정

날씨 위젯은 [OpenWeatherMap](https://openweathermap.org/api)의 Current Weather API를 사용합니다.
**API 키는 저장소에 커밋하지 않습니다.** `main.js`의 `API_KEY`는 플레이스홀더(`YOUR_OPENWEATHER_API_KEY`)로 두고,
아래 방법 중 하나로 주입하세요.

### 로컬에서 실행

`index.html`의 `<head>` 안에서 `main.js`보다 먼저 키를 정의합니다.

```html
<script>
  window.OPENWEATHER_API_KEY = "발급받은_키";
</script>
<script src="main.js"></script>
```

### Vercel에 배포

Vercel 프로젝트 설정의 Environment Variables에 `OPENWEATHER_API_KEY`를 추가하고,
빌드 단계에서 `index.html`에 위 스크립트를 주입하도록 구성합니다.
키가 없으면 날씨 영역만 표시되지 않고 나머지 페이지는 정상 동작합니다.
