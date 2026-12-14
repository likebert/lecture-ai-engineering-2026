# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E383O6ZIN3XY9W`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T07:24:10.692000+00:00 2026/12/14/[$LATEST]413210d785fe4391a6f14bb96e055ac6 Using model: us.amazon.nova-lite-v1:0
2026-12-14T07:24:14.783000+00:00 2026/12/14/[$LATEST]413210d785fe4391a6f14bb96e055ac6 Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は魔除けの桃を持って鬼退治に出発しました。犬、猿、雉が桃太郎の仲間に加わり、悪い鬼たちと戦いました。桃太郎たちは鬼ヶ島を倒し、宝を持ち帰って村人を救いました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 64, "totalTokens": 75, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T07:24:14.786000+00:00 2026/12/14/[$LATEST]413210d785fe4391a6f14bb96e055ac6 REPORT RequestId: 05afb5f0-d5fc-41e1-b683-5d7745729128       Duration: 5856.45 ms    Billed Duration: 6213 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 356.11 ms
```

- 気づき・疑問：桃太郎の話を質問したところ、「魔除けの桃を持って鬼退治に出発した」という回答が返ってきた。アプリ自体は正常に動作していたが、回答の内容には違和感があった。AIを用いたアプリでは、システムの動作確認だけでなく、回答内容の正確さも確認する必要があると感じた。また、使用するAIモデルによって、回答の精度にどの程度の違いがあるのか気になった。

## 宿題
- どこまで進んだか：基礎
- やったこと：
  Terraformを用いてAWS上にチャットアプリをデプロイし、ログイン、AIによる回答の生成、認証機能の動作を確認した。また、Lambdaのログからトークン数や実行時間を確認し、月額料金の試算を行った。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**
  - 実行日時：2026年12月14日16時24分（日本時間）
  - 使用モデル：us.amazon.nova-lite-v1:0
  - 入力トークン数：11
  - 出力トークン数：64
  - 合計トークン数：75
  - 実行時間：5856.45 ms
  - 最大メモリ使用量：92 MB

  チャット画面から質問を送信し、回答が返ることを確認した。

  **公開範囲**

  画面のURLには誰でもアクセスできるが、チャット機能を
  利用できるのは、あらかじめ登録されたメールアドレスで
  ログインした利用者のみである。
  ログインせずにAPIを呼び出したところ、HTTP 401が返された。
  また、利用者自身による新規アカウント登録はできない。

  **構成**

  | 役割 | AWSサービス | 対応するリソース・モデル |
  |---|---|---|
  | 画面の配信 | CloudFront | aws_cloudfront_distribution.website |
  | 画面ファイルの保存 | S3 | aws_s3_bucket.website |
  | 利用者の認証 | Cognito | aws_cognito_user_pool.chatbot |
  | APIの入口 | API Gateway | aws_api_gateway_rest_api.chatbot |
  | アプリの処理 | Lambda | aws_lambda_function.chat |
  | 回答の生成 | Bedrock | us.amazon.nova-lite-v1:0 |
  | ログの保存 | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |

  **月額試算**

  - 利用者数：100人
  - 1人あたりの質問数：1日10回
  - 月間利用日数：20日
  - 月間質問数：100 × 10 × 20 = 20,000回
  - 1回あたりの入力トークン数：11
  - 1回あたりの出力トークン数：64
  - 入力単価：0.06ドル / 100万トークン
  - 出力単価：0.24ドル / 100万トークン

  20,000 × (11 × 0.06 + 64 × 0.24) / 1,000,000
  = 0.3204ドル

  以上より、推論の月額料金は約0.32ドルとなる。
  ただし、会話を続けると過去の会話も入力に含まれるため、
  実際の料金は高くなる可能性がある。
  また、他のAWSサービスの利用料金や無料利用枠による
  割引は含めていない。

  参考：https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを用いて、演習の手順の確認、エラーの解決、実行結果の整理、料金の調査と月額試算を行った。コマンドの実行やチャットアプリへのログイン、回答の生成、認証結果、Lambdaのログについては、自分で実際に操作して確認した。

- 気づき・疑問：
月額料金を試算してみると、想像していたよりも推論にかかる費用が安いことに驚いた。ただし、今回は短い質問を1回送ったときのトークン数をもとに計算しているため、長い会話を続けた場合には、どの程度料金が増えるのか気になった。また、実際にサービスを運用する際には、利用者数だけでなく、利用者の使い方も想定して費用を見積もる必要があると感じた。

## 片付け
- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
