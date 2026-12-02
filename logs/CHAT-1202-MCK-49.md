# CHAT-1202-MCK-49

- 着手日時: 2026-12-02
- 対象issue: #304
- ブランチ: work/1202-mck
- 着手時HEAD: 4bcd95a09

## 指示

【Claude作成】Claude Code 向け指示：#304 の本文 (13) を直す（Observability の確かめ方の置き換えと、ビルド1回の所要時間の伸びの目安）
Chat-Ref: CHAT-1202-MCK-49
マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1202-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1202-mck を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1202-mck origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
常設 issue #304（月次運用チェック）の本文 (13) を、2027-01 の回より前に今の決定に合わせる。(a) Observability の行は「Free のまま・1日 0.5GB の枠」の前提で書かれているが、2026-12-02 に有料の枠のまま使う決定に変わった。(b) ビルド1回の所要時間の伸びの目安を 2026-12-01 に決めた。

### 決定（平野さん）
- 2026-12-02: #304 (13) の Observability の確かめ方は、Observability → Usage で「その請求期間の取り込み量（GB）と Included 50 GB に対する割合」と「Billable が 0 か」を毎月記録する。Billable が 0 でなければ #298 にコメントする。「Subscriptions で Observability が Free のままか」「1日 0.5GB の枠に迫る日が無いか」の記述は消す。Spend limits の行（Workers の $20・Block usage）はそのまま（OBS のチャットの案 A を平野さんが選んだ。途中の目安〈Included の50%〉は置かない）
- 2026-12-01: (13) のビルド1回の所要時間に伸びの目安を設ける。当月の中央値が前月の中央値の3倍を超えるか、1回でも3分を超えたら #298 にコメントする（「3倍」と「3分」の組み合わせ方はチャット側の案で、平野さんが推奨の案として選んだ）。根拠の値: 11月の基準 約30秒（25〜38秒、CHAT-1201-MCK-43 のログ）、12月の実測 本番18回 最短23秒・中央値36秒・最長71秒・失敗0（CHAT-1201-MCK-44 で #304 に記録した「2026-12 実施」のコメント）

### 前提（チャット側。平野さんの決定ではない）
- Observability を有料（Paid）の枠のまま使う決定（Observability の契約だけを解約して Free にする 2026-11-02 の決定を置き換えた）は docs/decisions/cloudflare.md の「2026-12-02（CHAT-1102-OBS-02）」の節にある。枠と単価（期間あたり取り込み 50 GB・保存 10 GB-月、超過は課金され止まらない）は、その節と docs/notes/cloudflare.md「ビルド時間の見積もり（2026-10-21、#363）」の Observability の行を正とし、本文に値を写すときはそこから取る（要確認）
- #304 の本文 (13) に「2026-12 の回の後に消してよい」の1行がある（CHAT-1201-MCK-43 のログ、2026-12-01 の引継ぎ文。要確認）。12月の回は済んだので、この指示で消してよい
- 本文の書きぶり（1行か複数行か、箇条の位置）は (13) の今の形に合わせて変えてよい。上の「決定」の中身だけは変えない
- 12/7 に作る #653 を閉じる指示（MCK の次の番号）には、この (13) の直しを入れない

## 手順
1. #304 の本文と最新のコメントを読む。ほかのセッションの着手中コメントがあれば止まる。本文 (13) の今の全文をログの `## 経過` に引用する。Observability の行・「2026-12 の回の後に消してよい」の行・ビルド1回の所要時間の行が前提のとおりにあるかを確かめ、無い・別の決定で書き換わっていれば止まる。docs/decisions/cloudflare.md の「2026-12-02（CHAT-1102-OBS-02）」の節も読み、上の「決定」と食い違えば止まる
2. #304 の本文 (13) を「決定」のとおりに直す（Observability の確かめ方の置き換え・「2026-12 の回の後に消してよい」の行の削除・ビルドの所要時間の目安の追記）。(13) 以外は変えない。直した後の (13) の全文をログの `## 経過` に引用する。#304 に、直したことを1つのコメントで書く（決定の日付と、この指示の Chat-Ref を添える）
3. 決定を docs/decisions/ の分野のファイルに CLAUDE.md の規則どおりに記録する（ビルドの目安と #304 の確かめ方。分野の選び方は docs/decisions/README.md に従う）

