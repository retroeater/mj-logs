# CHAT-1201-MKW-01

- 着手日時: 2026-12-01 08:17 JST
- 対象issue: なし（起票予定）
- ブランチ: work/1201-mkw
- 着手時HEAD: 224509131

## 指示

【Claude作成】Claude Code 向け指示：12/1 朝の run-daily の失敗（live / update、YouTube Data API の HTTP 500）を issue に記録する
Chat-Ref: CHAT-1201-MKW-01
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mkw の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-mkw を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-mkw origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
朝の報告（2026-12-01）で見つけた run-daily の失敗を、担当の系列が拾えるよう issue に記録する。コードも文書（docs/logs と docs/decisions/ 以外）も変えない。

### 決定（2026-12-01、平野さん）
- なし（無人の朝の報告からのフォロー）

### 前提（チャット側。平野さんの決定ではない）
- 失敗した run: run-daily.yml #65（run ID 46490460542、2026-12-01 04:00 JST、workflow_dispatch・cloudflare）。ジョブ「live / update」のステップ「層1 新着と配信予定・配信中の取り直し」が exit 1
- ジョブのログの末尾（チャット側が gh api で読んだ）: `scripts/fetch_live_channel_raw.py` の `walk_playlist` → `call("playlistItems", …)` で `RuntimeError: YouTube Data APIの呼び出しに失敗しました(HTTP 500)`、応答は `"reason": "backendError"`（"Internal error encountered."）
- `call()` は `scripts/lib/net_retry.call` を通すが、`is_transient` は HTTP の応答（HTTPError）を偽とするため、HTTP 500 は再試行されずに1回で落ちる（origin/cloudflare のコードで確かめた。要確認: Code が読み直す）
- 前日まで run-daily は成功（#61〜#64）。#506 に 12/1 の朝の失敗が自動で書かれている。同じ失敗を扱う open な issue は、チャット側の検索（fetch_live_channel_raw・YouTube 500）では見つからなかった。近い主題に #330（fetch_youtube_channels.py の取得失敗時の挙動、別のスクリプト）がある
- 渡し先は新規起票（Actions の失敗の原因調査の系列〈ACF〉が拾う想定）。ラベルは付けない

## 手順
1. 同じ趣旨の issue（open・closed とも。語: fetch_live_channel_raw、YouTube Data API、HTTP 500、backendError、層1）を検索する。直近7日に同じ趣旨のコメント・issue があれば、足さずに止まる。#330 の本文を読み、この件を含む主題なら #330 へのコメントに切り替える（本文・状態・ラベルは変えない）
2. 無ければ issue を新規起票する。題の案: 「run-daily の live / update が YouTube Data API の HTTP 500 で落ちる（fetch_live_channel_raw.py は 5xx を再試行しない）」。本文: 「【朝の報告からのフォロー（CHAT-1201-MKW-01、2026-12-01）】」＋前提の事実（run ID 46490460542・ステップ名・エラーの要約・`is_transient` が HTTP 応答を再試行しないこと）＋頼むこと（5xx〈少なくとも 500・503 の backendError〉を再試行の対象にするか、一時的な失敗として扱うかを担当の系列で決める。今日の /live の取り込みが欠けたかの確かめと、必要なら手動の再実行は平野さんの判断）＋「返事はこの issue に。朝のチャットは追わない」。最後に `Chat-Ref: CHAT-1201-MKW-01` の行
3. ログの `## 報告` に、起票した issue の番号・題（またはコメントした先）を書く

## 止まる条件
- 手順1で同じ趣旨の issue・コメントが直近7日にある
- 前提の run・ステップ・エラーが実物と食い違う（run 46490460542 のジョブのログで確かめる）
- 他セッションの着手中コメントが、同じ失敗を扱う issue にある
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

変更の範囲: docs/logs と docs/decisions/ のみ。

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MKW-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子 MKW の重複なし（全ブランチのコミット・docs/logs の履歴）。同じ Chat-Ref のコミットなし。work/1201-mkw はリモートに無く、origin/cloudflare から作成
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 0. 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 前提の確かめ（実物と一致）:
  - run 46490460542 は run-daily.yml #65、workflow_dispatch・cloudflare、2026-11-30T19:00:25Z（= 12/1 04:00 JST）、failure。attempt 1 のまま（再実行なし）。#64・#63 は success
  - 失敗したジョブは「live / update」（job 142101402979）のみ、失敗したステップは「層1 新着と配信予定・配信中の取り直し」
  - ジョブのログ: `fetch_live_channel_raw.py` の main → run_new → walk_all_playlists → walk_playlist → call で `RuntimeError: YouTube Data APIの呼び出しに失敗しました(HTTP 500)`、`"reason": "backendError"`・`"Internal error encountered."`
  - origin/cloudflare の `scripts/lib/net_retry.py`: `is_transient` は `urllib.error.HTTPError` を偽とする（モジュールの説明にも「HTTP の応答(4xx・5xx)はここでは再試行しない」）。`fetch_live_channel_raw.call` は HTTPError を RuntimeError に包んで投げる。前提どおり
  - 同じジョブのログに `##[error]鍵の形（AKIA）を含むため mj-logs へ写さない` が出るが、単体テストの出力（ステップは成功）で今回の失敗とは無関係
- 重複の検索（search/issues、open・closed）: fetch_live_channel_raw・YouTube Data API・HTTP 500・backendError・層1・is_transient・5xx 再試行・live / update・playlistItems・Internal error。同じ趣旨の issue は無し。直近7日に更新された #298・#564・#656・#657 のコメントにも該当の語なし。#506 は自動の記録のみ（着手中コメントなし）
- #330 の本文: `fetch_youtube_channels.py`（channels.list）の取得失敗時の流れの検証で、別のスクリプト・別の論点。この件を含まないため新規起票にした
- #699 を起票（ラベルなし）: 「run-daily の live / update が YouTube Data API の HTTP 500 で落ちる（fetch_live_channel_raw.py は 5xx を再試行しない）」
- 決定節は「なし」、作業中の平野さんの回答もなしのため docs/decisions には足していない

## 報告

- 状態: 完了
- ブランチ: work/1201-mkw
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1201-MKW-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-mkw
- 確認用URL: なし
- マージ: 済
- issue: #699 を起票（run-daily の live / update が YouTube Data API の HTTP 500 で落ちる（fetch_live_channel_raw.py は 5xx を再試行しない））
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0406bad）: https://github.com/retroeater/mj-logs/tree/main/guide/a0406bad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0406bad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/22450913.md
