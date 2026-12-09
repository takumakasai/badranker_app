# badranker_app

バドミントン ランキング管理アプリ（API: Ruby on Rails / Web: Nuxt.js / DB: PostgreSQL）

## 構成

- `api/` — Ruby on Rails（APIサーバー）
- `web/` — Nuxt.js（フロントエンド）
- `db` — PostgreSQL（Docker内のみ、ホスト側に別途インストール不要）

## 前提

- Docker（Colima使用時は事前に `colima start` でDockerデーモンを起動しておく）

## 起動方法

1. プロジェクトルートに移動

   ```sh
   cd /Users/takuma/Documents/Projects/badranker_app
   ```

2. （Colima利用時）Dockerデーモンを起動

   ```sh
   colima start
   ```

3. コンテナをビルドして起動

   ```sh
   docker compose up --build
   ```

4. 初回起動時のみ、別ターミナルでDBを作成・マイグレーション・初期データ投入

   ```sh
   docker compose exec api bundle exec rails db:create db:migrate db:seed
   ```

   - `db:seed`（`api/db/seeds.rb`）で初期ユーザー（ログイン用ID: `1111`〜`6666`）とクエストが作成される。
   - これを実行しないとユーザーが0件のため、ログイン画面で「ログインに失敗しました。ID、またはパスワードが違います。」となる。
   - 誤って複数回実行すると同じユーザーが重複して作成される（一意制約なし）。重複した場合は以下でリセットする。

     ```sh
     docker compose exec api bundle exec rails runner "User.delete_all; Quest.delete_all"
     docker compose exec api bundle exec rails db:seed
     ```

5. 起動確認

   - Web（Nuxt.js）: http://localhost:3101
   - API（Rails）: http://localhost:3100

## 停止方法

```sh
docker compose down
```

## デバッグ用構成

`docker-compose_debug.yml` を使う場合は以下のように `-f` オプションを指定する。

```sh
docker compose -f docker-compose_debug.yml up --build
```

### 通常構成（`docker-compose.yml`）とデバッグ構成（`docker-compose_debug.yml`）の違い

| 項目 | 通常構成 | デバッグ構成 |
| --- | --- | --- |
| apiコンテナ起動時の挙動 | `command` でRailsサーバーを自動起動 | `command` がコメントアウトされており、サーバーは自動起動しない |
| webコンテナ起動時の挙動 | `command` で `npm run dev` を自動起動 | `command` がコメントアウトされており、自動起動しない |
| webの環境変数 | `env_file` で `web/env`（`API_BASE_URL`）を読み込む | `env_file` の指定なし |

デバッグ構成はコンテナを起動したまま（サーバーは立ち上げない）にしておき、`docker compose -f docker-compose_debug.yml exec api bash` のようにコンテナへ入って、Railsのデバッガ（`byebug`/`debug`）やブレークポイントを使いながら手動でサーバーを起動したい場合などに使う。

## よくあるエラー

- `unable to get image ... docker.sock: ... no such file or directory`
  → Dockerデーモン（Colima）が起動していない。`colima start` を実行してから再度 `docker compose up --build` を行う。
