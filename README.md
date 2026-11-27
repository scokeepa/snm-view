# SNM 대표님 뷰 — 정적 화면

구글 시트 운영 대장(`상품마스터`)을 폰에서 보기 위한 **화면 껍데기**만 들어 있습니다.
데이터는 여기 없습니다. 화면은 `?k=<접근 키>`가 맞을 때만 Google Apps Script JSON API에서 받아옵니다.

- 키가 없으면 "접근 키가 필요합니다" 화면만 나옵니다.
- 소스: `scokeepa/NextSeller` `gas/webapp/Panel.html`을 `tools/build_static.py`로 빌드한 결과입니다. 이 파일을 손으로 고치지 마세요.
