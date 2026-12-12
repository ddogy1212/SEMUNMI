# SEMUNMI — 세계지도 챌린지

모바일/PC 브라우저에서 즐기는 국가 위치 퀴즈. 별도의 빌드 도구나 설치가 필요하지 않습니다.

## 실행 / 배포
1. GitHub 저장소의 Settings → Pages로 이동합니다.
2. Build and deployment → Source에서 Deploy from a branch를 선택합니다.
3. Branch는 main, 폴더는 /(root)를 선택하고 Save합니다.
4. Pages 배포가 성공한 뒤 표시되는 사이트 주소로 접속합니다.

예상 주소: https://ddogy1212.github.io/SEMUNMI/ (Pages 활성화 후)

## 게임
- 국기 퀴즈 및 국명 퀴즈: 3목숨, 정답 누적 및 최고 기록.
- AI 대결: 쉬움/중간/어려움/극악. 서로 나라를 출제하고 답을 확정합니다. 국가의 크기에 따라 AI의 정답 확률이 달라집니다.
- 온라인: 6자리 방 코드, 두 사람의 국기/국명 모드 투표(동표 무작위), 동시 출제 및 답안 제출, 양쪽의 준비 후 다음 라운드. 동시에 목숨이 0이 되면 무승부.
- AI 및 온라인 승리는 브라우저 localStorage에 누적됩니다. 계정 간 동기화는 지원하지 않습니다.

## 데이터 및 제한
- 지도: @cublya/world-atlas 3.0.0, Natural Earth 5.1.2의 1:10m UN-style 국경. 측량용 지도나 UN 공식 지도는 아닙니다.
- 국가 목록: UN 회원 193개국 + 옵서버 2개국. 시작할 때 195개의 고유 국가 코드와 인접 색상 충돌 여부를 검사합니다.
- 국기: Flagpedia/FlagCDN의 실제 국기 SVG.
- 확대/축소: D3 Zoom, 핀치 및 드래그; 작은 나라에 확대 시 선택 보조점 표시.
- 온라인: PeerJS Cloud/WebRTC 데이터 채널. 공개 신호 서버 및 각자의 네트워크에 의존하며 별도의 TURN 서버는 설정하지 않았습니다. 일부 방화벽/학교 네트워크에서는 연결이 실패할 수 있습니다. 친선 대결용이며 서버 기반 부정행위 방지 기능은 없습니다.
- 외부 CDN 연결이 필요합니다. 오프라인 사용은 지원하지 않습니다.

## 출처
- https://cublya.github.io/world-atlas/
- https://www.naturalearthdata.com/
- https://flagpedia.net/download/api
- https://peerjs.com/client/getting-started
