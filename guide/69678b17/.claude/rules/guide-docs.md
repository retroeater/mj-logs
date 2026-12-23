---
paths:
  - "CLAUDE.md"
  - "docs/handover.md"
  - "docs/notes/chat-side-operations.md"
  - "docs/instruction-template.md"
---

# ガイド4文書を直すとき

元は CLAUDE.md「CLAUDE.md / handover.md の更新ルール」。

- **docs/handover.md は「現状・ルール・次にやること」のみを書く。** 期日（日付）は書かない（カレンダー「ryoei.pro」が正。チャット側が作る）。 実装の詳細は issue のコメントか `docs/notes/<topic>.md` へ、handover には結論1〜2行と参照だけ
- 「最終更新」は日付＋直近の変更3行以内。外した行は archive へ移さず消してよい
- 4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）の上限と警告域は `check-assets.yml` が検査する（値の正はそこ。**作業ブランチの上で測る**）。
  警告域に近づいたら、足す前に `docs/notes/` へ移す。**警告が出たら、上限を上げずに4文書とも整理する**（同じ趣旨の記述をまとめ、
  事例は `docs/notes/handover-archive-2026.md` へ、場面限定の手順は `docs/notes/` へ。退避先には上限を置かない、#421）。
  上限は下げる方向にだけ動かし、上げるのは平野さんの判断。最終目標は CLAUDE.md 20KB・handover.md 24KB 前後（#292・#301 が進んだ時点で見直す、#492）
- **CLAUDE.md・handover.md・chat-side-operations.md には出典としてのChat-Refを書かない**（ログは定期削除で消える。issue番号は書いてよい）
