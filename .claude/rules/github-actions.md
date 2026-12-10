---
paths:
  - ".github/workflows/**"
description: >
  .github/workflows/ を編集する際の方針。runner 選択（public = GitHub ホステッド、ai-review の
  provider 専用 self-hosted runner は例外、ai-review の gate / preflight / post_feedback と軽量の job の light-public は別枠の限定的な許可）、必須チェックと集約ジョブ ci-complete、発火条件・concurrency・
  paths フィルタの書き方、ジョブ追加時のチェックリスト、キャッシュ方針（容量 10 GB・保存は main の push のみ・
  キー設計・効果の計測）、所要時間の計測方法と棚卸し結果を規定する。
---

# GitHub Actions 編集ルール

## 目的

CI は全 PR で走るため、ワークフロー数・ジョブ数・所要時間はそのまま待ち時間と課金分数になる。
**既存ワークフローへの集約・不要な発火の抑止・並列化**を優先し、ワークフロー・ジョブを安易に増やさない。
CI 独自のロジックは持たず、ローカルと同じ `make` / `scripts/` を呼ぶ（`.claude/rules/makefile.md`）。

## 現状のワークフロー

| ファイル | ジョブ（check 名） | トリガー | runs-on |
| --- | --- | --- | --- |
| `ci.yml` | `make check (...)` / `hook script tests (ubuntu-latest\|macos-latest)` / `PR title (...)` / `ci-complete` | `pull_request`・`push`（`main` のみ） | `make check` と `test-hooks` は `ubuntu-latest`（`test-hooks` の matrix のみ `macos-latest`。`macos-latest` は `main` への push だけ）。`pr-title` と `ci-complete` は軽量ランナー（`${{ github.event.repository.private && 'gha-light' \|\| 'gha-light-public' }}`。例外 3） |
| `ai-review.yml` | `ai-review / ai-review-gate`（集約）と provider ごとの `ai-review / <provider> / preflight`・`review`・`post_feedback`（provider は codex・antigravity）（Fandhe-AI/actions の `ai-review-multi.yml`。provider に local LLM の `ai-review / local-llm / *` が加わりうる。gate は local LLM の結果も判定に含める〔下記「必須チェックと集約ジョブ」〕） | `pull_request`（base が `main`。`opened` / `synchronize` / `reopened`） | gate・preflight・post_feedback は `ubuntu-latest`、review は self-hosted の provider 名のラベル（`codex`・`antigravity`。local LLM は `llm`） |
| `update-external.yml` | `update-external / *`（Fandhe-AI/actions の reusable workflow） | `schedule`（毎日 03:47 UTC）・`workflow_dispatch` | `ubuntu-latest`（`runner-json` で指定） |
| `main-red-notify.yml` | `notify`（Fandhe-AI/actions の `main-red-issue`。必須チェックではない） | `workflow_run`（`CI` の `completed`・`main`。ジョブの `if` で `ci.yml` の ID と `main` への push に限る） | 軽量ランナー（`${{ github.event.repository.private && 'gha-light' \|\| 'gha-light-public' }}`。例外 3） |

## runner 方針

本リポジトリは **public** であり、組織方針（Fandhe-AI/actions `docs/runner-policy.md`）に従い
**GitHub ホステッド（`ubuntu-latest`）を使う**。private の派生リポジトリでは `self-hosted`（または絞り込んだラベル）を使う。

- public リポジトリで self-hosted runner を使うと、fork からの PR 経由で untrusted なコードが runner 上で
  実行され得る。新規ジョブで `runs-on: self-hosted` を書かない
- reusable workflow の runner 入力は既定値が可視性で自動切替しないものがある。public から呼ぶ場合は
  `ubuntu-latest` を明示する（`ai-review.yml` の `post-feedback-runner`・`update-external.yml` の `runner-json`）。
  `ai-review.yml` の `post-feedback-runner` と `gate-runner`、および軽量の job の `runs-on` に限り、`gha-light-public` を使ってよい（下の「例外 3」）

### 例外 1: `test-hooks` の `macos-latest`

