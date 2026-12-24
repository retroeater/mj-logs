# CHAT-1224-GDI-16

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1224-gdi-iphone
- 着手時HEAD: 526f4e91

## 指示

【Claude作成】Claude Code 向け指示：iPhone での確かめを「WebKit → シミュレータ → 実機」の順に統一し、ガイド文書と wk390.py に反映する

Chat-Ref: CHAT-1224-GDI-16

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-gdi-iphone を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-gdi-iphone の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-gdi-iphone を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
iPhone での確かめ方が複数の文書に別々に書かれ、自動で確かめられるものまで平野さんの実機に頼んでいる。3段の順番を1か所に決め、ほかの文書はそこを指す形にする。

### 決定（2026-12-24、平野さん）
- iPhone での確かめは次の順に統一する: WebKit で確認（自動）→ WebKit で確認できず iPhone シミュレータで確認できる内容はシミュレータで確認（自動）→ 実機でしか確認できない内容は平野さんが実機で確認（手動）
- シミュレータを使う場面の決定（docs/decisions/operations.md「2026-12-24（CHAT-1224-MBF-08）」。「戻る」・履歴・シートの動きを変える指示のときだけ1回）は置き換えない。3段の順番に当てはめると、結果的にその場面だけで使うことになる
- 各段で確かめるものは次の表のとおり

| 段 | 確かめるもの | 担当 |
|---|---|---|
| 1. WebKit | ページの見え方、押した後の動き、文字の拡大、Chrome と判定したときの表示（iPhone の Safari・Chrome 共通） | 自動 |
| 2. シミュレータ（Safari） | 「戻る」・履歴・シートの動きを変えるとき、Safari の ‹ ボタンで戻る動き | 自動 |
| 3. 実機 | 左端からのスワイプ、日本語の変換の途中、Chrome 自体の画面（上下のバーとの重なり、メニュー、戻るボタン）、平野さんの端末の記録（★など）がある状態での見え方 | 平野さん |

- 1段目で足りればそこで終わる。「念のため実機で」の依頼はしない。頼むときは、1・2段目で確かめたことと、実機でしか分からない理由を添える
- 1段目を使う場面を、今の「位置で見せる変更」と「実機だけで起きる不具合の調べ」から、スマホの見た目や入力の部品を変える指示にも広げる
- `scripts/wk390.py` に「文字だけの拡大」と「iPhone の Chrome としての表示」の指定を足す
- 実機の読み上げ（VoiceOver。#186）は対象外で、今のまま変えない
- この内容の文書とスクリプトの変更は、Code がそのままマージしてよい（ガイド文の規則の変更を含めて承認）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| WebKit・シミュレータ・実機の使い分けが別々の文書・項にあり、自動で確かめられるものも実機の確かめとして報告・依頼されている | 推論的センサー: `.claude/rules/webkit.md` と `.claude/skills/verifier-mj/SKILL.md`（Code が変えたものから確かめ方を選ぶ所）。ガイド文: 順番と表の正を docs/notes/cloud-sessions.md に1つ置き、ほかの文書は参照にする | どの段が要るかは変えた中身で決まり、テストや hook では判定できない。CI で WebKit を動かす案（段2）は保留の決定（docs/decisions/operations.md「2026-12-22（CHAT-1222-SRV-86、#734）」） |
| 文字だけの拡大と Chrome としての表示を WebKit で見るには、毎回スクリプトを自分で書く必要がある | 計算的な道具: `scripts/wk390.py` の指定 | 1段目で見られる範囲が広がり、実機に頼むものが減る |

