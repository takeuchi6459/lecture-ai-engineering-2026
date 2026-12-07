# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.（作成だけで、削除・置き換えがないことを確認してから apply した）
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

- STEP 4 の apply の最後の行：apply は完了し、`terraform output` で各リソースの出力を確認した
- STEP 4 の `cloudfront_distribution_id`：E3FBN1O2SR50HZ
- STEP 5 のログイン前の API の結果：`401`（認証なしの POST は API Gateway で拒否された）
- STEP 5 の Lambda のログ：

```text
2026-12-07T07:20:02.631000+00:00 2026/12/07/[$LATEST]78c453a0da0446ccb28fedb6e95fa16e Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:20:04.693000+00:00 2026/12/07/[$LATEST]78c453a0da0446ccb28fedb6e95fa16e Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！現在時刻についてはリアルタイムで情報を提供できないため、お手元のデバイスの時計をご確認ください。\n\n明日の東京の天気については、リアルタイムで更新される情報源（例：気象庁のウェブサイト、天気予報アプリなど）で確認することをおすすめします。一般的に、東京の天気予報は信頼性の高い気象サービスで提供されています。\n\n天気予報をチェックするには、以下の方法が一般的です：\n\n1. **気象庁のウェブサイト**: [気象庁](https://www.jma.go.jp/)のホームページで最新の天気予報を確認できます。\n2. **天気予報アプリ**: スマートフォンの天気予報アプリ（例：Yahoo!天気、Weather Undergroundなど）で確認できます。\n3. **ニュースサイト**: 多くのニュースサイトも天気予報を提供しています（例：NHKニュース、毎日新聞など）。\n\nこれらのリソースを利用して、明日の東京の天気を最新の状態でお確かめください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 16, "outputTokens": 222, "totalTokens": 238, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:20:04.712000+00:00 2026/12/07/[$LATEST]78c453a0da0446ccb28fedb6e95fa16e REPORT RequestId: 65ac2a72-943e-423a-9de6-5fa7c6560628	Duration: 3945.47 ms	Billed Duration: 4309 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 363.28 ms
```

- 気づき・疑問：Codespace の Rebuild 前は terraform と aws が入っておらず、環境をそろえるところで時間がかかった。招待メールが届かなかったため、`aws cognito-idp admin-set-user-password` で自分のユーザーにパスワードを設定してログインした。plan を保存して apply に渡すと、読んだ計画だけが適用されるのが安心だった。「今は何時ですか？明日の東京の天気は？」と聞くと、リアルタイムの情報は持っていないと答え、気象庁などを確かめるよう案内した。ツールのない LLM だけの構成の限界がそのまま見えた。

## 宿題

- どこまで進んだか：基礎
- やったこと：演習の STEP 5 まで行い、動作・公開範囲・構成・月額試算を記録した。
- 基礎の記録：
  - 動作：画面からログインして「こんにちは。今は何時ですか？明日の東京の天気は？」と質問し、回答が返った。使ったモデルは `us.amazon.nova-lite-v1:0`。入力 16 トークン・出力 222 トークン（Lambda のログの usage）。Lambda の実行時間は 363.28 ms。時刻などの詳細は上の演習欄のログのとおり
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、ログインできるのは `allowed_emails` に書いたアドレスだけ。画面からのサインアップはできない。チャットの API はログインのトークンがないと 401 で拒否され、Lambda まで届かない。ログインしないと質問を送れない
  - 構成：画面の配信は CloudFront（E3FBN1O2SR50HZ）、画面ファイルは S3（`website_bucket_name`）、認証は Cognito（`user_pool_id`、`user_pool_client_id`）、API の入口は API Gateway（`chat_api_endpoint`）、アプリの処理は Lambda（`simplechat-chat`、python3.14、メモリ 128MB、タイムアウト 30 秒）、回答の生成は Bedrock の Nova Lite、ログは CloudWatch Logs。state は別の S3 バケットに置いた
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回と仮定。1 回あたり入力 16 トークン・出力 222 トークン（Lambda のログの usage）。Nova Lite の単価を入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークンとして、20,000 ×（16 × 0.06 / 1,000,000 ＋ 222 × 0.24 / 1,000,000）= 約 $1.08 / 月。会話を続けると、それまでの会話も入力に含まれるので、入力は増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。単価は Bedrock の料金ページで確かめた値に合わせる
- AI ツールを使った箇所と、自分で確かめた範囲：手順の整理、answer.md の下書き、月額の計算に AI を使った。plan の内容（36 to add、削除なし）、401 の応答、画面での回答、Lambda のログは自分で実行して確かめた
- 気づき・疑問：推論そのものの料金はかなり安く、規模が大きくなったときは、会話履歴で入力トークンが増える分と、CloudFront などの周辺サービスの料金の方が効いてきそうだと感じた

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
