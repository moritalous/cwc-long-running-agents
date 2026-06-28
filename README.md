# 長時間稼働する Claude エージェントのためのハーネスプリミティブ

Claude Code の組み込みコマンド [`/goal`](https://code.claude.com/docs/en/goal) を使えば、ジェネレーター／エバリュエーターのループをすぐに利用できます。完了条件を設定すると、別の高速モデルがターンごとにその条件を満たしているかチェックします。このリポジトリでは、同じ基盤となるプリミティブを、短く読みやすい[フック](https://code.claude.com/docs/en/hooks)と[サブエージェント](https://code.claude.com/docs/en/sub-agents)として提供しています。各メカニズムの仕組みを理解し、プロジェクトに合わせたハーネスを組み立てることができます。これらのパターンは [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)（2025年11月）と [Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps)（2026年3月）に基づいています。プロダクト内蔵の機能とカスタムハーネスの両方を試して、ワークフローに合うものを見つけることをお勧めします。

| | プロダクト内蔵 | カスタムハーネス（このリポジトリ） |
|---|---|---|
| **ループの実行主体** | [`/goal`](https://code.claude.com/docs/en/goal) | [以下のプリミティブ](#品質ループ) + [自作のループ](#ループの実行) |
| **「完了」の判定者** | 条件をチェックする別の高速モデル | あなたの [`agents/evaluator.md`](./claude-code-config/.claude/agents/evaluator.md) とプロンプト |
| **動作環境** | Claude Code インタラクティブ、[`-p`](https://code.claude.com/docs/en/headless)、Remote Control | Claude Code、ヘッドレス、または [Agent SDK](https://docs.claude.com/en/docs/claude-code/sdk) |

3つのプリミティブが品質ループを構成します：

- **デフォルト FAIL コントラクト。** すべての基準は初期値が `false` で、エージェントはエビデンスを開かずに合格にすることはできません。
- **フレッシュコンテキストのエバリュエーター。** Write/Edit ツールを持たない別のエージェントが、ビルドを経験していないコンテキストウィンドウから作業を評価します。
- **エージェント自身による引き継ぎ。** エージェントが自分の進捗メモを書き、git にコミットするため、次のセッションがスムーズに引き継げます。

さらに、監視や介入のための2つのオペレーター制御フックも含まれています。これらのパターンは [Agent SDK](https://docs.claude.com/en/docs/claude-code/sdk) の `PreToolUse`/`Stop` コールバックにそのまま対応しています。

> Code with Claude 2026 の Long-Running Agents ステーションの持ち帰り教材として作成。**これらはサンプルの構成要素であり、そのまま使えるハーネスではありません。** イベントデモであり、メンテナンスやコントリビューションの受付は行っていません。

## このリポジトリの使い方

**読んで必要なものを選ぶ。** 各プリミティブは他に依存しない単独のファイルです。下記の[品質ループの表](#品質ループ)で、各プリミティブのサンプルと Agent SDK での対応を確認できます。ファイルを開いてメカニズムの仕組みを把握し、合うものをコピーしてください。

**または、すべてをまとめてコピーして出発点にする。** プロジェクト内で `claude` を実行し、以下を貼り付けてください：

> github.com/anthropics/cwc-long-running-agents を /tmp にクローンし、その `claude-code-config/.claude/` ディレクトリをこのプロジェクトのルートにコピーして、フックスクリプトに実行権限を付与してください。その後、各フックとエバリュエーターサブエージェントの役割、およびこのプロジェクトに合わせて変更が必要な箇所を説明してください。

または手動で行います：

```bash
cp -r claude-code-config/.claude /path/to/your/project/
chmod +x /path/to/your/project/.claude/hooks/*.sh
```

いずれの方法でも、すべてのサンプルが `.claude/` に配線された状態で手に入ります。使用前に：`RESULTS_FILE` をプロジェクトの実際の結果ファイルに向け、`track-read.sh` のエビデンスファイルパターンを調整し、`.claude/` を含むディレクトリから `claude` を実行してください（サブディレクトリから起動するとフックは読み込まれません）。

**Agent SDK をお使いの場合、** このリポジトリはパターンリファレンスです。ここにあるシェルフックは `PreToolUse`/`Stop` コールバックと一対一で対応しています。Claude Code 内から SDK エージェントのスキャフォールドを生成するには、[`agent-sdk-dev` プラグイン](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/agent-sdk-dev)をインストールして、必要なプリミティブを実装するエージェントの作成を Claude に依頼してください。手書きの出発点としては、[autonomous-coding クイックスタート](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding)や [agent-sdk-workshop](https://github.com/anthropics/agent-sdk-workshop) のカリキュラムを参照してください。

## 品質ループ

| プリミティブ | Claude Code のサンプル | Agent SDK での対応 | 適用方法 |
|---|---|---|---|
| **デフォルト FAIL コントラクト** | [`hooks/track-read.sh`](./claude-code-config/.claude/hooks/track-read.sh) + [`hooks/verify-gate.sh`](./claude-code-config/.claude/hooks/verify-gate.sh) | `PreToolUse` コールバック | フック |
| **フレッシュコンテキストのエバリュエーター** | [`agents/evaluator.md`](./claude-code-config/.claude/agents/evaluator.md) サブエージェント（Write/Edit なし） | [`evaluator_optimizer.ipynb`](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/evaluator_optimizer.ipynb) | 手動で呼び出し |
| **エージェント自身による引き継ぎ** | [`CLAUDE.md`](./claude-code-config/.claude/CLAUDE.md) + [`hooks/commit-on-stop.sh`](./claude-code-config/.claude/hooks/commit-on-stop.sh) | システムプロンプト + `Stop` コールバック | 慣例 + フックによるバックストップ |

### デフォルト FAIL コントラクト

エージェントは、UI が明らかに壊れているにもかかわらず、ユニットテストや curl の後に機能を「合格」とマークすることがあります。プロンプトで丁寧にお願いしても、これを確実に防ぐことはできません。ハーネスは「完了」を構造的に保証します。各機能は、プロジェクト内に作成する `test-results.json` ファイルの1行として表現されます：

```json
{ "feature-1": { "passes": false }, "feature-2": { "passes": false } }
```

有効なエビデンスとして認められるのは、`track-read.sh` のパターンに一致するファイル（スクリーンショット、コンソールログ、結果ファイル）のみです。`PreToolUse` フックは、エージェントが先に Read ツールでエビデンスを開いていない限り、結果ファイルへの書き込みを拒否します。エージェントは自分が確認していない成功を主張できません。（同梱のフックは意図的にシンプルにしています。本番向けに補うべき点については `verify-gate.sh` のコメントを参照してください。）

### フレッシュコンテキストのエバリュエーター

ビルドを行ったエージェント自身が自分の作業を採点すべきではありません。各機能の完成後、あなた（またはラッパースクリプト）が、Write/Edit ツールを持たない別のサブエージェント（`agents/evaluator.md`）を呼び出します。このエバリュエーターは、ビルドを経験していないコンテキストウィンドウから差分とスクリーンショットをレビューし、`PASS` または `NEEDS_WORK` を具体的な指摘とともに返します。`NEEDS_WORK` の場合、その指摘が次のビルダーセッションの開始プロンプトとなり、ビルド→評価→再ビルドのループが閉じます。ラッパーからは `claude --agent evaluator -p "<レビュープロンプト>"` で呼び出します。判定結果をどう扱うかは自由です。

### エージェント自身による引き継ぎ

新しいセッションは前のセッションの記憶を持っていません。また、長いセッションでコンテキストウィンドウがいっぱいになると、Claude Code は履歴を要約するため、詳細が失われます。そこでエージェント自身が引き継ぎを管理します：各セッションを1つの機能に限定し、構造化された `PROGRESS.md` に作業中に書き込み、再起動時には必ず最初にそれを読み直し、意味のあるチェックポイントで `git add` とコミットを行い `git log` を第二の記録とします。`commit-on-stop.sh` はセッション終了時にまだコミットされていないものを拾うバックストップです。このレイヤーはモデルの能力に最も左右されます。新しいモデルほど脱線しにくく、自己スコープの精度が上がるため、モデルリリースごとに `CLAUDE.md` のどの部分がまだ必要かを再評価してください（[モデルアップグレード時の再簡素化](#さらに発展させる)を参照）。

4つ目の重要な要素である**主観的作業のルーブリック**は、プロジェクト固有のためここには含まれていません。エバリュエーターへの追加方法については[さらに発展させる](#さらに発展させる)を参照してください。

## ループの実行

ビルド→評価→再ビルドのサイクルを継続する方法は2つあります。`/goal` は Claude Code に組み込まれており、このリポジトリのプリミティブの有無にかかわらず動作します。もう1つの方法は、コントラクトファイルと独自の `evaluator.md` をループに直接組み込むものです。

### `/goal`：組み込みの完了チェッカー

```
/goal every feature in PROGRESS.md is implemented, committed, and its tests pass
```

ターンごとに別の高速モデルが条件をチェックし、条件が満たされるまでセッションを継続します。1行で済み、コントラクトファイルやフックは不要です。インタラクティブな Claude Code、[`claude -p`](https://code.claude.com/docs/en/headless)、Remote Control のいずれでも同じように動作します。[効果的な条件の書き方](https://code.claude.com/docs/en/goal#write-an-effective-condition)や、`/goal` と [`/loop` や Stop フックとの比較](https://code.claude.com/docs/en/goal#compare-to-other-autonomous-workflows)についてはドキュメントを参照してください。

### `evaluator.md` をゲートとして使う

デフォルト FAIL コントラクト（`test-results.json` + `verify-gate`）でエビデンスを強制し、独自のエバリュエータープロンプトで `PASS`/`NEEDS_WORK` を判定したい場合、ループはあなたのコード内に配置します。実行環境によって方法が異なります：

| 実行環境 | 方法 |
|---|---|
| **Claude Code** | カスタム [Stop フック](https://code.claude.com/docs/en/hooks#stop)が、各ターン後にエバリュエーターを新しい `claude` プロセスとして実行し、`PASS` 以外ではブロックする |
| **ヘッドレス**（[`claude -p`](https://code.claude.com/docs/en/headless)） | ラッパースクリプトがビルド間で `claude --agent evaluator -p` を呼び出す（以下の例） |
| [**Agent SDK**](https://docs.claude.com/en/docs/claude-code/sdk) | ジェネレーターとエバリュエーターで別々の `query()` 呼び出し；[`evaluator_optimizer`](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/evaluator_optimizer.ipynb) を参照 |

```bash
while grep -q '"passes": false' test-results.json; do
  claude -p "Read PROGRESS.md and build the next unfinished feature per CLAUDE.md."
  VERDICT=$(claude --agent evaluator -p "Review the most recent commit against its spec.")
  [ "$(echo "$VERDICT" | head -1)" = "PASS" ] || echo "$VERDICT" > NEXT_FINDINGS.md
done
```

各パスはフレッシュなコンテキストで実行されます。コントラクトファイルに未完了の項目がなくなった場合、1サイクルで変更がなかった場合、または予算に達した場合に終了します。`touch AGENT_STOP` で早期終了も可能です。ビルダーは `test-results.json` に書き込み（verify-gate がエビデンスの読み取りを強制）、エバリュエーターは別途判定を返します。「すべて true」を「独立して確認済み」とする場合は、`PASS` 時にラッパーにコントラクトを書かせてください。

## オペレーター制御

ループの実行を監視したり、途中で介入したりするための2つのフック：

| フック | 機能 |
|---|---|
| [`hooks/kill-switch.sh`](./claude-code-config/.claude/hooks/kill-switch.sh) | プロジェクトルートに `AGENT_STOP` ファイルが存在する間、すべてのツール呼び出しを停止します。 |
| [`hooks/steer.sh`](./claude-code-config/.claude/hooks/steer.sh) | プロジェクトルートの `STEER.md` の内容をエージェントに一度だけ通知し、その後クリアします。再起動せずに方向転換できます。 |

## 動作の観察

エージェントの動作はすべてディスクに記録されるため、ダッシュボードのコードなしでターミナルから長時間実行を観察できます：

```bash
watch -n 2 'tail -20 PROGRESS.md'                          # エージェント自身のメモ
watch -n 5 'git log --oneline -8'                          # 保存された作業
watch -n 5 'find screenshots -name "*.png" | tail -5'      # エージェントが見ているもの
watch -n 2 'wc -l < .claude/.evidence-reads 2>/dev/null'   # エビデンスの読み取り回数（ゲート付き書き込み後に0にリセット）
```

これらを `tmux` グリッドで実行すれば、すべてのプリミティブのライブビューが得られます。

## さらに発展させる

次のレイヤーのパターン。それぞれ [Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps) で詳しく解説されています：

| パターン | 追加される機能 | 参考資料 |
|---|---|---|
| **無人ループ** | セッション長を制限し、外部スクリプトが次のセッションを開始する（次の機能の選択、ビルド、評価、リセット） | [Why naive implementations fall short](https://www.anthropic.com/engineering/harness-design-long-running-apps#why-naive-implementations-fall-short)；[`ralph-loop`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) プラグイン |
| **プランナーエージェント** | 1行の依頼を `BUILD_PLAN.md` に展開し、ループがそれに沿って実行する最初のセッション | [The architecture](https://www.anthropic.com/engineering/harness-design-long-running-apps#the-architecture) |
| **スプリントコントラクト** | ビルダーとエバリュエーターが機能ごとの「完了」の定義に合意し、フックが強制するファイルに書き込む | [The architecture](https://www.anthropic.com/engineering/harness-design-long-running-apps#the-architecture) および [Removing the sprint construct](https://www.anthropic.com/engineering/harness-design-long-running-apps#removing-the-sprint-construct) |
| **評価ルーブリック** | エバリュエーターに、二値の合格/不合格ではなく、スコアリング原則（機能性、デザイン、完成度、独自性）とフューショットの例を提供する | [Frontend design: making subjective quality gradable](https://www.anthropic.com/engineering/harness-design-long-running-apps#frontend-design-making-subjective-quality-gradable)；[`frontend-design`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) プラグイン |
| **ブラウザ検証エバリュエーター** | ビルダーのスクリーンショットを信頼する代わりに、エバリュエーター自身が稼働中のアプリを開く | [Frontend design](https://www.anthropic.com/engineering/harness-design-long-running-apps#frontend-design-making-subjective-quality-gradable)（Playwright MCP の利用）；`agents/evaluator.md` の `tools:` に [`@playwright/mcp`](https://github.com/microsoft/playwright-mcp) または Claude in Chrome を追加 |
| **モデルアップグレード時の再簡素化** | モデルリリースごとに、ハーネスの各パーツを1つずつコメントアウトして、まだ効果があるものを確認する | [What comes next](https://www.anthropic.com/engineering/harness-design-long-running-apps#what-comes-next)；[Harnessing Claude's Intelligence](https://claude.com/blog/harnessing-claudes-intelligence) |
| **ホスティングされたランタイム** | Anthropic がループ、サンドボックス、スケジューリングをホストするため、これらを自分で運用する必要がない | [Claude Managed Agents](https://docs.claude.com/en/docs/managed-agents) |

---
