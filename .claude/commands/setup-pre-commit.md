---
name: setup-pre-commit
description: 現在のリポジトリにlint-staged（Prettier）、型チェック、テストを含むHuskyプリコミットフックをセットアップする。ユーザーがプリコミットフックの追加、Huskyのセットアップ、lint-stagedの設定、またはコミット時のフォーマット/型チェック/テストの追加を求めたときに使用。
---

# プリコミットフックのセットアップ

## セットアップ内容

- **Husky** プリコミットフック
- ステージングされた全ファイルにPrettierを実行する**lint-staged**
- **Prettier** 設定（ない場合）
- プリコミットフックの**typecheck**と**test**スクリプト

## 手順

### 1. パッケージマネージャーを検出する

`package-lock.json`（npm）、`pnpm-lock.yaml`（pnpm）、`yarn.lock`（yarn）、`bun.lockb`（bun）を確認する。存在するものを使用。不明な場合はnpmをデフォルトとする。

### 2. 依存関係をインストールする

devDependenciesとしてインストール：

```
husky lint-staged prettier
```

### 3. Huskyを初期化する

```bash
npx husky init
```

これにより`.husky/`ディレクトリが作成され、package.jsonに`prepare: "husky"`が追加される。

### 4. `.husky/pre-commit`を作成する

このファイルを書く（Husky v9+ではshebangは不要）：

```
npx lint-staged
npm run typecheck
npm run test
```

**適応**：`npm`を検出したパッケージマネージャーに置き換える。リポジトリのpackage.jsonに`typecheck`や`test`スクリプトがない場合は、その行を省略してユーザーに伝える。

### 5. `.lintstagedrc`を作成する

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. `.prettierrc`を作成する（ない場合）

Prettier設定が存在しない場合のみ作成する。これらのデフォルトを使用：

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. 確認する

- [ ] `.husky/pre-commit`が存在し実行可能
- [ ] `.lintstagedrc`が存在する
- [ ] package.jsonの`prepare`スクリプトが`"husky"`
- [ ] `prettier`設定が存在する
- [ ] `npx lint-staged`を実行して動作を確認

### 8. コミットする

変更・作成した全ファイルをステージングし、メッセージとともにコミット：`Add pre-commit hooks (husky + lint-staged + prettier)`

これは新しいプリコミットフックを通過することになり、全てが動作することの良いスモークテストになる。

## 注意事項

- Husky v9+ではフックファイルにshebangは不要
- `prettier --ignore-unknown`はPrettierが解析できないファイル（画像など）をスキップする
- プリコミットはlint-stagedを先に実行し（高速、ステージングのみ）、その後フルのtypecheckとテストを実行する
