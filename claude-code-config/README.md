# Claude Code 設定：長時間稼働プリミティブ

長時間稼働プリミティブをネイティブの Claude Code フックとして実装したサンプルです。`.claude/` をプロジェクトにコピーして出発点とし、ファイルパスやマッチングルールをプロジェクトに合わせて調整してください。

**必要環境：** `bash`、`git`、`python3`（フックは python3 で JSON をパースします。python3 がない場合、フックは何もせずに終了します）。

```bash
cp -r .claude/ /path/to/your/project/
chmod +x /path/to/your/project/.claude/hooks/*.sh
cd /path/to/your/project && claude
```

| ファイル | プリミティブ |
|---|---|
| `.claude/hooks/kill-switch.sh` | `./AGENT_STOP` が存在する間、すべてのツール呼び出しを停止 |
| `.claude/hooks/steer.sh` | `./STEER.md` の内容をエージェントに一度だけ通知し、その後クリア |
| `.claude/hooks/track-read.sh` + `verify-gate.sh` | エビデンス（スクリーンショット／コンソールログ）が Read されるまで、テストの合格マークを拒否 |
| `.claude/hooks/commit-on-stop.sh` | 各セッション終了時にコミット |
| `.claude/CLAUDE.md` | 進捗ファイルの慣例、一度に1機能ずつ、合格前にエビデンスを確認 |

検証ゲートは、プロジェクト内に作成する結果ファイル（デフォルト名は `test-results.json`、`RESULTS_FILE` で上書き可能）を保護します。形式は自由です。フックが関心を持つのは、ファイルが存在すること、そしてエージェントがファイルを変更する前にエビデンスを開いていることだけです。最小限の開始例：

```json
{ "feature-1": { "passes": false }, "feature-2": { "passes": false } }
```

ゲートはセッションレベルでエビデンスを追跡します（スクリーンショットを開くと1回の書き込みが許可されます）。テストごとのエビデンス追跡を行うには、`track-read.sh` を拡張して各スクリーンショットが属するテスト ID を記録し、`verify-gate.sh` でそれに基づいてマッチングさせてください。

無人のマルチセッション実行には、この設定と [`ralph-loop`](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop) プラグイン、または `claude -p "continue from PROGRESS.md"` をループ内で呼び出すラッパースクリプトを組み合わせてください。