## 止まる条件
- 手順1 の前提が食い違う（(13) の行が無い・別の決定で書き換わっている・cloudflare.md の決定と食い違う）
- #304 にほかのセッションの着手中コメントがある
- 変えたファイルが docs/decisions/・docs/logs/ 以外に及ぶ
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が、手順3 で追記する docs/decisions/ のファイルの同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- #304 の本文 (13) が直り、#304 にそのコメントがある（コメントの URL を報告に書く）
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-MCK-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾が指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致することを確かめた
- 同じ Chat-Ref のコミット: `git log --all --grep=CHAT-1202-MCK-49` は0件。`XXX` の重複は対象外。0章ゲートは実装を含まないため対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: work/1202-mck はローカル・リモートとも無く、`git checkout -b work/1202-mck origin/cloudflare` で作った
- #304 は Open。12-01 02:00 UTC 以降のコメントは MCK-48 の追記（02:54 UTC）だけで、ほかのセッションの着手中は無い
- 未マージの work/ ブランチで docs/decisions/ を変えているのは origin/work/1115-rsc-autowrite（docs/decisions/automation.md に 9行）だけ。この指示で追記するのは operations.md なので当たらない
- コードを変えない指示なので、サブエージェントのレビューは対象外

### 1. 直す前の (13) と前提の確かめ

直す前の #304 の本文 (13) の全文:

> - [ ] (13) Cloudflare の Billing で Workers Paid の使用量を見る: Workers Builds のビルド分（月 6,000 分）・Workers のリクエスト・D1（読み 月 250 億・書き 月 5,000 万）。枠の 8 割を超えた項目があれば #298 にコメントする
>   - 直近のビルド1回の所要時間（Workers & Pages → mj → Deployments）を控え、前月より大きく伸びていれば #298 にコメントする
>     - 使用量だけでは伸びに気づくのが遅れるため（2026-10 はビルドの回数がほぼ同じまま、1回が 33 秒〈09-29〉から 3〜4 分〈10-21〉に伸び、Free の枠〈月 3,000 分〉を使い切りかけた）
>   - 超過は課金になる（Builds は1分 $0.005）。6,000 分に迫ったら、ビルドを減らす案（`mj-ask`・`mj-scheduler` のプレビューのビルドを止める、watch paths を直す）を検討する（2026-10-21 の決定、`docs/decisions/cloudflare.md`）
>   - Observability（Workers Logs を含む）: 2026-12-01 から件数でなく取り込み量（GB）・保存量（GB-月）で数え、Workers Paid とは別の契約になる。Observability だけ Free にする（Workers Paid は続ける）
>     - Billing → Subscriptions で、Observability が Free のままか（有料の契約が付いていたら #298 にコメントし、平野さんが解約する）
>     - Observability の取り込み量（Free の枠は1日 0.5GB・保存7日。超えた日は取り込みが止まるだけで課金はない）。枠に迫る日があれば #298 にコメントする
>     - 出典: docs/notes/cloudflare.md「ビルド時間の見積もり」・docs/decisions/cloudflare.md「2026-11-02（CHAT-1102-OBS-01）」
>     - 2026-12 の回は切り替えの当日。解約の確認は 12/2 の【R#298】（OBS）が行うので、月次では Subscriptions の状態を読むだけにし、解約の確認・手続きはしない（この行は 2026-12 の回の後に消してよい）
>   - Billing → Spend limits で、Workers の行が $20 の上限（Block usage）のままか。外れていたら平野さんが戻す。上限に達していたら docs/notes/cloudflare.md「Workers の Spend limits」の再開の手順（2026-11-19・20 の決定、docs/decisions/cloudflare.md）
>   - 2026-10-21 に Workers Paid へ切り替えた（この issue のコメント CHAT-1021-WKP-01）

