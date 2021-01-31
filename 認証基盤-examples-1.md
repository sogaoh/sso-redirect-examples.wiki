## AWS Cognito User Pool 版

Cognito User Pool に登録されているユーザーを認証する実装例に関する情報です


### 環境情報

#### application
- PHP 8         (on Debian buster)
- Laravel 8     (on Debian buster)
- Node.js 14.15 (on Alpine Linux)
- NGINX 1.18    (on Alpine Linux)
- Redis 6.0     (on Alpine Linux) 
- MySQL 8.0     (on Debian buster)

#### infrastructure
- Terraform 0.13.5 〜
  - provider registry.terraform.io/hashicorp/aws v3.22.0 〜
- tflint 0.23.0 〜
  - ruleset.aws (0.1.1-bundled) [^1]
- ecspresso v1.3.2


### アプリケーションの起動に必要な設定項目

applications/run/.env.local

```.env

APP_NAME_C=Laravel
APP_ENV_C=local
APP_KEY_C=          # php artisan key:generate で生成されるキー
APP_DEBUG_C=true
APP_URL_C=http://localhost:3070

AWS_COGNITO_DOMAIN_PREFIX_C=  # アプリクライアント名
AWS_COGNITO_REGION_C=         # リージョンコード (ap-northeast-1 を想定)
AWS_COGNITO_CLIENT_ID_C=      # アプリクライアントID 
AWS_COGNITO_CLIENT_SECRET_C=  # アプリクライアントシークレット
AWS_COGNITO_USER_POOL_ID_C=   # Cognito User Pool ID 

#DB_EXPOSE_PORT_C=            # ローカルから MySQL DB に接続するポートを変える場合に設定してください
DB_HOST_C=db                  # DBホスト名 （docker-composeで起動する場合、service名）
DB_NAME_C=sso-example_local   # データベース名
DB_USER_C=dbuser              # DB接続ユーザー
DB_PASS_C=secret              # DB接続辞のパスワード
DB_ROOT_PASS_C=top_secret     # MySQL DB の root パスワード
REDIS_HOST_C=redis            # Redisホスト名 （docker-composeで起動する場合、service名）
```

    
### Cognito User Pool の設定項目

#### IaC 

infrastructures/aws-cognito/terraform.tfvars

```tfvars

region = "ap-northeast-1"

aws_access_key = "<YOUR_ACCESS_KEY>"
aws_secret_key = "<YOUR_SECRET_KEY>"

user_pool_name        = "<YOUR_USER_POOL_NAME>"
user_pool_client_name = "<YOUR_USER_POOL_CLIENT_NAME>"
user_pool_domain_name = "<YOUR_USER_POOL_DOMAIN_NAME>"   # 'cognito' を含めるとエラーになる

callback_urls = [
  "http://localhost:3070/sso/cognito/callback",  # example
]
logout_urls = [
  "http://localhost:3070/sso/cognito/logout",    # example
]

```


#### Manually

1. ユーザープールを作成する
    - **プール名**
    - どのように確認するか 
        - **デフォルトを確認する**
1. 全般設定 : プールID（=Cognito User Pool ID）は「全般設定」で確認できる
    - 属性
        - `(推奨) ユーザー名入力で大文字と小文字を区別しないことを有効にする` :  [チェックON]
    - ポリシー
        - (適宜)
    - アプリクライアント
        - **アプリクライアント名**
            - アプリクライアントID が設定される
            - アプリクライアントのシークレットはクライアントシークレットを作成がチェックONのとき設定される
        - [デフォルトのまま]トークンの有効期限 
        - [デフォルトのまま] アクセストークンの有効期限 
        - [デフォルトのまま] IDトークンの有効期限 
        - クライアントシークレットを作成 : [チェックON]
        - 認証フローの設定
            - ユーザー名パスワードベースの認証を有効にする (ALLOW_USER_PASSWORD_AUTH) : [チェックON]
            - 更新トークンベースの認証を有効にする (ALLOW_REFRESH_TOKEN_AUTH) : [チェックON]
        - セキュリティ設定
            - ユーザー存在エラーを防ぐ
                - 有効
