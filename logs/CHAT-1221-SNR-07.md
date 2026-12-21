# CHAT-1221-SNR-07

- 着手日時: 2026-12-21
- 対象issue: #792・#794
- ブランチ: work/1221-snr
- 着手時HEAD: ec2219b6a0

## 指示

【Claude作成】Claude Code 向け指示：SNR の申送り（外部サービスの手続きの確かめ方を chat-routines に足し、X の課金の前提を sns の記録から辿れるようにする）

Chat-Ref: CHAT-1221-SNR-07

マージ: ドキュメントのみの変更なので、完了したら cloudflare へ入れてよい（変えるのは docs/ と issue のコメントだけ。コード・生成物・ワークフローは変えない）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

SNR（選手「SNS」ページ、#792。2026-12-19〜21、指示 01〜06）の振り返りで出た知見のうち、手順に落とせるものを文書と issue に残す。新しいチャットが #792 の続き（X のランキングのページの形）を始められるようにする。

### 決定（2026-12-21、平野さん）

- 振り返りとレビューの後に「申送り」と言った（知見の選び方と文面はチャット側。下の「前提」）
- #792 のページの形の詰めは、この申送りの完了後に新しいチャットで始める

### 前提（チャット側。平野さんの決定ではない）

知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 外部サービスの利用規約・申請（監査）の手続きを調べる前に、チャット側が進め方の選択肢（どの SNS から始めるか）を平野さんに選ばせ、調査の後でやり直しになった（YouTube。SNR-01 の後） | ガイド文（docs/notes/chat-routines.md「外部サービスの設定を頼むとき」の既存の1行目への統合） | チャット側が平野さんに問う順の話で、テスト・hook・ワークフローからは見えない。Code の着手前の確認にも掛からない（指示文より前の会話で起きる）。既存の行「最初の調査の指示に『権限・共有・組織ポリシーの制約』の洗い出しを入れ…」に語を足せば足り、行を増やさない |
| Code の調査の報告（SNR-01「Developer Console で用途の説明を更新し承認を受ける」）と検索の要約を根拠に、チャット側が開いて確かめていない手続きとリンクを平野さんに渡し、2回開けなかった（404、ヘルプのトップへの転送） | ガイド文（同じ節の「設定の変更を頼むときは…公式ドキュメントで確かめてから頼む」の行への統合） | 同上（チャット側の手作業の頼み方）。既存の行は「公式ドキュメントで確かめる」までで、「渡すリンクを開く」「Code の報告にある外部の手続きも同じ」が無い |
| X の課金の前提（自動チャージはオン）が docs/decisions/saikyo.md にしか無く、sns の記録から辿れず、チャット側が買い足しを2回頼んだ | 資料（docs/notes/sns-book.md「X の数値」に参照1行。ガイド4文書ではない） | 事実の置き場所の話で、規則ではない。同じ内容を2箇所に書かず参照にする（CLAUDE.md「CLAUDE.md / handover.md の更新ルール」） |

- チャット側の判断: 足す文面の案（実物の行に合わせて語を整えてよい。規則と理由の一句だけにし、事例は archive へ）
  - 1行目への統合の案: 洗い出す対象に「利用規約・申請や監査の手続き」を足し、行の末尾に「**進め方の選択肢（どれから始めるか）は、この調査の結果を読んでから平野さんに出す**（調査の前に選ばせると、規約で前提が覆りやり直しになる）」を足す
  - 「設定の変更を頼むときは…」の行への統合の案: 「**平野さんに渡すリンクは、渡す前にチャット側が開いて確かめる。検索の要約・保存された写し・Code の調査の報告にある手続きを、開かずに根拠にしない**（開けないリンクは平野さんの手作業を増やす）」
