# CHAT-1211-MOK-02

- 着手日時: 2026-12-11
- 対象issue: なし
- ブランチ: work/1211-mok
- 着手時HEAD: fce0443d15

## 指示

【Claude作成】Claude Code 向け指示：Claude Code の Project の案内を導入しない決定を docs/decisions に記録する Chat-Ref: CHAT-1211-MOK-02 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1211-mok を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1211-MOK-01 のマージの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-mok を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-mok の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1211-MOK-01 のマージ（ログの `## 報告` の「マージ: 済」と、そのコミットが origin/cloudflare に入っていること）を確かめ、入っていなければ何もせず止まる。

目的
Claude Code のセッションに出た案内「セッションをまたいで retroeater/mj の作業を継続」（Project の設定）について、平野さんが導入しないと決めた。カレンダーにもリポジトリにも記録が無いので、docs/decisions に残す。コードもガイド文の規則も変えない。
決定（2026-12-11、平野さん）

* Claude Code の案内「セッションをまたいで retroeater/mj の作業を継続」（Project を設定し、セッションをまたいでメモリーと指示を保持する機能）は導入しない。試運転もしない。

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 書く先は docs/decisions/operations.md（運用。チャット側と Claude Code のやり取り）。見出しは `## 2026-12-11（CHAT-1211-MOK-02）`。
* チャット側が平野さんに示した理由（決定の節に「理由（チャット側の説明）」として書いてよい）:
   * 引き継ぎの正はリポジトリの文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/decisions/）と mj-logs のログで足りている。
   * Project のメモリーは mj-logs に写らない見込みで、チャット側から Code の根拠を追えなくなる（要確認。機能の仕様はチャット側で確かめられていない）。
   * 並行のセッション（系列ごとの別の指示）に、別の系列の文脈が混ざるおそれがある。
* 見直すきっかけ（チャット側の案）: 文書に書くほどでもないことを Code が毎回調べ直している、といった具体的な困りごとが出たとき。
* チャット側は 2026-12-11 に、最新ガイド（mj 19392a3c の写し）の docs/decisions/operations.md を「Project」「プロジェクト」で検索した。この案内についての既決は見つからなかった。ほかの分野のファイルは見ていない（要確認）。
* この決定は、チャット側が使っている claude.ai の Project（指示・申送りの文書・メモリー）の運用を変えない。

手順

1. docs/decisions/ の全体を「Project」「プロジェクト」「メモリー」で検索する。この案内（Claude Code のセッションに Project を設定すること）についての既決があり、上の決定と食い違えば止まる。
2. docs/decisions/README.md の書き方に従い、docs/decisions/operations.md に上の「決定」を足す（理由と見直すきっかけは「チャット側の説明」「チャット側の案」と分けて書く）。

止まる条件

* 手順1で、上の決定と食い違う既決が見つかった（どちらが正か平野さんの判断が要る）
* 差分が docs/logs と docs/decisions/ の外に出る
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-MOK-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子確認: `CHAT-1211-MOK-02` のコミットは全ブランチに無し（MOK は同じセッションの 01 の続き番号）。
- 作業ブランチ: origin/work/1211-mok はマージ済み（origin/cloudflare の祖先）、ローカルも祖先 → `git checkout work/1211-mok` 済みの状態で `git merge --ff-only origin/cloudflare`（19392a3c28..fce0443d15）。
- 0. 指示欄の末尾は指示文の最後の行と一致。MOK-01 のログの `## 報告` は「マージ: 済（ebb5e65819 …）」で、ebb5e65819 と追いの 19392a3c28 は origin/cloudflare の祖先。
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順はすべてある（欠けなし）。
- 手順1: `grep -rn -i -E "Project|プロジェクト|メモリー|メモリ" docs/decisions/`（全分野）。当たったのは claude.ai のプロジェクト（チャット側の指示・メモリーの preferences・申送りの文書、operations.md・site-review.md・saikyo.md・cloudflare.md）、GitHub Projects（operations.md 2026-09 の「当面使わない」）、GCP・X・OpenAI のプロジェクト、Workers Builds のプロジェクトだけ。Claude Code のセッションに Project を設定することについての既決は無く、食い違いなし。
- 手順2: docs/decisions/operations.md の末尾に `## 2026-12-11（CHAT-1211-MOK-02）` を足した。決定の行と、理由（チャット側の説明）・見直すきっかけ（チャット側の案）・チャット側の前提（claude.ai の Project の運用は変えない）を分けて書いた。理由の「Project のメモリーは mj-logs に写らない見込み」は機能の仕様が未確認である旨を残した。
- 差分は docs/logs と docs/decisions/ だけ。取り込み（ff-only）で衝突なし。
- マージ: check-assets の走らない差なので `python3 -m unittest discover -s scripts/tests` を手元で流して OK。再 fetch・祖先の確認の後 `git push origin work/1211-mok:cloudflare` → `fce0443d15..b0e3237e36`。

## 報告

- 状態: 完了
- ブランチ: work/1211-mok
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1211-MOK-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1211-mok
- 確認用URL: なし
- マージ: 済（b0e3237e36。fast-forward。この最終ログは docs/logs のみの追いの push）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 758a4759）: https://github.com/retroeater/mj-logs/tree/main/guide/758a4759

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/758a4759/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/758a4759/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/758a4759/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/758a4759/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/758a4759/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/758a4759/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/758a4759.md
