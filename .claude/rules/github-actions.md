---
paths:
  - ".github/workflows/**"
description: >
  .github/workflows/ を編集する際の方針。runner 選択（public = GitHub ホステッド、ai-review の
  provider 専用 self-hosted runner は例外〔本文は github-actions-ai-review.md〕、ai-review の gate / preflight / post_feedback と軽量の job の light-public は別枠の限定的な許可）、必須チェックと集約ジョブ ci-complete、発火条件・concurrency・
  paths フィルタの書き方、ジョブ追加時のチェックリスト、キャッシュ方針の索引（本文は github-actions-cache.md）、
  所要時間の計測方法と棚卸し結果を規定する。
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

本節の本文（例外の範囲・fork PR で実行されない根拠・`pull_request_target` の禁止）は `.claude/rules/github-actions-ai-review.md` にある。`ai-review.yml` を編集するときは同ファイルを読む（`ai-review.yml` の編集時は自動で読み込まれる）。この例外を根拠に他のジョブ・ワークフローを self-hosted 化しない。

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
    （`.claude/rules/github-actions-cache.md` の「キャッシュ方針」節）。self-hosted で `CARGO_HOME` を共有する場合の rust-cache の注意は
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

キャッシュを追加・変更するとき（`ci.yml` 以外のワークフローを含む）は `.claude/rules/github-actions-cache.md` を読む（`ci.yml` の編集時は自動で読み込まれる）。次の節は同ファイルにある: 「現状（2026-10-11 時点）」・「前提: 容量と課金」・「入れる前に効果を測る」・「保存は main への push だけ」・「キーの設計」・「サイズを抑える」・「追い出されても hit する設計」・「計測コマンド」・「キャッシュを追加・変更する PR のチェックリスト」。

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