- docs/notes/chat-routines.md には容量の上限が無い（同文書の冒頭「この文書には容量の上限を置かない」。チャット側が guide/92eabb2f で読んだ）。残り容量の計測は要らないが、上の2つは行を増やさず既存の行に足す
- archive の「外した記述」の節に、上の2つと同じ主題の行は見つからなかった（チャット側が mj の docs/notes/handover-archive-2026.md を「リンク」「開いて確かめ」で検索した範囲。要確認）
- X の課金の前提: docs/decisions/saikyo.md に「クレジットの自動チャージはオンのまま（2026-10-10）」がある（チャット側が mj の cloudflare で読んだ。32行目）
- 自動チャージが働いたこと: 2026-12-21 09:04 JST（00:04:39 UTC）に $10.00 の領収書。平野さんがチャットに画面を送った申告値で、ここからは検証できない。CHAT-1221-SNR-03 の全件の実行（00:03:54〜00:05:15 UTC。同ログの経過の表）の途中に当たる。残高は実行の前 $12.70・後 $13.84（どちらも平野さんの画面の申告値）で、逆算した減りは約 $8.86。ログの見込み（$8.49）との差の内訳は確かめていない
- アカウント名の変更の追跡（CHAT-1221-SNR-05）で、平野さんが【2】を手で直した人が古い名前へ戻されないことは、`scripts/fetch_x_metrics.py` の `first_pass()`（298行目から。docstring「前の数値 ID は、そのときの X の ID が今の【2】と同じときだけ使う」）でチャット側が読んだ。この道筋のテストがあるかは確かめていない（要確認）
- 「SNS申請文の下書き-2026-12-19.md」はチャットの中にしか無く、リポジトリにもプロジェクトにも保存していない。X の部分は使わなくなり（アプリの説明の更新に置き換えた）、YouTube の部分は #794 を再開するときにフォームを読み直して作り直す

## 手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。語は「外部サービス」「規約」「リンク」「自動チャージ」）、あれば止まって報告する。docs/notes/chat-routines.md「外部サービスの設定を頼むとき」・docs/notes/sns-book.md「X の数値」・docs/decisions/sns.md・docs/decisions/saikyo.md の今の内容と、docs/notes/handover-archive-2026.md の「〜から外した記述」の節（上の2つの主題を前に外していないか）を読む。
2. 文書を直す（成果物のコミットはログと別）。
   - docs/notes/chat-routines.md「外部サービスの設定を頼むとき」: 上の表の1つ目・2つ目を、既存の行への統合で足す（規則と理由の一句だけ）
   - docs/notes/handover-archive-2026.md: 事例を「2026-12-21 の申送り〈SNR〉」の節に置く（YouTube を先に勧めて調査の後でやり直した件、X の用途の届け出で開けないリンクを2回渡した件、自動チャージの記録を読まずに買い足しを2回頼んだ件。各1〜2行）。chat-routines の足した句から、ほかの行と同じ形で事例を指す
   - docs/notes/sns-book.md「X の数値」: X の課金の前提（自動チャージ）は docs/decisions/saikyo.md の該当の節が正であることを参照1行で足し、2026-12-21 に自動チャージが働いたこと（上の「前提」の申告値。「申告値ではこうなっている。ここからは検証できない」の形）を1行で足す。置き場所が「X の数値」より合う節があれば、そこでよい（選んだ場所を報告に書く）
   - 範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/ のすべて。足した規則と食い違う・重なる記述がほかにあれば、同じコミットで置き換える（処理を報告に書く）
3. 確かめて issue に書く（issue の本文・状態・ラベルは変えない。コメントだけ。着手中のコメントは #792 に書く）。
   - `scripts/tests/` に、`first_pass()` の「【2】の X が前の【5】（または【3】）の X と違うとき、前の数値 ID を使わず、新しい数値 ID をそのまま受け入れる（書き換えの対象にも『別のアカウントの疑い』にもならない）」を確かめるテストがあるかを見る。テストの名前とファイル・行を報告に書く。無ければ、テストは足さず（この指示は docs のみ）、#792 に「無い」ことと要るテストの形をコメントで残し、報告の「判断が必要なこと」に書く
   - #794 にコメント: 用途の説明の英文の下書き（本文にある「SNS申請文の下書き」）はチャットの中にしか無く、保存していない。再開するときは監査のフォームを読み直して作り直す
   - #792 にコメント: 申送りの要約（この指示で足した文書の場所、2027-01-01 の最初の月次の実行で確かめること〈docs/logs/CHAT-1221-SNR-05.md の経過「2027-01-01 の最初の実行で確かめること」を指す〉、ページの形〈URL・pro/ からの入口・載せるランキングの組み合わせ・足切り・載りたくない人を外す扱い・公開の時期〉は未決定で新しいチャットで詰めること）
   - 完了時に、この指示の「決定」と、振り返りの要点（うまくいかなかったこと3点と、足した規則の場所）を docs/decisions/operations.md に足す（書き方は docs/decisions/README.md。直近の振り返り・申送りの節の形に合わせる）

## 止まる条件

- 同じ論点の open issue がある、#792 に他セッションの着手中コメントがある
- 追記先の今の記述と上の文面の案が矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- archive の「外した記述」の節に、足す2つと同じ主題を前に意図して外した記録がある（足し戻さずに止まる）
- docs/decisions/saikyo.md に自動チャージの記述が無い、または「オフ」になっている（前提の食い違い。参照を足さずに報告する）
- 範囲の外（スクリプト・hook・ワークフロー・テスト）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが docs/notes/chat-routines.md の「外部サービスの設定を頼むとき」の同じ行、または docs/notes/sns-book.md「X の数値」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した文面は、文書ごとに前後の行を含めて経過に引用する）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-21）

