# CHAT-1218-SRV-65

- 着手日時: 2026-12-18
- 対象issue: #775
- ブランチ: work/1218-srv（origin/cloudflare から作った）
- 着手時HEAD: 未記入（下の「着手前の確認」）

## 指示

【Claude作成】Claude Code 向け指示：誕生日のケーキと放送対局の輪の土台を作り、slug が DOM にある箇所に付ける（#775 の1本目）
Chat-Ref: CHAT-1218-SRV-65
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
今日が誕生日の選手の丸い写真にケーキを、今日の放送対局に出る選手の丸い写真に輪を、サイト内のどのページでも付ける（#775）。この指示では、共通の土台（データ・共通の処理・見た目）を作り、slug が既に DOM にある箇所に付けるところまでを行う。slug の手がかりを足す箇所と詰まった並びの残りは、次の指示（SRV-66 の予定）で行う。
決定（2026-12-17〜18、平野さん）
CHAT-1215-SRV-63 の判断が必要なこと（#775 issuecomment-7764277844、ログの `## 報告` の1〜9）への回答:

* 1: A。輪の範囲はケーキと同じ全ページ。28px のチップ（順位変動・昇降級予測）は外す
* 2: C。輪の色は、明は朱 `#c2410c`、暗は淡い橙 `#fdba74`
* 3: B。輪の対象に実況・解説も含める（放送対局の対局者・実況・解説と、最強戦の卓。道場部ゲストは含めない。2026-12-15 の docs/decisions/pros.md「2026-12-15（CHAT-1215-SRV-63）」の決定のとおり）
* 4: A。行・カード・候補の中では合図だけ（行き先は今のまま）。写真だけが個別ページへのリンクの箇所（帰り道・Mつくの選手、saikyo/players/・houou 系の players/ の名前の面）は、行き先を `/pro/<slug>/#pro_plans` にする。個別ページの名前の面の写真は、同じページの「今後の予定」へ移るリンクにする
* 5: A。毎朝の pro/ の生成が、誕生日の前後4日分と放送対局の今日・明日の slug を小さな JSON に書く。読む側が端末の時計から日本時間の今日を出して引く。pro/ の生成は PRP の受け持ちなので、差分を伝言で見てもらう
* 6: A。新しい `assets/marks.js` を、`navbar.js` が `assets/nav.js` と同じ形で読み込む。`MutationObserver` で、JS が後から作る写真にも付け直す。`navbar.js` は TOP の受け持ちなので、差分を伝言で見てもらう
* 7: A。slug の手がかりが無い箇所は、生成（`scripts/lib/pro_search.load_slugs()`）と JS で `data-slug` を足す。title/search.json に slug を足す（次の指示で行う）
* 8: A。saikyo/vs/ のペアは輪だけ（ケーキは付けない）。28px のチップはどちらも付けない。32px の候補はケーキを写真の内側へ寄せる（はみ出し 3px）。帰り道・Mつくの選手の写真の hover・focus の 2px の白い輪は、放送の輪の外側に出す
* 9: B。サイトのトップの「お気に入りの予定」の誕生日の行にもケーキを付ける（次の指示で行う。データの slug を写真に写す箇所のため）
* サイトのトップの「誕生日」の面は、ケーキを本番に入れた後でなくす（関心のある選手の誕生日であることが少なく、トップの場所に置くほどの値打ちが低いため）。なくす作業は、ケーキの公開の後に TOP の系列へ伝言で頼む（A。SRV のケーキの指示に含める案 B は採らない）。この指示ではトップの誕生日の面に触らない（ケーキを付けない扱いは 2026-12-15 の決定のまま）
* 2026-12-11 の決定で docs/decisions に未記録だった2件（チャット側の控えから写す）: (1) minify の方針: HTML はしない。JS は段4（版の印と長いキャッシュ・JS の共通化）の最初に、圧縮後の減りを測ってから決める (2) Bootstrap への依存は完全に無くす（案A。TOP の古いナビの片付けの後、段4の最後に `--bs-*` を `--mj-*` に替え、Reboot から写した規則を自前の基本の規則に書き直し、クレジットの行と MIT の表示を消す。TOP の片付けだけで止める案B・今のままの案C は採らない）。(2) は、段4の最後の時点で docs/decisions/site-review.md「2026-12-10（CHAT-1210-SRV-24）」の「このサイトについて」のクレジットの Bootstrap の行は残す、を置き換える