開発者の多くは macOS でフックを実行するため、BSD 系コマンドの挙動と macOS 標準の bash 3.2 を検証する目的で
`macos-latest` を使う（GitHub ホステッドのため runner 方針には反しない。分単価が高いので他ジョブには広げない）。

- PR では ubuntu だけで走らせ、`macos-latest` は `main` への push だけで走らせる（2026-12-08 の組織の CI 方針。
  macOS の待ちで PR を止めない。`main` の赤は `main-red-notify.yml` が Issue にする）。PR で macOS 固有の不具合を
  見逃すことは受容済み。matrix を event で切り替える（ジョブは skip されず matrix の数が変わるだけなので、
  `ci-complete` の判定と ruleset の required は変えない）:

    ```yaml
    matrix:
      os: ${{ fromJSON((github.event_name == 'push' && github.ref == 'refs/heads/main') && '["ubuntu-latest","macos-latest"]' || '["ubuntu-latest"]') }}
    ```

  - `main` への push 以外（`pull_request`・`merge_group`・`workflow_dispatch` 等）は ubuntu だけになる
  - macOS・Windows の matrix を他のジョブに足すときも同じ形にする（PR では ubuntu 以外を走らせない）

### 例外 2: `ai-review.yml` の review ジョブ（public で self-hosted）

