---
name: migrate-to-shoehorn
description: テストファイルの`as`型アサーションを@total-typescript/shoehorn に移行する。ユーザーがshoehorn に言及する、テストの`as`を置き換えたい、または部分的なテストデータが必要なときに使用。
---

# Shoehorn への移行

## なぜshoehorn？

`shoehorn`はTypeScriptを満足させながらテストで部分的なデータを渡せる。`as`アサーションを型安全な代替に置き換える。

**テストコードのみ。** 本番コードでshoehorn を使わない。

テストでの`as`の問題：

- 使わないよう教わっている
- ターゲット型を手動で指定しなければならない
- 意図的に間違ったデータのためのダブルas（`as unknown as Type`）

## インストール

```bash
npm i @total-typescript/shoehorn
```

## 移行パターン

### 一部のプロパティのみ必要な大きなオブジェクト

変更前：

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20以上のプロパティ
};

it("idでユーザーを取得する", () => {
  // body.idのみ必要だが、Request全体を偽装しなければならない
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...20個のプロパティを偽装
  });
});
```

変更後：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("idでユーザーを取得する", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → `fromPartial()`

変更前：

```ts
getUser({ body: { id: "123" } } as Request);
```

変更後：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → `fromAny()`

変更前：

```ts
getUser({ body: { id: 123 } } as unknown as Request); // 意図的に間違った型
```

変更後：

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## それぞれの使い方

| 関数        | ユースケース                                           |
| --------------- | -------------------------------------------------- |
| `fromPartial()` | 型チェックを通過する部分的なデータを渡す           |
| `fromAny()`     | 意図的に間違ったデータを渡す（オートコンプリートを保持） |
| `fromExact()`   | 完全なオブジェクトを強制する（後でfromPartialと交換） |

## ワークフロー

1. **要件を収集する** — ユーザーに確認：
   - 問題を引き起こしている`as`アサーションを持つテストファイルはどれか？
   - 一部のプロパティのみ重要な大きなオブジェクトを扱っているか？
   - エラーテストのために意図的に間違ったデータを渡す必要があるか？

2. **インストールして移行する**：
   - [ ] インストール：`npm i @total-typescript/shoehorn`
   - [ ] `as`アサーションを持つテストファイルを見つける：`grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] `as Type`を`fromPartial()`に置き換える
   - [ ] `as unknown as Type`を`fromAny()`に置き換える
   - [ ] `@total-typescript/shoehorn`からのインポートを追加する
   - [ ] 型チェックを実行して確認する