- 同じ Chat-Ref のコミット: なし。`XXX`（SNR）は続きの指示
- 作業ブランチ: origin/work/1221-snr（77aa6dad0f）は cloudflare に入っていて、手元はその祖先だったので `git merge --ff-only origin/cloudflare`（ec2219b6a0）
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致
- ガイド文に規則を足す指示で、「知見 → 選んだ層 → 理由」の表がある（CLAUDE.md「Chat-Ref」）
- #792 の最後のコメントは CHAT-1221-SNR-06 の範囲の直し（このセッション）。他セッションの着手中コメントなし。着手中のコメント: https://github.com/retroeater/mj/issues/792#issuecomment-7901887023

### 手順1: 検索と読んだもの（2026-12-21）

- REST の `search/issues`（`repo:retroeater/mj is:issue`、クローズ済みを含む）で「外部サービス」「規約」「リンク」「自動チャージ」「開いて確かめ」: チャット側が外部サービスの手続き・リンクを確かめる規則や、X の自動チャージを主題にした issue は無い（止まらない）。「自動チャージ」で出た #230（AI 検索での言及の計測）は本文に語が無く、主題が違う
- docs/notes/chat-routines.md「外部サービスの設定を頼むとき」（210行目から6項目）を読んだ。案の2つと矛盾する記述は無い
- docs/decisions/saikyo.md 32行目（節「2026-10-09〜10（CHAT-1010-XAP-02）」）: 「X API は、X の開発者コンソールに 2021 年からある既存のアプリ「retroeater-mj」（プロジェクト「mj」）を使い、Bearer Token を再生成して使う。クレジットの自動チャージはオンのまま（2026-10-10）」。前提と一致（「オフ」ではない）。なお docs/decisions/site-review.md 348・353行目の「自動チャージはオフ」は Anthropic の API のクレジットの話で、X とは別
- docs/notes/sns-book.md「X の数値」（73行目から）・docs/decisions/sns.md を読んだ。X の課金の前提の記述は無かった
- docs/notes/handover-archive-2026.md の「〜から外した記述」の節（401行目〜1100行目台）を「リンク」「開いて」「公式ドキュメント」「規約」「選択肢」「自動チャージ」「ダッシュボード」で探した。同じ主題を前に意図して外した記録は無い（止まらない）。近いもの: 「書く前に実物で確かめる」の直接リンクの項から外した理由の一句「探す手間と別画面での操作を防ぐ」（直接リンクを付ける規則の理由で、渡す前に開く規則ではない）、「選択肢の意味を公式で確かめる」（GC の事例。外した行ではなく事例）
- 未マージの work/ ブランチで docs/notes/chat-routines.md・docs/notes/sns-book.md・docs/notes/handover-archive-2026.md・docs/decisions/operations.md を変えているものは無い（`git branch -r --no-merged origin/cloudflare` の各 work/ ブランチで `git diff --name-only origin/cloudflare...<ブランチ>`）

### 範囲の中の重なりの確かめ（2026-12-21）

- CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md・docs/logs/_template.md・docs/notes/chat-routines.md を「リンク」「開いて確かめ」「開いてから」「渡す前」「進め方」「どれから」「規約」で探した
- 重なる記述: docs/notes/chat-side-operations.md 87行目「**頼む・手順を答えるときは、各手順にその操作をするページへの直接リンクを付ける**（ワークフローなら `https://github.com/retroeater/mj/actions/workflows/<ファイル名>`。パスは実物で確かめ、推測で組み立てない）」。直接リンクを付けることとパスの組み立ての規則で、足した句（外部サービスの手続きのリンクを渡す前に開く・Code の報告や要約を開かずに根拠にしない）と食い違わない。主題が「リンクを付けるか」と「付けたリンクが開けるか」で別なので置き換えなかった（ガイド4文書の chat-side-operations.md は変えていない）
- 食い違う記述は無い

### 手順2: 足した文面（2026-12-21、ec83cfcbf3）

docs/notes/chat-routines.md「外部サービスの設定を頼むとき」（1つ目の項目を書き換え、4つ目の項目に続きの1行を足した。項目の数は変えていない）:

