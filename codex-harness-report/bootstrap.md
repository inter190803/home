# Codex 投入用ブートストラップ（M365 デバイス管理ハーネス）

根拠レポート: https://inter190803.github.io/home/codex-harness-report/ （設計理由・活用例・配分計画はそちら参照。このファイルは実行専用）

## 使い方
1. 会社PCで作業用フォルダを作り Git リポジトリとして初期化する（置き場所・リモートは社内ポリシーに従う）。このファイルはルートに置く。
2. 前提チェック: Codex に ChatGPT Enterprise アカウントでサインインできていること。使えるモデルは Codex のモデル選択画面で確認する（開始モデル・Fast Mode の可否はワークスペース設定で決まる）。
3. 下の「人間の作業」を先に済ませる（Codex にはやらせない）。
4. プロンプト1→2→3の順に1つずつ貼る。各プロンプトの「Done when」を確認してから次へ。検証が落ちた場合の自動リトライは最大3回まで、それ以上は原因報告を受けて人間が判断する。
5. モデル指定: プロンプト1〜3は Sol。定型整形・棚卸しは Luna、高 stakes の確認役だけ Astra（プロファイルはプロンプト1で用意）。

## 人間の作業（Codex にはやらせない）
- [ ] 契約形態の確認: 自社契約がクレジット制か USD トークン課金制か（配分計画の前提が変わる）
- [ ] 管理者へ依頼: overage limit = 0（または上限アラート）の設定。既定は上限なしで、枯渇しても利用が止まらず契約課金に流れうるため
- [ ] Codex Cloud が必要なら管理者に有効化を依頼（Enterprise では既定オフ）
- [ ] 2027-01-13 までに有効な Dots（dot）の棚卸し。dot が起動する Codex タスクも同じクレジットプールを消費し、1/14 から有効な dot に課金が始まる
- [ ] 本番テナントへの実行は常に人間が別ターミナルで行う。Codex のターミナルでは本番にサインインした状態にしないこと

---

## プロンプト1: Phase 1 初期構築（推奨モデル: Sol）

