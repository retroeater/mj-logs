# CHAT-1216-FCS-35

- 着手日時: 2026-12-16（JST）
- 対象issue: #769
- ブランチ: work/1216-fcs

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の「途中で抜けた選手」の降級の人数の食い違い（RSC-73 の No.20）を調べ、説明文の点検への平野さんの決定を記録する Chat-Ref: CHAT-1216-FCS-35 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈調査のログと決定の記録〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1216-fcs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1216-RSC-73 の説明文の点検（#769 のコメント https://github.com/retroeater/mj/issues/769#issuecomment-7756823377 ）の No.20 について調べる。表の下では結果が空の途中棄権の選手も「降級（途中棄権）」にまとめているのに、降級の人数から引くのは result が「降級」の選手だけになっている。この食い違いが実際の表で確率・ボーダーを変えているかを確かめる。コードは変えない。あわせて、点検の他の項目への平野さんの決定を記録する。
決定（2026-12-16、平野さん）

* No.4・5（「選手の実力差は入れていない」「<1% でも逆になることがある」などの断りの一文）: 足さない。2026-12-11 の決定（docs/decisions/houou.md の CHAT-1211-FCS-10 の節）のまま
* No.17（帯に「（中央値）」を足す）: 足さない。帯の形は CHAT-1211-FCS-10 のまま
* No.3（説明文の期の範囲「第23期前期〜第43期前期」に進行中の期が入らない）: このままにする。範囲は「確率の計算に使った基礎データ（σ）の期」で、進行中の期を含まないという理解で正しければ直さない
* No.20: Code に調べだけをさせる（この指示）

前提（チャット側。平野さんの決定ではない）

* チャット側が cloudflare で読んだこと（行番号は読んだ時点のもの。食い違えば実物に従い、ログに書く）:
   * scripts/generate_houou_pages.py の `forecast_sigma`（1392行あたり）は、順位変動のデータ（site.periods）の半期の表（キーが -1・-2）だけから σ を計算し、進行中の期を入れない。`render_forecast` の説明文の範囲（1562行あたり）も同じ半期の期のキーから `term_range` で作る。よって No.3 の平野さんの理解は正しいとチャット側は判断した
   * assets/houou_forecast.js の `positions`（84行あたり）の `outDown` は result が「降級」の選手だけを数え、`downCount` を減らす。表の下（616行あたり）は `result || DOWN_RESULT` で、result が空の選手も「降級（途中棄権）」にまとめる
* 確かめていないこと（要確認）: 生成時の確率（scripts/houou_forecast_calc.js）が `positions` と同じ数え方をしているか。過去の期・進行中の期のデータに「途中で抜けた（end が全節数より小さい）のに result が『降級』でない選手」がいるか
* 2026-12-13 の決定（docs/decisions/houou.md）により、進行中の期は後の節の順位表にいない選手を前の節からも消すので、進行中の期では該当が出ない見込み（要確認）
* No.11（節の途中でも「終了時点」と出る）は、2027-01-14 の第5節の取り込みの指示で扱う。No.12（括弧の半角）は、この調べの結果を見てから平野さんに伺う。どちらもこの指示では扱わない
* 調べの手段は、リポジトリにあるデータ（houou/forecast/ の json、順位変動のデータ）を読む使い捨てのスクリプトでよい。スクリプトはコミットしない（ログに要旨を書く）

手順

1. 上の「前提」の読み取り（`forecast_sigma`・`render_forecast` の範囲・`positions` の `outDown`・表の下の `outResults`）を cloudflare の実物で確かめる。houou_forecast_calc.js が降級の人数をどう数えるか（`positions` を使うか、別の数え方か）も読んで書く。食い違えば、その内容をログに書いて止まる
2. 過去の期と進行中の期のすべての表（期・リーグ・組）について、途中で抜けた選手（end が全節数より小さい選手）を洗い出し、result の値ごとに数える。result が「降級」でない選手（空・「残留」・その他）がいる表を全件、表で書く。列は「期・リーグ（組）・全節数・抜けた節・result の値・その表の降級の枠・`downCount`（その選手を数えない今の値）・その選手を降級に数えたときの値」。選手の氏名は書かない（抜けた理由に触れるため）
3. 手順2で該当があれば、その表の各時点（抜けた節より後の節）で、今の確率と予測ボーダー（prob の json の値）と、その選手を降級に数えたときの値とがどれだけ違うかを確かめる。全時点を計算し直すのが重いなら、違いの出る時点の数と1つの代表の時点の値だけでよい（どちらにしたかを書く）。該当が0件なら手順3は飛ばす
4. #769 に、着手中のコメントと結果のコメントを書く（本文・状態・ラベルは変えない）。結果のコメントには、手順2の件数と手順3の違い、それを踏まえた直し方の案（表示を result に合わせるか、人数の数え方を表示に合わせるか、直さないか）を、得・損を添えて書く。直しはしない
5. 上の「決定（2026-12-16、平野さん）」を docs/decisions/houou.md の FCS の節に「2026-12-16（CHAT-1216-FCS-35）」として記録する。RSC-73 の点検のコメントへのリンクと、No.3 の理解が正しかったこと（手順1で確かめた内容）を添える。CHAT-1211-FCS-10 の決定は置き換えない（変えなかったことの記録）

