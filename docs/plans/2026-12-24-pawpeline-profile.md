# workers.yml に self-hosted ランナー用の input を追加する

## Goal

- `workers.yml` の `verify` と `deploy` を、caller の指定で self-hosted ランナーに載せられるようにする。
- ランナーがジョブを取らないとき、run を止めて失敗として知らせる。

## Non-goals

- 既存 caller の動作変更、ubuntu-latest への自動フォールバック。
- `self-test.yml` と、ほかの reusable workflow / action の変更。

## Design notes

- `timeout-minutes` はランナーが割り当てられた後にしか効かない。待ち時間は GitHub-hosted の guard ジョブが別に見張る。
- reusable workflow が caller の持たない権限を宣言すると、run 全体が `startup_failure` になる。そのため `actions: write` はこのファイルに書かず、guard は caller の権限を継承する。既存の `contents: read` と `packages: read` は verify / deploy の job レベルへ移す。
- `verify` と `deploy` は guard に依存させない。
- guard の 2 ジョブは同じスクリプトを持ち、違いは `TARGET_JOB` だけにする。YAML アンカーや matrix は使わず、読みやすさを優先する。

共通検証コマンド: `actionlint -color`

オーケストレーターの後続手順 (ワーカーは実行しない):

1. PR の `self-test` が成功することを確認する。`smoke` と `smoke-subdir` は `actions: write` を渡していないので、既存 caller が壊れないことの確認になる。actionlint の shell 検査 (shellcheck) も CI で効く。
2. マージ後、README「バージョニング」に従って `v1` と不変タグを更新する。
3. 利用側の切り替え PR は `v1` の更新後に出す。先に出すと、未定義の input で起動に失敗する。

### Task 1: pawpeline 用の input と queue guard を追加する

- Files to touch: `.github/workflows/workers.yml`, `README.md`
- Files NOT to touch: `.github/workflows/self-test.yml`, `.github/workflows/nyanstall-publish.yml`, `.github/workflows/cloudflare-issue-closed.yml`, `actions/**`, `scripts/**`
- New dependencies: none
- Steps:
  1. `workers.yml` の `inputs` に、既存と同じ書式 (英語の description、`required: false`) で足す。
     - `pawpeline-profile`: string、default `""`。空なら ubuntu-latest。
     - `timeout-minutes`: number、default `360` (GitHub の既定と同じ)。`verify` と `deploy` に適用する。
     - `queue-limit-minutes`: number、default `15`。guard の timeout が 60 分なので、55 以下にすることを description に書く。
  2. workflow レベルの `permissions` を消し、`verify` と `deploy` のそれぞれに `permissions: { contents: read, packages: read }` 相当のブロックを足す。guard には `permissions` を書かない。Design notes の理由を短い日本語コメントで残す。
  3. `verify` と `deploy` の `runs-on` を次の式にし、`timeout-minutes: ${{ inputs.timeout-minutes }}` を足す。steps は変えない。

     ```yaml
     runs-on: ${{ inputs.pawpeline-profile != '' && fromJSON(format('["self-hosted","{0}"]', inputs.pawpeline-profile)) || 'ubuntu-latest' }}
     ```

  4. `verify-queue-guard` を足す。

     ```yaml
     verify-queue-guard:
       if: inputs.pawpeline-profile != ''
       runs-on: ubuntu-latest
       timeout-minutes: 60
       steps:
         - name: Fail when no runner picks up the job
           shell: bash
           env:
             GH_TOKEN: ${{ github.token }}
             REPO: ${{ github.repository }}
             RUN_ID: ${{ github.run_id }}
             RUN_ATTEMPT: ${{ github.run_attempt }}
             TARGET_JOB: verify
             QUEUE_LIMIT_MINUTES: ${{ inputs.queue-limit-minutes }}
           run: |
             while true; do
               # reusable workflow 経由のジョブ名は "<caller job> / verify" になる。
               state="$(gh api "repos/$REPO/actions/runs/$RUN_ID/attempts/$RUN_ATTEMPT/jobs?per_page=100" \
                 | jq -r --arg job "$TARGET_JOB" '
                     [.jobs[] | select(.name == $job or (.name | endswith(" / " + $job))) | .status]
                     | if length > 0 and all(. == "in_progress" or . == "completed") then "started" else "waiting" end
                   ')" || state=""
               if [[ "$state" == started ]]; then
                 exit 0
               fi
               (( SECONDS < QUEUE_LIMIT_MINUTES * 60 )) || break
               sleep 15
             done
             message="self-hosted ランナーが ${QUEUE_LIMIT_MINUTES} 分以内に ${TARGET_JOB} を取らなかったため、この run を止めます。"
             echo "::error::$message"
             echo "$message" >> "$GITHUB_STEP_SUMMARY"
             # force-cancel は always() を無視するため使わない。caller の通知ジョブを動かす。
             gh api -X POST "repos/$REPO/actions/runs/$RUN_ID/cancel" \
               || echo "::error::run のキャンセルに失敗しました。caller の permissions に actions: write が無い可能性があります。"
             exit 1
     ```

     対象ジョブが一覧に無い、API が失敗した、`waiting` / `pending` / `requested` のままの場合は待機を続ける。該当が複数なら全件の開始を待つ。
  5. `deploy-queue-guard` を足す。`needs: verify` とし、`if` は `deploy` の現在の条件に `inputs.pawpeline-profile != ''` を加える。step は手順 4 と同じで `TARGET_JOB: deploy` だけ変える。
  6. `README.md` の inputs 表に 3 つの input を足す。続く `packages: read` の説明は残し、`pawpeline-profile` を使う caller は次のブロックが必要で、`actions: write` は guard が run を cancel するためだと書き足す。使わない caller は変更不要であることも書く。

     ```yaml
     permissions:
       contents: read
       packages: read
       actions: write
     ```

- Acceptance:
  - input を渡さない caller では、`verify` と `deploy` が ubuntu-latest で従来と同じ権限で動き、guard は skip される。
  - `workers.yml` に workflow レベルの `permissions` と、`actions: write` の宣言が無い。
  - 2 つの guard のスクリプトは同一で、`verify` / `deploy` は guard を `needs` に持たない。
  - `self-test.yml` に差分がない。
- Verify: `actionlint -color`