前提（チャット側。平野さんの決定ではない）

* 既に決まっている形（docs/decisions/pros.md「2026-12-15（CHAT-1215-SRV-63）」）: ケーキは写真の右上に小さな線画を、丸い地を付けずに少しはみ出して重ねる。線は明 `#8a5a00`／暗 `#f2c230`、縁取りは面の色（明 `#ffffff`／暗 `#1c1c1e`）、線の太さの標準 2、絵文字でなく線画。輪は「今日」の合図だけで、札・アイコンは付けない。ケーキと輪は同じ写真に同時に付くことがある
* 輪の寸法（SRV-63 の案 C の画面と同じ形）: 写真の外に面の色のすき間 2px、その外に 2px の輪
* 丸い写真の箇所の番号は、CHAT-1215-SRV-63 のログ `## 経過`「調べ1」の表（32 箇所）のもの。この指示で付けるのは、slug が既に DOM にある箇所: #1（個別ページのある人）・9・12・18（個別ページのある人）・21・23〜28・31（在籍者）・32。ただし #26（トップの誕生日の面）はケーキを付けず輪だけ（2026-12-15 の決定）。#22（pro/ の最近見た選手のチップ）も 28px のチップなので、決定8 に合わせてどちらも付けない（チャット側の判断）。#15・16 は決定1・8 で付けない
* 次の指示に回す箇所: #2〜8・10・11・13・14・17・19・20・29・30（slug の手がかりを足す。#5 のペアの扱いと 32px の候補 #11・13・20 のケーキの寄せ方を含む）
* 押したときの行き先（決定4）は、輪が付く日だけ変わるので、`assets/marks.js` が輪を付けるときに、写真だけのリンク（#1・9・12）の href を `/pro/<slug>/#pro_plans` に替え、#23 の写真を同じページの「今後の予定」へのリンクにする形を案とする（生成とページの JS は変えない）。個別ページの「今後の予定」の id が `pro_plans` か（要確認）。違えば実物の id を使い、ログに書く
* 読み上げ（SRV-63 の調べ6）: 写真の alt は空のまま、写真を含むリンク（または行）の末尾に見えない文字で「、今日が誕生日」「、今日 放送対局に出演」を足す。リンクの無い箇所は写真の隣に置く
* データ（SRV-63 の調べ2・3）: 中身は昨日〜3日後の4日分の誕生日を `MM-DD → [slug]`、放送対局と最強戦の卓は今日・明日の `YYYY-MM-DD → [slug]`。置き場所・ファイル名は Code が決めてよい（pro/ の生成の受け持ちの範囲に置く）。.json のキャッシュは既定のままでよい
* 見た目の CSS の置き場所（`style.css` に足すか、`assets/marks.js` が読む別のファイルか）は Code が決めてよい。理由をログに書く
* 頭の1字への差し替え（`<img>` が同じクラスの `span.is-initial` に替わる）の後にも付くようにする。`<img>` には `::before`・`::after` が付かないので、ケーキは包む要素か隣の要素に置く
* 受け持ちの外のファイル: 生成の `scripts/generate_pro_pages.py`（PRP）と `navbar.js`（TOP）。CHAT-1209-SRV-13 と同じ形で、差分を受け持ちのチャットに伝言で見てもらい、「入れてよい」の返事をもらってから、SRV が今のブランチのままマージする（チャット側が伝言を作る）。ほかの受け持ちの外のファイル（league.js・saikyo.js・top.js・top_ask.js・pro.js・wayhome.py など）は変えない
* 決定の記録の置き場所は、ケーキ・輪は docs/decisions/pros.md（SRV-63 と同じファイル）、トップの誕生日の面の件はあわせて pros.md に書き top.md の該当の行（面の並び）に置き換えの注記を付けるか（要確認。top.md の決定の行は、面をなくす TOP の指示で置き換える形でもよい。Code が決めて理由を書く）、minify と Bootstrap の2件は docs/decisions/site-review.md
* #393（誕生日の X への自動投稿）を閉じた理由「誕生日はトップの面で足りる」（docs/decisions/top.md）は、面をなくした後はケーキで足りるとみなす（チャット側の案。記録には「チャット側の案」として書く）

手順

