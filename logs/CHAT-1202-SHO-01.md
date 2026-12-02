# CHAT-1202-SHO-01

- 着手日時: 2026-12-02
- 対象issue: #671
- ブランチ: work/1202-sho
- 着手時HEAD: 14588035a

## 指示

【Claude作成】Claude Code 向け指示：大会ページの title・説明文の称号（HOLDER_TITLES）を6大会へ広げる（#671）
Chat-Ref: CHAT-1202-SHO-01
マージ: 承認済み（チャットで）。ただし下の「止まる条件」の確かめが1つでも通らなければマージせずに止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1202-sho を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1202-sho origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
大会ページの `<title>` と説明文に称号を入れる形（`HOLDER_TITLES`、今は鳳凰戦だけ）を、称号が大会名と別の語になる6大会へ広げる。「十段位 歴代」などの検索を大会ページへ着地させるため（鳳凰戦では「鳳凰位 歴代」が title/houou/ に着地するようになった。#671 のコメント https://github.com/retroeater/mj/issues/671#issuecomment-7332848844 ）。
決定（2026-12-02、平野さん）

* 広げる範囲は「称号が大会名と別の語になる大会」だけ。称号が大会名と同じ大会・称号の無い大会には入れない（同じ語が2回出て、新しい検索語も増えないため）
* 大会と称号（連盟の公式の表記として平野さんが示したもの）: 十段戦＝十段位、王位戦＝王位、鸞和戦＝鸞和位、達人戦＝達人位、鳳匠戦＝鳳匠位、昇龍戦＝昇龍位
* 新しいページは作らない。h1・og:title は変えない（鳳凰戦と同じ）
* マージは条件付きで承認（下の「止まる条件」を満たすときだけ）
* #671 はこの指示では閉じない（閉じる時期は平野さんとチャットで決める）

前提（チャット側。平野さんの決定ではない）

* `scripts/generate_title_pages.py`（origin/cloudflare）の113行付近に `HOLDER_TITLES = {"houou": "鳳凰位"}`、その上に「簡略化: 鳳凰戦だけ(2026-11-05 の決定)…」のコメントがある。使うのは `taikai_page_title()`（899行付近）と `taikai_description()`（907行付近）。チャット側が 2026-12-02 に読んだ
* 6大会の slug は #671 のコメントの表から: judan（十段戦）・oui（王位戦）・ranwa（鸞和戦）・tatsujin（達人戦）・housho（鳳匠戦）・shouryu（昇龍戦）。シート「大会」の slug・大会名と一致するかは（要確認）
* 文書で `HOLDER_TITLES` に触れているのは `docs/notes/title-pages.md`（31行付近、「鳳凰戦の大会ページだけ…」）と `docs/decisions/seo-bing.md`（327行付近に「広げる大会と称号は次の指示で決める（未実装、#671）」）。ほかにもあれば同じく直す
* チャット側が 2026-12-02 に REST で見た範囲では、未マージの work/ ブランチで `scripts/generate_title_pages.py`・`title/` を変えているものは無かった
* 書く値の例（実物の大会名・期間・優勝者に従う）: title「十段戦 歴代十段位・優勝者（<期間>）」、説明文「十段戦について、歴代十段位（歴代優勝者、<期間>）をまとめています。現十段位は<優勝者>。」

手順

