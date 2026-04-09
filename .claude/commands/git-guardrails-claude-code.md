---
name: git-guardrails-claude-code
description: 危険なgitコマンド（push、reset --hard、clean、branch -Dなど）を実行前にブロックするClaude Codeフックをセットアップする。ユーザーが破壊的なgit操作の防止、gitセーフティフックの追加、またはClaude CodeでのGit push/resetのブロックを求めたときに使用。
---

# Gitガードレールのセットアップ

Claudeが実行する前に危険なgitコマンドを傍受してブロックするPreToolUseフックをセットアップする。

## ブロックされるもの

- `git push`（`--force`を含む全バリアント）
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

ブロックされた場合、Claudeはこれらのコマンドにアクセスする権限がないことを伝えるメッセージを受け取る。

## 手順

### 1. スコープを確認する

ユーザーに確認：**このプロジェクトのみ**（`.claude/settings.json`）にインストールするか、**全プロジェクト**（`~/.claude/settings.json`）にインストールするか？

### 2. フックスクリプトをコピーする

バンドルされたスクリプトは：[scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

スコープに基づいてターゲットの場所にコピーする：

- **プロジェクト**：`.claude/hooks/block-dangerous-git.sh`
- **グローバル**：`~/.claude/hooks/block-dangerous-git.sh`

`chmod +x`で実行可能にする。

### 3. フックを設定に追加する

適切な設定ファイルに追加：

**プロジェクト**（`.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**グローバル**（`~/.claude/settings.json`）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

設定ファイルがすでに存在する場合は、他の設定を上書きせず、既存の`hooks.PreToolUse`配列にフックをマージする。

### 4. カスタマイズについて確認する

ブロックリストにパターンを追加または削除したいか確認する。コピーしたスクリプトを適宜編集する。

### 5. 確認する

クイックテストを実行：

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <スクリプトパス>
```

終了コード2でBLOCKEDメッセージをstderrに出力するはず。
