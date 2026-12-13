# CHAT-1213-FCS-18

- 着手日時: 2026-12-13
- 対象issue: #376
- ブランチ: work/1213-fcs-csv（CHAT-1213-FCS-17 の続き）

## 指示

【Claude作成】Claude Code 向け指示：第1〜3節の CSV の名前を「別名」で名寄せしてから取り込み、プレビューで止まる（#376、FCS-17 の続き） Chat-Ref: CHAT-1213-FCS-18 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1213-fcs-csv を続けて使う（CHAT-1213-FCS-17 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1213-FCS-17 の判断待ちへの答え。E1 2組の第1・2節の名前と第3節以降の名前の入れ替わりは、同じ選手の改名（樫野凪 → かしのなぎ）。CSV の名前を既存の名寄せ（「別名」）で今の名前に直してから、第1〜3節を「鳳凰」シートに書き込み、プレビューで止まる。
決定（2026-12-13、平野さん）

* 第1〜3節の昇級・降級の枠は第4節の枠を使う（CHAT-1213-FCS-17 の決定のまま）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: E1 2組の入れ替わりは改名で、同じ選手。根拠は docs の既存の記述（`docs/decisions/houou.md` の名寄せの結果「樫野凪 → かしのなぎ」、`docs/decisions/dojo-guest.md`「『プロ』シートに『樫野凪』が無いのは改名のため」、`docs/notes/wrcr-top.md` の名寄せの例）。名寄せはほかのページと同じ `scripts/lib/name_book.load()`（「プロ」「連盟プロ以外」「別名」）を使い、CSV の読み取りに個別の読み替えを書き足さない（要確認。今の取り込みが名寄せを通していないなら、CSV の読み取りの段だけで通す）
* チャット側の判断: FCS-17 の仮置き1〜3（順位の付け直し・試合数を空にする・途中で抜けた選手を `build_units()` で扱う）と、E3 2組の3名を途中で抜けた選手として扱う形（E3 は降級の帯が無いので結果は残留、枠は変わらない）は、FCS-17 の報告のまま進める（過去に平野さんが決めた途中で抜けた選手の扱い〈CHAT-1211-FCS-04〉に沿うため）。プレビューで平野さんが見て、違えば直す
* 名寄せの後は、登録名に無い名前が第4節の取り込みと同じ1名になる見込み（FCS-17 の報告の表）

手順

1. CHAT-1213-FCS-17 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1213-FCS-18` を足す。CSV の読み取りに名寄せ（`name_book.load()`）を通し、テストを足す（樫野凪の行が かしのなぎ になること）
2. 作業ブランチの ref で dry を実行し、登録名に無い名前の数・表の数（各節 17）・行の数（1,674）を確かめる。止まる条件に当たらなければ書き込みを1回行い、作業ブランチで昇降級予測を再生成する
3. プレビューで、第43期後期の表で第1〜4節が選べること、第1〜3節の帯と確率、E3 2組の途中で抜けた3名の表示、E1 2組の第1〜3節で かしのなぎ が1人として続くことを、360px と 1280px で確かめる。docs/decisions/houou.md にこの指示の節を足し、判断待ちで止まる。平野さんに見てほしいページ（期・リーグ・節）を報告に書く

止まる条件

* 「鳳凰」シートに第43期後期の第1〜3節の行が既にある（書かずに止まる）
* 名寄せの後も、登録名に無い名前が第4節の取り込み（1名）より多い（書かずに止まり、表で書く。名前は書かない）
* dry の表の数・行の数が、タブ（第1節 560・第2節 557・第3節 557）と合わない
* 「鳳凰」シートへの書き込みが、第43期後期の第1〜3節の追記のほかに及ぶ形になった
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 生成物の差分に、第43期後期の第1〜3節の追加で説明できない行が出た（想定外の行は全部ログに書く）。昇降級予測のほかのページが変わった
* テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（書き込んだ行の数を書く）
* マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-FCS-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 「指示」欄の末尾が指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし。`FCS` は続きの系列
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし（冒頭の行は1行につながって貼られていた。「指示」欄には貼られたとおりに写した）
- 作業ブランチ: `git fetch --prune` の後、work/1213-fcs-csv はリモートにあり、ローカルと同じ（7580569a27）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽だったので、ログを先に push（指示の開始のコミット）してから origin/cloudflare を merge で取り込んだ（ba8d7ef11f、衝突なし。scripts/・.github/ の変更は入っていない）
- #376: open。最新のコメントは FCS-17 の自分のもの。着手中のコメント（7663365985）
- CHAT-1213-FCS-17 のログの状態に「/ 続き: CHAT-1213-FCS-18」を足した
- 未マージの work/ ブランチ: work/1212-fcs-pub・work/1213-sug が `scripts/generate_houou_pages.py` を変えている（この指示では変えない）。work/1115-rsc-autowrite が `scripts/check_unused_names.py` の `NAME_RESOLVERS` に行を足している（research_candidates の行の後。この指示が足すのは generate_title_pages の行の後で、別の箇所。止まらない）

### 手順1（名寄せ）

- 今の取り込み（Ampai の経路）は名寄せを通していない（Ampai の名前は今の登録名）。指示のとおり CSV の読み取りの段だけで通した
- `scripts/import_houou_ampai.py` に `resolve_names()` を足し、`csv_main()` で `name_book.load()` の `NameBook.resolve` を CSV の名前に当てる（今の名前と違えば直す。解決できない名前はそのまま）。直した名前の種類の数を出す（名前は Actions のログにだけ）
- 名寄せの関数の台帳（`scripts/check_unused_names.py` の `NAME_RESOLVERS`、`scripts/tests/test_name_resolvers.py` が関数と突き合わせる）に `import_houou_ampai.resolve_names` を「外す」（毎週の検査は「鳳凰CSV」シートを読まない、手動の1回だけの取り込み）で足した。足さないと上のテストが落ちる
- テスト: 改名前の名前（別名の変換前）が今の名前になること・解決できない名前がそのままになること・直した後は E1 2組の名前の差が出ないことを `scripts/tests/test_houou_csv_import.py` に足した。`python3 -m unittest discover -s scripts/tests` OK（skipped=1）
- コミット a5bd9dd11b

### 手順2（dry）

- dry（run 49049690904、a5bd9dd11b）: success（書いていない）
  - 名寄せで直した名前: 1種類（E1 2組の改名前の名前 → 今の名前。指示の改名と一致することを Actions のログで確かめた）
  - 第1節 17表 560名・第2節 17表 557名・第3節 17表 557名。書くなら 1,674行（タブの行の数と同じ）
  - 順位の付け直し: 51表（FCS-17 と同じ）
  - 登録名に無い名前: 1名（第4節の取り込みも 1名）
  - 節の間の名前の差は E3 2組の第1節→第2節だけ（第1節にいて第2節からいない3名。増えた名前は0）
  - 「鳳凰」シートに第43期後期 B 以下の第1〜3節の行は無い（あれば止まる確かめが通った）

## 報告

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a7bc10a1）: https://github.com/retroeater/mj-logs/tree/main/guide/a7bc10a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a7bc10a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
