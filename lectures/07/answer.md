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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：E1AYPZ9NYMIY79
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T13:51:19.832000+00:00 2026/12/05/[$LATEST]db258ed7ce9e4416aebbbee3f45ebd95 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:51:20.576000+00:00 2026/12/05/[$LATEST]db258ed7ce9e4416aebbbee3f45ebd95 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなことをお手伝いできますか？質問や話したいことがあれば、ぜひ教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:51:20.592000+00:00 2026/12/05/[$LATEST]db258ed7ce9e4416aebbbee3f45ebd95 REPORT RequestId: 995537e9-a830-4d92-88c8-500c7618a2c8	Duration: 2304.72 ms	Billed Duration: 2604 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 299.05 ms
```

- 気づき・疑問：
  - plan では、作成だけの 36 件で、削除・置換は 0 件だった。Lambda に許可される操作は `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream` と、共有の Bedrock のロールを引き受ける `sts:AssumeRole` だった。ただし Bedrock の権限の対象（`Resource`）は `"*"` で、使うモデルに絞られていない。講義の「必要な操作だけ許す権限」に合わせるなら、使うモデルの ARN に絞れるのか知りたい
  - ログに `Switching` の行が出ていないので、共有の Bedrock には切り替わらず、自分のアカウントの Bedrock（Nova Lite）で回答していた
  - 1 回の質問の実行時間は約 2.3 秒（課金は 2,604 ms）で、そのうち約 0.3 秒が初回起動（`Init Duration`）だった。メモリは 128 MB のうち 90 MB を使っていた
  - 「こんにちは」程度の短い質問では、入力 2・出力 29 トークンだった。講義の月額試算の例（入力 2,000・出力 500 トークン/回）と比べると、ずっと小さい。会話の履歴も送る仕組みなので、やり取りが続くと入力トークンが増えていくはず
  - ログインせずに API を呼ぶと 401 が返り、Lambda のログには何も残らなかった。認証を API Gateway で止めているので、ログインしていない人の要求では Lambda や Bedrock の料金がかからない
  - 実行した環境について：Codespaces ではなく、クラウドの作業環境（Claude Code）で実行した。Terraform 1.17.2 と AWS CLI を入れ、`aws sso login --use-device-code` の許可は手元の iPhone から行った。作業環境に別の AWS 認証情報の環境変数が入っていて、ログインしたプロファイルより優先されたため、最初は `InvalidClientTokenId` になった。環境変数の `AWS_ACCESS_KEY_ID` などは、プロファイルより先に使われると分かった。画面での確認（ログインと質問）は iPhone のブラウザで行った

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
