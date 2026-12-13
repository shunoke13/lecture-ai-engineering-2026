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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3P4HE0FDM392M
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば、いつでもどうぞ。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 24, "totalTokens": 26, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T22:57:50.427000+00:00 2026/12/13/[$LATEST]412d553d4ec540c09182998be4907a03 REPORT RequestId: 45b5b4f4-b2fe-4791-9015-b65ba901cc04   Duration: 2681.06 ms    Billed Duration: 3044 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 362.02 ms

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Amazon Bedrock（Nova Lite）を使うチャットアプリを Terraform で AWS に初回デプロイし、公開 URL での認証・チャット応答・CloudWatch Logs での実行記録・`terraform state list` による構成確認、および月額コストの試算を実施した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**
    - 実行時刻：2026-12-13 22:57:49 〜 22:57:50 UTC（日本時間 2026-12-14 07:57:49 〜 07:57:50 JST）
    - 使ったモデル：`us.amazon.nova-lite-v1:0`（`Switching to the shared Bedrock role` のログ出力はなく、自分の AWS アカウントの Bedrock が直接呼び出された）
    - トークン数：入力 `2` tokens / 出力 `24` tokens（合計 `26` tokens）
    - 実行時間：Duration `2681.06 ms`（Billed Duration `3044 ms`、初回起動時の Init Duration `362.02 ms`、最大メモリ使用量 `90 MB` / 割当 `128 MB`）
  - **公開範囲**
    - 画面の URL（Amazon CloudFront）：URL を知っていればログイン画面の表示自体は誰でもアクセス可能。ただし画面にサインアップ（Create Account）機能はなく、新規アカウント作成はできない。
    - ログイン（Amazon Cognito）：`terraform.tfvars` の `allowed_emails` に事前登録されたメールアドレスのユーザーのみサインイン可能。
    - チャット機能・API（API Gateway + Lambda）：ログイン後に取得した Cognito の認証トークンがない状態でのリクエストは API Gateway で `HTTP/2 401`（`UnauthorizedException`）となり拒否され、後段の Lambda や Bedrock は利用できない。
  - **構成**（`terraform state list` で確認したリソースとの対応）
    - 画面の配信（CDN）：Amazon CloudFront（`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`）
    - 画面ファイルの保存：Amazon S3（`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`）
    - 利用者の認証：Amazon Cognito（`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`）
    - API の入口・認可：Amazon API Gateway（`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用 OPTIONS メソッド・統合・レスポンス一式）
    - アプリの処理：AWS Lambda（`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`、`aws_lambda_permission.api_gateway`）
    - 回答の生成：Amazon Bedrock / Amazon Nova Lite（`aws_iam_role_policy.chat_lambda_bedrock` による呼び出し権限と環境変数 `MODEL_ID`）
    - ログ：Amazon CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
    - state の保存（Terraform 管理外）：Amazon S3（`simplechat-tfstate-<ACCOUNT_ID>-us-east-1`、スクリプトで事前作成）
  - **月額試算**
    - モデル単価（Amazon Nova Lite / 米国・Standard 従量料金）：入力 `$0.06` / 100万トークン、出力 `$0.24` / 100万トークン
    - 利用量の仮定：利用者 100 人 × 1 日 10 回 × 20 日 ＝ **月 20,000 回** の質問
    - ① 今回の実測トークン数（短い挨拶：入力 `2` tokens、出力 `24` tokens）で試算した場合：
      - 入力：20,000 回 × 2 tokens ＝ 40,000 tokens（0.04M） × $0.06 ＝ `$0.0024`
      - 出力：20,000 回 × 24 tokens ＝ 480,000 tokens（0.48M） × $0.24 ＝ `$0.1152`
      - 推論費用合計：**`$0.12 / 月`**（厳密値 `$0.1176`、無料利用枠適用前）
    - ② 実運用（会話履歴を含め 1 回あたり平均入力 `500` tokens、出力 `300` tokens）を想定した場合：
      - 入力：20,000 回 × 500 tokens ＝ 10M tokens × $0.06 ＝ `$0.60`
      - 出力：20,000 回 × 300 tokens ＝ 6M tokens × $0.24 ＝ `$1.44`
      - 推論費用合計：**`$2.04 / 月`**（無料利用枠適用前）
    - その他の課金対象：上記推論費用に加え、Lambda（リクエスト数・実行時間）、API Gateway（API 呼び出し回数）、CloudFront（データ転送量・HTTPS リクエスト数）、S3（ストレージ容量・リクエスト数）、CloudWatch Logs（ログの取込・保管量）にも利用量に応じた従量料金が発生する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：実行ログと `terraform state list` からの構成対応表の整理、および月額試算の計算確認。
  - 自分で確かめた範囲：AWS SSO ログイン、`terraform apply` によるデプロイ、ブラウザでのパスワード変更とチャット応答、未認証 `curl` での 401 応答、CloudWatch Logs の実測値を自身の環境で確認した。
- 気づき・疑問：短い質問では入力 2 トークン・出力 24 トークンと非常に少ない消費量だが、チャットアプリでは会話履歴（`conversationHistory`）が毎回送信されるため、やり取りが長くなるほど入力トークン数が累積してコストに影響することが分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
