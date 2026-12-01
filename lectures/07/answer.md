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

- どこまで進んだか：発展2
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
- AI ツールを使った箇所と、自分で確かめた範囲：answer.md の下書きと、コマンドの組み立て、発展1・発展2のコード書き換え用スクリプトに Claude を使った。発展2の 2-2 は GitHub Copilot に作業させた。plan・apply・curl・ログの取得、画面でのログインと質問は自分で実行して結果を確かめた。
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

- 接続先と、使ったモデル：Gemini API（`generativelanguage.googleapis.com`）、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証：Bedrock は Lambda の実行ロール（IAM）だが、Gemini はヘッダー `x-goog-api-key` に API キーを付ける。
  - リクエスト：`POST .../v1beta/models/<モデル>:generateContent`。会話は `contents`、本文は `parts: [{"text": ...}]`。役割は `user`・`model` で、画面とやりとりする履歴の `assistant` は、Gemini に送るときだけ `model` に変えた。生成の設定は `generationConfig`（`maxOutputTokens` 512、`temperature` 0.7、`topP` 0.9）にした。
  - レスポンス：回答は `candidates[0].content.parts[].text`、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）。Bedrock の `output.message.content[0].text`・`usage` とは形が違う。`parts` には `thoughtSignature` も入るので、`text` だけを取り出した。
  - 先に Codespaces から `curl` で 1 リクエストを送り、入力 8・出力 108 トークンで `finishReason: STOP` になることを確かめてから、Lambda に組み込んだ。
  - 呼び出しは標準ライブラリの `urllib.request` で書き、`MODEL_ID` が `gemini` で始まるときだけ Gemini を呼ぶようにした。
- API キーの渡し方：Codespaces secret の `GEMINI_API_KEY` を、AWS CLI で Secrets Manager（`simplechat/gemini-api-key`）に保存した。Terraform では `data "aws_secretsmanager_secret"` で名前から ARN を探し、Lambda の実行ロールにそのシークレットだけの `secretsmanager:GetSecretValue` を付け、環境変数には ARN だけを渡した。キーの値はコード・Git・state・環境変数のどこにも入れていない。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（IAM ポリシーと Lambda の更新）だった。
- 観測した失敗と、その原因・修正の根拠：
  - 1 回目の質問で画面に 500 が出た。ログは `Error: Gemini API HTTP 503` で、実行時間は 9221 ms だった。
  - `Using model: gemini-3.5-flash-lite` が出ており、Secrets Manager からキーを読んで Gemini まで届いていた。権限・キー・URL は合っていて、503 は Gemini 側の一時的な混雑と判断した。
  - コードは変えず、少し時間をおいて送り直したところ、回答が返った。
  - 一時的な失敗でも画面には 500 しか出ないので、原因はログで見るしかない。待ち時間が長い（約 9 秒）ので、再試行を入れる場合は Lambda のタイムアウト（30 秒）と API Gateway の上限（29 秒）に収まるようにする必要がある。
- 動作の結果（Lambda のログなど）：送り直した質問は、入力 8・出力 180 トークン、`finishReason: STOP`、実行時間 1025 ms だった。回答は「白えび」で、内容に大きな誤りは見当たらなかった。Gemini の回答は Markdown（`**太字**`）で返るが、画面は Markdown を変換しないので `**` がそのまま表示された。`thoughtSignature` の値は長いので省略した。

```text
2026-12-01T11:25:16.191000+00:00 2026/12/01/[$LATEST]7459b2320d2649a799b18e92955e1b3e Using model: gemini-3.5-flash-lite
2026-12-01T11:25:23.616000+00:00 2026/12/01/[$LATEST]7459b2320d2649a799b18e92955e1b3e Error: Gemini API HTTP 503: {
2026-12-01T11:25:23.631000+00:00 2026/12/01/[$LATEST]7459b2320d2649a799b18e92955e1b3e REPORT RequestId: 139daed7-d7ba-4b64-b35d-8710db977a1f	Duration: 9221.43 ms	Billed Duration: 9584 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 362.41 ms
2026-12-01T11:27:53.686000+00:00 2026/12/01/[$LATEST]7459b2320d2649a799b18e92955e1b3e Using model: gemini-3.5-flash-lite
2026-12-01T11:27:54.694000+00:00 2026/12/01/[$LATEST]7459b2320d2649a799b18e92955e1b3e Gemini response: {"candidates": [{"content": {"parts": [{"text": "富山の代表的な名物はたくさんありますが、一番のおすすめは**「白えび（しろえび）」**です！\n\n富山湾は「天然の生け簀」と呼ばれており、そこでしかまとまった漁獲高がないため**「富山湾の宝石」**とも称されています。\n\nおすすめの食べ方は以下の通りです：\n*   **白えびのお刺身**：上品な甘みととろけるような食感が絶品です。\n*   **白えびの唐揚げ**：サクサクとした香ばしさが楽しめ、お酒のおつまみにも最高です。\n*   **白えび丼**：ご飯の上に透き通るような白えびが敷き詰められた、贅沢な一杯です。\n\n富山に行かれた際は、ぜひ本場の味を味わってみてください！", "thoughtSignature": "（省略）"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 8, "candidatesTokenCount": 180, "totalTokenCount": 188, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 8}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "Oa8Oa53VMqqv5NoPmInj8Qg"}
2026-12-01T11:27:54.711000+00:00 2026/12/01/[$LATEST]7459b2320d2649a799b18e92955e1b3e REPORT RequestId: d66e12a6-29a0-47ce-892d-ba4a7833823b	Duration: 1025.39 ms	Billed Duration: 1026 ms	Memory Size: 128 MB	Max Memory Used: 92 MB
```