- チャット側の判断: 正の置き場所は docs/notes/cloud-sessions.md の「WebKit（Safari 相当）で撮る」の前の新しい節（見出しの文面は Code が決めてよい）
- チャット側の判断: シミュレータの台本の置き場所と手順（使うときに取り出して作業ブランチに置き、終わったら消す）は変えない。新しいワークフローは足さない
- iPhone の Chrome の描画は WebKit（2026-12-24 に web の記事と一覧で確かめた。日本では 2025年12月からほかのエンジンも認められているが、2026年10月の記事の時点で採用したブラウザは無い）。Chrome がエンジンを替えたらこの分け方を見直す、と正の節に1行書く
- 1段目で決めきれないと分かっているもの: 手元の字体は iPhone の Hiragino ではないので、1字の折り返しの際どい所（UIX のチャットの報告。要確認）。入力中のキーボードや Safari の上下のバーとの重なりは、どの段でも試していない。場面には足さず、決めきれない例が出たら平野さんに伺う、と書く
- 文字だけの拡大は、UIX のチャットが WebKitGTK 2.52.6 で `set_zoom_text_only(True)` と `set_zoom_level(1.3)` を使って見られたと報告している（要確認）。鳳凰戦のページの文字の最大の崩れ（docs/notes/houou-top.md の R-12）は、iPhone の Chrome の文字の拡大で見つかった
- 直す所の候補（2026-12-24 に語「実機・WebKit・シミュレータ」で見た。ほかにもあれば手順2で直す）: `.claude/rules/webkit.md`／`.claude/skills/verifier-mj/SKILL.md` の表の「ページの見た目」「入力の部品」の行／docs/notes/chat-routines.md「見た目・画面・入力の部品・新しいページ」の WebKit・プレビューで止まる指示・実機での確かめを頼む・「戻る」・入力の部品の各項／docs/notes/cloud-sessions.md の WebKit とシミュレータの2節／docs/new-page-checklist.md の公開の条件と公開後の確かめ／docs/notes/design.md の字体の見込みの行と「7. チャット側の決め方」／docs/notes/cloudflare.md「スマホ幅の異常をエミュレーションだけで見つけたら、起票の前に平野さんの実機で確かめる」／docs/handover.md の役割分担の表の「実機の確認」／docs/logs/_template.md の「未確認の項目」

## 手順
1. `scripts/wk390.py` に、文字だけの拡大の倍率と、iPhone の Chrome としての表示（UA。`mj-internal` は残す）の指定を足す。今までの呼び方はそのまま動くようにする。WebKitGTK を入れ、本番かプレビューの実際のページで、指定なし・文字の拡大・Chrome としての表示（`/start/` で Chrome のボタンが開くか）の3通りを撮って確かめ、結果をログの経過に書く
2. 3段の順番と表の正を docs/notes/cloud-sessions.md に置き、CLAUDE.md・docs/handover.md・docs/new-page-checklist.md・docs/instruction-template.md・docs/logs/_template.md・docs/notes/・`.claude/rules/`・`.claude/skills/verifier-mj/` を「実機・WebKit・シミュレータ」で洗い出して、食い違う記述を直す。同じ内容を2か所に書かず、正への参照にする。過去の記録（archive・ログ・決定・済んだ確かめの記録）は直さない。直した所と残した所を、理由つきの表でログの経過に書く
3. 上限のある文書は前後の bytes を測って経過に書く。`scripts/tests/` を通し、差分のレビューを CLAUDE.md「判断・作業の原則」のとおり行ってからマージする

## 止まる条件
- 直す内容が上の「決定」から外れる、または決定に無い規則の追加・変更が要る（マージせずに報告する）
- 差分が、手順2に挙げた文書・`scripts/wk390.py`・`scripts/tests/`・docs/decisions/・docs/logs/ の外に及ぶ。範囲の外（ほかのスクリプト・hook・ワークフロー）の食い違いは直さずに報告に書き、範囲の内の直しは進める
- `.claude/` の hook・settings の変更が要る
- 上限のある文書が警告域に入り、足した分を参照や統合で減らしても収まらない
- WebKitGTK で文字だけの拡大か Chrome としての表示ができない（できない指定だけ外して進め、表と文書をできる範囲に合わせずに、外したものを「判断が必要なこと」に書いてマージの前で止まる）
- 未マージの work/ ブランチが、直す行・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる所だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 3段の順番と表が1か所にあり、手順2の範囲の文書がそれと食い違わない
- `scripts/wk390.py` の3通りの結果がログにある
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-GDI-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。issue の指定は無し
- 未マージの work/ ブランチの重なり: docs/notes/design.md（1221-top・1224-mbf-menu・1224-srv・1224-yta-pub）、docs/notes/cloudflare.md（1223-tds・1224-mbf-menu・1224-yta-pub）、docs/new-page-checklist.md（1221-top・1223-gmf）、docs/notes/static-generation.md（1221-top・1224-mbf-menu・1224-yta-pub）、docs/notes/saikyo-page-design.md（1223-snu-page・1223-tds・1224-mbf-menu・1224-srv）、docs/notes/houou-top.md（1223-tds）、docs/handover.md（1224-yta-pub）。どれも直す行と別の行なので、外したものは無い

