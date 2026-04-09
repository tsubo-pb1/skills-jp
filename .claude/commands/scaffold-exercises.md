---
name: scaffold-exercises
description: リントをパスするセクション、問題、解答、解説を含む演習ディレクトリ構造を作成する。ユーザーが演習のスキャフォールド、演習スタブの作成、または新しいコースセクションのセットアップを求めたときに使用。
---

# 演習のスキャフォールド

`pnpm ai-hero-cli internal lint`をパスする演習ディレクトリ構造を作成し、`git commit`でコミットする。

## ディレクトリ命名

- **セクション**：`exercises/`内の`XX-section-name/`（例：`01-retrieval-skill-building`）
- **演習**：セクション内の`XX.YY-exercise-name/`（例：`01.03-retrieval-with-bm25`）
- セクション番号 = `XX`、演習番号 = `XX.YY`
- 名前はダッシュケース（小文字、ハイフン）

## 演習バリアント

各演習には以下のサブフォルダの少なくとも1つが必要：

- `problem/` — TODOを含む生徒のワークスペース
- `solution/` — 参照実装
- `explainer/` — TODOのない概念的な資料

スタブを作成するときは、計画で特別に指定されない限り`explainer/`をデフォルトにする。

## 必須ファイル

各サブフォルダ（`problem/`、`solution/`、`explainer/`）には以下の`readme.md`が必要：

- **空でない**（実際のコンテンツが必要、1行のタイトルでも可）
- 壊れたリンクがない

スタブ作成時は、タイトルと説明を含む最小限のreadmeを作成：

```md
# 演習タイトル

ここに説明
```

サブフォルダにコードがある場合は`main.ts`（1行以上）も必要。ただしスタブの場合、readmeのみの演習でも可。

## ワークフロー

1. **計画を解析する** — セクション名、演習名、バリアントタイプを抽出する
2. **ディレクトリを作成する** — 各パスに`mkdir -p`
3. **スタブreadmeを作成する** — タイトルを含む各バリアントフォルダの`readme.md`
4. **リントを実行する** — `pnpm ai-hero-cli internal lint`で検証
5. **エラーを修正する** — リントがパスするまで繰り返す

## リントルールのサマリー

リンター（`pnpm ai-hero-cli internal lint`）がチェックするもの：

- 各演習にサブフォルダがある（`problem/`、`solution/`、`explainer/`）
- `problem/`、`explainer/`、または`explainer.1/`の少なくとも1つが存在する
- プライマリサブフォルダの`readme.md`が存在し、空でない
- `.gitkeep`ファイルなし
- `speaker-notes.md`ファイルなし
- readmeに壊れたリンクなし
- readmeに`pnpm run exercise`コマンドなし
- readmeのみの場合を除き、サブフォルダごとに`main.ts`が必要

## 演習の移動/リネーム

演習を番号付け直したり移動したりするとき：

1. ディレクトリのリネームに`mv`ではなく`git mv`を使用 — gitの履歴を保持する
2. 順序を維持するために数値プレフィックスを更新する
3. 移動後にリントを再実行する

例：

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 例：計画からのスタブ作成

以下のような計画が与えられた場合：

```
セクション05：メモリスキルビルディング
- 05.01 メモリの紹介
- 05.02 短期記憶（explainer + problem + solution）
- 05.03 長期記憶
```

作成：

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

次にreadmeスタブを作成：

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# メモリの紹介"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# 短期記憶"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# 短期記憶"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# 短期記憶"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# 長期記憶"
```
