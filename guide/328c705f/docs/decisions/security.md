# セキュリティ（点検・診断・道具、#598 系）

Cloudflare の Security Overview の提案（security.txt など）の見送りは `cloudflare.md` にある。

## 2026-10-17（CHAT-1017-SEC-01）

- サイトのセキュリティ・脆弱性診断と対策を実施する（#598）
- Anthropic 公式の Security Guidance プラグインを導入する。まず claude.ai のプラグイン一覧で有効にし、クラウドセッションで動くかを確かめる（動かなければ対応は別途チャットで判断）
- 最初の一手は、ryoei.pro 固有の攻撃面の点検（CHAT-1017-SEC-01）。深い診断（Claude Security プラグイン）はプラグインの動作確認の結果を見てから判断する
- CSP（#9）は今回のスコープに入れない。#9 の後にセキュリティ点検を再度行う
- コミュニティ製のセキュリティ系プラグイン（securitymaxxing・OWASP Security Audit・Dependency Sentinel 等）は入れない（公式2つで足りる）

## 2026-10-18（CHAT-1018-SEC-02）

- 中-1（`/api/ask` の守りが `Origin` と D1 の回数だけ）: リスクは受容する（費用の上限は1日 200問×2呼び出しで固定済みで、最悪でも「その日使えない」だけ）。平野さんが Cloudflare のダッシュボードで `/api/ask` への Rate limiting rule を足す（手作業）。Turnstile（#543）は再開しない
- 中-2: 書籍の JSON-LD の `<` を逃がす。再生成の差分がその箇所だけなら本番の `books/` も更新する（凍結中でも可）。ほかに差分が出るならスクリプトの直しだけにする
- 中-3: http/https 以外の URL をリンクにしない共通の関数を `scripts/lib/` に置き、指摘の全箇所（JS 1か所を含む）に当てる。全ページの再生成で差分0を確かめる
- 中-4・中-5（第三者 action の SHA 固定・`secrets: inherit`・書き込み権限・`permissions` の無いワークフロー、zizmor の template-injection High 4件）: #564 の段④が終わるまで待ち、別の指示（SEC-04）で行う
- CI の検査ワークフロー: zizmor・pip-audit・履歴の鍵の走査を `workflow_dispatch` のみのワークフローとして作る。月1回の起動は #564 の段④の後に `workers/scheduler/schedule.json` に足す
- Security Guidance プラグインのコミット・停止時の LLM レビューは動かさない（クラウド環境に `ANTHROPIC_API_KEY` を置かない）。編集ごとのパターン照合だけで当面よしとする
- Claude Security プラグイン（深い診断）: 平野さんが claude.ai で有効にし、SEC-02 の直しの後に別の指示（SEC-03）で1回だけ `workers/`＋`scripts/lib/` を対象に走らせる → 置き換え: 2026-10-18（CHAT-1018-SEC-05）
- Mozilla HTTP Observatory の採点（2026-10-18、平野さんがブラウザで実施）: B（70/100、12項目中10合格）。減点は CSP 未実装（−25）と Subresource Integrity 未実装（−5）だけ。SRI は #9（CSP）と一緒に扱う。Cross-Origin-Opener-Policy・Cross-Origin-Embedder-Policy と HSTS の preload 登録は見送る

## 2026-10-18（CHAT-1018-SEC-05）

- Claude Security プラグインを claude.ai で有効にし、SEC-02 の直しの後に1回だけ `workers/`＋`scripts/lib/` を対象に走らせる。2026-10-18 に `workers/`・`scripts/lib/`・`assets/houou_ask.js` を medium で実行した（指摘0件、#598）（2026-10-18 の CHAT-1018-SEC-02 の決定を置き換える）

## 2026-10-18（CHAT-1018-SEC-06）

- 作成済みのトークン・サービスアカウントの一覧を棚卸しし、どこかで管理する仕組みを作る。中身はこれから決める（#601）
- GitHub の fine-grained のトークン `mj-actions-dispatch`（期限なし、約2か月未使用）は削除した（平野さん）
- `mj-logs-sync`（期限なし、`MJ_LOGS_TOKEN` と見込む）は、`sync-logs.yml` の削除（#298）のときに mj の Secret `MJ_LOGS_TOKEN` と一緒に消す
- `mj-scheduler`・`mj-read-for-mj-logs` は推奨どおり（対象は mj・mj-logs だけ、期限 2027-10-05）。再発行の予定はカレンダー「ryoei.pro」に入れた
- GitHub アカウントの 2FA は有効（Authenticator app・GitHub Mobile・Passkeys、リカバリーコード確認済み）。SMS は外した

## 2026-10-18（CHAT-1018-SEC-07）

