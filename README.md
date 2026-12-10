# SNM 대표님 뷰 — 정적 화면

구글 시트 운영 대장(`상품마스터`)을 폰에서 보기 위한 **화면 껍데기**만 들어 있습니다.
데이터는 여기 없습니다. 화면은 `?k=<접근 키>`가 맞을 때만 Google Apps Script JSON API에서 받아옵니다.

- 키가 없으면 "접근 키가 필요합니다" 화면만 나옵니다.
- 소스: `scokeepa/NextSeller` `gas/webapp/Panel.html`을 `tools/build_static.py`로 빌드한 결과입니다. 이 파일을 손으로 고치지 마세요.

## 파일

| 파일 | 무엇 | 누가 씁니까 |
|---|---|---|
| `index.html` | 화면 | 사람(브라우저) · 안드로이드 앱 WebView |
| `version.json` | 화면의 **빌드 지문**(`buildId`·`builtAt`) | 열려 있는 화면이 60초마다 읽어 "새 판이 나왔나"를 스스로 안다 |
| `apk-version.json` | 안드로이드 앱의 최신 버전·APK 주소·sha256 | 앱이 **열릴 때마다** 읽어 새 버전이면 설치 화면까지 안내한다 |
| `apk/snm-view-<버전>.apk` | 서명된 릴리스 APK(공개 내려받기) | 앱이 내려받기 |

`index.html` 과 `version.json` 은 **반드시 같은 빌드에서 나온 한 쌍**으로 올립니다
(하나만 올리면 화면이 영영 "새 버전"이거나 영영 "최신"이 됩니다).

```bash
# 화면 (NextSeller 저장소에서)
python3 gas/webapp/tools/build_static.py --api '<GAS /exec>' --sheet '<시트 주소>'
python3 gas/webapp/tools/publish_static.py --repo-dir ../snm-view --push

# 앱 APK (릴리스 APK 를 받은 뒤)
python3 android/ci/publish_public_manifest.py --repo-dir ../snm-view \
  --apk snm-view-1.0.3.apk --version-name 1.0.3 --version-code 10003 --notes "…" --push
```