`ai-review / <provider> / review`（provider: codex・antigravity・local LLM）は、provider ごとの
self-hosted 専用 runner（ラベルは provider 名。local LLM は `llm`。非 root・sudo なし・`docker.sock` なし・PAT なし・
1 ランナー 1 provider）で動く（codex は 2026-10-11 の実行で runner `fandhe-ai-review-1-codex-runner-2`・ラベル `codex` を確認）。
組織方針 `docs/runner-policy.md` §3 が public リポジトリでも許容する例外と定めている（ユーザー承認: codex 2026-08-07、
antigravity 2026-12-05、local LLM 2026-12-06）。理由は、認証が runner 上のログイン済みディレクトリ（home-dir 方式）で、
GitHub ホステッドでは資格情報を保持できないため。適用条件・wrapper の書き方・例外が及ばない範囲は
[Fandhe-AI/actions `ai-review/docs/runner-exception.md`](https://github.com/Fandhe-AI/actions/blob/main/ai-review/docs/runner-exception.md)
を正とし、本節では書き写さない。この例外は review ジョブに閉じる: `preflight`・`post_feedback`・`ai-review-gate` は
資格情報に触れないため、この例外の対象ではなく、既定では `ubuntu-latest` で動かす（wrapper の `post-feedback-runner: ubuntu-latest`。
`gha-light-public` を使う場合は別枠の「例外 3」）。この例外を根拠に他のジョブ・ワークフローを self-hosted 化しない。runner のグループは Fandhe-AI/actions の `ai-review.yml`（`ai-review-multi.yml` が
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

### 例外 3: light-public（`gha-light-public`）は ai-review の gate / preflight / post_feedback と軽量の job に可

GitHub ホステッドの同時実行の枠を空けるため、次の 2 つに限り `gha-light-public` を使ってよい。どちらも例外 2（review ジョブの
provider 専用 runner）とは**別枠の限定的な許可**で、例外 2 の対象を広げるものではない。`gha-light-public` は資格情報を持たない
軽量の self-hosted ランナーの public 用ラベルで、条件（PR の作成が collaborators のみ・ランナーグループの許可リストへの登録など）と
範囲は Fandhe-AI/actions の `docs/runner-policy.md` §3（「本 org の public リポジトリの `gha-light-public`」）を正とし、本節では書き写さない。

- ai-review の `preflight`・`post_feedback`・集約の `ai-review-gate`: `ai-review.yml` の wrapper で
  `post-feedback-runner: gha-light-public`（preflight と post_feedback）と `gate-runner: gha-light-public`（gate）を指定してよい。承認済み 2026-12-09
- 軽量の job の `runs-on`: §3 の条件（ビルド・テスト・Docker・sudo・apt を使わない、`GITHUB_TOKEN` 以外の secrets を受け取らない、
  公開・配布の書き込みをしない、など）を満たす軽量の job（`ci-complete`・`pr-title`・`main-red-notify.yml` の `notify` など）は
  `runs-on: gha-light-public` 可。承認済み 2026-12-10。`gha-light-public` は単独のラベルで書く（`[self-hosted, gha-light-public]` は割り当たらない）。
  本リポジトリは private の派生リポジトリへ複製されうるテンプレートなので、リテラルでなく
  `${{ github.event.repository.private && 'gha-light' || 'gha-light-public' }}` の式で書く（private の派生は `gha-light`）。
  この式は `pull_request`・`push`・`workflow_run`・`workflow_dispatch` のようにペイロードに `repository` があるトリガーのジョブだけに使い、
  `schedule` で起動するジョブには使わない（private でも `gha-light-public` になり待ち続ける）。`check`（shellcheck などの取得）・
  `test-hooks`・`update-external.yml` は軽量の job ではないため `ubuntu-latest` のままにする。ほかのセルフホストのラベル
  （`self-hosted` など）は、従来どおり例外 2 の review ジョブにだけ使う
- wrapper の runner の入力は `post-feedback-runner` と `gate-runner` の 2 つだけ。`runner`・`runner-label` など他の runner の入力は
  従来どおり GitHub ホステッドだけ
- 本 org にこのランナーが無い場合（派生リポジトリが別の org にある場合を含む）、または派生リポジトリが許可リストに入っていない public の
  場合は、`gha-light-public` を渡さず、上の runner 方針どおり `post-feedback-runner: ubuntu-latest` を明示し（`gate-runner` は既定のまま）、
  軽量の job の `runs-on` も `ubuntu-latest` へ戻す

## 必須チェックと集約ジョブ

- 2026-10-11 時点の記録: 必須チェックは未設定だった（`gh api repos/Fandhe-AI/template-dev/rulesets` と
  `.../rules/branches/main` は空、`main` の branch protection も無い）
- ruleset の required status checks には `ci-complete` と、ai-review の集約ジョブ `ai-review / ai-review-gate` の
  **2 本だけ**を登録する（どちらも `integration_id` 15368 の GitHub Actions に束縛。導入は `setup-repo-guards` スキル）。
  provider ごとの子ジョブ（`ai-review / codex / review` 等・`ai-review / local-llm / *`）は required にしない
  （local LLM の結果も gate が判定に含める。下記）。provider の追加・削除は Fandhe-AI/actions 側の変更だけで起き、
  required に列挙すると追随のたびに ruleset の PUT が要るため。provider ごとのジョブだけを登録すると、preflight の失敗で
  後続が skipped になり、skipped は required check を満たしてしまう。gate は `needs` の provider（codex・antigravity）が通ったときだけ成功する
  fail-closed の集約で、個別の `preflight` 等を足さなくてよい。local LLM は `needs` に入れず、gate のステップが同じ run の local LLM の
  結果（総括レビュー末尾の隠しマーカー）を最大 30 分待って読み、完走して P0/P1（ブロック対象）を出したときだけ gate を落とす。時間切れ・
  接続不可・未完了・失敗・取り消し・skipped・`local-llm: false`・結果が読めない・codex と antigravity の終了後 30 分以内に結果が出ない場合は
  「未実施」として通す（30 分を過ぎてから出た P0/P1 は止めない）。local LLM の runner が止まっていても gate が長時間止まらないための形で、
  `ai-review / local-llm / *` を required に足さない
- `ci.yml` のジョブを required に個別登録せず、集約ジョブ `ci-complete` だけを登録する
  - `ci-complete` は `if: always()` で全ジョブの結果を検査する fail-closed のジョブ。success 以外は失敗とし、
    skipped は明示的に許容したもの（`pr-title` の push イベント時）に限る
- **implement-issue-tree の autoMerge（`autoMerge: true`）を使う派生リポジトリでは、上記の最小集合のままにしない**:
  autoMerge G0 は、PR HEAD 上の check-run / commit status のうち ruleset の `required_status_checks` に含まれない context が
  1 件でもあれば辞退する。`ci-complete` だけだと ci.yml の他ジョブが client-only になり、autoMerge が構造的に成立しない。
  そのため PR HEAD へ報告される全 context（ci.yml の全ジョブ・他 workflow のジョブ・外部 App の check〔GitHub Actions 以外の App。
  発行元 App の `integration_id` で束縛〕）を個別に required へ列挙する。ai-review だけは例外で、provider ごとの子ジョブは
  required にせず、args `coveredChecks` で「gate が代表するチェック」として宣言し、G0 の client-only と checks 段の判定から外す
  （Fandhe-AI/agent-cli-skills#1126、2026-12-06 オーナー決定）。provider 別を required に足して G0 を通す運用には戻さない
  - autoMerge で実行するときの宣言（`externalChecks` は required に載せた外部 App の分を `{"app": "<App の slug>", "context": "<check 名>"}` の組で並べる。無ければ `[]`）:
    `"externalChecks": []` と `"coveredChecks": [{"gate": {"app": "github-actions", "context": "ai-review / ai-review-gate"}, "covers": ["ai-review / codex / *", "ai-review / antigravity / *", "ai-review / local-llm / *"]}]`
  - 除外が効く条件: gate が required に App ID 束縛で載り、HEAD で success し、PR が `.github` を変えていないとき。どれかを満たさなければ
    従来どおり辞退する（fail-closed）。宣言の無い実行と、`coveredChecks` を持たない版の implement-issue-tree（スキルは
    `update-external.yml` の「エージェントスキルを最新に更新」PR で入る）でも止まる
  - 除外の根拠は人の判断: gate（`ai-review-multi.yml@latest` の中）は codex・antigravity を `needs` で、local LLM を
    ステップでの結果の読み取りで代表する（local LLM が完走して P0/P1 を出したときだけ落とす）ため、`covers` に local LLM を含める。
    gate の `needs` や判定の中身は呼び出し先の版で変わり、G0 は検出できない。
    その変更は Fandhe-AI/actions 側のレビューと `multi-gate.test.mjs` で扱う
- ジョブ名（`name:`）・ジョブ ID・reusable workflow を呼ぶジョブ ID（`ai-review`。check 名 `ai-review / ai-review-gate` の先頭になる）を
  変えると check 名が変わる。required に登録済みの名前を変える場合は ruleset 側も同時に更新する
  （更新漏れは「永久に pending」でマージ不能になる）

## 発火条件の方針

- `push` は default ブランチ（`main`）のみ。PR ブランチは `pull_request` で検査し、二重実行しない
- concurrency の group は、PR は PR 番号、push は ref、それ以外のイベントは run ごとにする。`ci.yml` は PR では
  同じ PR の新しい run が古い run を取り消し、`main` への push では取り消さない（`cancel-in-progress: false` 相当。
  実行中 1 本 + 最新 1 本の待機。macOS は `main` への push だけで走るため、取り消すと macOS の結果が残らない push が出る。
  `main` の赤は `main-red-notify.yml` が Issue で知らせる。2026-12-08 の組織の CI 方針）

    ```yaml
    concurrency:
      group: ci-${{ github.workflow }}-${{ github.event_name == 'pull_request' && format('pr-{0}', github.event.pull_request.number) || github.event_name == 'push' && github.ref || format('run-{0}', github.run_id) }}
      cancel-in-progress: ${{ github.event_name == 'pull_request' }}
    ```

    - `workflow_dispatch`・`schedule` を足しても run ごとの group になり、push の run を止めず、push にも止められない
    - deploy / release / publish / タグ更新 / リポジトリへの書き戻しは `ci.yml` に足さず、検査と分けて別のワークフローにする
    - 待機中に新しい push に置き換えられて取り消された `main` の run は、`main-red-notify.yml` が通知しない（判定は `main` への
      push の最新の run で行うため）。例外として、取り消された run の完了の時点で新しい run がまだ一覧に出ていないと、
      一時的に「検証されないまま終わった」として起票し、新しい run の success で close する（上流
      `main-red-issue/README.md`）。置き換えられていない取り消し（手で取り消した最新の run など）は通知される
    - reusable workflow のトップレベル concurrency は効かないため、呼び出し側（wrapper）で設定する
    - schedule・自動 PR 作成のように中断すると不整合が残るものは `cancel-in-progress: false`（`update-external.yml`）
    - `main-red-notify.yml` には concurrency を付けない（`cancel-in-progress: false` でも、待機枠の置き換えで
      新しい run の完了通知が取り消され、取りこぼす）
- `paths` / `paths-ignore` は、required check を含むワークフロー（`ci.yml`・`ai-review.yml`）に
  **ワークフロー単位で付けない**。発火しないと check が報告されず pending のままマージ不能になる
  - ドキュメントのみの変更で重いジョブを省きたい場合は、ジョブ内の変更検知（`git diff` ベース等）で
    ジョブを skip し、`ci-complete` で「その条件での skipped」だけを許容する
  - 現状の `ci.yml` は全体で数十秒のため導入していない（費用対効果が見合う重いジョブを足した時に検討する）
- draft PR の skip は現状入れていない。入れる場合は `if: github.event.pull_request.draft == false` とし、
  trigger の `types` に `ready_for_review` を加える（加えないと ready にしても CI が走らない）
- schedule は日次以下の頻度にする（`update-external.yml` は 03:47 UTC の 1 回。repo ごとに時刻を分散、2026-12-09）

## ジョブ・ワークフローを追加するときのチェックリスト

1. 新規ワークフローを作らず、まず既存の `ci.yml` へのジョブ追加で済むか検討する（同じトリガーなら `ci.yml` に集約）
    - `main-red-notify.yml` はトリガーが `workflow_run` のため `ci.yml` に集約できない。PR に check を出さないので
      `ci-complete` の `needs` にも入らず（2.）、処理は `make` ではなく共通 action を呼ぶ（3.）。監視する
      `ci.yml` の ID を `if` と `workflow-id` に、名前（`CI`）を `workflows:` と `workflow-name` に固定で書く。
      `ci.yml` のファイル名変更・作り直し（ID が変わる）と派生リポジトリでは `if` と `workflow-id` を書き換え、
      `name:`（`CI`）の変更では `workflows:` と `workflow-name` も合わせる（ID は変わらないが `workflows:` の
      購読が外れ、通知が黙って起動しなくなる）。
      `ci.yml` の `on.push` は `branches`（か `branches-ignore`）で絞り、`tags`・`tags-ignore` を足さず、ジョブがすべて skip される形にしない
      （skipped も起票される。現状は `ci-complete` が `if: always()` で必ず動く）
2. 追加したジョブを `ci-complete` の `needs` に必ず加える（漏れると未検査のままマージ可能になる）。条件付きで skip
    するジョブは、許容する条件を `ci-complete` の jq 式に明示する
3. 処理は `make <target>` / `scripts/*.sh` を呼ぶ。CI 側に複数行のロジックを書かない
    （ツール導入のように CI 固有のステップは例外）
4. lefthook と同じ検査を同じ範囲で重複させない。役割分担は `.claude/rules/git-hooks.md`（重い・網羅的な検査は CI が正）
5. 不要な `needs` で直列化しない。独立したジョブは並列に走らせ、クリティカルパス（最長ジョブ）を短くする
    - 逆に、セットアップ（checkout・ツール導入・キャッシュ復元）が実処理より長いほど細かく分けない
6. キャッシュは効果を測ってから入れる。保存は `main` への push に限り、キーはルートの lockfile のハッシュで作る
    （「キャッシュ方針」節）。self-hosted で `CARGO_HOME` を共有する場合の rust-cache の注意は
    Fandhe-AI/actions `docs/runner-policy.md` §5
7. `actions/checkout` は既定の `fetch-depth: 1` のまま使い、履歴が必要な場合だけ深くする。submodule は必要時のみ取得する
8. 各ジョブに `timeout-minutes` と最小の `permissions` を付け、checkout は `persist-credentials: false`
9. ピン止め方針に合わせる
    - 公式・サードパーティ action は commit SHA で固定し、行末にタグをコメントする（`@<sha> # v7.0.1`）
    - 自組織（`Fandhe-AI/actions`）の reusable workflow と composite action（`main-red-issue` 等）は可変タグ `@latest`
      （既存の組織方針〔2026-08-18 のオーナー判断で SHA 固定から移行。`update-external.yml` の「参照の検証記録」の
      `Fandhe-AI/actions/*@latest` と同じ扱い〕の適用範囲の明確化で、ピン止めの対象を減らす変更ではない。
      第三者の action は SHA 固定のまま。上流 `main-red-issue/README.md` の「参照バージョン（`@latest`）」節も同じ）
    - CLI ツールはバージョン + SHA256 を `ci.yml` の `env` に宣言し、検証してから導入する（既存の `check` ジョブの方式）
10. 信頼できない入力（PR タイトル等）は `${{ }}` で `run` に直接展開せず `env` 経由で渡す（`pr-title` ジョブの方式）
11. 時間予算: `ci.yml` は PR の wall-clock で 2 分以内を目安とする。超える場合は並列化・キャッシュ・
    変更検知による skip を検討し、PR 本文に変更前後の実測を書く
12. 変更後は `actionlint` で検査し、PR 上で実際に CI を走らせて所要時間を確認する

## キャッシュ方針

GitHub Actions のキャッシュ（`actions/cache`・`actions/setup-node` の `cache`・`Swatinem/rust-cache` 等）を
追加・変更するときの方針。効かないキャッシュは復元時間と容量を浪費し、他のキャッシュを追い出すため、
「入れれば速くなる」とは考えない。

### 現状（2026-10-11 時点）

- 本リポジトリは GitHub Actions のキャッシュを使っていない（キャッシュ 0 件・0 バイト）。
  `ci.yml` のツールは `env` に宣言した版を SHA256 で検証して毎回導入する方式で、所要時間は数十秒
- 言語固有のジョブを足してキャッシュを入れる場合は、本節に従う

### 前提: 容量と課金

- リポジトリあたりの上限は 10 GB（Org 設定も 10 GB）。超えると最終アクセスの古い順に追い出され、
  7 日間アクセスの無いキャッシュは削除される
- Org の Actions 予算は $0 で、超過時は停止する。そのため 10 GB を超える上限は使えない
  （上限を上げると、10 GB を超えた時点でキャッシュが読み取り専用になる）。上限・予算の変更はユーザーが判断する

### 入れる前に効果を測る

- self-hosted runner ではツールチェーン・pnpm store・`CARGO_TARGET_DIR` 等がジョブをまたいで残ることがあり、
  GitHub のキャッシュが無意味（復元時間だけかかる）な場合がある。本リポジトリは GitHub ホステッドだが、
  private の派生リポジトリで self-hosted を使う場合は特に確かめる
- 組織内の実例
  - mirror-ui: pnpm キャッシュの復元に 1 ジョブ平均 75 秒かけていたが、install は `downloaded 0` で効果が無かったため撤去した
  - team-hub: `Swatinem/rust-cache` が `./target` を保存対象にしていたが、runner の `CARGO_TARGET_DIR` が別の場所で
    registry しか保存されておらず、さらに後処理が共有 `CARGO_HOME` の crate を消していたため撤去した
- キャッシュを足す・残す前に、キャッシュ有無のジョブログで効果を確かめる。見るのはパッケージの `downloaded` 件数、
  依存の再ビルド数（`Compiling` の行数）、復元にかかった秒数

### 保存は main への push だけ

PR から保存したキャッシュは `refs/pull/<N>/merge` スコープに入り、その PR からしか読めないのに容量を共有し、
`main` のキャッシュを追い出す。保存は `main` への push に限る。

- `actions/cache` は restore（全イベント）と save（`main` の push のみ）に分ける

    ```yaml
    - name: Restore cache
      id: cache
      uses: actions/cache/restore@<sha> # vX.Y.Z
      with:
        path: <path>
        key: <key>
        restore-keys: <prefix>
    # ...ビルド・テスト...
    - name: Save cache
      if: github.event_name == 'push' && github.ref == 'refs/heads/main' && steps.cache.outputs.cache-hit != 'true'
      uses: actions/cache/save@<sha> # vX.Y.Z
      with:
        path: <path>  # restore と同じ
        key: ${{ steps.cache.outputs.cache-primary-key }}
    ```

- `Swatinem/rust-cache` は `save-if: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}` を付ける
  （`github.ref` だけだと `main` 上の `schedule`・`workflow_dispatch` でも保存する。下の `cache-save` も同じ）
- Fandhe-AI/actions の `rust-base-ci.yml` を `cache: true` で呼ぶ場合は `cache-save: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}`
  を渡す（`cache` の既定は false、`cache-save` の既定は true のため、渡さないと PR でも保存する）
- `actions/setup-node` の `cache: pnpm` のように restore と save が一体の action は、PR でも保存する点に注意する

### キーの設計

- キーには中身のハッシュ（lockfile 等）を入れる。`github.sha`・`github.run_id` など毎回変わる値は入れない
  （入れる場合は restore-keys の前方一致で直近を拾う設計にし、保存は `main` に限る）
- `hashFiles('**/Cargo.lock')`・`hashFiles('**/pnpm-lock.yaml')` のような再帰 glob は使わず、ビルド対象に本当に入る
  ルートの lockfile を指定する。再帰 glob では `.agents/skills/*/samples/**` などスキルのサンプルの lockfile が混入し、
  依存が変わらないのにキーが変わって全キャッシュを作り直す（fandhe-browser・fandhe-frontend・fandhe-db・
  fandhe-container・template-frontend-react_router で発生）
- ビルド成果物（Rust の `target/` 等）をキャッシュするなら、キーにツールチェーンの版を入れる（`rustc -vV` の
  release・commit-hash、`dtolnay/rust-toolchain` の `cachekey` 出力等）。入れないと runner イメージの更新後も古い成果物に
  exact hit し続け、exact hit では再保存されないため依存を毎回全再ビルドする（fandhe-db で依存 135 crate を毎回再ビルドしていた）
- restore-keys で前方一致の部分復元を許し、キーが変わっても cold にならないようにする
- キーが捕捉しない変更で保存内容が変わるときは、キーの版セグメント（`-v2-` 等）を上げる。restore-keys の版も同時に上げ、
  版セグメントが無ければ追加する。対象はルートの `Cargo.toml` の `[profile]`、`RUSTFLAGS`・`CARGO_PROFILE_*` 等の env、
  `.cargo/config.toml`、ビルドコマンド・フラグなど（Rust の具体例は `.claude/rules/rust-build-profile.md`）。上げないと
  ツールチェーンの版と同じく古い成果物に exact hit し続ける。キーが `Cargo.toml` を含んで変わる場合も、restore-keys で
  旧世代を部分復元すると新旧の依存成果物が混ざった大きな初回保存になるため、版を上げて旧世代を拾わないようにする
- `Swatinem/rust-cache` はキーに `CARGO`・`RUST` 等で始まる env（action を実行した時点の値）・`.cargo/config.toml`・
  `rust-toolchain(.toml)`・**workspace メンバーの** `Cargo.toml` を含める（上流 `src/config.ts` は `cargo metadata --no-deps`
  の packages の manifest だけをハッシュする）。ルートが仮想 manifest（`[package]` なし）だとルートの `Cargo.toml` は
  ハッシュされず、ルートの `[profile]` の変更はキーに入らない。これや、後続のステップで設定する env・ビルドコマンドの
  フラグを変えたときは、`prefix-key` の版（既定 `v0-rust`）を上げる（fandhe-edge-model #530）
- Fandhe-AI/actions の `rust-base-ci.yml` を `cache: true` で呼ぶ場合、clippy・test のキーは
  `<cache-key-prefix>-<OS>-{clippy,test}-v4-<rustc の版>-<Cargo.lock のハッシュ>`（`cache-key-prefix` の既定は `rust-base-ci`）で、
  版セグメントは呼び出し側から変えられない（`cache-key-prefix` を変えると deny ジョブを含む全キャッシュが cold になる）。
  キーに入らない変更をしたら、**マージ後に** `main` スコープの `<prefix>-<OS>-{clippy,test}-v4-*` を削除する。
  マージ前に消すと、その間の `main` への push が旧設定の内容を同じキーで保存し直す

    ```bash
    # clippy・test それぞれ、OS（runner.os: Linux 等）ごとに一覧して id で消す
    gh cache list -L 100 --ref refs/heads/main --key <prefix>-Linux-clippy-v4- --json id,key
    gh cache delete <id>
    ```

### サイズを抑える

- 1 世代（キャッシュ種別ごとの最新 1 件）の合計が 10 GB に余裕をもって収まるようにする。
  キャッシュ種別を増やすときは「1 件のサイズ × 種別（ジョブ）× OS」を見積もる
- Rust なら保存前に workspace メンバーの成果物を prune する、`CARGO_INCREMENTAL=0`、CI 限定で
  `CARGO_PROFILE_DEV_DEBUG=line-tables-only` 等で縮める

### 追い出されても hit する設計

- 上限に達しても、毎回読まれる `main` の最新キャッシュは最後まで残る（最終アクセスの古い順に追い出されるため）。
  キーの切り替えで古い世代が追い出されても、新しい世代が保存済みならミスにならない
- 保存を `main` に限り、キーが不要に変わらない状態を保てていれば上限を上げる必要はない

### 計測コマンド

```bash
# 使用量（件数・バイト数）
gh api repos/{owner}/{repo}/actions/cache/usage
# 一覧（key・サイズ・ref・最終アクセス）
gh cache list -L 100
# 不要なキャッシュの削除（共有状態のため、key と ref を確認してから消す）
gh cache delete <id>
```

ジョブログでは次の行を見る。

- `Cache restored from key: <key>`: primary key と一致すれば exact hit、それ以外は restore-keys による部分復元
- `Cache not found for input keys: ...`: ミス
- `Cache saved with key: <key>`: 保存された（PR で出ていれば保存条件の誤り）

### キャッシュを追加・変更する PR のチェックリスト

PR 本文に次を確認したことを書く。

1. 効果を測った（キャッシュ有無の `downloaded` 件数・再ビルド数・復元秒数）
2. 保存が `main` への push に限られている
3. キーが中身のハッシュ（ルートの lockfile のみ）と、成果物を含むならツールチェーンの版でできており、restore-keys がある
4. 1 世代の合計サイズを見積もり、10 GB に余裕をもって収まる

## 所要時間の計測方法

```bash
# ワークフロー単位の実行時間（作成〜更新）。直近 30 件
gh run list --workflow ci.yml --limit 30 --json databaseId,conclusion,createdAt,updatedAt,event
# ジョブ単位の開始・終了
gh run view <run-id> --json jobs --jq '.jobs[] | [.name, .conclusion, .startedAt, .completedAt] | @tsv'
```

### 棚卸し結果（2026-10-11）

| ワークフロー | 件数 | 中央値 | 最大 | 主なジョブ（直近 1 件） |
| --- | --- | --- | --- | --- |
| `ci.yml` | 14 | 14 秒 | 69 秒 | check 約 7 秒・test-hooks ubuntu 約 6 秒 / macOS 約 20 秒・ci-complete 約 2 秒 |
| `ai-review.yml` | 7 | 50 秒 | 69 秒 | preflight 約 4 秒・review 約 37 秒・post_feedback 約 7 秒 |
| `update-external.yml` | 5 | 100 秒 | 106 秒 | skills 更新 約 96 秒・submodule 約 8 秒 |

この時点で push は `main` のみ・concurrency 設定済み・ジョブは並列で、ワークフローの統合や削除の余地は無かった。
変更点は `main` への push で `cancel-in-progress` を無効化したことのみ。
その後（2026-11-27）、`main-red-notify.yml` の動作を確かめてから、`main` への push でも新しい run が古い run を
取り消す設定に戻した（「発火条件の方針」の concurrency）。