止まる条件

* 手順1の読み取りが実物と食い違い、調べの前提が成り立たない（ログに書いて止まる）
* 同じ論点（途中棄権の降級の人数）を扱う open の issue か、#769 に他セッションの着手中コメントがある
* docs/decisions/houou.md の記録先の節の今の内容が、上の決定と矛盾している（同じ趣旨の記述があるだけなら止めず、置き換え・拡張してよい。処理を報告に書く）
* 差分が docs/（ログ・docs/decisions/houou.md）の外に及ぶ（コード・生成物・データを変える必要が出たら、変えずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-FCS-35.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- Chat-Ref の重複: `git log --all --grep CHAT-1216-FCS-35` で該当なし
- 0章ゲート: 指示文の最後の行が「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、この「指示」欄の末尾と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1216-fcs は無かったので origin/cloudflare から作った
- #769: Open。RSC-73 の着手中（7756220147）の後に完了のコメント（7756837928）があり、他セッションの着手中は無い。着手中のコメントを書いた（7758533898）
- 同じ論点の open の issue（search/issues「途中棄権」「途中で抜けた」「降級 人数」）: 途中棄権の降級の人数を扱う issue は無い（当たったのは #769 自身と、別の論点の #712・#767・#773 など）

### 1. 読み取りの確かめ（cloudflare 077da1d964 の親 = origin/cloudflare）

- `scripts/generate_houou_pages.py` `forecast_sigma`（1392 行）: 順位変動のデータ（`site.periods`）の、キーが `-0` で終わらない表（半期）だけの増分から σ を出す。docstring にも「進行中の期（R_昇降級予測の「鳳凰」）は入れない」。σ を使う `forecast_prob_files`（1550 行）も `forecast_sigma(site.periods)`
- `render_forecast`（1560 行）: 説明文の範囲は `term_range({…for k in periods if not k.endswith("-0")})`（1562 行）で、`periods` は `site.periods`（1577 行 `render_forecast(site.periods, site.live)`）。進行中の期（`site.live`）は範囲に入らない
- → No.3 の平野さんの理解（範囲は σ の基礎データの期で、進行中の期を含まない）は正しい。前提と一致
- `assets/houou_forecast.js` `positions`（77 行〜）: `outDown` は `out` のうち `result === DOWN_RESULT`（'降級'）の選手だけを数え（84 行）、`downCount` = `max(down.count − outDown, 0)`（88 行）。前提と一致（行番号は 84 行で一致）
- 表の下（616 行）: `outResults` は `ev.out` の `result || DOWN_RESULT` で、result が空の選手も「降級」の見出し（「降級（途中棄権）」）にまとめる。前提と一致
- `scripts/houou_forecast_calc.js`: `assets/houou_forecast.js` を `require` し（12 行）、第k節の確率は `fc.positions(unit, round)` の `active`・`upCount`・`downCount` で `simulate` する（168〜171 行。コメント「ブラウザの表と同じ並び・人数は fc.positions()」）。降級の人数の数え方は表と同じ（別の数え方は無い）
- `isOut`（29 行）: `typeof player.end === 'number' && player.end < round`。抜けた選手は「end より後の節」で外れる

### 2. 途中で抜けた選手の洗い出し

- 使い捨てのスクリプト（node。`assets/houou_forecast.js` を require して、ページと同じデータ〈過去の期 `houou/race/<期>.json`、進行中の期 `houou/forecast/<期>.json`〉の全表に `positions` を当てた。コミットしない）
- 対象: 462 表（過去の期 61 ファイル＋進行中の期 `43-2` の 17 表）
- end が全節数より小さい選手: 3 人（result「降級」2・「残留」1。空は 0）
  - 降級: 28-2 D2（全5節、第4節まで）・42-0 A1（全13節、第8節まで）。表示（「降級（途中棄権）」）と人数の扱い（降級の枠から1を引く）が合っている
  - 進行中の期（43-2）の選手は全員 `end` を持たない（557 人とも None、result は空）。`isOut` は常に偽で、該当は出ない（2026-12-13 の決定で、後の節にいない選手は前の節からも消している）
