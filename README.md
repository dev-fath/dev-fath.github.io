# dev-fath.github.io

필사 앱(io.github.devfath.pilsa)의 딥링크 도메인. 앱 쪽 설명은 [pilsa `docs/deep-link.md`](https://github.com/dev-fath/pilsa/blob/main/docs/deep-link.md).

| 경로 | 무엇 |
| --- | --- |
| `/` (`index.html`) | 간단한 안내 + Google Play 단추 |
| `/p/?id=<문구 id>` (`p/index.html`) | 연습지 QR 넘김 페이지 — 안드로이드는 「앱에서 열기」(intent://, 앱이 없으면 Play) · Play, 아이폰 · PC 는 안내 + Play |
| `/.well-known/assetlinks.json` | Android App Links 검증 파일 |
| `.nojekyll` | Jekyll 을 끈다 — 점으로 시작하는 `.well-known` 폴더가 서빙되게 |

링크 꼴이 `/p/<id>` 가 아니라 `/p/?id=<id>` 인 이유: GitHub Pages 는 경로 rewrite 가 없어, 쿼리로 받아야 `p/index.html` 한 장이 모든 문구에 200 으로 답한다. 인쇄된 QR 은 고칠 수 없으니 `p/index.html` 의 경로 · `id` 이름은 바꾸지 않는다.

## assetlinks.json 지문

| 지문(SHA-256) | 무엇 |
| --- | --- |
| `24:50:58:FD:71:DA:04:E6:7D:76:AF:53:5C:24:99:26:21:50:1A:02:7C:B5:39:F4:56:B6:31:B7:FB:6D:9C:C8` | 업로드 키(기존 키) — releases APK 판 · AAB 서명 |
| `17:6B:DD:0B:14:D5:32:34:53:A3:A8:78:28:6D:6E:E2:AB:E5:95:CA:EF:20:2A:B2:B6:1C:BB:AE:7E:8A:C6:7B` | Play 앱 서명 키(Play Console 「Digital Asset Links JSON」) |
| `A1:E3:34:E0:19:4A:CF:52:1C:1D:06:94:E0:E4:B2:3A:E8:02:C3:C5:6D:41:E3:E5:35:F8:08:C4:71:21:22:46` | 오너가 따로 준 값(내부 앱 공유 인증서로 보임) |

확인:

```bash
curl -sI https://dev-fath.github.io/.well-known/assetlinks.json | grep -i content-type   # application/json
curl -s 'https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://dev-fath.github.io&relation=delegate_permission/common.handle_all_urls'
adb shell pm verify-app-links --re-verify io.github.devfath.pilsa && adb shell pm get-app-links io.github.devfath.pilsa
```
