---
type: "リファレンス"
title: "テスト"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-3b029c4bc53e2ce27c5c5452
    resource: repo://src/test/java/io/github/futomaru/todoapp/TodoappApplicationTests.java
  - id: openwiki-source-96b9468c207e0c94df548581
    resource: repo://src/test/resources/application-test.properties
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# テスト

テストは層ごとに分けて書かれています。Mapper は H2 を使った DB 統合テスト、Service は Mockito による単体テスト、Controller は Mockito と `RestTestClient` による Web 層テスト、アプリ全体は `@SpringBootTest` による結合テストです。方針の理由は `doc/design.md` §11、サンプルと運用ルールは `doc/testing-guide.md` を参照してください。

## テストの全体像

| 対象 | テストクラス | 使う仕組み | 確かめていること |
| --- | --- | --- | --- |
| Mapper | `mapper/TodoMapperTest` | `@MybatisTest`（組み込み H2） | SQL が H2 上で正しく動くこと |
| Service | `service/TodoServiceTest` | JUnit 5 + Mockito（`@Mock`） | ビジネスロジック、例外、`Clock` による時刻設定 |
| Controller | `controller/TodoControllerTest` | `RestTestClient` + Mockito + `GlobalExceptionHandler` | HTTP のマッピング、ステータス、`Location`、`ProblemDetail` |
| アプリ全体 | `TodoappApplicationTests` | `@SpringBootTest(RANDOM_PORT)` + `@ActiveProfiles("test")` | コンテキストの起動と、API の一連の流れ |

## 結合テストの設定

`src/test/resources/application-test.properties` は `test` プロファイルでだけ読み込まれます。

- DB を `jdbc:h2:mem:tododb-it;DB_CLOSE_DELAY=-1` に切り替える。本番の `data/tododb` を汚さないためです。
- `DB_CLOSE_DELAY=-1` により、接続が一時的に閉じられてもデータが消えません。
- `schema.sql` は本番と同じものを読み込みます（`CREATE TABLE IF NOT EXISTS` なので冪等）。
- H2 コンソールは無効にします。

`TodoappApplicationTests` は、コンテキストが起動することを確かめる `ContextLoad` と、`ハッピーパスシナリオ` の 2 グループを持ちます。ハッピーパスは実サーバーに対して API を呼び出します。

> **注意**: `doc/testing-guide.md` の「現状」の記述には「ハッピーパスはまだ追加していない」とあります。しかし、現在のリポジトリの `TodoappApplicationTests` にはハッピーパスのテストが含まれています。ドキュメントの記述が実装に追いついていない状態です。

## テストの書き方の方針

- **`@Nested` クラス**で振る舞いのまとまりごとにグループ分けします（例: `class create`、`class findById`）。
- **テストメソッド名は日本語**で、振る舞いを文章で書きます。
- **`Clock` は `Clock.fixed(...)` で固定**して、`LocalDateTime.now(clock)` の結果を検証できるようにします。
- **異常系では副作用がないこと**も確かめます（例: `verify(mapper, never()).insert(any())`）。
- AAA（準備・実行・検証）の区切りは空行で示します。装飾コメントは必須ではありません。

## 各テストの例（要点）

### Mapper

`@MybatisTest` は組み込み H2 を用意し、各テストをトランザクションの中で実行して終わるとロールバックします。`insert` のテストでは、登録後に ID が採番され Entity に入ることを確かめます。

### Service

`Clock` をテスト用の固定時刻で注入し、`ArgumentCaptor` で Mapper に渡された `Todo` の `createdAt` / `updatedAt` を検証します。存在しない ID を指定したときに `TodoNotFoundException` が投げられることも確かめます。

### Controller

`RestTestClient.bindToController(new TodoController(service))` で Controller を単独で組み立て、`setControllerAdvice(new GlobalExceptionHandler())` で例外変換も組み込みます。これにより、Controller と例外ハンドラが協調した応答を確かめられます。

- 正常な作成で `201` と `Location` ヘッダが返ること。
- `title` が空文字のとき `400` で、`ProblemDetail` の `detail` が `Validation failed`、`errors` に `title` のエラーが含まれること。

> **Text Blocks の注意**: リクエストボディを `"""..."""` で書くときは、開始の `"""` の直後に改行が必要です。1 行で書くとコンパイルエラーになります。

## ファイルの配置

```
src/test/java/io/github/futomaru/todoapp/
├── TodoappApplicationTests.java            ← @SpringBootTest（結合）
├── controller/TodoControllerTest.java      ← RestTestClient + Mockito
├── service/TodoServiceTest.java            ← JUnit 5 + Mockito
└── mapper/TodoMapperTest.java              ← @MybatisTest

src/test/resources/application-test.properties
```

## 実行方法

```bash
./gradlew test                                  # 全テスト
./gradlew test --tests "*.TodoServiceTest"      # 特定クラスのみ
```

テストレポートは `build/reports/tests/test` に出力されます。CI でも `./gradlew build` の中でテストが実行されます（[開発ガイド](development-guide.md) を参照）。

## 関連ページ

- [開発ガイド](development-guide.md)
- [REST API](backend-api.md)
- [データモデルと永続化](data-model.md)