1. #775 が open か、同じ論点の open issue・他セッションの着手中コメントが無いかを確かめ、#775 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、変えるファイル（`scripts/generate_pro_pages.py`・`navbar.js`・`style.css`）の同じ関数・節を変えている未マージの work/ ブランチが無いかを確かめる。あわせて上の「決定」を docs/decisions に記録する（置き場所は「前提」のとおり）。CHAT-1215-SRV-63 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1218-SRV-65` を足す
2. 土台を作る: pro/ の生成が小さな JSON を書く（テストを足す。日付の境と 2/29 の扱いを含める）。`assets/marks.js` を作り、`navbar.js` から `assets/nav.js` と同じ形で読み込む。ケーキと輪の見た目（明暗）、読み上げの文字、`MutationObserver`、押したときの行き先（決定4）を入れる。トップの誕生日の面（`[data-top-birthdays]` の中）にはケーキを付けない。28px のチップには付けない
3. プレビューで、今日の JSON に載る選手の出る箇所を、390px の幅で明暗それぞれ撮ってログに添付する（少なくとも #1・9・12・21・23・25・26・31。ケーキと輪が同時に付く写真があればそれも。今日の対象が無い箇所は撮れなかったとして書く）。押したときの行き先を #1・9・12・23 で確かめる。ほかのページで、印の無い写真の見た目が変わっていないことを撮り比べで確かめる（既知のノイズは CHAT-1213-SRV-55 などのログのとおり）。受け持ちの外の2ファイルの差分の全文をログに引用し、判断待ちで止まる

止まる条件

* #775 が閉じている、同じ論点の open issue がある、他セッションの着手中コメントがある
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 決定4 の行き先の替え方、28px のチップを外すこと、トップの誕生日の面を除くことのどれかが、`assets/marks.js` だけでは実現できず、受け持ちの外のファイル（`scripts/generate_pro_pages.py`・`navbar.js` のほか）を変える必要が出た（変えずに、何をどう変える必要があるかを報告する）
* 印の無い写真・印の無いページで、撮り比べに既知のノイズのほかの違いが出た
* 共通ナビの読み込みが、印を付ける処理のために遅れる・壊れる（`navbar.js` の読み込みの順を変える必要が出た）
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（決定の記録だけを先に入れず、全部を判断待ちで止める）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-SRV-65.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 着手時HEAD: e299f9757f（origin/cloudflare。ヘッダの「未記入」はこの行で埋める）
- Chat-Ref の重複: 同じ Chat-Ref のコミットなし。`SRV` は SRV-52 からの続きで重複なし
- #775: open。コメントは SRV-63 の自分のもの1件だけ（他セッションの着手中コメントなし）。同じ主題の open の issue は検索で #775 のほかに無し
- 着手コメント: issuecomment-7836174058（本文をシェルの heredoc〈引用符付き EOF、展開なし〉で作った。Write で書く規則から外れたので記す）
- 0章ゲート: CLAUDE.md 21803B・handover.md 22211B（警告域 25600 未満）。cloudflare の直近のコミットは docs のみ
- 未マージの work/ ブランチで同じファイルに触れるもの（同じ関数・節ではないので止まらない）:
  - work/1204-prp-nenpyo: generate_pro_pages.py の年表の関数群（marks_json・main・run_check は触れていない）
  - work/1215-prp: generate_pro_pages.py の定数（別の行）・close_button・head
  - work/1218-wrt-4: navbar.js の 404 の分岐（mjNavBand の外）と style.css
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし

### 決定の記録（コミット 455de01143）

- docs/decisions/pros.md に 2026-12-18 の節（答え1〜9、トップの誕生日の面を外す決定、#393 のチャット側の案）。site-review.md に 2026-12-11 の決定2件（minify・Bootstrap を外し切る）
- CHAT-1215-SRV-63 の報告の状態を「判断待ち / 続き: CHAT-1218-SRV-65」へ

### 実装（コミット 50fb0da0b9）

- `scripts/generate_pro_pages.py`: `marks_json()` と定数 `MARKS_FILE`・`MARKS_BIRTHDAY_DAYS`・`MARKS_LIVE_DAYS`。`main()` が `pro/marks.json` を書き、`run_check()` も通す。誕生日は昨日〜3日後、輪は今日と明日（読む側が端末の日本時間の今日で引くため、生成と表示の日がずれても今日のキーがある）
  - 指示文の「昨日〜3日後の4日分」は日数が合わない（昨日〜3日後は5日）。5日分のキーを書いた（どちらの読みも含む）。下の「判断が必要なこと」
