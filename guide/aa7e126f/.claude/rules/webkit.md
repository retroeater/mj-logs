---
paths:
  - "style.css"
  - "assets/**/*.css"
  - "assets/marks.js"
---

# 位置で見せる変更を WebKit でも撮る

- 重ねる・絶対配置・SVG や画像を足す・行の高さに関わる変更は、Chromium の撮り比べに加えて、WebKit（WebKitGTK）の 390px で変えた所を撮る
  （Safari だけの崩れは Chromium では見えない。#775）。平野さんの実機だけで起きる不具合の調べも同じ
- WebKitGTK が無ければ止まらずに入れて試す（手順は docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」）。入らない・撮れないときは、撮れた所までを書き、「未確認の項目」に回す
