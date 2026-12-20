# CHAT-1204-PRP-69

- 着手日時: 2026-12-04
- 対象issue: #641・#695
- ブランチ: work/1204-prp（マージ済みのローカルが origin/cloudflare と同じ。差なし）
- 着手時HEAD: 177dcdf8f（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの選び方を最強戦の形にそろえ、検索の照合の規則を1か所にまとめ、放送対局の日付を案 D にしてマージする Chat-Ref: CHAT-1204-PRP-69 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず、鳳凰戦・女流桜花・WRC・WRC-R・最強戦・タイトル戦の検索で同じ語に同じ選手が引ける〈まとめる前と後で照合の結果が同じ〉こと、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1204-PRP-68 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開の前に入れると決めていた残りのうち、3つを入れる（2026-12-04 の平野さんの決定の順の2つ目）。pro/ は未公開のまま。
決定（平野さん）
比較ページ（2026-12-04）

* 選手の選び方を最強戦の対戦成績（saikyo/vs/）と同じ形にする: 左右に選手名の入力欄を2つ置き、間に VS のアイコン（32px）。「選手を選ぶ」の文字は外す
* 2つの入力欄の薄い文字（プレースホルダー）は、左右とも「選手名」
* 入力欄を押したときに「最近見た選手・お気に入り」を候補の先頭に出す今の動きは残す。今の「変更」のボタンは、入力欄の形に替わるなら外してよい（入力欄で選び直せるため） 検索の照合（2026-12-03）
* pro/ のトップの検索欄で打つと表も絞られる動きは残す。照合の規則（`assets/league.js` と `assets/pro.js` の2か所）は1か所にまとめる 放送対局の日付（#695 の pro/ 側、案 D。2026-12-03）
* 個別ページの放送対局の並びは、最後の動画の日付の順。日付は最初と最後の両方を出す。書き方は CHAT-1203-LVP-75 で live/ に入った日付の幅の書き方の関数を使う（同じ年は後ろの年を省く・月は残す・年をまたぐときは両方に年・同じ日は1つ） このマージは承認済み（上の条件つき。2026-12-04）

前提（チャット側。平野さんの決定ではない）

* 比較ページの入力欄の部品は、saikyo/vs/ の入力欄と同じものを使う（作り直さない）。選んだ後に入力欄に何を出すか（名前・写真）は saikyo/vs/ にそろえる。URL の `?a=`・`?b=` で選んだ状態で開ける今の動きは保つ
* 照合のまとめ: まとめる前に、`league.js` と `pro.js` の照合の違い（ひらがな・カタカナ・ローマ字・空白・旧名など）を表にしてログに書き、違いがあるときは、どちらにそろえたかを書く（公開中のページの結果が変わる方向にはそろえない。変わるなら止まる）。条件の「同じ語に同じ選手が引ける」は、各ページの索引に対して、代表の語（姓・名・読み・ローマ字・旧名・1文字）で照合の結果を前後で比べるテストで確かめる
* 日付の関数は、LVP-75 で入った関数を `git grep` で探して使う（同じ処理を pro/ に書き写さない）。見つからなければ止まる
* 記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-69）の節を足す。`docs/notes/pro-pages.md` を直す。`docs/new-page-checklist.md`「localStorage の規約」のキーの一覧に、`mj:recent-players:title`（TTL の伝言、2026-12-03）と、まだ載っていない `mj:recent-players:<slug>` のキーを足す（文書だけ）。#695 に pro/ 側が入ったことをコメントする

手順

