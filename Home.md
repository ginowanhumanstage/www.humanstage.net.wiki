[宜野湾 HUMAN STAGE](https://www.humanstage.net/) のフロントリポジトリ。

## 設計

- Getsby で生成
- headless cms として WordPress を使用
  - 以下の条件で再ビルドが実行される
    - master ブランチが更新された際
    - Post、Page に更新があった際
      - WordPress の JAMstack Deployments プラグインが Webhook を走らせ実行
    - 毎日午前 3 時～ 4 時の間
      - GoogleAppScript にトリガーを設定し Webhook を走らせ実行

## 開発時に指定が必要な環境変数

- WP_BASE_URL (WordPress の URL)

## 開発のルール

- ブランチ戦略は [Github flow](https://guides.github.com/introduction/flow/) へ沿う
  * が、現状テストが充実しているとは言いがたいので、develop ブランチを用意する
    - master ブランチ = 本番環境
    - develop ブランチ = 開発環境
  * 将来的には完全に Github flow にしたい