1. アプリの統合
    - アプリクライアントの設定
        - 有効なIDプロバイダ
            - Cognito User Pool : [チェックON]
        - サインインとサインアウトのURL -> 複数指定可能なのでカンマ区切りで全環境分設定するのが良さそう
            - **コールバックURL** : http://localhost:3070/sso/cognito/callback
            - **サインアウトURL** : http://localhost:3070/sso/cognito/logout
        - OAuth 2.0
            - **許可されている OAuth フロー**
                - `Authorization code grant` と`Implicit grant` にチェックON
            - **許可されている OAuth スコープ**
                - (全部にチェックON した)
            - (ホストされたUI) : ドメイン名を設定してあると起動できる。ただし、state がつかない。デモ用？
    - ドメイン名
        - Amazon Cognito ドメイン
            - **ドメインのプレフィックス** : 適宜設定。長めにしておいた方が良さそう。 [^2]
1. フェデレーション
    - (変更点なし)    

    
### 利用方法

```
0. Cognito User Pool で必要項目を設定
  0.1. IaC(Terraform) で設定する場合
    0.1.0. infrastructures/aws/cognito/terraform.tfvars の全項目を設定
    0.1.1. terraform init
    0.1.2. terraform plan
    0.1.3. tflint    # --deep は v0.23.0 で Remove 
    0.1.4. terraform apply 
1. applications/run/.env.local の全項目を設定
2. cd /path/to/applications/run
3. make local  # local用 .env をコピーしてローカル環境を起動
4. make cln    # Laravel コンテナに入る
  4.1. make vendor  # composer install など
  4.2. make clr     # キャッシュ類のクリア
  4.3. make migrate # DB初期化
  4.4. exit 
5. make web    # フロントエンド コンテナに入る
  5.1. npm i        # ライブラリインストール（１回でOK）
  5.2. npm run dev  # jsビルド 
  5.3. exit 
6. open localhost:3070 

そのほか、Makefile にいくつか便利コマンドを用意してます。
キャッシュのクリアなどで利用できると思います。
```


#### コンテナイメージ整備方法
AWS ECS 等で利用可能となる想定のコンテナイメージ作成を簡素化してあります。

```
1. applications/.env.local の全項目を設定
2. cd /path/to/applications
3. make build  # auth-client/nginx-proxy, auth-client/laravel-app コンテナが build されます
   - `make build BLDARG_NODEV_OPT=--build-arg=NO_DEV_OPT=` とすることで、image でありながら test 可能なコンテナを build もできます
   - その場合、 次に make up -> make cln -> (コンテナ内で) make test 
4. make run-web / make run-cln でイメージの中身を確認できます

コンテナレジストリに PUSH して利用する等、適宜後続作業を行ってください
```


## 関連情報

- [ユーザープールの開始方法 - Amazon Cognito](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/getting-started-with-cognito-user-pools.html)    
- [AWSリージョンコード一覧](https://docs.aws.amazon.com/ja_jp/general/latest/gr/rande.html#regional-endpoints)
- Cognito User Pool Auth API [^3]
    - [ログイン](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/login-endpoint.html)
    - [トークン取得](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/token-endpoint.html)
    - [USERINFO](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/userinfo-endpoint.html)
    - [ログアウト](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/logout-endpoint.html)
- Terraform Registry > Providers - hashicorp - aws
    - [Resource: aws_cognito_user_pool](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_pool)
    - [Resource: aws_cognito_user_pool_client](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_pool_client)
    - [Resource: aws_cognito_user_pool_domain](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_pool_domain)
    - [Resource: aws_ecr_repository](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository)
    - [Resource: aws_ecr_lifecycle_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_lifecycle_policy)


[^1]: [tflint v0.23.0](https://github.com/terraform-linters/tflint/releases/tag/v0.23.0) にて `--deep` オプションは削除されたので `.tflint.hcl` で対応。  
[^2]: サインイン・サインアウト時にURLがアドレスバーに出るので。  
[^3]: 必須項目の記述が足りていないと思われます。特にログアウト。applications/auth-client/app/Libs/Sso/CognitoAuthRequest.php#buildLogoutRequestで設定されている項目が必要です。