- Observability の行・「2026-12 の回の後に消してよい」の行・ビルド1回の所要時間の行は、前提のとおりにあった
- docs/decisions/cloudflare.md「2026-12-02（CHAT-1102-OBS-02）」: 「Cloudflare Observability は画面から解約できないため、有料（Paid）の枠のまま使う。Workers Paid は続ける（… CHAT-1102-OBS-01 の「… Free プランにする」を置き換える）」。決定と食い違いなし
- 枠の値は docs/notes/cloudflare.md の Observability の表（Paid: 取り込み「課金の期間あたり 50GB。超過は $0.25/GB」、保存「10GB-月。超過は $0.10/GB-月」）から取った

### 2. 直した後の (13)

PATCH の後に本文を読み直し、送った本文と一致することを確かめた（末尾の空行の違いだけ）。直した後の (13) の全文:

> - [ ] (13) Cloudflare の Billing で Workers Paid の使用量を見る: Workers Builds のビルド分（月 6,000 分）・Workers のリクエスト・D1（読み 月 250 億・書き 月 5,000 万）。枠の 8 割を超えた項目があれば #298 にコメントする
>   - 直近のビルド1回の所要時間（Workers & Pages → mj → Deployments）を控え、当月の中央値が前月の中央値の3倍を超えるか、1回でも3分を超えたら #298 にコメントする（2026-12-01 の決定。基準: 11月 約30秒〈25〜38秒〉、12月 本番18回 最短23秒・中央値36秒・最長71秒）
>     - 使用量だけでは伸びに気づくのが遅れるため（2026-10 はビルドの回数がほぼ同じまま、1回が 33 秒〈09-29〉から 3〜4 分〈10-21〉に伸び、Free の枠〈月 3,000 分〉を使い切りかけた）
>   - 超過は課金になる（Builds は1分 $0.005）。6,000 分に迫ったら、ビルドを減らす案（`mj-ask`・`mj-scheduler` のプレビューのビルドを止める、watch paths を直す）を検討する（2026-10-21 の決定、`docs/decisions/cloudflare.md`）
>   - Observability（Workers Logs を含む）: 2026-12-01 から件数でなく取り込み量（GB）・保存量（GB-月）で数え、Workers Paid とは別の契約になる。画面から解約できないため有料（Paid）の枠のまま使う（Workers Paid は続ける。2026-12-02 の決定）。Paid の枠は課金の期間あたり取り込み 50 GB・保存 10 GB-月で、超過は止まらずに課金される
>     - Observability → Usage で、その請求期間の取り込み量（GB）と Included 50 GB に対する割合、Billable が 0 かを毎月記録する。Billable が 0 でなければ #298 にコメントする
>     - 出典: docs/notes/cloudflare.md「ビルド時間の見積もり」・docs/decisions/cloudflare.md「2026-12-02（CHAT-1102-OBS-02）」
>   - Billing → Spend limits で、Workers の行が $20 の上限（Block usage）のままか。外れていたら平野さんが戻す。上限に達していたら docs/notes/cloudflare.md「Workers の Spend limits」の再開の手順（2026-11-19・20 の決定、docs/decisions/cloudflare.md）
>   - 2026-10-21 に Workers Paid へ切り替えた（この issue のコメント CHAT-1021-WKP-01）

- #304 へのコメント: https://github.com/retroeater/mj/issues/304#issuecomment-7333904738

### 3. 決定の記録

- docs/decisions/operations.md に「2026-12-02（CHAT-1202-MCK-49）」を足した（#304 の月次の決定はこれまで operations.md に置いている。Observability を有料の枠のまま使う決定そのものは cloudflare.md の OBS-02 で、参照だけ書いた）

## 報告

- 状態: 完了
- ブランチ: work/1202-mck
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1202-MCK-49.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1202-mck
- 確認用URL: なし
- マージ: 済（5b8d81c88。cloudflare へ fast-forward）
- issue: #304（本文 (13) を直し、コメント https://github.com/retroeater/mj/issues/304#issuecomment-7333904738 ）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f41d9a3d）: https://github.com/retroeater/mj-logs/tree/main/guide/f41d9a3d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41d9a3d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41d9a3d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41d9a3d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41d9a3d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41d9a3d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f41d9a3d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4bcd95a0.md
