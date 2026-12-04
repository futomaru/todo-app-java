---
type: "リファレンス"
title: "データモデルと永続化"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-4033061efd0343a991bdbd86
    resource: repo://src/main/java/io/github/futomaru/todoapp/mapper/TodoMapper.java
  - id: openwiki-source-c59fc851701ed367f2fd955b
    resource: repo://src/main/java/io/github/futomaru/todoapp/service/TodoService.java
  - id: openwiki-source-2995ce030e79da17d6712043
    resource: repo://src/main/resources/schema.sql
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# データモデルと永続化

Todo の保存には **H2（ファイルモード）** を使い、SQL は **MyBatis のアノテーション方式**（`TodoMapper` の `@Select` などに直接記述）で書いています。テーブル定義は `schema.sql` にあります。

## テーブル定義（`schema.sql`）

```sql
CREATE TABLE IF NOT EXISTS todos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description VARCHAR(1000),
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

| 列 | 型 | 制約 | 補足 |
| --- | --- | --- | --- |
| `id` | BIGINT | 主キー、AUTO_INCREMENT | 挿入時に DB が採番する |
| `title` | VARCHAR(255) | NOT NULL | |
| `description` | VARCHAR(1000) | NULL 可 | |
| `completed` | BOOLEAN | NOT NULL, 既定値 FALSE | |
| `created_at` | TIMESTAMP | NOT NULL | 値は Service 層が設定する |
| `updated_at` | TIMESTAMP | NOT NULL | 値は Service 層が設定する |

`created_at` と `updated_at` の既定値を DB に持たせず、Service 層で `Clock` から取得した現在時刻を入れています。テストで時刻を固定しやすくするためです。`CREATE TABLE IF NOT EXISTS` なので、起動のたびに実行しても既存のテーブルは壊れません。

## Entity（`Todo`）

`Todo` は DB の 1 行に対応する **可変 POJO** で、Lombok の `@Getter` `@Setter` `@NoArgsConstructor` を付けています。

```java
public class Todo {
  private Long id;
  private String title;
  private String description;
  private boolean completed;
  private LocalDateTime createdAt;
  private LocalDateTime updatedAt;
}
```

MyBatis が列を値へ詰めるため、引数なしのコンストラクタとセッターが必要です。API には直接返さず、`TodoResponse`（不変 record）に変換してから返します。

## Mapper（`TodoMapper`）の SQL

| メソッド | SQL の要点 |
| --- | --- |
| `findAll()` | `SELECT * FROM todos ORDER BY id` |
| `findByCompleted(boolean)` | `WHERE completed = #{completed}` を付けて `ORDER BY id` |
| `findById(Long)` | `WHERE id = #{id}`、戻り値は `Optional<Todo>` |
| `insert(Todo)` | `INSERT`。`@Options(useGeneratedKeys = true, keyProperty = "id")` で採番された ID を Entity に書き戻す |
| `update(Todo)` | `title` / `description` / `completed` / `updated_at` を `WHERE id` で更新 |
| `deleteById(Long)` | `DELETE ... WHERE id = #{id}` |
| `deleteCompleted()` | `DELETE FROM todos WHERE completed = TRUE` |

Mapper は SQL の実行だけを担当し、Java 側で条件分岐や加工はしません。`completed` の絞り込みや `null` の判定は Service 層で行います。

## 列名とフィールド名の対応

`application.properties` の `mybatis.configuration.map-underscore-to-camel-case=true` により、`created_at` 列は `createdAt` フィールドに自動対応します。SQL では `#{createdAt}` のように Java 側の名前でパラメータを書きます。

## DB の場所と起動時の動き

- 接続先は `jdbc:h2:file:./data/tododb` です。アプリを起動したカレントディレクトリの `data/` 配下にファイルが作られます。
- `spring.sql.init.mode=always` により、起動のたびに `schema.sql` が実行されます。
- H2 コンソールは `http://localhost:8080/h2-console` で開けます（開発用、`spring.h2.console.enabled=true`）。
- テストでは `application-test.properties` によりインメモリ DB（`jdbc:h2:mem:tododb-it;DB_CLOSE_DELAY=-1`）に切り替わり、本番の `data/` を汚しません。

## 注意点

- `description` の最大長は DB 側（1000 文字）と DTO 側（`@Size(max = 1000)`）で同じ値に揃えてあります。片方だけ変えると、バリデーションを通ったのに DB で失敗する原因になります。
- `title` の最大長も同様に 255 文字で揃えています。

## 関連ページ

- [REST API](backend-api.md)
- [アーキテクチャ](architecture.md)
- [テスト](testing.md)
