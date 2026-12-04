---
type: "リファレンス"
title: "REST API"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-0cbd38cb9bc7c14f3de03e35
    resource: repo://src/main/java/io/github/futomaru/todoapp/controller/TodoController.java
  - id: openwiki-source-014e96a5606e54786dac086f
    resource: repo://src/main/java/io/github/futomaru/todoapp/exception/GlobalExceptionHandler.java
  - id: openwiki-source-c59fc851701ed367f2fd955b
    resource: repo://src/main/java/io/github/futomaru/todoapp/service/TodoService.java
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# REST API

Todo リソースの REST API は `TodoController` が提供します。ベースパスは `/api/v1/todos` です。詳細な仕様（スキーマや例）は `doc/api.yaml` が正本です。このページは実装側から見たエンドポイントの対応関係をまとめます。

## エンドポイント一覧

| メソッド | パス | 処理 | 成功時のステータス |
| --- | --- | --- | --- |
| GET | `/api/v1/todos` | 一覧取得。`?completed=true` / `false` で絞り込み可能 | 200 |
| GET | `/api/v1/todos/{id}` | 1 件取得 | 200 |
| POST | `/api/v1/todos` | 作成 | 201（`Location` ヘッダ付き） |
| PATCH | `/api/v1/todos/{id}` | 部分更新（送られたフィールドだけ更新） | 200 |
| DELETE | `/api/v1/todos/{id}` | 1 件削除 | 204 |
| DELETE | `/api/v1/todos?completed=true` | 完了済みをまとめて削除 | 204 |

`completed` クエリを省略すると全件を返します（`TodoService.findAll` で `null` の場合に全件取得へ分岐）。

## リクエストの DTO

作成（`TodoCreateRequest`）

| フィールド | 型 | 制約 |
| --- | --- | --- |
| `title` | String | 必須（`@NotBlank`）、最大 255 文字 |
| `description` | String | 任意、最大 1000 文字 |

更新（`TodoUpdateRequest`）

| フィールド | 型 | 制約 |
| --- | --- | --- |
| `title` | String | 省略可、指定する場合は 1〜255 文字 |
| `description` | String | 省略可、最大 1000 文字 |
| `completed` | Boolean | 省略可 |

更新では `null`（省略）のフィールドは変更されません。`TodoService.update` が各項目を `null` チェックしてから上書きしています。

## レスポンスの DTO

`TodoResponse` は次の項目を持つ不変 record です。

```json
{
  "id": 1,
  "title": "牛乳を買う",
  "description": null,
  "completed": false,
  "createdAt": "2026-12-05T10:00:00",
  "updatedAt": "2026-12-05T10:00:00"
}
```

`TodoResponse.from(Todo)` で Entity から変換されます。Entity をそのまま返さない理由は [アーキテクチャ](architecture.md) と `doc/design.md` を参照してください。

## エラー応答

エラーはすべて `ProblemDetail`（RFC 7807）で返り、`Content-Type` は `application/problem+json` です。

| 状況 | 発生源 | ステータス |
| --- | --- | --- |
| 存在しない ID を指定 | `TodoNotFoundException` → `GlobalExceptionHandler.handleTodoNotFoundException` | 404 |
| リクエストボディのバリデーション違反（`@Valid`） | Spring 標準の `ResponseEntityExceptionHandler` | 400 |
| 必須クエリパラメータの欠落など | Spring 標準の `ResponseEntityExceptionHandler` | 400 |

`GlobalExceptionHandler` は `ResponseEntityExceptionHandler` を継承しており、アプリ固有の例外（404）だけを自分で定義し、それ以外の Spring 標準例外は親クラスの処理に任せています。

フロントエンドの `app.js` は、この `ProblemDetail` の `errors`（フィールド単位のエラー）または `detail` を読み取り、画面にエラー文を表示します。

## 動作確認の例

```bash
# 作成
curl -i -X POST http://localhost:8080/api/v1/todos \
  -H 'Content-Type: application/json' \
  -d '{"title":"牛乳を買う"}'

# 完了にする
curl -X PATCH http://localhost:8080/api/v1/todos/1 \
  -H 'Content-Type: application/json' \
  -d '{"completed":true}'

# 完了済みを一括削除
curl -i -X DELETE 'http://localhost:8080/api/v1/todos?completed=true'
```

## 関連ページ

- [アーキテクチャ](architecture.md)
- [データモデルと永続化](data-model.md)
- [フロントエンド](frontend.md)
- [テスト](testing.md)