1. 比較ページ: 選手の選び方を saikyo/vs/ の形にする。テストを直す・足す
2. 検索の照合: 違いの表を作り、照合の規則を1か所にまとめる。前後の照合の結果を比べるテストを足す
3. 放送対局の日付: 個別ページの放送対局の並びと日付を案 D にする。テストを直す・足す
4. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ と、`league.js` を使うページを作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。比較ページを 390px の明るい配色で1枚スクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-69/` に置く。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ が noindex のままかを確かめる

止まる条件

* 上の手順4 のテストの止まる条件
* 照合をまとめると、公開中のページの検索の結果が変わる
* LVP-75 の日付の幅の関数が見つからない
* 公開中のページの生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット無し・`PRP` は既存の識別子・work/1204-prp はマージ済み（ローカルが origin/cloudflare〈177dcdf8f〉と同じ）で、そこから続けた。#641・#695 は open で他セッションの着手中コメント無し（#695 に着手コメント）。目的の重なる未マージの `work/` ブランチ無し（LVP-75 は cloudflare に入っている）。「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行の欠けは無し（貼られた指示文は見出しの記号が落ちた形だったので、貼られたままを「指示」欄に置いた）
- 3. 放送対局の日付（582a16c36）
  - LVP-75 の関数を `git grep` で見つけた: `scripts/generate_live_pages.py` の `date_span_label(first, last)`（同じ日は1つ・同じ年は後ろの年を省く・年をまたげば両方に年）と `updated_order()`（最後の動画の日付の降順）。pro/ の `page_cards()` を `page_date_order()`＋`date_label(p.date)` から `updated_order()`＋`date_span_label(p.date, p.updated)` に替えた（書き写していない）
  - live/ の docstring・コメントの「pro/ は今のまま」「後で同じ形にする」を直した（live/ の出力は変わらない）。`page_date_order()` は live/ のトップの最新の1件で使うので残した
  - テスト: 並び（最初の日付が古くても最後の日付が新しい対局が先）と日付の幅（「2026年6月1日〜9月5日」）
- 1. 比較ページ（0226d2b3a）
  - saikyo/vs/ の入力欄は `generate_saikyo_pages.build_vs_card()`（カード・入力欄・自前の ✕）と CSS の `.mj-saikyo-n-vs-*`。この関数に `prefix`・`controls`・`disabled` を足して pro/ から呼ぶ（saikyo/vs/ の出力は同じ。`test_search_clear`・`test_saikyo_vs` が通る）。pro_pages の生成が saikyo の生成のコードを読むので、`regenerate.py` の `SHARED_GENERATORS["pro_pages"]` に `saikyo_pages` を足した
  - 左右の入力欄の薄い文字は「選手名」、読み上げの名前は「1人目の選手を選ぶ（選手名で検索）」「2人目の…」。「比べる選手を選ぶ」の見出しと前の選ぶ欄（`pro_pick_input`）は外した。候補（`pro_pick_list`）と「最近見た選手・お気に入り」の1行は2つのカードの下に1つ
  - 選んだ後のカードは saikyo/vs/ の `fillCard()` と同じ形（写真 40px・名前 太字・「変更」）。写真と名前は個別ページへのリンクのまま（前の比較ページの動き）。「変更」は saikyo/vs/ にそろえて残した（決定は「外してよい」）。読みは saikyo/vs/ に無いので外した
  - 右の欄は左を選ぶ前から使える（saikyo/vs/ の右は左と同卓した選手から選ぶので無効にしているが、pro/ は誰とでも比べられる）
  - `?a=`・`?b=` で開く・無効な slug を消す・表は前のまま
  - Playwright（ローカルの静的サーバ、390px）で確かめた: 左に打つ → 候補 → Enter で選ぶ → 右の欄へフォーカス → 候補を押す → `?a=..&b=..`・表 10行・表へフォーカス。「変更」→ 入力欄 → Esc で元の選手（「変更」へフォーカス）。「変更」→ 欄の外を押す → 元の選手。URL を開き直すと2人と表。最近見た選手を入れると、空の欄を押して2件と「最近見た選手・お気に入り」、反対の側の選手は除く。ページのエラー 0（初めの版で「変更」を押すと、フォーカスのある「変更」を消して欄の外へ出たと扱いエラーになっていたので、先に入力欄へフォーカスを移すよう直した）
  - DOM のつなぎは検査が無いので `簡略化:` を書いた（saikyo.js と同じ扱い）
- 2. 検索の照合（79de5571c）
  - まとめる前の違いの表

    | 項目 | `assets/league.js`（候補） | `assets/pro.js`（表の絞り込み・比較ページの候補） |
    |---|---|---|
    | 正規化 | NFKC・空白を消す・小文字・カタカナ→ひらがな | 同じ（写し） |
    | 引く語 | 名前・読み・ローマ字・姓名を逆にしたローマ字・旧名（pro/ の索引だけ） | 同じ（写し。ローマ字の空は `''` にしてから） |
    | 当たり方 | 部分一致（どれかの語） | 部分一致（どれかの語） |
    | 並び | 先頭一致 → 部分一致、それぞれ索引の並び | 表は並びを持たない。比較ページの候補は同じ並び |
    | ひらがな・カタカナ | 同一視 | 同じ |
    | 空白 | 語・引く語とも消す | 同じ |

    違いはローマ字が空のときの扱いだけ（league.js は索引のローマ字が文字列である前提。今の索引はすべて文字列なので結果は同じ）。どちらにも寄せる必要が無く、pro.js の `''` の扱いを含めて1つにした
  - 置き場所: `assets/league.js` の先頭の `mjSearch`（`normalize`・`keys`・`hit`・`rank`）。league.js の候補と、pro.js の `searchNormalize`・`searchKeys`・`queryMatches`・`pickCandidates` はこれを呼ぶ。pro.js を読む 1,100 ページはすべて league.js を先に読む（確かめた）。node のテストでは pro.js が `require('./league.js').search` で読む（league.js の部品の部分は document が無ければ動かない）。共通の新しいファイルは作っていない（作ると公開中のページに `<script>` が増え、生成物が変わるため）
  - 確かめ: `scripts/tests/test_search_match.py`（まとめる前の規則の写しを基準に、鳳凰戦 651語・女流桜花 181語・WRC 315語・WRC-R 194語・pro/ 1,007語〈旧名を持つ 21人の旧名を含む〉の代表の語〈名前・頭2字・後ろ2字・1文字・読み・ローマ字の姓と名・旧名〉で、league.js の並びと pro.js の絞り込み・比較ページの候補が前と同じ）。規則を1か所変えると落ちることを2通り（先頭一致を末尾一致に・カタカナを直さない）で確かめた
  - 最強戦（`assets/saikyo.js`）とタイトル戦（`assets/title.js`）の検索は自分の照合を持ち、今回の2か所に入らない（変えていない）
  - ブラウザ（Playwright）: houou/・jwrc/ の個人成績の検索欄の候補、pro/ のトップの表の絞り込み（1,098 → 39行）と候補が動き、エラー 0
- 記録: `docs/notes/pro-pages.md`（比較ページ・照合・放送対局・検査の一覧）、`docs/notes/live-page-design.md`（pro/ も同じ規則になった）、`docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-69）の節
  - `docs/new-page-checklist.md`「localStorage の規約」: `mj:recent-players:title` を含め、コードで使うキー（houou・ouka・jwrc・wrcr・saikyo・pro・title）はすべて既に一覧にあった（旧キー `mj:recent-players` も引っ越し元として書かれている）。足すものが無いので変えていない
