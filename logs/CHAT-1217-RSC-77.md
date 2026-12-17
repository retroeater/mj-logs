# CHAT-1217-RSC-77

- 着手日時: 2026-12-17
- 対象issue: なし
- ブランチ: work/1217-rsc
- 着手時HEAD: ca25335db0

## 指示

【Claude作成】Claude Code 向け指示：組織の月間支出上限とワークスペース ryoei-pro-oneoff の上限についての 2026-12-17 の平野さんの決定を、docs/decisions/site-review.md に記録する（ドキュメントのみ） Chat-Ref: CHAT-1217-RSC-77 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1217-rsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。新しい作業ブランチ work/1217-rsc を origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-11-15 に「組織の月間支出上限は 2026-12-17 まで $200 のままにし、12/17 に $100 に戻すか別の額にする」と決めていた（docs/decisions/site-review.md の CHAT-1115-RSC-30 の節）。その 12/17 の決定と、12月分のクレジットの確認の結果を記録する。
決定（2026-12-17、平野さん）

* 組織の月間支出上限を $200 から $300 に上げ、2026-12-31 までに決め直す（12月の使用が上限 $200 にほぼ届き〈チャット側の見積もりで約 $190。Console は未確認〉、このままでは AI 検索〈ryoei-pro-ask〉や毎朝の自動の呼び出しも 2027-01-01 UTC まで止まるため。$100 に戻すと、今月はすでに超えているので、すぐにすべての API が止まる）。引き上げは平野さんが Console で行う
* ワークスペース ryoei-pro-oneoff の月の上限は $200 のままにし、2026-12-31 に組織の上限と一緒に決め直す（$30 に戻すと年内は調べものを一切回せなくなるため）

前提（チャット側。平野さんの決定ではない）

* 12月分の API クレジット: API credit (Ultra) $200.00 が 2026-12-14 に付与され、有効期限は 2027-01-14 10:49 JST（2026-12-15 22:35 にチャット側が平野さんの Chrome で請求の画面を読んだ）。11月分（$200、2026-11-14 付与）は 2026-12-17 9:00 JST に失効し、失効の前の残りは2026-12-15 22:35 の時点で $74.24 だった。購入クレジットは $4.81、自動チャージは入れていない（2026-11-13 の決定のまま）
* 11月分の残りの使い道（CHAT-1214-RSC-60〜CHAT-1216-RSC-76）の実額は、docs/decisions/pros.md の CHAT-1216-RSC-72〜74 の節とそれぞれのログにある。ここでは足し合わせない
* 12/31 の決め直しは、チャット側がカレンダー「ryoei.pro」の 12/31 の予定と RSC のチャットの予約で行う

手順

1. docs/decisions/site-review.md の、Claude API のプロモーションクレジットと組織の月間支出上限の節（CHAT-1115-RSC-30 の決定のある節）の末尾に、上の「決定」と「前提」の1つ目を「## 2026-12-17（CHAT-1217-RSC-77、月間支出上限の決め直し）」の形で足す。節の作りが合わなければ、ファイルの末尾に同じ見出しで足し、元の節から参照する1行を足す
2. docs/decisions/automation.md・operations.md で ryoei-pro-oneoff の上限を「$30」と書いている行があれば、置き換えずに「（2026-12 は $200。12/31 に決め直す、CHAT-1217-RSC-77）」を添える
3. cloudflare へマージする

止まる条件

* docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
* 差分が docs/decisions/site-review.md・automation.md・operations.md とこのログの外に出る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1217-RSC-77.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: なし。0章: 「指示」欄の末尾は指示文の最後の行と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: そろっている
- 対象の issue: 指示に無い。work/1217-rsc はリモートに無かったので origin/cloudflare（ca25335db0）から作った

### 手順1

- CHAT-1115-RSC-30 の決定は docs/decisions/site-review.md の「## 2026-11-15（CHAT-1115-RSC-30）」で、それ自体が日付の見出しの節（その後に 2026-12-05 以降の節が続く）。その末尾に「## 2026-12-17…」の見出しを置くと日付の並びが崩れるため、ファイルの末尾に「## 2026-12-17（CHAT-1217-RSC-77、月間支出上限の決め直し）」を足し、RSC-30 の節の末尾に参照の1行を足した
- 足したのは「決定」の2つと「前提」の1つ目（「チャット側の前提」として）。今の内容との矛盾: なし（2026-12-15 の RSC-71 の節の「ryoei-pro-oneoff の月の上限を $160 から $200 に上げた」と合う）

### 手順2

- 「$30」と書いた行に「（2026-12 は $200。12/31 に決め直す、CHAT-1217-RSC-77）」を添えた（置き換えていない）: automation.md 2行（ワークスペースを作った報告の行、「$30 に戻す」の行）、operations.md 1行（キーの使い分けの行）
- docs/notes/github-actions.md「Claude API のキーの Secret」と docs/notes/research-candidates.md の上限の行も「月の支出上限 $30」と書いている。指示の差分の範囲の外なので変えていない（どちらも「大きい作業の前に平野さんが上限をそのつど上げる」の基本の値として書かれており、矛盾とはみなさなかった）

## 報告

- 状態: 完了
- ブランチ: work/1217-rsc
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1217-RSC-77.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1217-rsc
- 確認用URL: なし
- マージ: ドキュメントのみ。check-assets（run 50103056293）の成功の後、cloudflare へ ca25335db0..07dd53c8fb。この最終ログを追いの push で入れた
- issue: なし
- 判断が必要なこと: docs/notes/github-actions.md「Claude API のキーの Secret」と docs/notes/research-candidates.md の上限の行の「月の支出上限 $30」に、同じ添え書きを足すか（この指示の差分の範囲の外なので変えていない）
- 未確認の項目: 組織の上限の $300 への引き上げ（平野さんの Console の作業。このセッションからは確かめられない）。12月の使用額（約 $190 はチャット側の見積もり）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bb0764e5）: https://github.com/retroeater/mj-logs/tree/main/guide/bb0764e5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/bb0764e5.md
