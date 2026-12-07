# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E17Q52CHHYXGHW"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
REPORT RequestId: 03e50aaf-c27c-409d-b8a8-2407f6c57696 Duration: 2510.93 ms    Billed Duration: 2842 ms        Memory Size: 128 MB     Max Memory Used: 90 MB       Init Duration: 330.10 ms
```

- 気づき・疑問：
Terraformで設計を記載しておくことで、AWSの複数サービスの環境が簡単に実装できることがわかった。普段はコンソールからの操作が多いため、驚いた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：基礎では手順を進めることで、AWSの構成や料金を理解した。実装では、実際にBedrockを使ってモデルに変更を加える方法、その戻し方を確認した。TemperatureやmaxTokenはBedrock側で指定すると思っていたので、lambda側で指定する必要があることが勉強になった。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
| 動作 | ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間）時刻: 2026-12-07T03:58:16.438000+00:00, 使ったモデル: us.amazon.nova-lite-v1:0, トークン数: "inputTokens": 548, "outputTokens": 512, "totalTokens": 1060, "cacheReadInputTokenCount": 0, 実行時間: Duration: 2483.28 ms    Billed Duration: 2484 ms"cacheWriteInputTokenCount": 0, |
| 公開範囲 | 自分のメールアドレスのみ、 ログインしないとチャットボットの画面で質問ができない|
| 構成 | 以下に記入 |
  | 役割 | AWS のサービス | state上の名前 |
  |---|---|---|
  | ブラウザに画面を配信する（CDN） | Amazon CloudFront | aws_cloudfront_distribution.website |
  | CloudFrontからS3にアクセスする(OAC) | Amazon CloudFront | aws_cloudfront_origin_access_control.website |
  | 画面ファイルの保存 | Amazon S3 | aws_s3_bucket.website(画面ファイルの保存先), aws_s3_bucket_cors_configuration.website(クロスオリジン通信を認める設定。別ブラウザやPC・スマホからもアクセスできるようになる) , aws_s3_bucket_policy.website(バケットへのアクセス許可。この場合はCloudFront経由のアクセス許可), aws_s3_bucket_public_access_block.website(公開バケットポリシーをブロック), aws_s3_object.config_js(画面が接続先を知るための設定), aws_s3_object.frontend["assets/index-CcxwEGk7.css"](buildで作られたCSSファイル), aws_s3_object.frontend["assets/index-Y9S7VBKr.js"](buildで作られたJavaScriptファイル), aws_s3_object.index_html(アプリの入り口となるindex.htmlを保存) |
  | 利用者の認証 | Amazon Cognito |aws_cognito_user.allowed[0] aws_cognito_user_pool.chatbot aws_cognito_user_pool_client.chatbot |
  | API の入口 | Amazon API Gateway | aws_api_gateway_rest_api.chatbot(チャットアプリ用のAPIを作る), aws_api_gateway_authorizer.cognito(利用者のログイン・トークンを検証する) |
  | アプリの処理 | AWS Lambda（Python） | aws_lambda_function.chat(関数本体), aws_lambda_permission.api_gateway(APIがlambdaを呼び出す許可) |
  | 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | aws_iam_role_policy.chat_lambda_bedrock(lambdaがBedrockのモデル呼び出しを行うことを許可する権限) |
  | ログ。Lambdaが出力したログをCloudWatchのチャットボット用ロググループに保存する | Amazon CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |
| 月額試算 | 利用者10人 x 1日50回 x 20日 = 10,000回 x (input_token548 x 0.06/1M + output_token512 x 0.24/1M) = 45.168 USD |
- AI ツールを使った箇所と、自分で確かめた範囲：ログ・公開範囲と構成・月額試算の一部は自分で確かめた。構成の各stateが何を意味するのか？月額試算についての疑問点はAIツールに質問して理解を深めた。model IDのus.amazon.nova-lite-v1.0におけるus.というのがクロスリージョンを意味すると理解した。
- 気づき・疑問：
  Bedrockについての記載はstateにあまり多くなかった。stateには、Bedrockとの界面・周辺サービスや呼び出し・権限についての方が多かった。各stateを理解することで、AWSサービスどうしの繋がりがよくわかり、アーキテクチャの理解が深まった。
  また、トークン切れになることが多かったため、maxTokenをもっと多く設定する必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：lambda/index.pyのmaxTokensを1024に変えた。トークン上限になることが多かったため。Temperatureを0に変えた。実利用ではブレが少ないモデルが好まれるため。
- plan の差分（最後の行と、変わるリソース）：
  Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-06T03:29:26.953+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "ZA0uzARX8um+uIhRM+HaBenLnmTE3Pnw/BiGyI8Upyo="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：
  最大トークンを増やしたため、以前は途中で終わっていた回答が全て出力された。
  温度を0にしたため、同じ質問を2回して全く同じ回答が得られた。
- 戻し方と、戻した結果：
  - 戻し方: git diffで変更を確認し、git restore /workspaces/lecture-ai-engineering-2026/simplechat/lambda/index.pyで変更を元に戻した。そのあと、terraform plan -out=day7.tfplan およびterraform apply day7.tfplanで元に戻した。
  - 戻した結果: 途中で途切れるようになった。温度も戻したが、3回質問してほぼ同じ答えが返ってきて、目に見える差は感じなかった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
