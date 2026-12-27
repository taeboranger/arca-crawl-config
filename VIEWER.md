# VOD 보관함

- 주소: https://arca-crawl.anyproject.dev/
- 앱 이미지: 기존 워커와 동일한 SHA. 웹은 별도 Deployment에서 `python viewer.py`를 실행한다.
- 원본 데이터: `arca-crawl-archive`의 `/archive/posts`. 읽기 전용이며 워커 세션·체크포인트는 마운트하지 않는다.
- 로그인: Vault KV v2 `kv/arca-crawl-prod-session`에 **기존 storage-state.json을 유지하면서** 문자열 키 `viewer-password`를 추가한다. 무작위 영문·숫자 24자 이상을 사용한다. 아카라이브 계정 비밀번호는 사용하지 않는다.
- VSO는 뷰어 전용 Secret `arca-crawl-viewer`에 `password` 한 키만 전달한다. 키가 없거나 너무 짧으면 잠금 화면만 표시한다. 갱신은 VSO(1분)와 Secret 볼륨 전파 후 다음 요청부터 적용된다. 비밀번호 변경이나 Pod 교체 시 다시 로그인한다. 로그인 유효 시간은 최대 12시간이다.
- 배포: 운영 Argo CD 앱은 `arca-crawl-prod`이며 이 저장소의 HEAD를 자동 동기화한다. 루트의 Application 예시를 중복 등록하지 않는다. 기존 PVC는 삭제하거나 새로 만들지 않는다.
- 점검: `kubectl -n arca-crawl get deploy,pod,ingress,certificate,vaultstaticsecret`로 상태를 확인한다. `/healthz`는 프로세스 점검용이다. 비로그인 요청은 `/`에서 `/login`으로 이동하고 `/media/1/001-video.mp4` 요청은 401이어야 한다. 로그인 후 본문 검색, 이미지 열기, 동영상 탐색을 확인한다.
- 롤백: 뷰어 코드가 없는 이전 이미지로 되돌리는 경우 먼저 뷰어의 base 및 overlay 리소스 참조를 제거한다. 아카이브 PVC와 세션 관련 리소스는 유지한다.
