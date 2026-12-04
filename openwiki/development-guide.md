---
type: "リファレンス"
title: "開発ガイド"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-e560413277439079b0684419
    resource: repo://.github/workflows/ci.yaml
  - id: openwiki-source-18fdeaac7d12c7b7f20e3a74
    resource: repo://build.gradle
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# 開発ガイド

このページは、開発を始めるときに必要な操作（ビルド・起動・CI・開発環境）と、コードや Git を書くときの約束事をまとめます。詳細な規約の本文は `doc/coding-standards.md` と `doc/git.md` が正本です。

## ビルドと起動

Gradle ラッパー（`gradlew`）を使います。Java 25 が必要です（`build.gradle` の toolchain で指定）。

```bash
./gradlew bootRun   # 起動（http://localhost:8080）
./gradlew build     # コンパイル・テスト・JAR 生成
./gradlew test      # テストのみ
```

ビルドには次のプラグインが入っています。

- `org.springframework.boot`（Spring Boot 4.1.0）
- `io.spring.dependency-management`
- `com.diffplug.spotless`（Google Java Format 1.35.0 による整形）

整形の確認・適用は Spotless のタスクで行います（`./gradlew spotlessCheck` / `./gradlew spotlessApply`）。

## CI（GitHub Actions）

`.github/workflows/ci.yaml` が次の条件で動きます。

- `main` への push
- `main` 宛ての Pull Request

ジョブの内容は次のとおりです。

1. JDK 25（Temurin）をセットアップする。
2. `gradlew` に実行権限を付ける。
3. `./gradlew build` を実行する（コンパイル・テスト・JAR 生成をまとめて検証）。
4. テストレポート（`build/reports/tests/test`）をアーティファクトとして保存する。失敗時も `if: always()` で保存されます。

## 開発コンテナ（devcontainer）

`.devcontainer/` に VS Code / Dev Containers 用の設定があります。

- ベースは `Dockerfile` で、ワークスペースは `/workspace` にバインドマウントされます。
- ポート `8080` が転送されます。
- 作成後に `./gradlew --no-daemon dependencies` が実行され、依存関係を取得します。
- Gradle のキャッシュは名前付きボリュームに置かれます。
- フォーマッタは Google Java Format（GoogleStyle）、保存時整形が有効です。

## コーディング規約（要点）

`doc/coding-standards.md` の要点は次のとおりです。

- **DTO は `record`** を使い、入力検証はコンポーネントに Jakarta Bean Validation を付ける。Controller は `@Valid` を付けるだけ。
- **Entity は可変 POJO** で、Lombok の `@Getter` `@Setter` のみを使う。`@Data` は使わない。
- **ローカル変数は `var`** で型推論する。
- **複数行 SQL はテキストブロック** で書く。
- **`LocalDateTime.now()` を直接呼ばず**、`Clock` を DI して `LocalDateTime.now(clock)` を使う。
- **`Optional<T>` は戻り値専用**（引数やフィールドには使わない）。
- **MyBatis の列名変換は設定に任せる**（`@Results` は書かない）。
- **Javadoc は Markdown 形式の `///`** で書く（`/** ... */` の HTML 形式は使わない）。

命名は次のとおりです。

| 対象 | 例 |
| --- | --- |
| リクエスト DTO | `TodoCreateRequest`、`TodoUpdateRequest` |
| レスポンス DTO | `TodoResponse` |
| 例外 | `TodoNotFoundException` |
| テーブル | `todos`（複数形・スネークケース） |

## Git の運用（要点）

`doc/git.md` の要点は次のとおりです。

- **GitHub Flow** を採用する。`main` に直接 push せず、ブランチを切って PR で取り込む。
- ブランチ名は `<type>/<kebab-case-description>`（例: `feature/add-todo-filter`）。type は `feature` `fix` `docs` `refactor` `test`。
- **1 コミット = 1 つの論理的変更** にする（`git bisect` で原因を追いやすくするため）。
- コミットメッセージは **Conventional Commits** に従い、subject は英語の命令形で書く（例: `fix: return 404 when todo not found`）。

## 関連ページ

- [クイックスタート](quickstart.md)
- [テスト](testing.md)
- [アーキテクチャ](architecture.md)