1. #671 が open であること、`HOLDER_TITLES` と2つの関数が前提のとおりであること、6つの slug がシート「大会」にあり大会名が上の表のとおりであることを確かめ、食い違えば止まる。`git branch -r --no-merged origin/cloudflare` で、`scripts/generate_title_pages.py` の `HOLDER_TITLES`・2つの関数か `title/` の6大会のページを変えている未マージのブランチが無いことを確かめる。#671 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. `HOLDER_TITLES` に6大会を足し、コメントの「簡略化: 鳳凰戦だけ」を今回の決定（称号が大会名と別の語の大会だけ、2026-12-02、#671）に直す。`docs/notes/title-pages.md` と `docs/decisions/seo-bing.md` を、追記先の今の内容を読んでから直す（seo-bing.md は「未実装」の行を置き換え、上の「決定」を書く。同じ趣旨の記述は置き換え・拡張してよく、矛盾して判断が要るときだけ止まる）。title/ を再生成し、同じシートの読み取りで変更前（origin/cloudflare のコード）と変更後の生成物を比べる（比べ方は Code が選び、ログに書く）
3. 止まる条件に当たらなければマージし、本番で6ページを確かめる（`?v=<未使用の値>` を付けて取り、`<title>` と `<meta name="description">` が見込みどおり。title/houou/ が変わっていないこと）。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする。#671 に、6大会の新しい title・説明文の表（全件）と、効果は翌月以降の Search Console の月次の取得分（docs/gsc/<YYYY-MM-01>/）で見ることをコメントする。#671 は閉じない

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 手順1の前提が食い違う。同じ論点の open issue（#671 のほか）や、ほかのセッションの着手中コメントがある
* 変更前後の生成物の比べで、6大会の大会ページ（title/<slug>/index.html）の `<title>`・説明文（description と、それを写す og:description・twitter:description などの meta、JSON-LD の description があればそれも）のほかに差分がある。title/houou/・期ページ・入口・search.json など、ほかのファイルに1行でも差分がある、または6ページのうち1つでも変わっていない（search.json などが title・説明文を写していて差分が出たときは、その行を全部ログに書いて止まる）
* 6ページの新しい `<title>`・説明文が、`taikai_page_title()`・`taikai_description()` の形（「<大会名> 歴代<称号>・優勝者（期間）」「<大会名>について、歴代<称号>（歴代優勝者、…）をまとめています。現<称号>は…。」）と上の称号の表どおりでない
* テスト（既存の title/ のテスト）が通らない。今回の変更で落ちると分かっているテストは直してよい（直した内容をログに書く）
* （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/generate_title_pages.py` の `HOLDER_TITLES`・`taikai_page_title()`・`taikai_description()`、または `docs/notes/title-pages.md`・`docs/decisions/seo-bing.md` の同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。`docs/decisions/*.md` の末尾の追記どうしの衝突は docs/notes/branch-operations.md のとおり解いてよい
* マージ後の自動の再生成（regenerate-page.yml など）で変わる範囲は、今回の6ページの title・説明文と、無関係なページ・シート側の変更の反映だけを見込む。それ以外に今回の変更による差分が出たら報告する。マージ後の check-run の失敗は「今回の変更による失敗」と「無関係な失敗」を分け、無関係なら原因を報告に書いたうえで本番の確かめと #671 へのコメントを進めてよい
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。6大会の新しい title・説明文は表で全件書く（略さない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-SHO-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0: ログの「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致することを確かめた
- 着手前の確認: `SHO` の重複なし（全ブランチのコミット・`docs/logs/` の履歴とも0件）。`work/1202-sho` はローカル・リモートとも無かったので `git checkout -b work/1202-sho origin/cloudflare`（14588035a）。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 手順1:
  - #671 は open（ラベルなし）。ほかのセッションの着手中コメントなし（最後は CHAT-1202-MHT-01 の着手中と結果のコメントで、その作業は完了済み）
  - `HOLDER_TITLES = {"houou": "鳳凰位"}` は113行、コメントは112行。`taikai_page_title()` 899行・`taikai_description()` 907行。前提のとおり
  - シートを読む鍵（`SHEETS_READER_SA_KEY`）はコンテナに無い（docs/notes/cloud-sessions.md「鍵」）。slug・大会名は origin/cloudflare の生成済み `title/<slug>/index.html`（シートから生成）で確かめた: judan＝十段戦・oui＝王位戦・ranwa＝鸞和戦・tatsujin＝達人戦・housho＝鳳匠戦・shouryu＝昇龍戦。今回の再生成（シートの読み取り）の結果でも確かめる
  - 同じ論点の open issue: 「称号」「HOLDER_TITLES」「十段位」で検索し、#671 のほかに無い
  - 未マージの work/ ブランチ: `git diff --stat origin/cloudflare...<branch>` で `scripts/generate_title_pages.py`・`title/` の6大会・`docs/notes/title-pages.md`・`docs/decisions/seo-bing.md` を見た。当たるのは `origin/work/1101-prp-pub` だけで、`generate_title_pages.py` の `member_link()`・`member_holder()`・`period_body()`・`pages()`（期ページの決勝メンバーの行き先）と6大会の期ページ（`title/<slug>/<期>.html`）、`title-pages.md` の40行付近・109行付近。`HOLDER_TITLES`・2つの関数・大会ページ（index.html）・title-pages.md の31行は変えていない（同じファイルの別の箇所なので止まらない）
  - #671 に着手中のコメント（https://github.com/retroeater/mj/issues/671#issuecomment-7340271432 ）。CLAUDE.md の順（コードを触る前）より後、コードの編集の後に書いた（順の取り違え）
- 手順2:
  - `HOLDER_TITLES` に6大会を足し、コメントを「簡略化: 称号が大会名と別の語の大会だけ(2026-12-02 の決定、#671)」に直した
  - テスト: 変更後に `test_descriptions.py` の2件が落ちた（王位戦〈slug oui〉を「称号の無い大会」の例にしていた）。今回の変更で落ちると分かっているものなので直した: `test_taikai_span_and_holder` の見込みを王位の形に、`test_holder_title_only_for_houou` を `test_holder_title_only_for_listed` に改め、王位戦を称号ありの例に、女流桜花（ouka）を称号なしの例に足した。全件 OK（2441件）
  - 文書: `docs/notes/title-pages.md` の31行を7大会に書き換え。`docs/decisions/seo-bing.md` は、docs/decisions/README.md の規則（前の決定を消さずに「→ 置き換え」を付ける）を指示文の「未実装の行を置き換え」より優先し、前の行の末尾に「→ 置き換え: 2026-12-02（CHAT-1202-SHO-01）」を付け、末尾に今回の決定の節を足した。ほかに `HOLDER_TITLES` に触れる文書は無い（`docs/notes/site-findings.md` の「鳳凰位 歴代」は過去の観測の記録なので変えない）
  - 比べ方: `regenerate-page.yml` を作業ブランチで手動実行（target_page `title_pages`・dry_run 真・compare_ref `origin/cloudflare`）。同じジョブの中で同じシートの読み取りから新旧のコードで生成し、中身の違うファイルの名前と行数を見る。続けて dry_run 偽で作業ブランチへ生成物をコミットさせ、6ページの行の中身を origin/cloudflare と比べる
- 比べの結果1（同じシートの読み取りで新旧のコード）: regenerate-page.yml run 46846987618（work/1202-sho、title_pages・dry_run 真・compare_ref origin/cloudflare）、success。注釈「compare: 差分あり 6 件」で、title/housho・judan・oui・ranwa・shouryu・tatsujin の index.html（各8行）だけ。title/houou/・期ページ・入口・search.json・years.json は差分なし
- 比べの結果2（中身）: 同じワークフローを dry_run 偽で実行（run 46847215060、success）し、作業ブランチへ 45a326123「chore: regenerate title/ via GitHub Actions」がコミットされた。`git diff -U0 origin/cloudflare...HEAD -- title/<slug>/index.html` の変わった行は6ページとも4行ずつ（`<title>`・meta description・og:description・ページ末尾の説明文 `p.mj-lead`）で、h1・og:title は変わっていない。twitter:description は無く、JSON-LD（パンくず）に description は無い。大会名・slug はシートの読み取り結果でも表のとおり
  - ほかに sitemap-title.xml の6ページの lastmod が 2026-11-05〜11-30 → 2026-12-02 に変わった（ワークフローの `update_sitemap_lastmod.py --from-git` が6ページの変更から導く。生成物の比べ〈compare〉には出ないもので、マージ後の自動の再生成でも同じ行が変わる。6ページの変更に従う行なので止まる条件の「ほかのファイル」には当たらないと判断した）
- テスト: `python3 -m unittest discover -s scripts/tests` 2441件 OK（変更前のコードでは、直したテストの王位戦の2つの見込みが通らない）
- 自己レビュー（docs/notes/self-review.md、2回）:

| 指摘 | 扱い |
|---|---|
| 1回目: oui が称号ありになり、称号の無い大会で現タイトルホルダーが全員不明のときの分岐をテストが通らなくなった（test_descriptions.py `test_taikai_span_and_holder`、提案） | 直した（b27d69489、`test_holder_title_only_for_listed` のループに名前なしの確かめを足した） |
| 2回目: 足した `endswith("をまとめています。")` は称号の有無どちらでも真で、称号なし側は前の行の assertEqual に頼っている（提案） | 意図どおり（同じ反復の前の行で称号なし側を完全一致で確かめている。2回目の後に直すとレビューを受けない変更になるため直さない） |
| 2回目: houou・oui の反復の名前なしの確かめは既存のテストと重なる（提案、害なし） | 意図どおり（同上） |

- 取り込み: origin/cloudflare に fab7dfd71（docs のみ、CHAT-1202-AIC-58 のログと docs/decisions/operations.md）が進んでいたので `git merge origin/cloudflare`（衝突なし）。テスト再実行 OK
- 未マージの work/ ブランチとの衝突: `git merge-tree` で HEAD と各ブランチを試すと7本（1009-swp-526・1011-swp-hnd・1011-swp-nav・1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1201-prp-pg）が衝突するが、origin/cloudflare と各ブランチでも同じファイルが衝突し、今回の変更で増える衝突のファイルは0件。work/1101-prp-pub とは衝突しない
- マージ: push 直前に再 fetch し `git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin work/1202-sho:cloudflare`（`fab7dfd71..cceca667c`、fast-forward）
- マージ後: cceca667c の check-run は Workers Builds: mj・regenerate（ページの再生成 run 46848059481）・sync（サイトマップの lastmod の同期 run 46848059443）とも success、notify は skipped。再生成・同期による追いのコミットは0件（作業ブランチで再生成済みのため差分なし）
- 本番（`curl -A 'mj-internal …' https://ryoei.pro/title/<slug>/?v=<未使用の値>`、マージの直後）: 6ページの `<title>`・meta description が下の表どおり。title/houou/ は「鳳凰戦 歴代鳳凰位・優勝者（第1期〜第42期）」「…現鳳凰位は白鳥翔。」のまま。ブラウザでの見え方は確かめていない
- #671 にコメント（https://github.com/retroeater/mj/issues/671#issuecomment-7340467698 ）。#671 は閉じていない
- 決定の記録: `docs/decisions/seo-bing.md` に今回の決定の節を足した（手順2のコミット）

### 6大会の新しい title・説明文（本番の値）

`<title>` の末尾の「 | 日本プロ麻雀連盟 | ryoei.pro」は略した。説明文は meta description・og:description・ページ末尾の説明文に同じ文。

| ページ | `<title>` | 説明文 |
| --- | --- | --- |
| title/judan/ | 十段戦 歴代十段位・優勝者（第1期〜第43期） | 十段戦について、歴代十段位（歴代優勝者、第1期〜第43期）をまとめています。現十段位は岡本和也。 |
| title/oui/ | 王位戦 歴代王位・優勝者（第1期〜第51期） | 王位戦について、歴代王位（歴代優勝者、第1期〜第51期）をまとめています。現王位は石川正明。 |
| title/ranwa/ | 鸞和戦 歴代鸞和位・優勝者（第1期〜第6期） | 鸞和戦について、歴代鸞和位（歴代優勝者、第1期〜第6期）をまとめています。現鸞和位は白鳥翔。 |
| title/tatsujin/ | 達人戦 歴代達人位・優勝者（第1期〜第3期） | 達人戦について、歴代達人位（歴代優勝者、第1期〜第3期）をまとめています。現達人位は森山茂和。 |
| title/housho/ | 鳳匠戦 歴代鳳匠位・優勝者（第1期） | 鳳匠戦について、歴代鳳匠位（歴代優勝者、第1期）をまとめています。現鳳匠位は清水香織。 |
| title/shouryu/ | 昇龍戦 歴代昇龍位・優勝者（第1期〜第2期） | 昇龍戦について、歴代昇龍位（歴代優勝者、第1期〜第2期）をまとめています。現昇龍位は山脇千文美。 |

## 報告

- 状態: 完了
- ブランチ: work/1202-sho
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1202-SHO-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1202-sho
- 確認用URL: なし（本番の HTML で6ページと title/houou/ を確かめた。プレビューは使っていない）
- マージ: 済（cceca667c。origin/cloudflare の取り込みのマージコミットを含む fast-forward）
- issue: #671（着手中・結果のコメント。閉じていない）
- 判断が必要なこと: なし
- 未確認の項目: ブラウザでの見え方と Google の検索結果の表示。効果（「十段位 歴代」などの着地が大会ページに移るか）は 2027-01-01 の Search Console の月次の取得分（docs/gsc/2027-01-01/）以降で見る
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cceca667）: https://github.com/retroeater/mj-logs/tree/main/guide/cceca667

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cceca667/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/14588035.md