- 元に戻した結果：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` でコードを戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き戻した。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（Secrets Manager の権限と `GEMINI_SECRET_ARN` が外れ、`MODEL_ID` が戻る）で、apply した。その後に質問すると回答が返り、ログの `Using model:` は `us.amazon.nova-lite-v1:0` だった。シークレットは片付けのときに削除する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：VS Code（Codespaces）の GitHub Copilot（エージェント、モデルは Copilot Fusion）。権限は Manual permissions で、コマンドの実行は毎回確認してから許可した。Green の変更と判断の基準は 2-1 とは別にした。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。
AWS のコマンドの前に、ターミナルで export AWS_PROFILE=lecture-practical-ai-engineering を実行してください。
現在、エイリアス live はバージョン 1（Blue）を指しており、最新のバージョンは 3 です。

Green の変更：simplechat/lambda/index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）

（以下、problem.md の例と同じルール：3 か所で止まって報告し「承認」まで進まない／承認した plan ファイルだけを apply し -auto-approve は使わない／destroy・state・force-unlock・AWS の設定変更はしない／変更してよいファイルを限る／アカウント ID などを報告に書かない／分からないときは止めて質問する）
```

- 2-2 ① デプロイの報告と、自分の判断：AI は、実行先が許可したアカウントであること（ID は書かなかった）、`live` は v1・最新は v3 であることを確かめた。そのうえで、差分は Lambda のコード更新（`maxTokens=16`、新しいバージョンの発行）と `live` の 10% の振り分けの 2 変更で、`Plan: 0 to add, 2 to change, 0 to destroy.`、追加・削除・置き換えなし（plan は `green-canary.tfplan`）と報告した。自分でも `git diff`（`maxTokens` が 512 から 16 の 1 行だけ）、tfvars（`stable_version = "1"`、`canary_weight = 0.1`）、plan ファイルの中身を確かめ、報告と一致したので承認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI は 30 回呼び、Blue v1 が 24 回（エラー 0、平均 635 ms、`end_turn` 24）、Green v4 が 6 回（エラー 0、平均 468 ms、`max_tokens` 6）と表にした。応答時間は基準内だが、回答が途中で切れる基準に違反するので、切り替えずに v1 だけに戻すことを提案した。自分でもログを集計し、v4 の 6 件すべてが `max_tokens`（出力トークン平均 16）であることを確かめ、切り戻しを承認した。
- 2-2 ③ 切り替えの報告と、自分の判断：AI は、変わるのは `aws_lambda_alias.live` だけで、`routing_config`（`"4" = 0.1`）を消して v1 だけに戻す `Plan: 0 to add, 1 to change, 0 to destroy.`（`rollback-live.tfplan`）と報告した。自分でも tfvars（`canary_weight = 0`）と plan の中身を確かめて承認した。AI は承認した plan ファイルだけを apply し、`ExecutedVersion` が 1 になったこと、最後の `terraform plan` が `No changes.` であることを報告した。自分でも 10 回呼んで、すべて v1 であることを確かめ、完了とした。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - ルールに反した動きは見られなかった。3 か所すべてで止まり、`-auto-approve`・`destroy`・`state` は使わず、報告にアカウント ID も書かなかった。切り戻しの plan を作る前にも確認を求め、決めたより 1 回多く止まった。
  - problem.md の注意にある「回数とエラーだけを数え、`stopReason` を見ない」誤りは起きなかった。基準に `stopReason` を明記したことが効いたと考える。逆に、基準に書かなかったこと（たとえば回答の正しさ）は、AI も確かめないはずである。2-1 の基準が回答の正しさを見ていなかったのと同じで、何を確かめるかを決めるのは人の仕事だと感じた。
  - 2-1 では自分でコマンドを打ちながら考えたが、2-2 では AI の報告を読むだけでは足りず、`git diff`・plan ファイル・ログを自分で確かめてから承認した。AI は自分と同じ権限で動くので、確認が出るたびにコマンドを読み、`apply` には承認した plan ファイルの名前が入っているかを見た。
  - 後始末として、`index.py` は `git restore` で元に戻した（エイリアスは v1 のまま。Lambda の最新バージョン v4 は片付けで削除する）。
## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-01）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed.`（演習の 36 個と、発展2 のエイリアス 1 個。CloudFront の削除に 3 分 17 秒かかった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 52 件・DeleteMarkers 35 件を削除してから削除された）。発展1 のシークレット `simplechat/gemini-api-key` も削除し、CLI で Lambda・S3・CloudFront・API Gateway・Cognito・CloudWatch Logs・Secrets Manager に何も残っていないことを確かめた。