```text
Goal:
この空のリポジトリに、Microsoft 365 デバイス管理業務向けの最小構成ハーネスを作成する。
対象業務: Intune / Defender for Endpoint / Entra ID / PowerShell (Graph SDK) / Power Automate / Power BI / Power Apps / Copilot Studio / 運用手順書作成。

Context:
- 参照する設計はこのリポジトリに置いた bootstrap.md の構成どおり。詳細な知識ファイルの中身は今回作らず、骨格と雛形だけを作る。
- 個人設定は ~/.codex/ 配下、プロジェクト設定はこのリポジトリ配下に置く。プロファイルは ~/.codex/<name>.config.toml の別ファイル方式。

Constraints:
- テナントID (GUID)、シークレット、証明書サムプリント、実ユーザーUPN、端末シリアルをいかなるファイルにも書かない。必要な箇所は <TENANT_ID> 等のプレースホルダにする。
- クレジット節約: ダミーファイルを大量に作らない。空フォルダには .gitkeep のみ。サブエージェントは使わず直列で実行する。自動リトライは最大3回まで。
- AGENTS.md は全階層の合算で 12KB 以内（公式上限 32KiB より厳しい自前上限）。行数目安: グローバル ≦30行 / ルート ≦100行 / サブ ≦50行。
- config の既定: approval_policy = "on-request"、sandbox_mode = "workspace-write"、web_search = "cached"。never + danger-full-access の組み合わせは作らない。Fast モードを前提にしない。

作成するもの:
1. ディレクトリツリー:
   - AGENTS.md（ルート。内容は後述）
   - .codex/config.toml（上記の既定値）
   - .agents/skills/（空でよい。スキルは後続プロンプトで1本ずつ追加）
   - docs/base/（tenant-context.md / naming-conventions.md / verified-facts.md の雛形のみ）
   - docs/manifests/（ps-automation.md / intune-entra-ops.md / defender-kql.md / doc-runbook.md の雛形のみ。各ファイルは「最初に読むファイルの目録」形式で、対象パックへのリンクだけを書く）
   - docs/packs/（pack-endpoint-intune.md / pack-security-defender.md / pack-identity-entra.md / pack-power-platform.md / cross-tech-standards.md の雛形のみ）
   - docs/decisions/（ADR 用、空でよい）、templates/、src/（powershell / intune-entra-defender / power-automate / power-bi / power-apps / copilot-studio）、outputs/（いずれも空でよい）
   - scripts/verify/check-core-budget.py、scripts/verify/test-json-valid.py
2. ルート AGENTS.md: 次の5点だけを書く。(1) リポジトリの目的 2〜3行 (2) フォルダ地図（docs/ は base/manifests/packs の3層で、作業時は最初に docs/manifests/ の該当マニフェスト1つだけを開き、1ターンで新たに開く知識ファイルは最大2つまで、と明記） (3) 絶対禁止事項（機密の直書き禁止、テナントへの変更は承認なしに実行しない、変更系スクリプトは [CmdletBinding(SupportsShouldProcess=$true)] と -WhatIf 必須、廃止済みモジュール AzureAD / MSOnline 禁止、未確認の API は「要確認」と明記） (4) 検証コマンド（pwsh -File scripts/verify/test-powershell.ps1 / python scripts/verify/test-json-valid.py / python scripts/verify/check-core-budget.py） (5) 完了報告の形式（変更ファイル一覧・検証結果・人間が実行前に確認すべきリスク）
3. ~/.codex/AGENTS.md（個人共通ルール数行: 回答は日本語、機密をファイルに書かない）と ~/.codex/config.toml の雛形。既存ファイルがある場合は上書きせず、差分案を提示して止まること。
4. プロファイル雛形（いずれも approval_policy = "on-request"）:
   - ~/.codex/audit.config.toml: sandbox_mode = "read-only"（調査・レビュー用）
   - ~/.codex/docs-light.config.toml: model は Luna 系、sandbox_mode = "workspace-write"（定型整形用）
   - ~/.codex/highstakes.config.toml: model は Astra 系、sandbox_mode = "read-only"（二段検証の確認役用）
   モデル名はワークスペースで許可された実在の名前に置き換え、置き換えた場合は報告に明記すること。
5. scripts/verify/check-core-budget.py: 全階層の AGENTS.md 合算サイズが 12KB を超えたら終了コード 1 を返す。あわせて docs/ 内 Markdown のリンク切れと、UUID / シークレットらしき文字列の混入を警告する。
6. scripts/verify/test-json-valid.py: リポジトリ内の JSON 構文エラーと機密らしき文字列を検出する簡易チェッカー。

Done when:
- 作成ファイルをツリー形式で報告している。
- python scripts/verify/check-core-budget.py と python scripts/verify/test-json-valid.py を実行し、両方とも終了コード 0。
- AGENTS.md 合算が 12KB 以内であることをチェック結果で示している。
```

## プロンプト2: 構築結果の自己検証（推奨モデル: Sol）

```text
Goal:
プロンプト1で構築したハーネスを、実装者とは別の観点で検証し、不足があれば是正する。

Context:
- 対象はこのリポジトリ全体と ~/.codex/ 配下の設定・プロファイル。基準は bootstrap.md のプロンプト1の「作成するもの」と「Done when」。

Constraints:
- 検証は読み取り中心に行い、是正はハーネス構成ファイル（AGENTS.md、config、雛形、検証スクリプト）の範囲に限る。業務ファイルは作らない。
- サブエージェントは使わない。自動リトライは最大3回まで。

検証する3点:
1. ツリー照合: プロンプト1で指定したディレクトリとファイルがすべて実在し、余分なダミーファイルがない。
2. 設定照合: .codex/config.toml と各プロファイルの値が指定どおり（approval_policy / sandbox_mode / web_search / モデル）。プロファイルが別ファイル方式になっている。
3. 予算照合: python scripts/verify/check-core-budget.py を実行し、AGENTS.md 合算 ≤12KB・リンク切れなし・機密混入なし。あわせて test-json-valid.py も実行する。

Done when:
- 3点それぞれの判定（合格 / 是正済み / 要人間判断）と根拠（実行コマンドと結果）を報告している。
- 是正した場合は是正後に検証コマンドを再実行し、終了コード 0 を示している。
- 判断できない点は推測で埋めず「要確認」として列挙している。
```

