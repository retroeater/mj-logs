# CHAT-1215-SUG-12

- 着手日時: 2026-12-15
- 対象issue: なし（指示文に issue の指定なし）
- ブランチ: work/1215-sug
- 着手時HEAD: 57218f1937

## 指示

【Claude作成】Claude Code 向け指示：SUG のチャットの振り返りの申送り。chat-routines.md に「実機の確かめを頼むときは正しいときに見える形を書く」の1行を足し、振り返りの記録と約束を docs/decisions に残す
Chat-Ref: CHAT-1215-SUG-12
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SUG のチャット（2026-12-11〜14、CHAT-1212-SUG-01〜CHAT-1214-SUG-11。候補の部品を assets/suggest.js に、写真の関数を assets/photo.js にまとめた。#752 は閉じた）の振り返りと Fable 5.2 のレビューの申送り。規則を1行だけ足し、あとは記録と約束を残す。

### 決定（2026-12-14〜15、平野さん）
- 振り返り（チャット側）と Fable 5.2 のレビューを受けて「申送り」を指示した（2026-12-14 23:58。中身と層はチャット側の案）
- この申送りを、止まる条件を満たせば cloudflare へマージしてよい（案A、2026-12-15 00:00。判断待ちで止めて文面を見てからの案B は採らない）
- saikyo/vs の「戻る」の直し（CHAT-1214-SUG-09 の (a)）は、チャット側が「正しい形」（戻ったとき検索欄が消え、元の選手のカードが2人とも並ぶ）を示した後に、平野さんが iPhone でもう一度試して「OK」（2026-12-14 23:58）。その前の「OK」（23:26）は、「指示どおりに操作したが、期待する挙動が分からず、違和感がなかったので OK とした」もの（23:56 の平野さんの説明）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由（チャット側の案）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 平野さんに実機の確かめを頼むとき、操作だけを書いて「正しいときに見える形」を書かなかった。結果の「OK」を期待の形と照らせず、確かめをやり直した（SUG-09 の後。SUG-02・04・06・08 の依頼も操作と問いだけだった） | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1行） | テスト・hook では確かめられない。Code の報告に書かせる形にすれば、チャット側が依頼に写すだけになり、毎回の手順に入る |
| 重さの止まる条件を「移す前の3回の幅」で書き、ばらつきだけで止まる条件に当たった（SUG-02。SUG-03 から交互に8回の中央値に直した） | 足さない | chat-routines.md「指示の種類ごとの確かめ」の「計測を伴う指示は、環境・回数・判定を最初の指示で決めて書く」（交互に・20回を目安・中央値）が既にある。SUG-02 を書く前にこの項を読まなかった。守り方の問題 |
| ガイドの版が変わったのに雛形を読み直さなかった（SUG-06 以降）／mj を読み取りでつながず実物を見なかった／平野さんに頼む前にチャット側がプレビューを開かなかった（4つの段すべて）／テストと注釈だけの指示（SUG-11）でマージの可否を聞いた／レビューの提案（SUG-08 の (a)）を伺わずに「直す」と決めた／プレビューのリンクに `?v=` を付けなかった（SUG-06・08） | 足さない（約束にする） | どれも決まりが既にある（指示文の skill の「読む」手順、chat-side-operations.md の読み方・確認用 URL・平野さんの判断とマージの許可）。守り方の問題 |