- テスト: Python 2631件 OK。Node: ask 243・pros-redirect 7・scheduler 47、失敗 0（AI 検索の player・redo の失敗は無し）
- 作り直し（作業ブランチの ref で `pro_pages` と league.js を使うページ）: 変わったのは pro/ だけ（コミット d746e139a）。origin/cloudflare との差は pro/・docs/・scripts/・assets/・style.css の中だけで、公開中のページの生成物の差は無い。サイトマップの揺れも無し。style.css の差は `.mj-pro*` のセレクタだけ（外したクラスの参照は生成物・JS に残っていない）
- 作業ブランチの最新の中身のあるコミット 3160e262b の `Workers Builds: mj`: success
- スクリーンショット: `docs/logs/CHAT-1204-PRP-69/compare-390-light.png`（390px・明るい配色・2人を選んだ状態。ページのエラー 0）。「変更」のボタンは saikyo/vs/ の部品に含まれるので、そろえて残した
- レビュー（新しい文脈のサブエージェント、2回）
  - 1回目（origin/cloudflare..3160e262b）: 重要1・軽微3
    - 重要: 「変更」の後に打って ✕ を押すと、Safari・Firefox ではボタンにフォーカスが移らず、元の選手のカードに戻る → ✕ の mousedown で既定の動作を止め、欄にフォーカスを残す（候補の項目と同じ方法）。Chromium で Safari の動き（ボタンの mousedown でフォーカスが body へ抜ける）をまねて、直す前は戻り・直した後は欄に残ることを確かめた
    - 軽微: 「変更」の色・文字サイズが `.mj-race button` に負けて saikyo/vs/ と違う → `.mj-pro .mj-saikyo-n-vs-change` で同じ値に（紺・13px を確かめた）
    - 軽微: 読み込みの前・失敗のとき、欄の操作で「選手のデータを読み込めませんでした」が消える → 選手が空なら候補を出さない。読み込んだ後に欄にいれば出し直す（compare.json を 404 にして文言が残ることを確かめた）
    - 軽微（直さない）: pro.js が league.js の `mjSearch` に頼るので、league.js だけ読めないと pro.js が動かない。今の生成物では pro.js を読む 1,100 ページすべてが league.js を先に読む
    - 直したコミット: febb844dc
  - 2回目（febb844dc）: 低2・参考1
    - 低: 読み込みの後の出し直しが、カードに替わって隠れた欄も相手にする → 見えている欄だけに
    - 低: 「変更」のフォーカスの枠も `.mj-race button:focus-visible` に負ける → saikyo/vs/ と同じ枠に
    - 参考（直さない）: 索引の選手が空のとき「該当する選手はいません」も出ない（正常なデータでは起きない）
    - 直したコミット: 686ccf2de（往復は2回までなので、3回目は頼んでいない。Playwright で上の確かめを再度通した）
  - テスト（直した後）: Python OK、Node ask 243・pros-redirect 7・scheduler 47、失敗 0。686ccf2de の `Workers Builds: mj`（作業ブランチ）success