- `assets/marks.js`（新規）: 今日の印が1件でもあるときだけ `assets/marks.css` を読み、読み終えてから写真を包む（読む前に包むと読み上げの文字とケーキの線画が一瞬そのまま見えるため）。印の無い日は JSON 1本を読むだけで DOM も CSS も変えない
  - slug は 行の `data-slug` → `/pro/<slug>/` へのリンク → 候補の `data-suggest-key`（slug の形のときだけ）→ 個別ページの名前の面（`.mj-pro-face`、パスの slug）の順
  - 決定4: 輪の日、名前の文字が無い（写真だけの）リンクは `/pro/<slug>/#pro_plans` へ。#23 は写真を `<a href="#pro_plans">` で包む（`#pro_plans` があるときだけ）
  - 読み上げ: リンクが aria-label を持てばその末尾に「、今日が誕生日」など、無ければリンク・候補の末尾に見えない文字を足す
  - 決定8: `.mj-pro-recent-link`（28px のチップ）は付けない。32px の候補（行の中でない `.mj-houou-suggest-photo`）は `is-tight` でケーキを内側へ（はみ出し 3px）
  - トップの誕生日の面（`[data-top-birthdays]`）はケーキを付けない（輪は付く）
  - 頭の1字の丸への差し替え（`img.replaceWith`）は包みの中で起き、丸が最初の子になるので輪は残る。後から足した写真は MutationObserver で付ける
- `assets/marks.css`（新規）: style.css に置かなかったのは、印の無い日・ページの CSS を1バイトも変えないため（撮り比べの差を印のある写真だけにする）。暗い配色の範囲は style.css の `--mj-n-*` が暗くなる範囲と同じ。番組のページは常に暗い
- `navbar.js`: `mjNavBand()` の nav.js の後に `assets/marks.js` を同じ形で足す（3行と注記1行）。帯の描画と nav.js の読み込みの順は変えない
- テスト: `scripts/tests/test_marks.py`（5件）、`scripts/tests/js/marks.test.js`（11件）、`scripts/tests/test_navbar.py` の読み込み先の期待を2か所直した
- お気に入りの誕生日の行（#29）は `/pro/<slug>/` へのリンクなので今の時点でケーキが付く（決定9の向きと同じ。行の形は次の指示で見る）
- docs/notes/pro-pages.md に「丸い写真のケーキと輪」の節と出力の一覧の `marks.json`
- テスト: `python3 -m unittest discover -s scripts/tests` 3494件 OK（skipped 1）、`node --test scripts/tests/js/*.test.js` 297件 pass
- 公開: `assets/` は既存の公開ディレクトリ（check-assets の許可リストの追加は要らない）。`pro/marks.json` は pro/ の中

### プレビューの用意

- 作業ブランチで `regenerate-page.yml` を target_page=pro_pages で手動実行（run 50267640920）。pro/marks.json をブランチに作るため（鍵が要るのでこのコンテナでは生成できない）
  - 結果: success。bot のコミット 9c392f62d2（pro/marks.json 新規・pro/rio.tojo.29/index.html・sitemap-pro.xml）
  - 生成された marks.json: birthdays は 12-17〜12-21 の5キー（12-18 は5人）、live は 2026-12-18（12人）・2026-12-19（7人）
- プレビューはコミットごとの Workers Builds（check-run「Workers Builds: mj」success）。URL はログに書かない（ターミナルの報告だけ）

### プレビューで見つけて直したこと

- 比較ページ・AI 検索の候補（#25・#32）に印が付かなかった。`assets/suggest.js` の `show()` が `data-suggest-key` の前に `idle:`・`match:` を付けるため。前置きを外して直した（b81ee28421）。直す前のコードで新しいテストが2件落ちることを確かめた（`not ok 3`・`not ok 10`、pass 9 / fail 2）

### 撮影（390px、明・暗）