## プロンプト3: 最初のスキル ps-graph-script の生成と試走（推奨モデル: Sol）

```text
Goal:
最初のスキルとして ps-graph-script を作成し、小さな実タスクで試走して使える状態にする。

Context:
- 配置先は .agents/skills/ps-graph-script/。あわせて templates/powershell-tool.ps1.tmpl と scripts/verify/test-powershell.ps1 を作る。
- 試走タスクは人間がこのプロンプトの末尾に1件指定する（未指定なら、テナントに接続しないダミーデータでの CSV 出力スクリプトを試走題材にする）。

Constraints:
- SKILL.md の description は1〜2行で、「何をするか」に加えて「テナントへの変更実行には使わない」等の除外条件を1句入れる。
- スキルの手順は「(1) templates/powershell-tool.ps1.tmpl をコピー (2) ロジック実装 (3) Pester モックテスト作成 (4) scripts/verify/test-powershell.ps1 実行」の順で固定する。
- 生成スクリプトはテナントに接続しない（モック検証まで）。変更系は -WhatIf 必須、廃止済みモジュール禁止、機密の直書き禁止。
- 自動リトライは最大3回まで。

作成するもの:
1. .agents/skills/ps-graph-script/SKILL.md（フロントマター name: ps-graph-script を含む）
2. templates/powershell-tool.ps1.tmpl（[CmdletBinding(SupportsShouldProcess=$true)]、パラメータブロック、標準エラーハンドリング、結果サマリ出力）
3. scripts/verify/test-powershell.ps1（PSScriptAnalyzer と Pester を実行し重大エラーで終了コード 1。未インストール時は警告して構文チェックのみのフォールバック）

Done when:
- 3ファイルのパスとコマンド名が相互に矛盾していない。
- 試走タスクの成果物が scripts/verify/test-powershell.ps1 をエラー0件で通っている。
- 試走で使ったモデルと、発生した手戻りの回数を報告している。
```

## プロンプト4以降（Phase 2 / 3 への接続・短縮版）

詳細はレポート §5（プロンプト4・5）と §6 / §9 を参照。要点だけ置く。

- **Phase 2（初回タスクと同時）**: templates の拡充と test-powershell.ps1 の実務調整は、最初の実務タスクに合わせて行う。先行して一括生成しない。
- **スキル追加（Phase 3）**: intune-json-diff / kql-hunt-author / ops-runbook-gen は、実タスクが発生したときにプロンプト3と同じ型で1本ずつ作る。領域別 AGENTS.md と docs/packs/ の中身も同じ扱い。
- **着手前リサーチ（Phase 0）**: 新しい業務領域では Plan mode で公式仕様との比較だけを行い、結論を docs/decisions/ に ADR として残す（レポート §5 プロンプト4）。一般調査は ChatGPT 側で済ませ、Codex には適用設計から渡す。
- **二段検証（高 stakes のみ）**: 条件付きアクセス変更・本番 Intune 構成・大量端末向けスクリプトでは、highstakes プロファイルで別モデルを確認役に立てる（レポート §5 プロンプト5）。全タスクにはかけない。
- **棚卸し**: 月1回、人間トリガで Luna を使い AGENTS.md / docs を棚卸しする。Scheduled tasks 化する場合も Luna 固定＋「差分がなければ3行で即終了」の停止条件つきに限る。
