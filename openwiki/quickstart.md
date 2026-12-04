---
type: "リファレンス"
title: "クイックスタート"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T23:10:49.808Z
sources:
  - id: openwiki-source-18fdeaac7d12c7b7f20e3a74
    resource: repo://build.gradle
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-0cbd38cb9bc7c14f3de03e35
    resource: repo://src/main/java/io/github/futomaru/todoapp/controller/TodoController.java
  - id: openwiki-source-ece093ad10b91f3da0b7e34f
    resource: repo://src/main/resources/application.properties
generated: { by: "claude-code", at: "2026-12-04T23:10:49.808Z" }
---

# クイックスタート

このリポジトリは、Java・Spring Boot・MyBatis・H2 を学ぶための **Todo アプリ（MVP）** です。追加・編集・完了切替・削除・完了フィルタ・完了済みの一括削除という、TodoMVC 相当の基本機能を REST API とブラウザの画面の両方で提供します。

## まず動かす

必要なもの: **JDK 25**（Gradle の toolchain で指定）

```bash
./gradlew bootRun
```

起動後に <http://localhost:8080> を開くと、Alpine.js で作られた画面が表示されます。API は `http://localhost:8080/api/v1/todos` で呼び出せます。

| 用途 | コマンド |
| --- | --- |
| 起動 | `./gradlew bootRun` |
| ビルド（テスト含む） | `./gradlew build` |
| テストのみ | `./gradlew test` |

DB はファイル（`./data/tododb`）に保存されるため、アプリを再起動してもデータは残ります。H2 のデータを直接見たいときは <http://localhost:8080/h2-console> を使えます。

## 技術の全体像

| 項目 | 採用技術 |
| --- | --- |
| 言語 | Java 25 |
| フレームワーク | Spring Boot 4.1.0（`build.gradle` 時点） |
| Web | Spring MVC（REST API） |
| DB アクセス | MyBatis（SQL をアノテーションで記述） |
| DB | H2（ファイルモード） |
| フロントエンド | HTML / CSS / Alpine.js（ビルド不要の SPA） |
| テスト | JUnit 5 / Mockito / `@MybatisTest` / `RestTestClient` |

> 補足: `README.md` の技術スタック表には Spring Boot 4.0.x と書かれていますが、現在の `build.gradle` は 4.1.0 を使っています。このページは `build.gradle` の記述を基準にしています。

## 読む順番

目的に応じて、次のページから読み進めてください。

1. [アーキテクチャ](architecture.md): 層の構成（Controller → Service → Mapper → H2）と、1 件の作成処理の流れ。
2. [REST API](backend-api.md): エンドポイント、リクエスト・レスポンスの形、エラー応答（ProblemDetail）。
3. [データモデルと永続化](data-model.md): `todos` テーブル、Entity、Mapper の SQL。
4. [フロントエンド](frontend.md): 画面と `app.js` の状態管理、API 呼び出し。
5. [テスト](testing.md): 層ごとのテストと実行方法。
6. [開発ガイド](development-guide.md): CI、devcontainer、コーディング規約、Git 運用。

設計の「なぜ」（判断の理由）は `doc/design.md` にまとまっています。このウィキは「何がどこにあるか」を把握するための案内です。

## ディレクトリの見取り図

```
src/main/java/io/github/futomaru/todoapp/
├── controller/   REST エンドポイント
├── service/      ビジネスロジック・トランザクション境界
├── mapper/       MyBatis の SQL
├── entity/       DB 行に対応する Todo
├── dto/          API の入出力（record）
└── exception/    独自例外と ProblemDetail への変換
src/main/resources/
├── application.properties   DB・MyBatis・Virtual Threads の設定
├── schema.sql               テーブル定義
└── static/                  フロントエンド
doc/                         設計・仕様・規約のドキュメント
```

## 既存ドキュメントの索引

| ファイル | 内容 |
| --- | --- |
| `doc/architecture.md` | 全体構成（What） |
| `doc/design.md` | 設計判断の理由（Why） |
| `doc/api.yaml` | OpenAPI 3.0 の API 仕様（正本） |
| `doc/coding-standards.md` | コーディング規約 |
| `doc/testing-guide.md` | テスト方針とサンプル |
| `doc/git.md` | Git 運用ルール |
