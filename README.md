# 서울 탐방 통합 웹 앱

경복궁 문화유산 탐방, 서울 길찾기, 지역별 날씨 앱을 하나의 메인 페이지에서 실행하는 프로젝트입니다.

## 주요 기능

| 앱 | 기능 | 실행 경로 |
| --- | --- | --- |
| 경복궁 | 문화유산 소개, 영상, 음악, 갤러리 | [경복궁 앱](./Kyungbok/Gyeongbokgung.html) |
| 서울 길찾기 | Google Maps 연동, GPS 위치 확인, 경로 검색 | [지도 앱](./Map/Seoul_GoogleMaps_GPS_Navigation.html) |
| 날씨 | 도시 검색, 현재 위치 날씨, 예보, 즐겨찾기 | [날씨 앱](./Weather/weather-app-integrated.html) |

## 폴더 구조

```text
repository/
├── index.html
├── README.md
├── Kyungbok/
│   └── Gyeongbokgung.html
├── Map/
│   └── Seoul_GoogleMaps_GPS_Navigation.html
└── Weather/
    └── weather-app-integrated.html
```

메인 페이지의 링크는 모두 상대경로를 사용합니다. 폴더 및 파일 이름의 대소문자를 그대로 유지해야 합니다. 메인 화면으로 돌아가려면 브라우저의 뒤로 가기를 이용합니다.

## 실행 방법

1. 위 구조대로 파일을 배치합니다.
2. VS Code에서 프로젝트 폴더를 엽니다.
3. Live Server로 index.html을 실행합니다. 또는 Python이 설치되어 있다면 프로젝트 폴더에서 `python -m http.server 8000`을 실행하고 브라우저에서 `http://localhost:8000/`으로 접속합니다.
4. 원하는 앱 카드를 클릭합니다.

## GitHub Pages 배포

1. GitHub에서 저장소를 생성합니다.
2. 프로젝트 폴더 자체가 아닌 내부의 index.html, README.md 및 세 앱 폴더를 저장소 최상위에 업로드합니다.
3. 저장소 Settings → Pages에서 배포 원본으로 Deploy from a branch를 선택합니다.
4. 업로드한 브랜치(예: main)와 /(root)를 선택하고 Save를 누릅니다.
5. 배포 후 Pages에 표시되는 HTTPS 주소로 접속합니다.

## 앱별 실행 조건 및 주의사항

- 경복궁 앱: 원본은 jQuery Mobile CDN과 별도 리소스를 참조합니다. 첨부된 HTML만으로 모든 콘텐츠를 재생할 수는 없습니다. Kyungbok/style.css, Kyungbok/assets/scene-01.jpg, Kyungbok/imges/ 폴더의 원본 이미지·영상·음악, 저장소 최상위 assets/ 폴더에 있는 scene-03.jpg, scene-04.jpg, palace-melody-2.mp3를 추가해야 합니다. 원본의 imges 폴더 철자를 유지하고, 백슬래시 경로는 웹 표준 슬래시(/)로 정리하는 것을 권장합니다.
- 지도 앱: 앱 내부 지도 표시에는 Google Maps API 키가 필요합니다. 필요한 API 활성화 및 결제 설정을 확인하고 앱의 설정 화면에 키를 입력합니다. openrouteservice 키는 선택 사항입니다. API 키를 공개 저장소에 직접 기록하지 말고 웹사이트 및 API 제한을 적용합니다.
- 날씨 앱: Open-Meteo의 기상·도시 검색 API를 이용하므로 인터넷 연결이 필요합니다.
- GPS 기능은 HTTPS 또는 localhost 환경과 브라우저의 위치 접근 권한이 필요합니다.
- 기존 세 앱의 HTML은 수정하지 않았습니다. 통합 페이지는 별도의 빌드나 프레임워크 없이 실행됩니다.

## 기술 구성

HTML5, CSS3, JavaScript, jQuery Mobile(경복궁), Google Maps 및 Open-Meteo API.