### 1. `scripts/wk390.py`

- 足した指定: `text=<倍率>`（文字だけを拡大）、`chrome`（UA を iPhone の Chrome にする。`mj-internal` は残る）。`dark`・幅の指定と、指定なしの動きは変えていない。検査は `scripts/tests/test_wk390.py`（2件）
- WebKitGTK 2.52.6 をコンテナに入れ、本番のページを幅 390px で撮った:

| ページ | 指定 | 結果 |
|---|---|---|
| `/houou/` | なし | ルートの字 16px、h1 の高さ 35px |
| `/houou/` | `text=1.3` | ルートの字 20.8px、h1 の高さ 45px。字だけが大きくなり、幅 390px のまま横のはみ出し無し（scrollWidth 390） |
| `/start/#5` | なし | Safari・Chrome のボタンはどちらも閉じている（UA が Linux で、iPhone と判定されない） |
| `/start/#5` | `chrome` | Chrome のボタンが開き、iPhone の手順が出る（`aria-expanded` が true） |

- `/start/#5` で probe から Chrome のボタンを `click()` すると、押した後の形も撮れた
- 前提の（要確認）2件: 文字だけの拡大は `set_zoom_text_only(True)`・`set_zoom_level(1.3)` でできた。手元の字体は、`Hiragino Sans` を引くと Inter、日本語の字は WenQuanYi Zen Hei で、iPhone の Hiragino ではない
- 確かめていないこと: iPhone の Chrome の文字の拡大が、これと同じ計算か（文書にもそう書いた）

### 2. 文書

正は docs/notes/cloud-sessions.md「iPhone での確かめの順番」（新しい節）。

直した所:

| 場所 | 前 | 後 |
|---|---|---|
| cloud-sessions.md「WebKit（Safari 相当）で撮る」 | いつ使うかは rule | いつ使うかは正の節。新しい指定と、押した後の撮り方を足した |
| `.claude/rules/webkit.md` | 位置で見せる変更だけ。CSS と `marks.js` で読み込む | スマホの見た目・入力の部品。すべての CSS と、`assets/`・`start/`・最上位のページの JS（`navbar.js` など5つ）で読み込む |
| `verifier-mj/SKILL.md` の表 | 入力の部品は「iPhone の実機の分は報告」 | WebKit で行い、実機でしか分からない分だけ報告。見た目の行に WebKit、シミュレータの行を足した |
| chat-routines.md の WebKit・確かめを頼む・入力の部品の3項 | 位置で見せる変更だけ／実機を頼む範囲の決めが無い／実機の確かめは Code ではできない | 広げた場面／3段目だけ／WebKit で確かめさせ、残りだけ頼む |
| new-page-checklist.md の公開の条件・公開後の確かめ | 平野さんの実機での最終確認・実機で navbar から | 正の節の順・Chromium と WebKit で本番を開く |
| design.md の字体の見込み・スクショの頼み方 | 最終は実機で見る | WebKit でも見て、際どい所は正の節。頼むものは3段目だけ |
| cloudflare.md の本番の見え方・スマホ幅の異常 | 見え方は確かめられず、目視は平野さん／起票の前に実機 | 本番を Chromium と WebKit で開く／起票の前に WebKit |
| houou-top.md「字の大きさへの連動」 | 文字の拡大は再現できない。実機は平野さん | WebKit で文字だけを拡大して見る |
| saikyo-page-design.md の残っている確認事項 | 実機での見え方と操作 | iPhone での見え方と操作（順番は正の節） |
| handover.md の役割分担 | 実機の確認 | 実機でしか分からないことの確認。「最終更新」に1行足し、古い1行を外した |
| `_template.md` の「未確認の項目」 | 決めが無い | 実機に残すのは3段目に当たるものだけ |
| chat-side-operations.md の「本番の見え方」の行 | 平野さんの目視か、Claude Code の headless Chrome | Claude Code の Chromium と WebKit（実機に頼むものは正の節） |
| skills.md の rule の表・static-generation.md の `wk390.py` | 前の場面・前の指定 | 今の形 |

残した所:

