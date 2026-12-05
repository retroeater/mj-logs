# CHAT-1206-LVP-80

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-lvp
- 着手時HEAD: 846f456dd4

## 指示

【Claude作成】Claude Code 向け指示：12/4〜12/6 の毎朝の再生成のコミットで、Workers Builds（mj・mj-ask）が成功しているかを確かめる（調査だけ）
Chat-Ref: CHAT-1206-LVP-80
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIC 系列からの知らせ（2026-12-03）: live/ の再生成のコミット d3424b3f3（2026-12-02 19:06 UTC）で、Workers Builds の mj と mj-ask が失敗した（mj-ask は Cloudflare 側の一時的な不調の見込みで、平野さんが画面でやり直して成功。根拠は CHAT-1203-AIC-59 のログの `## 経過`）。その後の毎朝の再生成で、同じ失敗が続いていないかを確かめる。読むだけで、ビルドのやり直しやコードの変更はしない。

### 決定（2026-12-03、平野さん）
- なし（AIC 系列の依頼による確認。続けて失敗していれば、平野さんに知らせる）

### 前提（チャット側。平野さんの決定ではない）
- 毎朝の運行（run-daily.yml）は 12/4・12/5・12/6 の 04:00 JST の回がどれも success（mj-logs の actions/status.md、2026-12-06 04:18 JST の書き出し）
- check-run の読み方は docs/notes/cloudflare.md の「チャット側が成否を確かめるとき」と「ビルドが Cloning で失敗したとき」（Worker ごと・本番とプレビューの別で複数付く）

## 手順
1. CHAT-1203-AIC-59 のログの `## 経過` の表を読み、d3424b3f3 と 00c214b7e の check-run の記録をこのログに引用する
2. origin/cloudflare の 2026-12-03 15:00 UTC（12/4 00:00 JST）以後のコミットのうち、Workers Builds の check-run が付いたものを全部挙げる（再生成のコミット〈`chore: regenerate` など〉と、それ以外のマージを分けて書く）。コミットごとに、`Workers Builds: mj` と `Workers Builds: mj-ask` の本番の check-run の結論・完了時刻・Build ID を表にする（略さず全件。付いていないものは「なし」と書く）
3. failure・cancelled・timed_out が1件でもあれば、Worker 名・Build ID・本番かプレビューか・コミット・check-run の出力（`.output.summary` と `.output.text` の失敗の行）をログに書く。ビルドのやり直しはしない。続けて失敗しているか（同じ Worker で2回以上）を `## 報告` の「判断が必要なこと」に書く

## 止まる条件
- check-run を読む手段（GitHub MCP・`gh api`）が無い・権限が無い。別の手段は試さずに止まる
- 手順2の範囲に、check-run が付いていると見込まれるコミット（docs 以外を変えた cloudflare への push）が1件も無い

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、行が無くても完了報告のうえマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-LVP-80.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1206-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1206-lvp/docs/logs/CHAT-1206-LVP-80.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1206-lvp
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2a4ba750）: https://github.com/retroeater/mj-logs/tree/main/guide/2a4ba750

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2a4ba750/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md