```
## 外部サービスの設定を頼むとき

- **最初の調査の指示に「権限・共有・組織ポリシーの制約、利用規約・申請や監査の手続き」の洗い出しを入れ、実装の指示では要る Secret・変数・共有をすべて列挙する。進め方の選択肢（どれから始めるか）は、この調査の結果を読んでから平野さんに出す**（調査の前に選ばせると、規約で前提が覆りやり直しになる。事例は handover-archive-2026.md の 2026-12-21 の申送り〈SNR〉の節）
- **外部の API を使う実装の指示では、本番の手順の前に「そのアカウント・プランで対象の API を1件だけ呼んで通る」ことを手動実行で確かめる手順を最初に置く**
...
- **設定の変更を頼むときは、選択肢の意味と、ダッシュボードの画面の名前（ボタン・欄）とその影響を公式ドキュメントで確かめてから頼む**（名前から推測しない。「害は無い」と確かめずに言わない）。
  **平野さんに渡すリンクは、渡す前にチャット側が開いて確かめる。検索の要約・保存された写し・Code の調査の報告にある手続きを、開かずに根拠にしない**（開けないリンクは平野さんの手作業を増やす。事例は同じ申送り〈SNR〉の節）
  **設定が保存されたかは、スクリーンショットではなく動き（check-run・実行の結果など）で確かめる**
```

- 事例の指し方は同じ文書のほかの行（「事例は handover-archive-2026.md の 2026-12-05 の申送り〈WKP〉の節」）に合わせた

docs/notes/handover-archive-2026.md（末尾に節を足した。前の節は「改善案・活用案の対象の数と重なりを確かめずに出した例（DUO、2026-12-15〜16）」）:

```
- 記録は docs/decisions/operations.md「2026-12-16（CHAT-1216-DUO-01）」の (i)〜(iii)。規則は chat-routines.md「指示の種類ごとの確かめ」の活用案の項と chat-side-operations.md「場面ごとに読む文書」の表の行（CHAT-1216-DUO-02）

## 2026-12-21 の申送り〈SNR〉

- 選手「SNS」ページ（#792）で、利用規約・監査の手続きを調べる前に、チャット側が進め方（YouTube を先に出す）を平野さんに選ばせた。調べ（CHAT-1219-SNR-01）で YouTube は監査なしでは順位・派生の値・30日を超える保存ができないと分かり、「監査を申請し、結果が出るまで新着だけ」（CHAT-1219-SNR-02）を経て、範囲を X だけにした（CHAT-1221-SNR-06、YouTube は #794 に分けた）
- X の用途の届け出: SNR-01 の報告「Developer Console で用途の説明を直して承認を受ける」と検索の要約を根拠に、チャット側が開いて確かめていない手続きとリンクを平野さんに渡し、2回開けなかった（404、ヘルプのトップへの転送）。従量課金には用途の承認の手続きが無いと分かり、「アプリの説明を更新してから取得を始める」に置き換えた（CHAT-1221-SNR-03）
- X のクレジットの自動チャージがオン（docs/decisions/saikyo.md、2026-10-10）なのを読まず、チャット側が買い足しを2回頼んだ。sns の記録から辿れなかった
- 規則は docs/notes/chat-routines.md「外部サービスの設定を頼むとき」の2行、参照は docs/notes/sns-book.md「X の数値」の2行（CHAT-1221-SNR-07）
```

docs/notes/sns-book.md「X の数値」（置き場所は指示のとおりこの節。課金を書いた「取り方」の項目の直後に2項目）:

```
- 取り方: `GET /2/users/by`（`user.fields=created_at,protected,public_metrics`）を1回100人ずつ、1秒あけて呼ぶ。課金は返ったユーザー1人 $0.010（User: Read）。**対象の人数 × 単価が `MAX_COST`（$12）を超えるなら1件も呼ばずに止める**（入力では上げられない）
- 課金の前提: X のクレジットの自動チャージがオンかどうかの正は docs/decisions/saikyo.md の「2026-10-09〜10（CHAT-1010-XAP-02）」の節（2026-10-10 にオンのまま）
- 自動チャージが働いた記録: 2026-12-21 の初回の全件の取得（00:03:54〜00:05:15 UTC）の途中、00:04:39 UTC に $10.00 の領収書があり、残高は実行の前 $12.70・後 $13.84（平野さんの画面の申告値ではこうなっている。ここからは検証できない）
- 失敗: 5xx と接続の失敗は …
```