- `marks.json` は route で差し替えた（実データに検証用の slug を足す: 誕生日 sho.shiratori.23・chifumi.yamawaki.29・arisa.ai.42・ryosuke.aida.35、輪 sho.shiratori.23・chifumi.yamawaki.29・yuki.aizawa.38・ryosuke.aida.35・koji.takano.36）。今日の実データだけでは #1・#9・#12・#23 の選手に印が無いため。#31 の AI 検索の答えも `/api/ask` を route で検証用の答え（選手3人のカード）に差し替えた
- 画像: `docs/logs/CHAT-1218-SRV-65/<番号>-<light|dark>.jpg`（#1・#9・#12・#21・#23・#25・#26・#31・#32。2倍で撮って半分に縮めた）
- 付いた印（Playwright で `.mj-mark` を数えた。明・暗とも同じ）:

| 番号 | 印 | 行き先・読み上げ |
|---|---|---|
| #1 wayhome/ | 輪＋ケーキ | 写真のリンクが `/pro/chifumi.yamawaki.29/#pro_plans`。見えない文字「、今日が誕生日、今日 放送対局に出演」 |
| #9 saikyo/players/ | 輪＋ケーキ | `/pro/sho.shiratori.23/#pro_plans`。aria-label「白鳥翔の連盟プロのページ、今日が誕生日、今日 放送対局に出演」 |
| #12 houou/players/ | 輪＋ケーキ | #9 と同じ |
| #21 pro/ の表 | 22枚（実データの誕生日・輪＋検証用） | 行のリンクは変えない（`arisa.ai.42/` など） |
| #23 pro/sho.shiratori.23/ | 輪＋ケーキ | 写真が `<a href="#pro_plans">`、文字「今後の予定、今日が誕生日、今日 放送対局に出演」 |
| #25 比較の候補 | 輪＋ケーキ（`is-tight`） | 候補の末尾に見えない文字 |
| #26 トップの誕生日の面 | 輪だけ（koji.takano.36・tomohiro.miura.28。ケーキなし） | 行き先は変えない |
| #31 AI 検索の答えのカード | 輪（＋ケーキ） | 行き先は変えない |
| #32 AI 検索の候補 | 輪＋ケーキ（`is-tight`） | 候補の末尾に見えない文字 |

- ページの JS のエラー（pageerror）: 全ページ0件。共通ナビの帯（`.mj-nav-band`）: 全ページ1件

### 押したときの行き先（決定4、プレビューで押した）

| 場所 | 押した後の URL | `#pro_plans` の見出しの位置 |
|---|---|---|
| #1 wayhome/ の写真 | /pro/chifumi.yamawaki.29/#pro_plans | 画面の上端（top 0） |
| #9 saikyo/players/ の写真 | /pro/sho.shiratori.23/#pro_plans | top 0 |
| #12 houou/players/ の写真 | /pro/sho.shiratori.23/#pro_plans | top 0 |
| #23 pro/sho.shiratori.23/ の写真 | /pro/sho.shiratori.23/#pro_plans | top 0 |

### 印の無いページの撮り比べ（本番 ryoei.pro〈marks.js なし〉とプレビュー〈実データの marks.json〉）

- 390px・全体の撮影。8ページ（/houou/・/houou/players/?name=白鳥翔・/saikyo/players/?name=白鳥翔〈写真48枚〉・/pro/sho.shiratori.23/・/pro/compare/・/title/・/wayhome/・/saikyo/）。どれも今日の印の選手がいないページ
- 結果: 8ページとも画像の寸法が同じで、画素の差なし（`ImageChops.difference(...).getbbox()` が None）。プレビュー側は marks.js と marks.css を読んでいて（今日の印が実データにあるため）、`.mj-mark` は0
- 既知のノイズ（Cloudflare Web Analytics・note の画像の取得の失敗）はこのコンテナのネットワークの制限で両方とも同じに落ちた。差には出ていない

### 包む前後の寸法（レビューの指摘4・6をプレビューで実測）

- 直す前: #1 の写真が 4px 下がり（y 412→416）、リンクが 44→48px に伸び、リンクに下線の指定（text-decoration-line: underline）が付いていた
- marks.css に `.mj-video-player-link > .mj-mark { display: flex }` と `a:has(> .mj-mark > img:first-child) { text-decoration: none }` を足した（4c5d7f4a16）
- 直した後（本番の印なし / プレビューの印あり）: #1 写真 [168,412,28,28]・リンク [168,404,36,44]・下線なしで一致。#9・#12 は写真・リンクとも [32,207,72,72] で一致。#21 の行（ryosuke.aida.35）は写真 [24,338,40,40]・行 [24,338,164,40] で一致
- 写真が読めず頭の1字の丸に差し替わった houou/players/ でも、輪の日の行き先は `/pro/sho.shiratori.23/#pro_plans`、aria-label は「白鳥翔の連盟プロのページ、今日 放送対局に出演」（指摘1の直しの実測。画像の要求を route で落とした）