| 場所 | 理由 |
|---|---|
| cloud-sessions.md のシミュレータの節、chat-routines.md の「戻る」の項 | 2026-12-24（CHAT-1224-MBF-08）の決定のまま。正の節と合う |
| chat-routines.md の「プレビューで止まる指示」・実機の結果が食い違ったときの項 | 「実機でしか分からない所だけを頼む」で正の節と合う／頼んだ後の扱い |
| new-page-checklist.md の過去のページの表、site-findings.md・video-mtsuku.md・static-generation.md の実機比較・pro-pages.md・design.md の行全体のリンク・skills.md の実機で確認済み | 済んだ確かめの記録・事実 |
| saikyo-page-design.md の「境目を測り直すなら実機のフォントで」 | 字体の幅の話で、手元の字体では測れない |
| branch-operations.md の「実機で確かめていないこと」 | ログのどの欄に書くかの規則で、確かめる順番ではない |
| a11y-manual-check.md・handover.md の #186 の行 | 実機の読み上げは対象外 |
| ryoei-world.md の「iPhone での実測は平野さんの確かめ」 | 描画の速さの計測の記録（2026-11-03） |
| CLAUDE.md・instruction-template.md | 3つの語が無い |

### 3. 上限のある文書

| 文書 | 前 | 後（バイト） | 警告域 |
|---|--:|--:|--:|
| docs/handover.md | 23,444 | 23,551 | 25,600 |
| docs/notes/chat-side-operations.md | 22,863 | 22,951 | 25,600（純増の検知は 23,552） |
| `.claude/rules/*.md` の合計 | 4,061 | 4,352 | 8,192 |

CLAUDE.md（23,110）・instruction-template.md（9,377）は変えていない。

### 自己レビュー（サブエージェント）

1回目（de54a6e748）:

| 指摘 | 扱い |
|---|---|
| 要修正: chat-side-operations.md の「本番の見え方」の行が「平野さんの目視」のまま（3つの語が無く、洗い出しに掛からなかった） | 直した |
| 要修正: `webkit.md` の読み込みの対象に、最上位と `start/` の JS が無い | 足した |
| `webkit.md` の `style.css` は `**/*.css` に含まれる | 消した |
| `_template.md` に足した文が、元の文と理由の間に入っている | 後ろへ移した |
| ryoei-world.md の iPhone の計測が「残した所」の表に無い | 表に足した |
| design.md のスクショの頼み方に「文字の大きさの段階」が残る | 見送り（頼むときの書き方で、確かめる順番ではない） |

2回目（de54a6e748..ce6f9fb940）: 要修正は無し。任意1件（`wayhome_episodes.js` が rule の対象に無い）は見送り（検索欄の無いページで、見た目は CSS の側で読み込まれる）

### 検査とマージ

- cloudflare が進んだので取り込んだ（衝突なし）。その後のテストの全件: 4503 件 OK。check-assets: run 51501155991、7e950bc720、success
- マージの push の範囲: `a77f1b9f70..7e950bc720`

## 報告

- 状態: 完了
- ブランチ: work/1224-gdi-iphone
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1224-GDI-16.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1224-gdi-iphone
- 確認用URL: なし（文書と手元の道具だけで、サイトの表示は変わらない）
- マージ: 済（7e950bc720）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目:
  - 正は docs/notes/cloud-sessions.md「iPhone での確かめの順番」。`wk390.py` の3通り（指定なし・`text=1.3`・`chrome`）は、本番のページで動いた
  - 文字の拡大は、iPhone の Chrome の拡大と同じ計算かを確かめていない（文書にもそう書いた）。食い違いが出たら、WebKit の結果と iPhone の画面を比べる
  - 仮置き: `.claude/rules/webkit.md` を読み込む対象を、すべての CSS と、`assets/`・`start/`・最上位のページの JS に広げた（場面を広げる決定に合わせるため）／ほかの案: 今までの CSS と `marks.js` だけ／戻し方: rule の先頭の `paths` を戻す
  - CLAUDE.md「判断・作業の原則」は「ブラウザでの本番の見え方」を、セッションから到達できない例に挙げたまま。実際は Chromium と WebKit で開ける。3つの語が無く、届かない領域の例として書かれた文なので、直していない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8b65b25d）: https://github.com/retroeater/mj-logs/tree/main/guide/8b65b25d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8b65b25d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526f4e91.md