- 実行の時刻は docs/logs/CHAT-1221-SNR-03.md の経過の表（171行目、run 50698347695「success（00:03:54〜00:05:15 UTC）」）で確かめた。逆算の減り（約 $8.86）と見込み（$8.49）の差の内訳は、指示の前提のとおり確かめていない（書いていない）
- テスト: `python3 -m unittest discover -s scripts/tests` 3700件 OK（skipped 1）。変えたのは docs/ だけなので、サブエージェントのレビューの対象外

### 手順3: first_pass() のテスト（2026-12-21）

- `scripts/fetch_x_metrics.py` の `first_pass()`（298行目）: `same = bool(numeric) and then.lower() == handle.lower()`（309行目）。前の数値 ID は、そのときの X の ID（`known` の2つ目）が今の【2】と同じときだけ使う
- あったテスト（`scripts/tests/test_fetch_x_metrics.py` の `RenameTest`）:
  - `test_new_numeric_accepted_after_hirano_changed_id`（349行目）: 【2】 `OldName`、前の数値 ID `5` を取ったときの ID `Before`、アカウント名での取得が数値 ID `99` で返る → 「別のアカウントの疑い」（`others`）が空、状態は取得済み、数値 ID は `99`（新しい数値 ID をそのまま受け入れる）
  - `test_id_changed_by_hirano_is_not_retried`（311行目）: 同じ状況でアカウントなしのとき → 引き直さず（`retry` が空）、書き換え（`renames`）も空、数値 ID は空
  - 前の数値 ID を【5】→【3】の順で取ること（【3】の X とそのときの ID を組で持つこと）は `test_known_ids_prefer_metrics_tab_then_images`（272行目）
- 検査が条件を見ていることの確かめ: scratchpad に scripts/ を写し、309行目を `same = bool(numeric)` に変えて `RenameTest` を回すと、上の2件（311・349行目）が FAIL（16件中2件）。元のコードでは 16件 OK。写しは消した
- テストがあるので、#792 への「無い」のコメントと「判断が必要なこと」は無し。349行目のテストは `renames` を直接は確かめていないが、数値 ID が返った人は `retry` に入らず `second_pass()` が書き換えないので、書き換えの対象にならない（311行目のテストが `renames` を確かめている）

### 手順3: issue のコメント（2026-12-21）

- #794: 英文の下書きはチャットの中にしか無く保存していない、再開するときは監査のフォームを読み直して作り直す。https://github.com/retroeater/mj/issues/794#issuecomment-7901935021
- #792: 申送りの要約（足した文書の場所、2027-01-01 の最初の実行で確かめることは CHAT-1221-SNR-05 のログの経過の同じ名前の節、`first_pass()` のテスト、ページの形〈URL・pro/ からの入口・載せるランキングの組み合わせ・足切り・載りたくない人を外す扱い・公開の時期〉は未決定で新しいチャットで詰める）。マージの後に書いた: https://github.com/retroeater/mj/issues/792#issuecomment-7902018273
- issue の本文・状態・ラベルは変えていない

### 手順3: 決定（2026-12-21、d274c13d95）

- docs/decisions/operations.md に「2026-12-21（CHAT-1221-SNR-07、#792）」の節を足した（形は直近の申送りの節「2026-12-20（CHAT-1220-ANL-08）」に合わせた）。決定2つ、うまくいかなかったこと (i)〜(iii)、足した規則の場所、事実として残る点、作業中の回答: なし


### マージ（2026-12-21）

- 差は docs/decisions/operations.md・docs/logs/CHAT-1221-SNR-07.md・docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/notes/sns-book.md だけ（`git diff --name-only origin/cloudflare...HEAD`）
- 最初の祖先の確かめは偽（ほかのセッションの push、4db35cb684）。`git merge --no-edit origin/cloudflare` で取り込み（衝突なし、661a473602）、作業ブランチへ push して確かめ直し、真
- 最初の `git push origin work/1221-snr:cloudflare` は mj-git-guard が止めた（docs/notes は検査の要るパスで、661a473602 に check-assets の success が無い）。hook の案内のとおり作業ブランチで check-assets.yml を手動実行（run 50731181260、661a473602、success）し、再 fetch して祖先を確かめ直してから push: 4db35cb684..661a473602。この追いの push はログだけ

## 報告

- 状態: 完了
- ブランチ: work/1221-snr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr
- 確認用URL: なし
- マージ: 済（661a473602、cloudflare 4db35cb684..661a473602。ドキュメントのみ）
- issue: #792（着手中・申送りの要約のコメント）・#794（下書きを保存していないことのコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a24c8017）: https://github.com/retroeater/mj-logs/tree/main/guide/a24c8017

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a24c8017/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a24c8017/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a24c8017/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a24c8017/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a24c8017/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a24c8017/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md