### 自己レビュー（1回目、HEAD b81ee28421 の差分）

| 指摘 | 扱い |
|---|---|
| 写真だけのリンクの判定が `link.textContent` で、頭の1字の丸（字を持つ）だけのリンクの行き先が替わらない（marks.js、要修正） | 直した（78040ee5f9。包みの外に字が無ければ写真だけとみなす。上の実測） |
| aria-label への追記の二重を防いでいない（検討） | 直した（78040ee5f9。末尾が同じなら足さない。テストを足した） |
| 見えない文字が名前と区切りなしで続く（検討） | 直した（78040ee5f9。先頭に「、」） |
| 番組の写真を包むと行の箱で写真が下がるおそれ（検討、目視で要確認） | 直した（4c5d7f4a16。実測で 4px 下がっていた） |
| 壊れた href で `new URL` が例外を投げ、MutationObserver の登録まで止まる（検討） | 直した（78040ee5f9。try で '' を返す。テストを足した） |
| `a:has(> img)` の下線を消す規則が包んだ写真に当たらない（検討） | 直した（4c5d7f4a16） |
| 提案: 暗い配色の範囲が style.css と2か所にある旨の注記 | 直した（78040ee5f9、marks.css の注記） |
| 提案: 番組の暗い配色の条件を style.css に揃える | 直した（78040ee5f9） |
| 提案: `is-tight` の条件が calendar.js の行にも当たり得る | 意図どおり（今は slug が取れず印が付かない。印を付ける場所を足す次の指示で見る） |

- レビュー中に見つけた候補の key の前置きの不具合は、自分で先に見つけて直していた（b81ee28421）

### 自己レビュー（2回目、b81ee28421..4c5d7f4a16 の差分だけ）

| 指摘 | 扱い |
|---|---|
| 頭の1字の丸だけのリンクの直しを確かめるテストが無い。fake_dom.js の `textContent` が子孫の字を合わせないので、旧の判定でも新の判定でも区別できない（要修正） | 見送り（下の「判断が必要なこと」）。コードの動きはプレビューで実測した（上の「包む前後の寸法」の最後の項）。fake_dom.js は全ページの JS のテストの共通の部品で、`textContent` を子孫まで合わせると他のテスト（297件）の前提が変わるため、2回目の後に直さず次の指示に回す |
| aria-label の無いリンクを使い回して写真を描き直すと、見えない文字が2つになる（検討） | 意図どおり（使い回す実装は今のコードに無い〈レビューも同じ結論〉。aria-label の側の守りは残す） |
| 包みに見えない文字を入れる形（個別ページの名前の面）では「、」の位置が前になる（検討・軽微） | 意図どおり（名前は別の見出しの要素で、続けて読まれない） |
| `a:has(> .mj-mark > img:first-child)` の当たり過ぎ（確認） | 問題なし（レビューの結論） |
| 提案3件（`catch {`、注記2か所の言い回し） | 見送り（2回目の後にコードを変えないため。次の指示で直すなら一緒に） |

- テスト（最後のコードのコミット 4c5d7f4a16 の状態）: `python3 -m unittest discover -s scripts/tests` 3494件 OK（skipped 1。4c5d7f4a16 は marks.css だけの変更で、Python のテストの対象外）、`node --test scripts/tests/js/*.test.js` 298件 pass

### 受け持ちの外のファイルの差分（全文。PRP・TOP の伝言の確かめ用）

`git diff origin/cloudflare...HEAD -- scripts/generate_pro_pages.py navbar.js`（基点 e299f9757f）:

```diff
diff --git a/navbar.js b/navbar.js
index 25b14f6237..b080f608c7 100644
--- a/navbar.js
+++ b/navbar.js
@@ -141,6 +141,10 @@ function mjNavBand(current) {
 	var script = document.createElement('script')
 	script.src = '/assets/nav.js'
 	document.head.append(script)
+	// 丸い写真のケーキと輪(#775)
+	var marks = document.createElement('script')
+	marks.src = '/assets/marks.js'
+	document.head.append(marks)
 }
 
 // NAV_ITEMS に今いる項目の印を付けた一覧(window.mjNavItems の形: {label, href, target, current} と {label, children, current})。
diff --git a/scripts/generate_pro_pages.py b/scripts/generate_pro_pages.py
index f3d9bc92fc..36420c7a95 100644
--- a/scripts/generate_pro_pages.py
+++ b/scripts/generate_pro_pages.py
@@ -132,6 +132,10 @@ CLEAR_LABEL = "絞り込みを解除"  # 絞り込みの1行の「✕ 解除」
 NONE_TEXT = "該当する選手はいません"  # 絞り込みで0人のときだけ見える文(live/・title/ と同じ、#412。PRP-21 の L4)
 FAV_EMPTY = "お気に入りの選手はまだいません。選手のページの ☆ で追加できます"  # 「個別ページ」をやめた(2026-11-30 の決定 T7)
 PLANS_FILE = "plans.json"  # 全在籍者の今後の予定(新しいトップ〈#101〉のお気に入りの予定が読む。2026-11-03 の決定)
+MARKS_FILE = "marks.json"  # 丸い写真のケーキと輪の元(assets/marks.js が全ページで読む。#775、2026-12-18 の決定 5)
+# 誕生日は昨日から3日後まで、放送対局・最強戦の卓は今日と明日。読む側が端末の時計の日本時間の今日で引くので、生成の後に0時をまたいでも、
+# 生成が止まった翌日も今日のキーがある
+MARKS_BIRTHDAY_DAYS, MARKS_LIVE_DAYS = range(-1, 4), range(0, 2)
 SEARCH_FILE = "search.json"  # 選手を探す部品の索引
 COMPARE_PLACEHOLDER = "選手名"  # 比較ページの左右の入力欄の薄い文字(2026-12-04 の決定)
 COMPARE_SIDES = (("a", "1人目の選手を選ぶ（選手名で検索）"), ("b", "2人目の選手を選ぶ（選手名で検索）"))  # ?a=・?b= の側と読み上げの名前
@@ -1825,6 +1829,24 @@ def plans_json(site):
     return json.dumps({"plans": rows}, ensure_ascii=False, separators=(",", ":")) + "\n"
 
 
+def marks_json(site, today):
+    """pro/marks.json: {"birthdays": {"MM-DD": [slug]}, "live": {"YYYY-MM-DD": [slug]}}(#775)。キーは MARKS_* の日の全部(空でも置く)。
+    live は放送対局(対局者・実況・解説)と最強戦の卓。道場部ゲストは入れない(2026-12-18 の決定 3)。
+    簡略化: 2/29 生まれは閏年の 2/29 にだけ入る(サイトのトップの誕生日の面と同じ。平年に寄せるならここ)"""
+    days = [today + datetime.timedelta(days=d) for d in MARKS_BIRTHDAY_DAYS]
+    birthdays = {d.strftime("%m-%d"): [] for d in days}
+    live = {(today + datetime.timedelta(days=d)).isoformat(): set() for d in MARKS_LIVE_DAYS}
+    for pro in site.pros:
+        _label, key = birthday_parts(pro.birthday)
+        if key in birthdays:
+            birthdays[key].append(pro.slug)
+        for plan in site.plans.get(pro.name, []):
+            if plan.kind in (KIND_LIVE, KIND_SAIKYO) and plan.date in live:
+                live[plan.date].add(pro.slug)
+    data = {"birthdays": {k: sorted(v) for k, v in birthdays.items()}, "live": {k: sorted(v) for k, v in live.items()}}
+    return json.dumps(data, separators=(",", ":")) + "\n"
+
+
 def ics_text(text):
     """TEXT の値のエスケープ(RFC 5545 3.3.11)"""
     return text.replace("\\", "\\\\").replace(";", "\\;").replace(",", "\\,").replace("\r\n", "\\n").replace("\n", "\\n")
@@ -2064,7 +2086,8 @@ def remove_stale(slugs):
 
 
 def main():
-    site = prepare()
+    today = datetime.datetime.now(JST).date()
+    site = prepare(today=today)
     started = time.time()
     drawn, kept, removed_images, skipped = draw_ogp(ogp_images(site), ogp_renderer(houou_pages.race_page.print_warning))
     print(f"選手別の OGP 画像: 描いた {drawn}枚・描き直さなかった {kept}枚・消した {removed_images}枚・描かなかった {skipped}枚"
@@ -2072,6 +2095,7 @@ def main():
     write(OUTPUT_DIR / "index.html", render_top(site))
     write(OUTPUT_DIR / SEARCH_FILE, search_index(site))
     write(OUTPUT_DIR / PLANS_FILE, plans_json(site))
+    write(OUTPUT_DIR / MARKS_FILE, marks_json(site, today))
     write(OUTPUT_DIR / COMPARE_FILE, compare_json(site))
     write(OUTPUT_DIR / COMPARE_DIR / "index.html", render_compare(site))
     for pro in site.pros:
@@ -2099,6 +2123,7 @@ def run_check():
         result.attempt("AI 検索のプロフィール", ask_profiles, site)
         result.attempt("_redirects の区画", redirects_content, site, live_pages.REDIRECTS_PATH.read_text(encoding="utf-8"))
         result.attempt("今後の予定の JSON", plans_json, site)
+        result.attempt("ケーキと輪の JSON", marks_json, site, datetime.datetime.now(JST).date())
         result.attempt("比較ページ", render_compare, site)
         result.attempt("比較ページの JSON", compare_json, site)
         for pro in site.pros:
```

