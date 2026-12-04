---
type: "リファレンス"
title: "フロントエンド（SPA）"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-e782cc3eee330ae905c3390e
    resource: repo://src/main/resources/static/app.js
  - id: openwiki-source-092f27a113a562c5a22ece0d
    resource: repo://src/main/resources/static/index.html
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# フロントエンド（SPA）

フロントエンドは `src/main/resources/static/` にある静的ファイルだけで構成された SPA です。ビルドツールは使わず、**HTML / CSS / JavaScript** と **Alpine.js（CDN 読み込み）** で動きます。Spring Boot が静的ファイルを配信するため、サーバーを起動すれば同じオリジンで開けます。

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | 画面の骨組み。Alpine.js の属性（`x-data` `x-model` `x-for` など）で振る舞いを指定する |
| `app.js` | Alpine コンポーネント `todoApp` の本体。状態と REST API の呼び出しを持つ |
| `style.css` | 見た目のスタイル |

## 読み込みの順序

`index.html` は次の 2 つのスクリプトを `defer` 付きで読み込みます。

1. `app.js`（自前のスクリプト）
2. Alpine.js（jsDelivr の CDN、`alpinejs@3.13.10`）

`app.js` は `alpine:init` イベントのリスナを登録します。Alpine の起動より前にリスナを登録しておくことで、`Alpine.data('todoApp', ...)` が確実に使えるようにしています。

## 状態（state）と操作

`app.js` の `todoApp` コンポーネントが持つ主な状態は次のとおりです。

| 名前 | 内容 |
| --- | --- |
| `todos` | 画面に表示する Todo の配列（サーバーから取得した値） |
| `filter` | `'all'` `'active'` `'completed'` のいずれか |
| `newTitle` | 入力欄の文字列 |
| `error` | 表示するエラー文（`null` なら非表示） |

主な操作メソッドは次のとおりです。

| メソッド | 呼び出す API | 完了後の処理 |
| --- | --- | --- |
| `reload()` | `GET /api/v1/todos`（`filter` に応じて `?completed=...` を付与） | `todos` を差し替える |
| `create()` | `POST /api/v1/todos`（`title` のみ送信） | 入力欄を空にして `reload()` |
| `toggle(t)` | `PATCH /api/v1/todos/{id}`（`completed` を反転） | `reload()` |
| `remove(id)` | `DELETE /api/v1/todos/{id}` | `reload()` |
| `clearCompleted()` | `DELETE /api/v1/todos?completed=true` | `reload()` |

作成時は前後の空白を `trim()` で取り除き、空なら送信しません。

## 画面とデータの結び付き

`index.html` の要素は Alpine の属性で状態と結び付いています。

- 入力欄は `x-model="newTitle"` で双方向に結び付き、フォーム送信は `@submit.prevent="create"` で処理します。
- フィルタのタブは `@click` で `filter` を書き換えてから `reload()` を呼びます。現在のタブは `aria-current` で示します。
- 一覧は `<template x-for="t in todos" :key="t.id">` で描画します。
- 完了チェックは `@change="toggle(t)"`、削除ボタンは `@click="remove(t.id)"` です。
- フッターの未完了件数は `todos.filter(x => !x.completed).length` で計算しています。件数もサーバー側ではなく画面側で数えます。

## エラー表示

API が失敗（`res.ok` が false）すると `handleError` が呼ばれます。応答の JSON（`ProblemDetail`）を読み、次の順で表示文を決めます。

1. `errors` 配列があれば、`フィールド名: メッセージ` を ` / ` で連結する（バリデーション違反のとき）。
2. なければ `detail` を使う（404 の `Todo not found: ...` など）。
3. どちらもなければ `title (status)` を使う。

JSON として読めない場合は `ステータスコード ステータス文言` を表示します。

## 仕組みの流れ

```
ユーザー操作（クリック・入力）
  → Alpine のメソッド（例: toggle）
  → fetch() で /api/v1/todos を呼ぶ
  → 成功なら reload() で一覧を再取得して描画し直す
  → 失敗なら handleError() で error に文字列を入れて表示
```

一覧を毎回サーバーから取り直す方式のため、状態の食い違いが起きにくい代わりに通信は増えます。学習用に単純さを優先した設計です。

## 関連ページ

- [REST API](backend-api.md)
- [アーキテクチャ](architecture.md)
