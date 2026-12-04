---
type: "リファレンス"
title: "アーキテクチャ"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-0cbd38cb9bc7c14f3de03e35
    resource: repo://src/main/java/io/github/futomaru/todoapp/controller/TodoController.java
  - id: openwiki-source-014e96a5606e54786dac086f
    resource: repo://src/main/java/io/github/futomaru/todoapp/exception/GlobalExceptionHandler.java
  - id: openwiki-source-4033061efd0343a991bdbd86
    resource: repo://src/main/java/io/github/futomaru/todoapp/mapper/TodoMapper.java
  - id: openwiki-source-c59fc851701ed367f2fd955b
    resource: repo://src/main/java/io/github/futomaru/todoapp/service/TodoService.java
  - id: openwiki-source-ece093ad10b91f3da0b7e34f
    resource: repo://src/main/resources/application.properties
  - id: openwiki-source-2995ce030e79da17d6712043
    resource: repo://src/main/resources/schema.sql
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# アーキテクチャ

このアプリは **Spring Boot + Spring MVC + MyBatis + H2（ファイルDB）** で作られた Todo の REST API と、それを呼び出す静的 SPA（Vanilla JS + Alpine.js）から成ります。レイヤーは次の一直線です。

```
ブラウザ (static/index.html + app.js [Alpine.js])
    │  fetch() → REST 呼び出し
    ▼
TodoController (REST) → TodoService (@Transactional) → TodoMapper (@Mapper) → H2 (file-based)
```

各層の役割は次のとおりです。

| レイヤー | クラス | 役割 | 持たせない責務 |
| --- | --- | --- | --- |
| Controller | `TodoController` | HTTP のマッピング、`@Valid` によるリクエスト検証の依頼、ステータスコードと `Location` ヘッダの組み立て | ビジネスロジック |
| Service | `TodoService` | ユースケースの実装、トランザクション境界、Entity と DTO の変換、例外のスロー | HTTP に関する処理 |
| Mapper | `TodoMapper` | SQL の実行（`@Select` / `@Insert` / `@Update` / `@Delete`） | Java 側での分岐や加工 |

## 1 件の Todo を作成するときの流れ

1. `POST /api/v1/todos` が届く。
2. `TodoCreateRequest`（`@NotBlank` の `title` など）が `@Valid` で検証される。失敗時は Spring 標準の例外となり、`ProblemDetail` で 400 系の応答になる。
3. `TodoController.createTodo` が `TodoService.create` を呼ぶ。
4. `TodoService.create` が `Clock` から現在時刻を取得し、`Todo` Entity に値を詰めて `TodoMapper.insert` を呼ぶ。
5. `insert` は採番された `id` を `Todo` に書き戻す（`@Options(useGeneratedKeys = true)`）。
6. Service は `TodoResponse.from(todo)` で DTO に変換して返す。
7. Controller が `201 Created` と `Location` ヘッダを付けて応答する。

## 存在しない ID の扱い

`TodoService` は `TodoMapper.findById` が空の場合に `TodoNotFoundException` を投げます。`GlobalExceptionHandler` がこれを捕捉し、404 の `ProblemDetail`（RFC 7807、`application/problem+json`）に変換します。

## ディレクトリ構成

```
io.github.futomaru.todoapp/
├── controller/       ← REST エンドポイント
├── service/          ← ビジネスロジック・@Transactional 境界
├── mapper/           ← MyBatis の @Mapper インターフェース
├── entity/           ← DB 行と対応する可変 POJO（Todo）
├── dto/              ← API の入出力（不変 record）
└── exception/        ← 独自例外と ProblemDetail への変換

src/main/resources/
├── application.properties  ← DataSource・MyBatis・Virtual Threads・H2 コンソールの設定
├── schema.sql              ← 起動時に実行される CREATE TABLE 文
└── static/                 ← フロントエンド（index.html / app.js / style.css）
```

## 設定の要点（application.properties）

- `spring.datasource.url=jdbc:h2:file:./data/tododb` … DB はファイルとして保存される。
- `spring.sql.init.mode=always` … 起動のたびに `schema.sql` を実行する。テーブル作成は `IF NOT EXISTS` なので冪等。
- `mybatis.configuration.map-underscore-to-camel-case=true` … `created_at` 列を `createdAt` フィールドへ対応させる。
- `spring.threads.virtual.enabled=true` … リクエスト処理を Virtual Threads で行う。
- `spring.h2.console.enabled=true` … 開発用の H2 コンソール（`/h2-console`）。本番では無効にする前提。

テスト用には `src/test/resources/application-test.properties` があり、インメモリ H2（`jdbc:h2:mem:tododb-it`）に切り替えて本番の DB ファイルを汚さないようにしています。

## 技術スタック

| 項目 | 採用技術 |
| --- | --- |
| 言語 | Java 25（Gradle toolchain） |
| フレームワーク | Spring Boot 4.1.0 |
| Web 層 | Spring MVC |
| DB アクセス | MyBatis（`mybatis-spring-boot-starter` 4.0.0） |
| DB | H2（ファイルモード） |
| バリデーション | Jakarta Bean Validation |
| null 表現 | JSpecify（`@Nullable`） |
| ボイラープレート削減 | Lombok（Entity のみ） |
| フロントエンド | HTML / CSS / Alpine.js（CDN 読み込み） |
| テスト | JUnit 5 / Mockito / `@MybatisTest` など |
| ビルド | Gradle（Spotless による整形チェック付き） |

設計の理由（なぜこの層構成か、なぜ Entity と DTO を分けるか）は `doc/design.md` にまとまっています。このページは「何がどこにあるか」の把握を目的としています。

## 関連ページ

- [クイックスタート](quickstart.md)
- [REST API](backend-api.md)
- [データモデルと永続化](data-model.md)
- [フロントエンド](frontend.md)
- [テスト](testing.md)
- [開発ガイド](development-guide.md)
