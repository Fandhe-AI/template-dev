---
paths:
  - ".github/workflows/ai-review.yml"
description: >
  ai-review.yml の review ジョブの runner 例外（public でも provider 専用の self-hosted runner。例外 2）。
  例外の範囲・fork PR で実行されない根拠・pull_request_target の禁止。ai-review.yml の編集時に読み込まれる。
  runner 方針の本体・例外 1 と 3・必須チェックは github-actions.md。
---

# GitHub Actions 編集ルール（ai-review の review ジョブの runner 例外）

`.claude/rules/github-actions.md` の「runner 方針」の例外のうち、ai-review の review ジョブの節の本文。runner 方針の本体・ほかの例外・必須チェック・発火条件・ジョブ追加時のチェックリストは同ファイルに従う。

## 例外 2: `ai-review.yml` の review ジョブ（public で self-hosted）

`ai-review / <provider> / review`（provider: codex・antigravity・local LLM）は、provider ごとの
self-hosted 専用 runner（ラベルは provider 名。local LLM は `llm`。非 root・sudo なし・`docker.sock` なし・PAT なし・
1 ランナー 1 provider）で動く（codex は 2026-10-11 の実行で runner `fandhe-ai-review-1-codex-runner-2`・ラベル `codex` を確認）。
組織方針 `docs/runner-policy.md` §3 が public リポジトリでも許容する例外と定めている（ユーザー承認: codex 2026-08-07、
antigravity 2026-12-05、local LLM 2026-12-06）。理由は、認証が runner 上のログイン済みディレクトリ（home-dir 方式）で、
GitHub ホステッドでは資格情報を保持できないため。適用条件・wrapper の書き方・例外が及ばない範囲は
[Fandhe-AI/actions `ai-review/docs/runner-exception.md`](https://github.com/Fandhe-AI/actions/blob/main/ai-review/docs/runner-exception.md)
を正とし、本節では書き写さない。この例外は review ジョブに閉じる: `preflight`・`post_feedback`・`ai-review-gate` は
資格情報に触れないため、この例外の対象ではなく、既定では `ubuntu-latest` で動かす（wrapper の `post-feedback-runner: ubuntu-latest`。
`gha-light-public` を使う場合は別枠の `.claude/rules/github-actions.md` の「例外 3」）。この例外を根拠に他のジョブ・ワークフローを self-hosted 化しない。runner のグループは Fandhe-AI/actions の `ai-review.yml`（`ai-review-multi.yml` が
中で `@latest` で呼ぶもの）のジョブだけに制限されるため、wrapper は `ai-review-multi.yml@latest` で呼ぶ。

fork PR で実行されない根拠（単一 provider の `ai-review.yml` で、Fandhe-AI/actions の `latest` タグ = `187cd8b` を
2026-10-11 に確認した記録。multi は provider ごとに同じ `ai-review.yml` を呼ぶ）:

- reusable workflow `.github/workflows/ai-review.yml` の `preflight` ジョブは
  `if: github.event.pull_request.head.repo.full_name == github.repository` で fork PR では起動しない
- `review` は `needs: preflight` かつ `if: needs.preflight.outputs.run == 'true'` のため、preflight が起動しなければ実行されない
- `docs/runner-policy.md` §3 は例外の前提として「fork からの PR では実行しない」「ジョブユーザーに passwordless sudo を
  与えない」「信頼できないリポジトリへ runner を共有しない」を挙げ、review ジョブには sudo を検証する fail-closed の
  ステップがある

この保証は本リポジトリではなく上流（可変タグ `latest`）にある。上流の変更で前提が崩れていないかは、
`ai-review.yml` を変更するときに上記の条件を再確認する。`ai-review.yml` の trigger に `pull_request_target` を
使わない（fork PR に書き込み権限・secrets を渡すことになる）。
