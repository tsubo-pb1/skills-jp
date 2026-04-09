---
name: obsidian-vault
description: wikilinksとインデックスノートを使ってObsidianボールト内のノートを検索、作成、管理する。ユーザーがObsidianでノートを見つける、作成する、または整理したいときに使用。
---

# Obsidianボールト

## ボールトの場所

`/mnt/d/Obsidian Vault/AI Research/`

ルートレベルでほぼフラット。

## 命名規則

- **インデックスノート**：関連トピックを集約する（例：`Ralph Wiggum Index.md`、`Skills Index.md`、`RAG Index.md`）
- **タイトルケース**：全ノート名
- 整理のためのフォルダなし — リンクとインデックスノートを使用

## リンク

- Obsidianの`[[wikilinks]]`構文を使用：`[[ノートタイトル]]`
- ノートは下部に依存関係/関連ノートへのリンク
- インデックスノートは`[[wikilinks]]`のリストのみ

## ワークフロー

### ノートを検索する

```bash
# ファイル名で検索
find "/mnt/d/Obsidian Vault/AI Research/" -name "*.md" | grep -i "キーワード"

# コンテンツで検索
grep -rl "キーワード" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"
```

またはボールトパスで直接Grep/Globツールを使用。

### 新しいノートを作成する

1. ファイル名に**タイトルケース**を使用
2. 学習の単位としてコンテンツを書く（ボールトのルールに従って）
3. 下部に関連ノートへの`[[wikilinks]]`を追加
4. 番号付きシーケンスの一部の場合は、階層的な番号付けスキームを使用

### 関連ノートを見つける

ボールト全体で`[[ノートタイトル]]`を検索してバックリンクを見つける：

```bash
grep -rl "\\[\\[ノートタイトル\\]\\]" "/mnt/d/Obsidian Vault/AI Research/"
```

### インデックスノートを見つける

```bash
find "/mnt/d/Obsidian Vault/AI Research/" -name "*Index*"
```
