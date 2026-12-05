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
- STEP 4 の `cloudfront_distribution_id`：E1K5NR9A1GOKYS
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T06:42:37.934000+00:00 2026/12/05/[$LATEST]925258f56202450187243b1adff9070e Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:42:42.935000+00:00 2026/12/05/[$LATEST]925258f56202450187243b1adff9070e Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、どうぞお知らせください。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:42:42.955000+00:00 2026/12/05/[$LATEST]925258f56202450187243b1adff9070e REPORT RequestId: c21c517f-21c9-4295-bf73-5128f16ecc30	Duration: 6809.64 ms	Billed Duration: 7133 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 323.14 ms
```

- 気づき・疑問：手順通りにコマンドを実行してチャット画面のログインや応答までは確認できたが、Terraform や AWS のそれぞれのサービスが裏側でどう連携し　　　　　ているのかはまだほとんど理解できておらず、難しく感じました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：手順に沿って AWS にチャットアプリを公開し、パスワード変更とログイン、チャットのやり取り、ログの確認を行った。その後、誰が使えるかの範　　　　　　　囲と作られた部品の一覧を整理し、月の料金を計算しました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 
　- **動作（ログで確かめたこと）**
    - 時刻：2026-12-05 06:42:37 〜 06:42:42（世界標準時）
    - 使ったモデル：`us.amazon.nova-lite-v1:0`
    - トークン数：入力 2、出力 35（合計 37）
    - 実行時間：6809.64 ミリ秒（約 6.8 秒）
  - **公開範囲**
    - 画面の URL：URL を知っていれば誰でもログイン画面までは開ける。
    - サインアップ：勝手な新規登録はできず、あらかじめ設定ファイルに登録した人（`aws_cognito_user.allowed[0]`）しか使えない。
    - API：ログインした人しか呼び出せない仕組みになっている。
    - ログインしないとできないこと：ログイン画面を見る以外はできず、質問を送ったり返事をもらったりすることはできない（ログインせずに直接呼び出すと 401 エラーではじかれる）。
  - **構成（役割ごとの主なリソース）**
    - 画面の配信（CloudFront）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存（S3）：`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]` など
    - 利用者の認証（Cognito）：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口（API Gateway）：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` など
    - アプリの処理（Lambda）：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda` など
    - 回答の生成（Bedrock）：`aws_iam_role_policy.chat_lambda_bedrock`（呼び出す権限）と `aws_lambda_function.chat` に設定されたモデル名（`us.amazon.nova-lite-v1:0`）
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算**
    - 前提：100 人が 1 日 10 回 × 20 日 ＝ 月 20,000 回質問すると仮定。トークン数はログの数字（入力 2、出力 35）を使用。
    - 単価：Amazon Nova Lite の料金（1,000 トークンあたり 入力 $0.00006、出力 $0.00024）で計算。
    - 計算：`20,000 回 × (2 × $0.00000006 + 35 × $0.00000024) = $0.1704`（約 0.17 ドル／月）
    - ※会話を続けると過去のやり取りも入力に含まれるためもう少し増えるほか、Lambda や CloudFront などの利用料も別にかかる。
- AI ツールを使った箇所と、自分で確かめた範囲：
　　- AI ツールを使った箇所：離席後の再ログイン方法の確認や、`terraform state list` で出てきた英語のリソース名がどの役割にあたるかの整理、料金計算　　　の確認に Gemini を使いました。
  　- 自分で確かめた範囲：ターミナルでのコマンド実行、ブラウザでの初回パスワード変更とログイン、チャットの送受信、未ログイン時のエラー確認、ログの表　　示は自分で動かして確かめました。
- 気づき・疑問：まだ AWS の仕組みや英語表記はよく分からず難しく感じましたが、1 つのチャット画面の裏側でたくさんの道具が動いていることと、AI の返事に　　　　　　　　かかる料金自体は月 2 万回使っても数十円ほどで意外と安いことがわかりました。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。`
