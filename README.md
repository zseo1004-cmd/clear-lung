# 맑은 숨

금연·감연 도우미 (오프라인 PWA). 서버 없이 정적 파일만으로 동작해요.

## GitHub Pages로 배포
1. 새 저장소를 만들고 이 폴더의 파일을 모두 올려요 (index.html, manifest.webmanifest, sw.js, 아이콘 4개).
2. 저장소 Settings → Pages → Branch를 main / (root)로 지정해요.
3. 발급된 https 주소를 폰 브라우저로 열고 한 번 접속하면 오프라인 캐시가 만들어져요.
4. 홈 화면에 추가하면 앱처럼 쓸 수 있어요 (iPhone: 공유 → 홈 화면에 추가, Android: 설치).

## 알아두기
- 기록은 각 기기·브라우저의 localStorage에 저장돼요. 앱의 설정 탭에서 백업 파일을 자주 저장하세요.
- 코드를 고쳐 다시 올릴 때는 sw.js의 V 값(malgeun-sum-v6)을 올려야 새 버전이 반영돼요.
- 서비스 워커는 https 또는 localhost에서만 동작해요. index.html을 파일로 직접 열면 앱은 되지만 오프라인 캐시는 안 돼요.