- result が「降級」でない途中で抜けた選手がいる表（全件）:

| 期 | リーグ（組） | 全節数 | 抜けた節 | result の値 | その表の降級の枠 | `downCount`（今の値） | その選手を降級に数えたときの値 |
|---|---|---|---|---|---|---|---|
| 第24期前期（24-1） | D2 | 5 | 第4節まで打ち、第5節で抜けた | 残留 | なし（0） | 0 | 0 |

- この選手の表の下の見出しは「残留（途中棄権）」（result があるので `result || DOWN_RESULT` は「残留」）。表示と人数の扱いは合っている

### 3. 確率・ボーダーへの違い

- 該当は 24-1 D2 の 1 表。この選手が外れるのは第5節（最後の節）だけで、確率を出す節は第1〜4節（`houou/forecast/prob/24-1.json` の該当の表の `r` のキーが 1〜4）。違いの出る時点は 0。降級の枠も無く、降級に数えても `downCount` は 0 のまま（`max(0 − 1, 0)`）
- 計算し直しは要らなかった（違いの出る時点が無いため。全時点を確かめた扱い）
- 結論: No.20 の食い違い（result が空の途中で抜けた選手を、表示は降級にまとめ、人数からは引かない）は、今のデータでは1表も起きていない。食い違いが起きる条件は「途中で抜けた選手の result が空」で、過去の期のデータには無く、進行中の期は `end` を持たない

### 4・5. コメントと決定の記録

- #769 に結果のコメント（7758561941）: 件数・違い（0）・直し方の案3つ（A 直さない／B 表示を result に合わせる／C 人数の数え方を表示に合わせる）の得・損と、Code の見立て（今は A で足りる。気になるなら、途中で抜けた選手の result が空なら生成で警告する検査を別の指示で足す）。本文・状態・ラベルは変えていない
- docs/decisions/houou.md の末尾に「2026-12-16（CHAT-1216-FCS-35）」の節を足した（決定4項目・No.3 の確かめ・No.20 の調べの結果・チャット側の前提）。記録先の CHAT-1211-FCS-10 の節は、断りの一文は要らない・帯は「昇級ボーダー予測 +81.4」の形・説明文の期の範囲はデータから入れる、で今回の決定と矛盾しない。置き換えていない
- 差分: docs/logs/CHAT-1216-FCS-35.md・docs/decisions/houou.md だけ
- テスト: Python OK（skipped 1）。check-assets: run 49713723214 success（head d31d2d1949）
- マージ: push 直前の再 fetch で `git merge-base --is-ancestor origin/cloudflare HEAD` が真。`git push origin work/1216-fcs:cloudflare`: `0015629398..d31d2d1949`

## 報告

- 状態: 完了
- ブランチ: work/1216-fcs
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1216-FCS-35.md
- 比較URL: https://github.com/retroeater/mj/compare/0015629398...d31d2d1949
- 確認用URL: https://github.com/retroeater/mj/issues/769#issuecomment-7758561941
- マージ: 済み `0015629398..d31d2d1949`（docs のみ: docs/decisions/houou.md・このログ）。check-assets run 49713723214 success、テスト OK
- 読み取りの確かめ: 前提の5点（`forecast_sigma`・`render_forecast` の範囲・`positions` の `outDown`・表の下の `outResults`）は実物と一致。`houou_forecast_calc.js` は `fc.positions()` を使い、降級の人数の数え方は表と同じ。No.3 の平野さんの理解は正しい
- No.20 の調べ: 462 表のうち途中で抜けた選手は 3 人（降級 2・残留 1・空 0）。result が「降級」でないのは 24-1 D2 の 1 人（残留。降級の枠なし、`downCount` は今も降級に数えても 0、外れるのは確率を出さない最後の節だけ）。確率・ボーダーが変わる表・時点は 0。進行中の期の選手は `end` を持たず該当しない
- 直し方の案: #769 のコメント 7758561941（A 直さない／B 表示を result に合わせる／C 人数の数え方を表示に合わせる。Code の見立ては A、気になるなら生成で警告する検査を別の指示で）
- 決定の記録: docs/decisions/houou.md「2026-12-16（CHAT-1216-FCS-35）」（No.3・4・5・17・20。CHAT-1211-FCS-10 は置き換えていない）
- issue: #769（open のまま。コメント 7758533898〈着手中〉・7758561941〈結果〉）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 77fdde3f）: https://github.com/retroeater/mj-logs/tree/main/guide/77fdde3f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/77fdde3f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00156293.md