### cloudflare との差（報告の時点）

- origin/cloudflare は着手後に進んだ（WRT-07 のマージ〈navbar.js の 404 の分岐・assets/nav.js の1行〉と毎朝の再生成など）。`git merge-tree` で衝突なし。マージする指示で取り込む

## 報告

- 状態: 判断待ち / 続き: CHAT-1218-SRV-66
- ブランチ: work/1218-srv
- ログ: https://github.com/retroeater/mj/blob/work/1218-srv/docs/logs/CHAT-1218-SRV-65.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-srv
- 確認用URL: プレビューあり（URL は最終報告）。確かめたページ: wayhome/・saikyo/players/・houou/players/・pro/・pro/<slug>/・pro/compare/・トップ（誕生日の面・AI 検索）。この版で見えるはずの印: 今日（12/18）が誕生日の在籍者（pro/ の表の赤木クロなど）の写真の右上のケーキ、今日の放送対局の在籍者（トップの誕生日の面の高野宏治など）の写真の朱の輪
- マージ: しない（指示の「判断待ちで止まる」。決定の記録も先に入れていない）
- issue: #775（着手コメント issuecomment-7836174058。open のまま）
- 判断が必要なこと:
  1. マージの可否。受け持ちの外の `scripts/generate_pro_pages.py`（PRP）と `navbar.js`（TOP）の差分の全文は `## 経過`「受け持ちの外のファイルの差分」。マージすると毎朝の pro/ の再生成で pro/marks.json が日ごとに変わり、全ページが marks.js（と印のある日は marks.css）を読む
  2. 誕生日の日数。指示文の「昨日〜3日後の4日分」は日数が合わない（昨日〜3日後は5日）。5日分（昨日・今日・1〜3日後）のキーを書いた（どちらの読みも含む）。4日にするなら昨日か3日後のどちらを外すか
  3. 2回目のレビューの要修正（テストの穴）を見送った。頭の1字の丸だけのリンクの行き先の判定を node のテストで押さえるには、共通の部品 `scripts/tests/js/fake_dom.js` の `textContent` を子孫の字まで合わせる形に変える必要がある（他のテストへの影響を見る）。動きはプレビューで実測済み。次の指示で直すか
  4. 撮影で印を出すため、marks.json と AI 検索の答えを Playwright の route で差し替えた（今日の実データでは #1・#9・#12・#23 の選手に印が無い）。実データだけで見えるのは #21・#26 など
  5. お気に入りの誕生日の行（#29）は `/pro/<slug>/` へのリンクなので、今の時点でケーキが付く（決定9の向き。行の形は次の指示で見る）
- 未確認の項目:
  - 本番での見え方（マージしていない）
  - #18・#24・#27・#28 は撮っていない（指示の「少なくとも」の範囲外。slug の手がかりは同じ形なので付く見込みだが、実物では見ていない）
  - 実機（iOS Safari など）での見え方。撮影は Chromium だけ
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d1989469）: https://github.com/retroeater/mj-logs/tree/main/guide/d1989469

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d1989469/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d1989469/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d1989469/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d1989469/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d1989469/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d1989469/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b74fb7af.md
