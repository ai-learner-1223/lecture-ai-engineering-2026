# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：apply の実行中に Codespace が停止し、最後の行は画面で確認できなかった。再開後に `terraform plan` を実行すると `No changes. Your infrastructure matches the configuration.` となり、36 個のリソースがすべて作成済みであることを確認した。
- STEP 4 の `cloudfront_distribution_id`：E1HQL97QZWITIF
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ：

```text
2026-12-01T10:08:22.609000+00:00 2026/12/01/[$LATEST]df8c0f3e65fa4a42b6f3d69048e22877 Using model: us.amazon.nova-lite-v1:0
2026-12-01T10:08:24.769000+00:00 2026/12/01/[$LATEST]df8c0f3e65fa4a42b6f3d69048e22877 Bedrock response: {"output": {"message": {"content": [{"text": "富山県は、海産物や山の幸に恵まれた地域で、さまざまな名物料理があります。その中でも特に有名なのが「富山ブラックラーメン」です。\n\n### 富山ブラックラーメン\n富山ブラックラーメンは、その濃厚なブラックソースが特徴的なラーメンです。ソースは、醤油ベースで、動物系と植物系のスープをブレンドし、トマトやバター、ニンニクなどの独特の調味料で仕上げています。スープは非常に深い色をしており、その見た目もインパクトがあります。\n\n- **特徴**:\n  - 濃厚なブラックソース\n  - 独特の風味\n  - 太めのストレート麺\n\n富山ブラックラーメンは、ラーメン好きの間で非常に人気があり、全国各地のラーメン店でも富山ブラックをアレンジしたメニューを見かけることがあります。\n\n他にも、富山には「越中とやま牛」を使った焼肉や、「いちご」を使ったスイーツなど、様々な名物がありますが、富山ブラックラーメンは特に知名度の高い名物料理の一つです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 261, "totalTokens": 269, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T10:08:24.789000+00:00 2026/12/01/[$LATEST]df8c0f3e65fa4a42b6f3d69048e22877 REPORT RequestId: c779b8c0-13da-4ab3-adf9-ef425bb0e3ae	Duration: 3956.18 ms	Billed Duration: 4301 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 343.96 ms
```

- 気づき・疑問：
  - 招待メール（仮パスワード）が届かなかった。ログイン画面の「Reset Password」は、まだ一度もログインしていないユーザーには使えなかった。そこで `aws cognito-idp admin-set-user-password --permanent` でパスワードを設定してログインした。
  - ログインせずに呼んだ `curl` は API Gateway で 401 になり、Lambda のログには何も残らなかった。認証の確認は Lambda に届く前に済んでいる。
  - 1 回の質問で、入力 8 トークン・出力 261 トークン、実行時間は約 4.0 秒（初回の起動 Init Duration 約 0.34 秒を含む）、メモリは 128 MB 中 90 MB だった。実行時間の大半は回答の生成待ちと考えられる。
  - STEP 1 の `converse` は自分のアカウントの Bedrock で成功した。
  - Nova Lite の回答にはもっともらしい誤りが含まれていた。

## 宿題

- どこまで進んだか：実装
- やったこと：演習の STEP 5 までを終え、動作・公開範囲・構成を確かめ、推論の月額を試算した。
- 基礎の記録：
  - 動作：2026-12-01 10:08（UTC）に「富山の名物」を 1 回質問した。モデルは `us.amazon.nova-lite-v1:0`、入力 8 トークン・出力 261 トークン、実行時間は 3956 ms（課金 4301 ms、初回のため Init Duration 344 ms を含む）、メモリは 128 MB 中 90 MB だった。
  - 公開範囲：
    - 画面（CloudFront）は誰でも開けるが、ログインしないとチャットは使えない。
    - S3 のバケットは一般公開を禁止しており、CloudFront からだけ読める。
    - API（`POST /chat`）は Cognito のトークンがないと API Gateway で 401 になり、Lambda は呼ばれない。
    - サインアップはできず、ログインできるのは `allowed_emails` に書いた 1 アドレスだけである。
  - 構成：
    - 画面の配信：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website` と、`aws_s3_object`（index.html・config.js・assets）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` など
    - アプリの処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`
    - 回答の生成：`aws_iam_role_policy.chat_lambda_bedrock`（Bedrock の呼び出し権限。Bedrock 自体は Terraform では作らない）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算（推論のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回あたりは今回のログの入力 8・出力 261 トークンとした。
    - 単価：Nova Lite（us-east-1、オンデマンド）入力 $0.06・出力 $0.24（100 万トークンあたり）。
    - 計算：20,000 ×（8 × 0.06 + 261 × 0.24）÷ 1,000,000 ≒ $1.26／月
    - 会話を続けると履歴が入力に足される。1 回の入力を 500 トークンと仮定すると、20,000 ×（500 × 0.06 + 261 × 0.24）÷ 1,000,000 ≒ $1.85／月になる。
    - 費用のほとんどは出力トークンで決まる。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、この試算に含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：answer.md の下書きと、コマンドの組み立てに Claude を使った。plan・apply・curl・ログの取得、画面でのログインと質問は自分で実行して結果を確かめた。
- 気づき・疑問：
  - 今回の質問は入力が短く、費用は出力の長さでほぼ決まった。実際の利用では、会話の履歴で入力が増えていく点を見込む必要がある。
  - Lambda などの無料利用枠は試算に含めていない。

### 実装 の記録

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。より小さく安いモデルにしたとき、速さと回答の質がどう変わるかを見るため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID` だけ（update in-place）で、出力の `model_id` も同じく変わった。削除や置き換えはなかった。

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }
    }
Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問「富山の名物を1つ教えて」、会話をクリアしてから送信）：
  - Nova Lite：入力 8・出力 261 トークン、実行時間 3956 ms（初回で Init Duration 344 ms が別にかかった）。「富山ブラックラーメン」を挙げたが、スープに「トマトやバター」を使うなど誤りを含んでいた。
  - Nova Micro：入力 9・出力 164 トークン、実行時間 1012 ms。「とやまラーメン」「1958 年創業の富山ラーメン本店」と、確かめられない名前と年を断定して答えた。
  - Micro は速く、回答も短かったが、作り話がより具体的になった。
  - 1 回目は会話をクリアする前に送ってしまい、前の質問と回答が履歴として入り、入力が 282 トークンになった。比較のため、クリアしてから送り直した。
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないため、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き戻し、plan（`0 to add, 1 to change, 0 to destroy`）を確かめてから apply した。その後の `terraform plan` は `No changes.` で、`terraform output model_id` が `us.amazon.nova-lite-v1:0` に戻ったことを確かめた。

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