- マージ: 686ccf2de を cloudflare へ（push の直前に再 fetch し、origin/cloudflare が HEAD の祖先であることを確かめた）
  - マージの後の「ページの再生成」「サイトマップの lastmod の同期」は success で、コミットは増えていない。本番の `Workers Builds: mj` は success（本番ビルド失敗の検知は skipped）
  - 本番: pro/・pro/<slug>/・pro/compare/ は noindex のまま。本番の pro/compare/ の HTML が新しい部品（`mj-saikyo-n-vs-card`）で、本番の pro.js が 686ccf2de の版であることを確かめた（ブラウザでの見え方は本番では見ていない）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - 比較ページの「変更」のボタンは、saikyo/vs/ の部品に含まれるのでそろえて残した（決定では「外してよい」）。外すなら別の指示で
  - pro.js が league.js の照合（`mjSearch`）に頼るようになった。今はすべてのページが league.js を先に読む。共通のファイルに分けると公開中のページの `<script>` が増えるので分けていない
  - `docs/new-page-checklist.md`「localStorage の規約」は、使っているキーがすべて載っていたので変えていない

## 報告

- 状態: 完了
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1204-PRP-69.md
- 比較URL: https://github.com/retroeater/mj/compare/177dcdf8f...686ccf2de
- 確認用URL: なし
- マージ: 済（686ccf2de）
- issue: #641・#695
- 判断が必要なこと: なし
- 未確認の項目: ✕ の直しの iPhone・Safari・Firefox の実機での動き（Chromium で Safari の動きをまねて確かめただけ）。本番のブラウザでの見え方
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