- `/api/ask` に Cloudflare の Rate limiting rule「Throttle /api/ask (#598)」を足した: POST `/api/ask`、IP ごと、1分に5回を超えたら Block 10分、順序 Last（#598 中-1。Pro の枠は 2/2 で埋まった）
- その応答は Cloudflare 既定の 429 のままにする（`assets/houou_ask.js` は上限の JSON を「翌0時から受け付けます」と出し、10分で解ける Block と食い違うため）
- Claude Security プラグインは定期では回さない。`workers/` を大きく変えたときに Scan changes、#9 の後の再点検で1回回し、その時点の使用量を見て今後の間隔を決め直す → 置き換え: 2026-10-20（CHAT-1020-SEC-15）
- GitHub の Secret scanning／Push protection は、個人の private リポジトリでは使えないので見送る。代わりは `security-check.yml` の履歴の走査（#300）
- Actions の Workflow permissions の既定は、SEC-04 で各ワークフローに `permissions` を明示し、PR を作るワークフローが無いことを確かめてから、平野さんが読み取りだけにし、PR の作成・承認の許可を外す（先に変えると `permissions` の無い `regenerate-page.yml` の push が止まる）
- GitHub と Cloudflare のアカウントの 2FA は認証アプリにそろえた（GitHub は SMS を外し、Cloudflare はメールの 2FA を外した）

## 2026-10-18（CHAT-1018-SEC-08）

- 認証情報の台帳（#601）の項目に、各認証情報の期限を含める
- 台帳の棚卸しは四半期に1回行う（毎月にはしない）

## 2026-10-18（CHAT-1018-PRV-01）

- ryoei.pro のスプレッドシートは、すべて非公開（一般的なアクセスを「制限付き」）にして、非公開のフォルダへ移す（#557。2026-10-13 の「基本は非公開のフォルダに置く」の続き）
- 非公開への切り替えで開発の進め方に問題が出る点は、先に手当てする（その調べを CHAT-1018-PRV-01 で始めた）

## 2026-10-18（CHAT-1018-SEC-09）

- #300（秘密のコミットの検知）をクローズする（Secret scanning／Push protection は使えず、代替は `security-check.yml` の履歴の走査）
- 将来の見直しは、#9 の後の再点検で「Secret scanning／Push protection が個人の private リポジトリで使えるようになっていないか」を確かめる形で拾う

## 2026-10-18（CHAT-1018-PRV-02）

- 生成のシートの読み取りは、gviz・htmlview・CSV エクスポートをやめ、すべて Sheets API に替える（URL にトークンを付ける形は採らない。#557）
- 読むアカウントは、読み取り専用のサービスアカウントを新しく作る（`live-channel-writer` は使い回さない）。手順は docs/notes/sheets-reader.md
- Google Charts 依存の4ページ（ouka_ranking・ouka_results・wrc_ranking・wrc_results）は、ouka/（#591）・jwrc/（#599）の公開で転送して廃止する。静的な生成には作り直さない。「R_タイトル戦_成績」を非公開にするのは、その転送の後
- Claude Code の環境でシートを直接読めなくなった後の確かめは、読むだけのワークフローで行う（`regenerate-page.yml` に dry_run・check の入力を足す。値はジョブのログに出さない）。Claude Code の環境に鍵は置かない

## 2026-10-18（CHAT-1018-SEC-04）

- SEC-04 は WFL（#564）の段④より先に、別の指示で行う。段④は SEC-04 のマージを待ってから着手する
- #598 の中-4（第三者 action の SHA 固定と `.github/dependabot.yml`）・中-5（`secrets: inherit` を明示に、書き込み権限を job 単位に、`permissions` の無いワークフローに明示）・低-1（`run:` の `${{ }}` を env 経由に）・低-2（push しない checkout に `persist-credentials: false`）を直す
- `.github/dependabot.yml` は SHA 固定と同時に入れる。Dependabot security updates は Off のまま
- Workflow permissions の既定（Read and write・PR の作成と承認の許可あり）は、SEC-04 のマージの後に平野さんが手で読み取りだけにし、許可のチェックを外す
- `mj-scheduler` の参考（CHAT-1018-SEC-05）も一緒に直す

## 2026-10-18（CHAT-1018-SEC-10）

- Settings → Actions の Workflow permissions の既定を読み取りだけにする（PR の作成・承認の許可も外す）のは、2026-10-19 04:00 JST の run-daily の定期実行が success になったのを確かめてから、平野さんが手で行う（SEC-04 の Secret・permissions の確かめと、既定の切り替えの確かめを混ぜないため）
- Dependabot のメジャー版の上げの PR（初回の #602〜#607）は閉じる。`.github/dependabot.yml` でメジャー版を対象外にし、マイナー版・パッチ版だけを受ける。メジャー版は認証情報の台帳の四半期の棚卸し（#601）でまとめて見る
- SEC-04 で Code が指示から変えた点（`dependabot.yml` の `directories: ["/", "/.github/actions/*"]`、`cooldown: default-days: 7`、範囲外のテストの1行の直し 892bde4ae）はそのまま受け入れる

## 2026-10-19（CHAT-1019-OUK-26）

- Google Charts を読むページが0になったことを確かめて、#7 を閉じる（#582 で旧ページを消したため）
- #9（CSP）には、`www.gstatic.com` が不要になったことと、外部から読んでいるドメインの一覧をコメントで残す。CSP を書く作業は SEC のチャットが行う
- 作業中の回答: なし

## 2026-10-19（CHAT-1019-SEC-11）

- #9（CSP）は SEC のチャットで進める（#7 が閉じて、待つものが無くなったため）
- 2段で進める: 段1 で `Content-Security-Policy-Report-Only` を入れて違反を実測し、違反が無いのを確かめてから段2 で本番の CSP に切り替える。段2 の後に、予定していたセキュリティの再点検と Claude Security の1回の実行を行う（docs/notes/security.md「次回の手順」）
- #9 の「状況: 待ち」のラベルは外す
- 作業中の回答: なし

## 2026-10-19（CHAT-1019-SEC-12）

- スタイル: typed.js のカーソルの CSS を index.css に移し、typed.js に `<style>` を足させない（`style-src-elem` のハッシュを無くす）。`style-src-attr 'unsafe-inline'` は残す。古いブラウザ向けの予備として `style-src` に `'unsafe-inline'` を置く
- SRI（Observatory −5、Web Analytics の `beacon.min.js` に `integrity` が無いこと）は直さない。Cloudflare は同じ URL で中身を更新し、版を固定すると全ページの作り直しが要り、配信元の Cloudflare 自身から守ることにしかならないため。読み込み先は CSP の `script-src` で絞る
- `img-src` は `'self' data: https:` にする（選手の写真の URL はシートから来るので、列挙すると新しいドメインの写真が黙って表示されなくなる。画像はスクリプトとして動かない）
- 段2 はすぐ行う。切り替えの後に、平野さんが iPhone の Safari でトップ・大会のページ1つ・jpml_pros.html の表示を確かめる。崩れていたら CSP の行を外して戻す
- 作業中の回答: なし

## 2026-10-19（CHAT-1019-SEC-13）

- 平野さんが iPhone の Safari で本番（トップ・大会のページ・jpml_pros.html）を確かめ、表示の崩れは無かった。#9 を閉じる
- cloudflare/security-audit-skill（ https://github.com/cloudflare/security-audit-skill ）は導入しない。Claude Security プラグインと役割が重なり（多エージェントの監査と検証。2026-10-18 の実行で指摘0件）、ryoei.pro の攻撃面（`workers/`・`scripts/lib/`・`assets/houou_ask.js`）には重すぎ（1回のトークンが Claude Security 以上で、作者が複数回の実行を勧める）、実行に OS レベルのサンドボックスが要りクラウドセッションでは満たせないため。2026-10-17 の「コミュニティ製のセキュリティ系プラグインは入れない（公式2つで足りる）」の範囲内
- 作業中の回答: なし

## 2026-10-19（CHAT-1019-SEC-14）

- #9 の後の再点検と Claude Security の1回の実行を、2026-10-19 にすぐ行う。2026-10-19 に (a)〜(h) の再点検（`security-check.yml` の zizmor 58 件・pip-audit 0・履歴の新規 0）と、Claude Security を `workers`・`scripts/lib`・`assets/houou_ask.js`（67 ファイル）に medium で1回実行した（指摘0件、約8分。結果は #598）
- cloudflare/security-audit-skill はこの再点検でも使わない（2026-10-19 の CHAT-1019-SEC-13 のとおり）
- 作業中の回答: なし

## 2026-10-20（CHAT-1020-SEC-15）

- 再点検（CHAT-1019-SEC-14）の直しは2本に分ける: (1) Worker（低-10・低-4）＝CHAT-1020-SEC-15、(2) 生成とフロント（中-3 の残り・低-6・低-7・低-8 後半）＝次の指示（SEC-16）。低-3（CI の `packages:` の版の固定）は #564 か Dependabot の扱いと合わせて別に行う。低-5（答えの文の検証）は直さない（影響が質問した本人の画面だけのため）（#598）
- Claude Security は定期では回さない。`workers/` を大きく変えたときの Scan changes に加え、再点検（年1回か大きな変更の後）のときに1回回す。使用量はセッションから見えないので、次に回すときは平野さんが直前・直後に claude.ai の Settings → Usage のスクリーンショットを撮り、%の差で量る（2026-10-18 の CHAT-1018-SEC-07 を置き換える）
- CHAT-1020-SEC-15 のマージは承認済み（条件付き）
- 確認の結果（決定ではない。平野さんの画面での確認、2026-10-20）: Mozilla HTTP Observatory の取り直しは A+（105/100、12項目中11合格。前回 B 70/100）。スキャンは 2026-10-19 12:20 GMT（本番の CSP を入れた後）。不合格は Subresource Integrity（−5、直さない決定のまま〈2026-10-19 の CHAT-1019-SEC-12〉）だけ。CSP の分析で ✕ が付いたのは「style-src に 'unsafe-inline'」と「default-src が 'none' でない」の2つで、点数には効かず、どちらも SEC-12 で意図して残した形（平野さんが渡したレポートの PDF をチャット側が読んで確かめた、CHAT-1020-SEC-18）。GitHub の Settings → Advanced Security に Secret scanning／Push protection の項目は無い（個人の private リポジトリではまだ使えない。代わりは引き続き `security-check.yml` の履歴の走査）。Actions の Workflow permissions の既定は 2026-10-19 12:59 に読み取りだけにし、PR の作成・承認の許可を外した（CHAT-1018-SEC-10 の予定の実施）
- 作業中の回答: なし

## 2026-10-20（CHAT-1020-SEC-16）

- 低-8 後半（`scripts/generate_jpml_pros.py` の選手リンクの `?name=`）は、`&`・`#`・`%`・`+`・空白だけを逃がし、日本語はそのまま残す（全部を `%E6…` の形にはしない。jpml_pros.html の 671 件のリンクを変えないため）（#598）
- `workers/ask/src/index.mjs` の 404・405 の応答に `x-content-type-options: nosniff` が無い件は、次に `workers/ask` を変える指示で一緒に直す（#598）
- CHAT-1020-SEC-16 のマージは承認済み（条件付き。直す前と直した後の全ページの生成物の差分が0件であること）
- 作業中の回答: なし

## 2026-10-20（CHAT-1020-SEC-17）

- #598 の残りを新しい issue（#619）に起票してから、#598 を閉じる（案A。低-3 を #564 に移す案は採らない）
- #619 に入れるのは3件: (1) 低-3 CI の `packages:` の版の固定（requirements 化。#564 か Dependabot の扱いと合わせる）、(2) `workers/ask/src/index.mjs` の 404・405 の応答の `x-content-type-options: nosniff`（次に `workers/ask` を変える指示で一緒に直す）、(3) 参考: `assets/houou_ask.js` の `image.src = thumb` が scheme を確かめない（`img` なので実行されず CSP の `img-src` でも制限される。直すなら (2) か `assets/houou_ask.js` を触る指示のついでに）
- 作業中の回答: なし

## 2026-10-21（CHAT-1021-PRV-04）

- 連盟員名簿（`meibo.SPREADSHEET_ID`、題「20261016_連盟員名簿0.75」）は連盟公式のもので平野さんの持ち物ではなく、非公開化の対象外。今の共有（リンクを知っている全員が閲覧可）のまま読み取りを続ける（2026-10-18 の決定）
- スプレッドシートの題の「R_…」への付け替えは意図したもの（「ryoei.pro_」が長いため）。コードのコメントに残る旧名は、切り替えの作業の中で今の題に直す（2026-10-18 の決定）
- 手順書（docs/notes/sheets-reader.md）の手作業は済んだ: Google Sheets API は有効、サービスアカウント `sheets-reader` を作成（ロールなし）、Secret `SHEETS_READER_SA_KEY` を登録。名前は手順書の案のまま。「20210430_「孤立牌」と「1メンツ+1」の比較」を `sheets-reader` に閲覧者で共有（一般的なアクセスは変えていない）
- 本番に影響を出さないため、検証は本番のシートではなく別の非公開のシートで行う。検証用のスプレッドシート「R_検証_sheets-reader」を Private のフォルダに作り、一般的なアクセスは「制限付き」、`sheets-reader` に閲覧者で共有した（ID は `scripts/check_sheets_reader.py` の `VERIFY_ONLY_SPREADSHEET_ID`）
- 確かめのための手動実行だけのワークフロー（`check-sheets-reader.yml`）を cloudflare へマージしてよい

## 2026-10-21（CHAT-1021-SEC-19）

- mj の Actions の Secret `MJ_LOGS_TOKEN` と GitHub の fine-grained PAT `mj-logs-sync` を削除した（平野さんの手作業。2026-10-18〈CHAT-1018-SEC-06〉の「`sync-logs.yml` の削除〈#298〉のときに一緒に消す」が済んだ。参照0件は CHAT-1021-BIL-02 で確かめた）。認証情報の台帳 #601 から外した。残っている GitHub の PAT は `mj-read-for-mj-logs`・`mj-scheduler` の2つ
- 作業中の回答: なし

## 2026-10-21（CHAT-1021-PRV-05）

- 本番のブックを sheets-reader に共有する方法は、フォルダごと。ただし「Public」「Private」ではなく専用のフォルダを用意する
- 専用フォルダ「【本番環境】」を用意し、一般的なアクセスを「リンクを知っている全員（閲覧者）」、`sheets-reader` を閲覧者にした。すべてのブックをこのフォルダへ移した（平野さん、09:58 に完了の連絡）
- 切り替えの進め方は「一括＋差分0」: `lib/sheets.py` の中身を Sheets API に替え、全ページの再生成で差分0を確かめてマージする。最後に専用フォルダの一般的なアクセスを「制限付き」にして、中のブックをまとめて非公開にする
- PRV-04 の手動実行のワークフロー（`check-sheets-reader.yml`）を、コードが読む全ブックを対象に広げて cloudflare へマージしてよい

## 2026-10-21（CHAT-1021-PRV-06）

- 生成の読み取りは gviz・htmlview・CSV エクスポートをやめ、すべて Sheets API に替える。読むアカウントは読み取り専用の `sheets-reader`。Claude Code の環境に鍵は置かず、確かめは読むだけのワークフロー（`regenerate-page.yml` の dry_run・check）で行い、値はジョブのログに出さない（2026-10-18 の決定の再掲）
- 切り替えは「一括＋差分0」。`lib/sheets.py` の中身を Sheets API に替え、全ページの再生成で差分0を確かめてマージする。最後に専用フォルダ「【本番環境】」の一般的なアクセスを「制限付き」にして、中のブックをまとめて非公開にする（平野さんの手作業）
- 新旧のコードで同じ時点に全ページを生成して差分が0なら、cloudflare へマージしてよい
- 「R_AIボット」（`ASK_SHEET_ID`）には質問の本文などのセンシティブな内容は入っていないので、専用フォルダに置いたまま、他のブックと同時に非公開にする（CHAT-1021-PRV-05 の報告の「急ぎでフォルダの外へ戻す」を置き換える）
- 連盟員名簿（`meibo.SPREADSHEET_ID`）は専用フォルダへ移していない（連盟公式のファイルで、平野さんの管理ではない）。今の共有（リンクを知っている全員）のまま、sheets-reader で読む

## 2026-10-21（CHAT-1021-PRV-07）

- 専用フォルダ「【本番環境】」の一般的なアクセスを「制限付き」にした（平野さん）
- check-sheets-reader の期待値・テスト・docs の変更を cloudflare へマージしてよい

## 2026-10-22（CHAT-1022-PRV-08）

- 元の「Public」フォルダは平野さんが削除した（2026-10-21。本番のブックは削除の前に専用フォルダへ移してあり、CHAT-1021-PRV-07 で全冊を sheets-reader で読めることを確かめた後）
- 作業中の回答: なし

## 2026-10-22（CHAT-1022-PRV-09）

- #557 を閉じる
- 残りの「Sheets API の 1分あたりの上限（429）の待ちの様子見」は、予約実行が長引いたときに別の issue を起票する（今は起票しない。「閉じる時点で残る作業は別の issue に起票する」より、この決定を正とする）
- （元の「Public」フォルダの削除は CHAT-1022-PRV-08 の節に記録済み）

## 2026-11-01（CHAT-1101-MCK-30）

- 案（a）: `_headers` の CSP の `connect-src 'self'` を `connect-src 'self' https://cloudflareinsights.com` にする（Web Analytics の手動のビーコンの送り先、CHAT-1101-MCK-24）。本番で確かめる前提でマージしてよい
- 未実施: 未マージの work/1028-lgn・work/1029-lgn-page が `_headers` の同じ行を変えていたため、0章ゲートで止めた（判断待ち）
- 作業中の回答: なし

## 2026-11-01（CHAT-1101-MCK-33）

- CHAT-1101-MCK-30 の案（a）（CSP の `connect-src` に `https://cloudflareinsights.com`）を、未マージの LGN のブランチ（work/1028-lgn・work/1029-lgn-page）より先に入れる。0章ゲートの重なりは承知のうえとする（MCK-30 の「未実施」はこれで実施）
- LGN のブランチを後で取り込むときの `_headers` の衝突は「CSP の行の中身は cloudflare 側、末尾の改行と `/log/*` の規則は LGN 側」で解いてよい（MCK のチャットが LGN のチャットへ伝える）
- マージしてよい
- 作業中の回答: なし

## 2026-11-02（CHAT-1102-MCK-36）

- CSP の確かめ方を規則にする（CHAT-1101-MCK-24 の「判断が必要なこと」の3つ目）。CSP（`_headers`）を変えたら、マージ後に実際のブラウザで外部への送信が CSP の違反なしに通ることを確かめる（docs/notes/cloudflare.md「配信設定」の CSP の段落）
- マージしてよい
- 作業中の回答: なし

## 2026-11-04（CHAT-1104-PIL-01）

- Pillow を今すぐ 13.0.0 に上げる（Dependabot alerts、#660）。版とハッシュの照合（`--require-hashes`）の形は保つ。`docs/decisions/pros.md` の 2026-10-31（CHAT-1031-PRO-04）の「同じ版（12.3.0）」はこの版に読み替える
- `.github/dependabot.yml` に pip を足すことはこの指示ではしない。四半期の棚卸し（#601）までは待たない（Dependabot のメジャー版を棚卸しでまとめて見るのは github-actions の PR の扱いで、今回は手で上げる）
- マージの承認の条件: (1) 差分が `scripts/requirements-ogp.txt`（版とハッシュ）と、非互換への対応で変えた Pillow を使うスクリプト・そのテスト・docs だけ (2) テストがすべて成功 (3) 帰り道の OGP 画像を 13.0.0 で作り直しても、コミット済みの画像と寸法が同じ (4) 作業ブランチで `regenerate-page.yml` の帰り道の手順を dry-run で動かして success。(4) は dry-run では帰り道の手順が動かないため、2026-11-04 に案A へ読み替えた（下の CHAT-1104-PIL-02）
- 作業中の回答: なし

## 2026-11-04（CHAT-1104-PIL-02）

- CHAT-1104-PIL-01 のマージの条件 (4) は案A で読み替える: 手元の Python 3.12 の venv に `--require-hashes -r scripts/requirements-ogp.txt` で入り、`render_ogp()` の出力がコミット済みとバイト一致したことで代える
- マージの直後に cloudflare で `regenerate-page.yml` を `target_page: all`・dry-run なしで手動実行し、帰り道の手順（`id: build_wayhome_ogp`）がランナーで success になることを確かめる
- マージは承認済み。案B（作業ブランチで dry-run なしの実行）・案C（画像だけを作る入力をワークフローに足す）は採らない
- 作業中の回答: なし

## 2026-11-04（CHAT-1104-ACF-36）

- Sheets API の 429 の件を、別の issue として今起票する（2026-10-22 の CHAT-1022-PRV-09 の条件に当たった）→ #662。対策は #662 で決める
- 作業中の回答: なし

## 2026-11-04（CHAT-1104-ACF-37）

- #662 の対策は段階を分けて進める。先に計測と可視化（`lib/sheets.py` の呼び出し数・待ちの出力と、全ページの生成1回の計測）を行い、数が出てから対策を決める
- 作業中の回答: なし

## 2026-11-04（CHAT-1104-ACF-39）

- work/1104-acf-count（CHAT-1104-ACF-37 の `lib/sheets.py` の呼び出し数・待ちの出力）を cloudflare へマージしてよい。条件は、cloudflare を取り込んだ後にテストが通ることと、差が計測の変更・docs・ログの範囲に収まること。#662 の対策は別の指示
- 作業中の回答: なし

## 2026-11-04（CHAT-1104-ACF-40）

- #662 の対策として、ページをまたぐ読み取りのキャッシュを自律開発で進める
- 範囲はキャッシュだけ。batchGet（同じブックの複数タブを1回で読む）は入れない（効果を見てから別に判断）
- ACF-37 で足した「呼び出しのたびの1行」（`Sheets API の読み取り: …`）は消し、ページごとの要約の行（`Sheets API の呼び出し: …`）は残す
- マージの条件 (1)〜(3)（取り込み後のテスト・作業ブランチの dry_run・all・compare_ref で新旧の差分0かつ飛ばしたページ0・新しい側の呼び出しの総和 150 以下）をすべて満たせば、プレビューを待たずに cloudflare へマージしてよい
- 作業中の回答: なし

## 2026-11-05（CHAT-1105-ACF-42）

- #662 を閉じる
- batchGet・Sheets API の上限の引き上げ申請・共通の concurrency group は今は行わない。キャッシュの後も 429 でページを飛ばすことが起きたら、新しい issue で扱う（チャット側の提案を平野さんが選んだ。ACF-42 の時点ではチャット側が選択肢の説明に足した方針だったが、2026-11-05 に単独の問いで平野さんの決定と確認した、CHAT-1105-ACF-43）
- 作業中の回答: なし

## 2026-11-30（CHAT-1130-SCG-01）

- Anthropic の記事「The enterprise guide to securing coding agents」を今の運用と照らし、次の A〜D を進める
  - A: hook（mj-git-guard）が落ちたときに「通す」にならないようにする
  - B: mj-logs へ写す前に、秘密の値の走査を入れる
  - C: Claude の GitHub App の対象リポジトリが必要な分だけかを、ダッシュボード側の確認に足す
  - D: 外部の文章を Claude API に渡すワークフローを、点検の観点に足す
- E（GitHub Actions から Google への認証を、JSON の鍵から Workload Identity Federation に替える）は今は行わず、#601 の棚卸しへ回す
- マージは条件（取り込み後のテスト・足したテストが直す前に落ちる・hook が効いた状態で git 操作が通る・同期の対象の走査の当たりが0件か既知・レビューの指摘が残っていない）をすべて満たせば行ってよい
- 作業中の回答: なし

## 2026-11-30（CHAT-1130-SCG-02）

- 確認の結果（決定ではない。平野さんの画面での確認、2026-11-30）: Claude の GitHub App（GitHub の Settings → Applications）の Repository access は「Only select repositories」（「All repositories」ではない）。選ばれているのは3つで、mj・mj-logs と、ryoei.pro 以外の用途の private リポジトリ1つ（平野さんが Claude の別のプロジェクトで今も使っている。名前は書かない）。3つとも使用中で、対象は使う分だけ。変えない
- 作業中の回答: なし

## 2026-12-04（CHAT-1204-PCR-01）

- 2026-12-03: `fetch-gsc.yml`・`update-live-channel.yml`（#668 と同じく、書き込みの資格情報を持ったまま pip install する形）は PRP の系列では直さず、セキュリティ点検の系列が #668（`regenerate-page.yml`）と同じ直し方で直す（PRP のチャットからの伝言）
- 2026-12-04: マージは条件付きで承認。次をすべて満たせば Code がそのまま cloudflare へマージする: テスト（Python・Node すべて）が全部通る／2本とも作業ブランチでの手動実行（書き込まない入力）が success／push の段を手元の bare リポジトリの4通り（変更あり・変更なし・リモートが先行・横取り）で確かめる／zizmor の指摘の件数が origin/cloudflare より増えない／差分が2本のワークフローとその説明の docs・ログ・テストだけ／サブエージェントのレビューの指摘が残っていない
- 作業中の回答: なし

## 2026-12-04（CHAT-1204-PCR-02）

- CHAT-1204-PCR-01 の判断待ちへの回答
  - `workers/ask/test/week3.test.mjs` の失敗（WRC-R の第8期が入り、期待値が古くなった）は例外にせず、テストを直す
  - push の段の外で同じ job の書き込みのトークンを渡している段（`fetch-gsc.yml`「robots.txtの差分を知らせる」、`update-live-channel.yml`「層2 使われていない登録を調べる」）も直す。トークンを使う段を依存を入れない別の job に移し、権限は最小にし、結果は job の出力で渡す（`check-image-links.yml` の `gone_list` の形）
  - 同じ形の `fetch-redirect-counts.yml`・`fetch-youtube.yml` は PCR-02 のマージの後に別の指示で直す
  - テストは全部のワークフローを走査し、依存を入れる job について「checkout に資格情報を残さない」「`github.token` を持つ段は push・pull の段だけ」を確かめる。上の2本だけを名前を挙げた例外にする
- マージは条件付きで承認（テストが例外なく全部通る／2本の手動実行が success／push の段と分けた job を bare の4通りで確かめる／zizmor の件数が増えない／差分が2本のワークフロー・week3 のテスト・テスト・説明の docs だけ／走査のテストが origin/cloudflare で落ち作業ブランチで通る／レビューの指摘が残っていない）
- 作業中の回答: なし

## 2026-12-04（CHAT-1204-PCR-03）

- CHAT-1204-PCR-02 の判断待ちへの回答
  - `update-live-channel.yml`「層2 使われていない登録を調べる」は、`scripts/check_unused_names.py` に前回の注記をファイルで受ける入力を足し、依存を入れない job（`issues: read` だけ）が `update` の前に #475 の bot のコメントを読んで、注記を job の出力で渡す。`update` の段はトークンを持たない。振る舞いは変えない
  - `actions/github-script`・`upsert-issue` の知らせの段（`regenerate-page.yml:regenerate` の2段、`update-live-channel.yml:update` の層2・層3の知らせ3段）は、このマージの後に共通の部品（`commit-push`・`upsert-issue`）と一緒に直す。それまで走査のテストの例外にする
  - 走査のテストのトークンの確かめは、書き込みの権限（`write` の付く権限）を持つ依存を入れる job すべてに当てる。`regenerate-saikyo.yml:abema` は後で直すまで例外にする
  - `week3.test.mjs` の末尾の固定値も、データから最新の期を読む形に直す
- 例外の一覧は `fetch-redirect-counts.yml`・`fetch-youtube.yml`・`regenerate-saikyo.yml:abema`・上の知らせの5段だけ
- マージは条件付きで承認（PCR-02 の条件に、`check_unused_names.py` の振る舞いが変わらないことをテストで示すことを足した8項目）
- 作業中の回答: なし

## 2026-12-04（CHAT-1204-PCR-04）

- CHAT-1204-PCR-03 の判断待ちへの回答: `workers/ask/test/week3.test.mjs` の取り込みの衝突は origin/cloudflare の版（CHAT-1204-AIC-62 の直し）を採り、このブランチの直しは捨てる。week3 を直す決定（PCR-02 の決定1・PCR-03 の決定4）は AIC-62 で満たされたものとして外す
- PCR-03 のほかの決定はそのまま。マージの条件の差分の範囲から `week3.test.mjs` を外す
- 後の指示に回したもの（#668。走査のテストの `PENDING` は下の2・4項目目。1項目目の `upsert-issue` と3項目目の既定のトークンはテストが見ない）:
  - 共通の部品 `commit-push`（checkout の資格情報で push）・`upsert-issue`（`actions/github-script` の既定のトークン）
  - `fetch-redirect-counts.yml:fetch`・`fetch-youtube.yml:fetch`（setup-python の `packages:` と `commit-push`）
  - `actions/github-script`・`upsert-issue` の知らせの5段（`regenerate-page.yml:regenerate` の帰り道の知らせ2段、`update-live-channel.yml:update` の層2・層3の知らせ3段）
  - `regenerate-saikyo.yml:abema`（issue を書く `GH_TOKEN` を依存を入れた python と同じ段で渡す）
- 作業中の回答: なし

## 2026-12-04（CHAT-1204-PCR-05）

- CHAT-1204-PCR-04 の判断待ちへの回答
  - 走査のテスト（`scripts/tests/test_push_credentials.py`）は、今は段の本文に書かれたトークンだけを見る。例外は `fetch-redirect-counts.yml:fetch`・`fetch-youtube.yml:fetch`・`regenerate-saikyo.yml:abema` の3つ。PCR-03 の「知らせの5段を走査のテストの例外にする」はこれで置き換える
  - #475 の前回の注記は、bot のコメント本文ごと job（`update-live-channel.yml` の `unused_prev`）の出力で渡し、注記の取り出しは Python（`scripts/check_unused_names.py`）のまま
- 後の指示に回したもの（#668。PCR-04 の一覧をこれで置き換える）:
  - 共通の部品 `commit-push`（checkout の資格情報で push）・`upsert-issue`（`actions/github-script` の既定のトークン）
  - `fetch-redirect-counts.yml:fetch`・`fetch-youtube.yml:fetch`（setup-python の `packages:` と `commit-push`。走査のテストの例外）
  - `regenerate-saikyo.yml:abema`（issue を書く `GH_TOKEN` を依存を入れた python と同じ段で渡す。走査のテストの例外）
  - 知らせの5段（`regenerate-page.yml:regenerate` の帰り道の知らせ2段、`update-live-channel.yml:update` の層2・層3の知らせ3段）
  - PCR-04 で、既定のトークンを数えると当たった9つの job: `check-image-links.yml` の check・saikyo・sns_book、`check-meibo.yml` の meibo・ampai、`check-saikyo-unregistered.yml:check`、`check-wayhome.yml:check`、`sync-dojo-calendar.yml:sync`、`sync-yotei.yml:sync`
  - 既定でトークンを受け取る action を数える走査のテストの読み方（`upsert-issue` を直す指示で、知らせの5段・9つの job と一緒に入れる）
- マージは PCR-03 の条件1〜8のとおり（条件付きで承認）。条件6の例外は上の3つ。取り込みの後に、テスト・走査のテスト・レビューを取り直し、手動実行と zizmor は取り込みで関係するファイルが変わったときだけ取り直す
- 作業中の回答: なし

## 2026-12-05（CHAT-1205-PCR-06）

- #668 の残りを2本に分ける。この指示は共通の部品 `commit-push` とそれを使う `fetch-redirect-counts.yml`・`fetch-youtube.yml`、`regenerate-saikyo.yml:abema`
  - `commit-push`: 呼ぶ側の checkout に資格情報を残さず、push の段だけにトークンを渡し、道具は絶対パスで呼ぶ（入力 `token`。依存を入れない `check-image-links.yml:gone_list`・`cleanup-logs.yml:cleanup` も同じ形）
  - `abema`: issue への書き込みを依存を入れない別の job（`abema_notice`）に移し、結果は job の出力で渡す
  - 走査のテストの例外は0にする
- 後の指示（CHAT-1205-PCR-07）に回したもの（#668。PCR-05 の一覧をこれで置き換える）:
  - 共通の部品 `upsert-issue`（`actions/github-script` の既定のトークン）
  - 知らせの5段（`regenerate-page.yml:regenerate` の帰り道の知らせ2段、`update-live-channel.yml:update` の層2・層3の知らせ3段）
  - 既定のトークンを数えると当たる9つの job: `check-image-links.yml` の check・saikyo・sns_book、`check-meibo.yml` の meibo・ampai、`check-saikyo-unregistered.yml:check`、`check-wayhome.yml:check`、`sync-dojo-calendar.yml:sync`、`sync-yotei.yml:sync`
  - `fetch-redirect-counts.yml:fetch` の #568 へのコメント（`upsert-issue`。依存を入れ、`issues: write` を持つ job の中）
  - 既定でトークンを受け取る action を数える走査のテストの読み方
- マージは条件付きで承認（テストが例外なく全部通る／`commit-push` を使う全部のワークフローと `regenerate-saikyo.yml` の手動実行〈書き込まない形〉が success／`commit-push` の push の段と `abema` で分けた job を bare の4通りで確かめる／zizmor の件数が増えない／差分が部品・それを使うワークフロー・`regenerate-saikyo.yml`・テスト・説明の docs だけ／走査のテストの例外が0で、origin/cloudflare では3つで落ちる／呼ばれ方ごとの振る舞いが変わらない／レビューの指摘が残っていない）
- 作業中の回答: なし


## 2026-12-06（CHAT-1206-MCE-01）

- CVE-2026-133949（pip 同梱の certifi の eMudhra の証明書）が CI に当たるかを、Code に run のログで版を確かめさせ、セキュリティの系列の issue（#619）に書かせる
- 作業中の回答: なし

## 2026-12-06（CHAT-1206-PCR-07）

- #619 に着手する。先に (2) Worker `mj-ask` の 404・405 の応答の `x-content-type-options: nosniff` をこの指示で直し、(1) CI の依存のハッシュ付きの requirements 化は、PCR の系列の `upsert-issue`・知らせの段の指示のマージの後に別の指示で直す（案A）。(3) `assets/houou_ask.js` の `image.src = thumb` はこの指示では触らない
- (2) は直した: 404・405 を `workers/ask/src/ask.mjs` の `notFound`・`methodNotAllowed` で作り、nosniff を付ける（入口の `route.mjs` と週次の入口 `weekly.mjs`）。404・405 のほかの応答は変えない。nosniff の無いほかの応答（週次の入口の 401・200）は直さずに残し、範囲を広げるかは後で決める
- マージは条件付きで承認（テストが全部通り 404・405 の nosniff のテストを足す／足したテストが直す前のコードで落ちる／差分が `workers/ask` と説明の docs だけ／404・405 のほかの応答が変わらないことをテストで示す／マージの後に Workers Builds の `mj-ask` が success で、本番の 404・405 に nosniff が付く／レビューの指摘が残っていない）
- 作業中の回答: なし

## 2026-12-06（CHAT-1206-PCR-08）

- 週次の入口（`workers/ask/src/weekly.mjs`）の 401（Bearer が合わない）と 200（週次の要約）にも `x-content-type-options: nosniff` を足すのを、すぐ短い指示で行う（案B）。`workers/pros-redirect` の 301・Worker の例外による 500 系・WAF の 403 は範囲の外のまま
- 直した: `ask.mjs` の `NOSNIFF` を `weekly.mjs` でも使う。ほかのヘッダと本文は変えない
- マージは CHAT-1206-PCR-07 と同じ条件（対象を週次の入口の 401・200 に置き換え、本番は 401 で確かめ、200 は合言葉が要るのでテストで代える）で承認
- 作業中の回答: なし

## 2026-12-05・12-07（CHAT-1207-PCR-09）

- 2026-12-05: #668 の残り（CHAT-1205-PCR-06 の節の「後の指示に回したもの」。その節は後の指示を CHAT-1205-PCR-07 と書いたが、実際の番号は CHAT-1207-PCR-09）をこの指示で直す
- 2026-12-07: 直し方は PCR-01〜06 と同じ形で Code が案を出してそのまま進める（知らせの段を、依存を入れない別の job〈権限は最小。issue に書くなら `issues: write` だけ〉に移し、結果は job の出力で渡す）
- 直した: 依存を入れる12の job から `issues: write` と、既定でトークンを受け取る段（`upsert-issue`・`actions/github-script`）を外した
  - issue を書く段は、依存を入れない別の job に移した（`check-image-links.yml` の check_issue・saikyo_issue・sns_book_issue、`check-meibo.yml` の meibo_issue・ampai_issue、`check-saikyo-unregistered.yml:check_issue`、`check-wayhome.yml:notice`、`sync-dojo-calendar.yml:notice`、`sync-yotei.yml:notice`、`regenerate-page.yml:wayhome_notice`、`update-live-channel.yml:notice`、`fetch-redirect-counts.yml:comment`）
  - 前回の知らせを読む段は、依存を入れる job の前の job に移した（`check-wayhome.yml:prev`、`regenerate-page.yml:wayhome_prev`）
  - #352 の節の差し替え（`check_image_links.py --issue-section`）は、読む直後・書く直前に行うよう、書く job の中で行う（標準ライブラリだけで動く）
  - job の間で渡す中身（本文・結果の JSON）は gzip して base64 にする。受け取る側の環境変数1つの上限（128KB）のため（sns_book の結果は全件切れのとき base64 だけで約 384KB、gzip で約 53KB）
  - 走査のテストは、既定でトークンを受け取る action の段も数え、依存を入れる job が `issues: write` を持たないこと、issue を書く job の checkout が資格情報を残さないことも見る。例外は0
  - 呼ぶ側（`run-daily.yml` など）の権限は変えていない（呼ばれる側の job が求める権限は今までと同じ範囲）
- #668 で直したもの（CHAT-1204-PCR-01〜CHAT-1207-PCR-09。PCR-07・08 は #619）: `regenerate-page.yml`・`update-live-channel.yml`・`fetch-gsc.yml` の push の段と、依存を入れない別の job への切り出し（`fetch-gsc.yml:robots`・`update-live-channel.yml:unused_prev`）、走査のテスト（PCR-01〜05）／共通の部品 `commit-push` とそれを使う4本・`regenerate-saikyo.yml:abema`（PCR-06）／`upsert-issue` と知らせの段の12の job、既定のトークンを数える走査のテスト（この指示）
- マージは条件付きで承認（テストが例外なく全部通る／変えたワークフローすべての手動実行〈書き込まない形〉が success、無い本は bare で代える／分けた job を bare の4通りで確かめる／zizmor の件数が増えない／差分が `upsert-issue`・それを使うワークフロー・知らせの段のあるワークフロー・呼ぶ側の権限・テスト・説明の docs だけ／走査のテストの例外が0で、origin/cloudflare では今回の対象で落ちる／呼ばれ方ごとの振る舞いが変わらない／レビューの指摘が残っていない）
- 作業中の回答: なし

## 2026-12-06・12-08（CHAT-1208-PCR-10）

- 2026-12-06: #619 は (2) を先に直し（PCR-07・08 で済み）、(1) CI の依存のハッシュ付きの requirements 化は PCR の `upsert-issue`・知らせの段の指示（PCR-09）のマージの後に直す
- 2026-12-08: 版上げは `.github/dependabot.yml` に pip を足して回す（案A）。action と同じく月1回・マイナー版とパッチ版だけ・`cooldown` 7日。2026-11-04 の「`.github/dependabot.yml` に pip を足すことはこの指示ではしない」（CHAT-1104-PIL-01）はこれで置き換える
- 2026-12-08: requirements のファイルの分け方・作り方・部品 `setup-python` の入力の形は Code が案を出してそのまま進める。既存の `scripts/requirements-ogp.txt` の形にそろえる
  - Code の案（そのまま採った）: 組ごとに `scripts/requirements-google.txt`・`-requests.txt`・`-anthropic.txt`・`-security.txt`（依存の依存も版と各版の全ファイルのハッシュを並べる。`uv pip compile --generate-hashes` で作る）。部品の入力 `packages` は `-r scripts/requirements-<組>.txt` を受け、部品が `--require-hashes` を付ける。Dependabot の pip は `directories: ["/scripts"]`。走査のテスト `scripts/tests/test_pip_require_hashes.py`
- 2026-12-08: #619 の (3)（`assets/houou_ask.js` の `image.src = thumb`、参考）は直さずに閉じる。#668 は PCR-01〜09 で直し終わったので閉じる（2027-01-01 の run-monthly の確かめはチャット側が追う）
- マージは条件付きで承認（テストが全部通る／pip install がすべてハッシュ付きの requirements から `--require-hashes` で入り、走査のテストが直す前のコードで落ちる／変えたワークフローすべての手動実行〈書き込まない形〉が success／入る版が今と同じかそれ以上で pip-audit の指摘0件／zizmor の件数が増えない／差分が requirements・`dependabot.yml`・部品・使うワークフロー・テスト・説明の docs だけ／レビューの指摘が残っていない）
- 作業中の回答: なし

## 2026-12-08（CHAT-1208-PCR-11）

- CHAT-1208-PCR-10 の判断待ちへの回答:
  1. `fetch-youtube.yml` は、手動実行の代わりの確かめ（同じ部品・同じ入力の13の job の手動実行が success、手元の Python 3.14 で入る）でマージの条件3を満たしたとする（案A）。本番の初回（2026-12-14 の月曜 03:00 の run-weekly）はチャット側が確かめる
  2. `anthropic` の SDK の版上げの PR は止める（案A）。`.github/dependabot.yml` の pip の `ignore` に `anthropic` を足す。版を上げるときは指示で決めて上げる（`docs/decisions/dojo-guest.md` の固定のまま）。脆弱性は Dependabot alerts で知る
  3. `docs/notes/security.md` の道具の表の pip-audit の行を、この指示で実物に合わせて直す（案A）
- CHAT-1208-PCR-10 の決定とマージの条件1〜7はそのまま有効。条件3は上の1のとおり読み、条件6の範囲に `docs/notes/security.md` を足す。条件1・7はこの指示の変更の後に取り直し、条件4・5は取り込みで `.github/` や requirements が変わったときだけ取り直す
- 作業中の回答: なし

## 2026-12-09（CHAT-1209-WKP-45、#564）

- CHAT-1209-WKP-44 の判断待ちへの回答:
  - 朝の報告（mj-logs の `actions/morning.md`）の9節には常設 issue の題をこのまま出す（番号とリンクだけにする案は採らない）。`docs/notes/security.md` の (f) を今の形に合わせ、常設 issue の題に人の名前・非公開の情報を入れないことを書く
  - 9節の行の形は WKP-44 で Code が選んだ形（URL を行の末尾に置く。ほかの節と同じ）のままにする（`[#番号 題](URL)` に戻さない）
- 作業中の回答: なし

## 2026-12-17（CHAT-1217-OWB-01、#601）

- Cloudflare Workers の `federated_credentials`・`oidc_tokens` の binding（open beta。Cloudflare のブログ記事 https://blog.cloudflare.com/oidc-workers-bindings ）は、今は採らない（見送り）
- #601 の次の四半期の棚卸しで判断する項目に、条件付きで足す
- 再検討の条件（チャット側の案。平野さんが案として「よい」とした）: 次の3つをすべて満たしたとき
  - この機能が GA になった
  - `wrangler.jsonc` だけで binding を宣言できる（記事の設定例はすべて `cloudflare.config.ts`）
  - Anthropic 側でワークスペース（`mj-ask` が使うもの）の月の支出上限がそのまま効く
- 置き換えの候補（事実。決定ではない）: Worker `mj-ask` の Secret `ANTHROPIC_API_KEY`・`GOOGLE_SA_KEY`（`workers/` の3つの Worker の設定とコードで、Anthropic・Google の長期の鍵はこの2つだけ）
- GitHub Actions 側の鍵はこの機能の対象外。2026-11-30（CHAT-1130-SCG-01）の E とは別の項目で、E は置き換えない
- 作業中の回答: なし

## 2026-12-18（CHAT-1218-PCR-12）

- check-assets の run に毎回付く failure の注釈「鍵の形（AKIA）を含むため mj-logs へ写さない: docs/notes/leak.md」（検査の見本のファイル名）を消す直しを、SEC（PCR）の系列で出す
- 作業中の回答: なし

## 2026-12-21（CHAT-1221-MEQ-01）

- #791（CVE-2026-143945 の ryoei.pro への影響の確かめ）に Cloudflare Radar の Zero Wire の記載（Workers の実行環境の V8 は Cloudflare が修正済み）を書いて閉じてよい（2026-12-21 の朝のチャットで了承）
- 作業中の回答: なし

## 2026-12-21（CHAT-1221-DSG-01）

- 鍵（API キー・トークン・サービスアカウントの鍵）の漏えいと、エージェントの意図しない操作（本番の更新・外部への送信・ファイルの削除など）が起きたときの初動を docs の1か所にまとめる。順は「止める → ログやセッションを消さない → 消すだけでなく失効して再発行 → 記録」（DS-930 から。置き場所は `docs/notes/security.md`「鍵が漏れた・意図しない操作が起きたとき」）
- 差分の自己レビューの観点に「テストを通すために期待値を変えない。変えたら理由を報告する。期待値は実装の出力から取らない」を足す（`docs/notes/self-review.md`「渡すもの」）
- DS-930 の候補のうち「同じ方針で2回失敗したら3回目を試さず止まる」規則は取り入れない（近い決まりが既にあるため）
- 止まる条件に当たらなければ、この指示の変更（docs だけ）を cloudflare へマージしてよい
- 作業中の回答: なし

## 2026-12-21（CHAT-1221-DSG-02）

- `.claude/settings.json` に、確認をすべて省くモード（bypassPermissions）を無効にする設定を足す。公式ドキュメントでキーの名前と値を確かめ、クラウドセッションで効くことを実測できたときだけ入れる（DS-930 から。入れた: `permissions.disableBypassPermissionsMode: "disable"`、`docs/notes/skills.md`「permissions.deny」）
- 同名の定義の重複を見つける検査を1本足す。重複が見つかったら、直さずに一覧を報告して止まる（`scripts/tests/test_duplicate_definitions.py`）
- 止まる条件に当たらなければ、この指示の変更を cloudflare へマージしてよい
- 作業中の回答: なし

## 2026-12-22（CHAT-1222-SIM-01）

- `security-check.yml` を月1回動かす（採用。未マージ）
- 次の3件を1本の指示にまとめてよい: `security-check.yml` の月1回の起動、本番と同じ内容を返す workers.dev の URL を止めること、`/api/ask` と `/hit` で本文を読む前に大きさを制限すること
- 作業中の回答: なし

## 2026-12-23（CHAT-1223-SIM-03）

- 履歴の走査の既知の一覧に、12/15 のコミットの1件（`workers/hit/test/weekly.test.mjs`。鍵ではない）を足す（CHAT-1222-SIM-01 の「判断が必要なこと」の1つ目への回答。2026-12-23、平野さん）
- 作業中の回答: なし

## 2026-12-23（CHAT-1223-SIM-04）

- CHAT-1222-SIM-01（セキュリティ検査の月1回の起動・本番の workers.dev の URL の停止・`/api/ask` と `/hit` の本文を読む量の上限）と CHAT-1223-SIM-03 の直しを cloudflare へマージしてよい。マージの直後に本番のページが開くかを確かめ、workers.dev の設定が原因で崩れたら、足した設定の2行（`workers_dev`・`preview_urls`）を戻す（2026-12-23、平野さん）
- 作業中の回答: なし