- 足す1行の文面の案（実物の並び・言い回しに合わせて変えてよい。趣旨は変えない）: 「平野さんに実機・画面での確かめを頼む指示・依頼: 操作ごとに『正しいときに見える形』（直しの確かめなら『直す前に見える形』も）を、Code の報告の『判断が必要なこと』に書かせ、チャット側は依頼にそのまま写す。平野さんの短い返事（『OK』など）は、どの操作でどの形を見たかが分からなければ、決定に書く前に確かめる」
- 置き場所: docs/notes/chat-routines.md（`check-assets.yml` が大きさを測る文書ではない〈要確認〉。mj-logs の写しで 46,332 バイト）。docs/instruction-template.md の入力の部品の行には足さない（写しで 12,032 バイト、警告域 12,288 バイトまで 256 バイトしか無いため）。同じ節の「平野さんの実機の結果がチャット側・Code の確かめと食い違ったとき」の行の近くが合う見込み
- 振り返りの記録（docs/decisions/operations.md に、規則ではなく記録として残す。チャット側の報告と Fable 5.2 のレビューの写し。平野さんが1件ずつ承認したものではない）:
  - 範囲: CHAT-1212-SUG-01〜CHAT-1214-SUG-11 の11本。すべて完了・マージ済み（ログの記述による。#752 のクローズもログの記述で、チャット側は実物を見ていない）
  - うまくいかなかったこと: 上の表の左の列の8件
  - 事実として残る点: 4つの段はどれも「プレビューで止まる → 平野さんが iPhone で確かめる → 続きで直してマージ」の2本で進んだ／移す途中でほかの系列の依頼を入れた（PRP の2件〈pro/ の候補を絞り込みに合わせる・重さの内訳〉、TSF の title/ の大会の行、LVP の写真の関数）／SRV とは「戻る」で欄が空になる件の分け方を伝言で決めた／書籍の節が本番から消えていたのを SUG-07 で見つけ、平野さんがシートを戻して SUG-09 の再生成で戻った／マージの扱いは段ごとに伺った（うち SUG-11 は聞かなくてよかった）
  - 取り下げた提案: 「マージの扱いを系列の最初に一度で決める」（chat-side-operations.md「平野さんの判断とマージの許可」と例外が既にある）
- 前回の約束（docs/decisions/operations.md「2026-12-13（CHAT-1213-TSF-10）」の節）の結果: (a) 生成物の JSON の形を変えた指示で読む側を洗ったか → SUG-04（houou 系の search.json に旧名の列）では指示に入れず、Code が league.js が既に旧名を引くことを確かめた（守れていない）。(b) 実機の結果が食い違ったときの開き直し → 食い違いが起きず該当なし。(c) ガイドの版が変わったとき雛形を読み直したか → SUG-05 までは差分を見た。SUG-06 以降は守れなかった。(d) mj を読み取りでつないで実物を見たか → 守れなかった（一度も試していない）
- 約束（次に検索・候補の部品を扱うチャットの振り返りで確かめる。チャット側の案）: TSF-10 の (a)〜(d) を引き継ぐ／(e) 動きや見た目を変える指示で、平野さんに頼む前にチャット側がプレビューを開いたか／(f) 平野さんの短い返事を、確かめた結果として記録する前に意味を確かめたか

## 手順
1. 同じ論点（実機の確かめの頼み方・期待する形・短い返事の扱い）の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。あわせて CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md を「正しいとき」「期待」「見える形」「実機」で検索し、同じ趣旨・反対の趣旨の記述を表にする
2. docs/notes/chat-routines.md「指示の種類ごとの確かめ」の今の内容を読み、前提の1行を足す（同じ趣旨の記述があれば、置き換え・拡張してよい。処理を報告に書く）。chat-routines.md が大きさを測る文書かを check-assets.yml で確かめ、足す前後の bytes を書く
3. docs/decisions/operations.md に、この指示の節（決定・表・振り返りの記録・前回の約束の結果・約束）を足す

## 止まる条件
- 同じ論点の open issue がある
- 足す先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止まらない）
- chat-routines.md が大きさを測る文書で、足すと警告域を超える
- 変える範囲が docs/notes/chat-routines.md・docs/decisions・docs/logs の外に出た（範囲の外〈スクリプト・hook・ワークフロー・ほかのガイド文書〉の食い違いは直さずに報告に書き、範囲の内の直しはマージしてよい）
- 未マージの work/ ブランチが chat-routines.md「指示の種類ごとの確かめ」の同じ行を変えている（同じファイルの別の箇所なら止まらずログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。足した1行の文面を報告に引用する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-SUG-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0. ログの「指示」欄の末尾は指示文の最後の行と一致した。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けは無い。同じ Chat-Ref のコミット・SUG の重複は無い（続きの系列）
- 1. issue の検索（REST の search/issues、is:issue、クローズ済みも含む。語は「実機 確かめ」「期待する形」「見える形」「正しいとき」「短い返事」「実機 依頼」「iPhone 確かめ 頼む」）: 同じ論点を主題にする issue は無かった（#186 はアクセシビリティの実機確認で別の論点。#752 は closed）
- 1. ガイド文の検索（「正しいとき」「期待」「見える形」「実機」）:

| 場所 | 記述 | 趣旨 |
|---|---|---|
| docs/notes/design.md「実機確認（スクショ）を頼むとき」 | ページごとに、画面に入れる要素・スクロールの位置・文字の大きさの段階を書く | 同じ趣旨（頼み方の補い。写す範囲の指定で、期待の形は書いていない） |
| docs/instruction-template.md 16行目付近 | iPhone の実機の確かめは Code ではできないので、平野さんに見てもらうページと操作を報告に書かせる | 同じ趣旨（操作まで。今回の1行が「見える形」を足す） |
| docs/notes/cloudflare.md 779行目付近 | スマホ幅の異常をエミュレーションだけで見つけたら、起票の前に平野さんの実機で確かめる | 別の場面（起票前の確かめ） |
| docs/notes/chat-routines.md「平野さんの実機の結果が…食い違ったとき」 | 新しいタブで開き直してもらい、アドレスバーの写る画面写真をもらう | 同じ趣旨（隣に置いた） |
| docs/notes/ask-worker.md 588行目 | 「期待する結果」（D1 の列の確かめ） | 無関係 |

  反対の趣旨の記述は無かった。CLAUDE.md・handover.md・_template.md には当たりが無い
- 2. 大きさ: check-assets.yml が上限・警告域を測るのは handover.md・CLAUDE.md・chat-side-operations.md・instruction-template.md・.claude/rules、純増の検知は chat-side-operations.md だけ。chat-routines.md は測られない。46,332 → 46,930 bytes（+598）
- 2. 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で chat-routines.md・decisions/operations.md を変えているものは無い
- 2. 1行を「平野さんの実機の結果がチャット側・Code の確かめと食い違ったとき」の直前に足した（新しい行。置き換えはしていない。案の文面に事例の括弧〈SUG-09〉を足した）
- 3. docs/decisions/operations.md の末尾に「2026-12-15（CHAT-1215-SUG-12）」の節を足した
- 成果物のコミット d33eb9dafc。cloudflare が ITJ-06 の5コミット分進んでいたので取り込んだ（衝突なし。変更ファイルは重ならない）
- 自己レビュー: 変更は docs だけ（コード・生成物・ワークフロー・配信設定を変えていない）なので行っていない
- 注: decisions の節はヒアドキュメント（引用符付き）で足した。CLAUDE.md は Write・Edit を求めるが、展開は起きていない（中身を目で確かめた）
- マージ: check-assets を作業ブランチで手動実行（2376d1bcf0、success）。その後 cloudflare の docs だけの進み（ITJ-06 のログ・決定）を取り込み、祖先を確かめて e1d44c8743 を cloudflare へ push した。取り込みは計3回（ITJ-06 の成果・再生成・ログ）、衝突なし

## 報告

- 状態: 完了
- ブランチ: work/1215-sug
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-SUG-12.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-sug
- 確認用URL: なし（docs だけ）
- マージ: 済（e1d44c8743。d5315636f3..e1d44c8743）
- issue: なし
- 判断が必要なこと: なし。足した1行（docs/notes/chat-routines.md「指示の種類ごとの確かめ」）:
  > 平野さんに実機・画面での確かめを頼む指示・依頼: 操作ごとに「正しいときに見える形」（直しの確かめなら「直す前に見える形」も）を、Code の報告の「判断が必要なこと」に書かせ、チャット側は依頼にそのまま写す。平野さんの短い返事（「OK」など）は、どの操作でどの形を見たかが分からなければ、決定に書く前に確かめる（操作だけを頼み、期待の形が分からないまま「違和感が無い」で OK が返り、確かめをやり直した。SUG-09）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 62b9d220）: https://github.com/retroeater/mj-logs/tree/main/guide/62b9d220

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/62b9d220/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/62b9d220.md
