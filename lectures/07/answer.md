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

- どこまで進んだか：実装まで（基礎・実装。発展1・発展2 は行わず、片付けた）
- やったこと：演習の STEP 5 まで終えたアプリで、動作・公開範囲・構成を確かめ、推論の月額を試算した。続けて実装で、生成の設定（`maxTokens`）を 1 か所変えて再デプロイし、前後を比べてから元に戻した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**
    - 画面から送った質問（2026-12-05 13:51 UTC）：`Using model: us.amazon.nova-lite-v1:0`、入力 2・出力 29 トークン（`stopReason: end_turn`）、`Duration: 2304.72 ms`（課金 2,604 ms、初回起動 299 ms）、メモリ 90/128 MB。共有の Bedrock への切り替え（`Switching`）は出ていない
    - 「こんにちは」程度では試算に使えないので、アプリの Lambda を `aws lambda invoke` で直接呼び、ふつうの質問でも測った（アプリと同じ経路で Bedrock を呼ぶ。設定は `maxTokens: 512`、`temperature: 0.7`、システムプロンプトなし）
      | 質問 | 入力 | 出力 | stopReason |
      |---|---|---|---|
      | 「クラウドとは何ですか？初心者向けに説明してください。」1 回目 | 16 | 512 | max_tokens |
      | 同 2 回目 | 16 | 415 | end_turn |
      | 同 3 回目 | 16 | 512 | max_tokens |
      | 会話 1 往復目（同じ質問） | 16 | 512 | max_tokens |
      | 会話 2 往復目「オンプレミスとの違いは何ですか？」 | 542 | 512 | max_tokens |
      | 会話 3 往復目「費用を抑えるコツを3つ教えてください。」 | 1,073 | 230 | end_turn |
    - 6 回中 4 回が出力の上限 512 トークンで止まっていた（回答が途中で切れている）。会話を続けると、それまでの質問と回答も入力に含まれるので、入力が 16 → 542 → 1,073 と増えた
  - **公開範囲**
    - 画面の URL（CloudFront）：URL を知っていれば誰でも画面のファイルを読み込める（地域の制限なし、HTTPS に転送）。S3 バケットは一般公開を禁止していて、CloudFront 経由でしか読めない
    - API（API Gateway の `POST /chat`）：Cognito のログインのトークンがないと 401 で拒否される（ログインせずに `curl` で呼んで 401 を確認）。認証なしで通るのは、ブラウザの事前確認の `OPTIONS` だけ
    - サインアップ：`allow_admin_create_user_only = true` で、画面からのサインアップはできない。ログインできるのは `allowed_emails` に書いた 1 人だけ
    - ログインしないとできないこと：質問を送ること（Lambda と Bedrock の呼び出し）。画面は開けても、チャットは使えない。ログインしていない要求は API Gateway で止まるので、Lambda・Bedrock の料金もかからない
  - **構成**（`terraform state list` で 44 件。うち 36 件が作ったリソース）
    | 役割 | 作られたリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution`、`aws_cloudfront_origin_access_control` |
    | 画面ファイルの保存 | `aws_s3_bucket`、`aws_s3_bucket_public_access_block`、`aws_s3_bucket_policy`、`aws_s3_bucket_cors_configuration`、`aws_s3_object`（4 件） |
    | 利用者の認証 | `aws_cognito_user_pool`、`aws_cognito_user_pool_client`、`aws_cognito_user`（1 人） |
    | API の入口 | `aws_api_gateway_rest_api`・`resource`・`method`（3）・`integration`（3）・`authorizer`・`deployment`・`stage` など計 17 件 |
    | アプリの処理 | `aws_lambda_function`、`aws_lambda_permission`、`aws_iam_role`、`aws_iam_role_policy_attachment` |
    | 回答の生成（Bedrock を呼ぶ権限） | `aws_iam_role_policy`（`bedrock:InvokeModel` ほか） |
    | ログ | `aws_cloudwatch_log_group` |
  - **月額試算**（推論の料金のみ）
    - 単価：Amazon Nova Lite（us-east-1、オンデマンド）入力 $0.06・出力 $0.24 ／ 100 万トークン。AWS の料金 API（`aws pricing get-products --service-code AmazonBedrock`）で確かめた（2026-12-05）。講義資料 p.95 の値とも一致
    - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
    - 1 回あたりのトークン数：上の 6 回の実測から、会話を 3 往復続ける使い方を想定し、入力は 3 往復の平均 544、出力は上限の 512 とした
    - 推論の月額 = 20,000 ×（544 × 0.06 ＋ 512 × 0.24）÷ 1,000,000 = 20,000 × 0.0001555 ≒ **$3.11／月**
    - 比較：講義資料 p.95 の仮定（入力 2,000・出力 500）なら $4.80／月。会話が 10 往復ほど続くと入力が 5,000 トークンを超え、入力の割合が大きくなる
    - ほかの料金（無料利用枠を引く前の考え方）：Lambda は「実行時間 × メモリ」と回数（1 回約 2.6 秒 × 128 MB）、API Gateway は要求の数、CloudFront は転送量と要求の数、S3 は保存量と読み出し、CloudWatch Logs はログの取り込み量。この規模では推論の料金と同じくらいか小さいと考えるが、金額は計算していない
- AI ツールを使った箇所と、自分で確かめた範囲：作業はクラウドの作業環境の AI（Claude Code）が行い、コマンドの実行・plan の読み取り・ログの集計・料金 API の照会・answer.md の下書きをした。私は、AWS へのログインの許可（iPhone でデバイスコードを承認）、メールアドレスの利用と apply の承認、画面でのログインと質問の送信、記録の内容の確認を行った
- 気づき・疑問：
  - 出力の上限 512 トークンで、6 回中 4 回の回答が途中で切れていた。画面からは、回答が切れたのか、そこで終わったのかが分かりにくい。ログの `stopReason` を見て初めて気づいた（実装でこれを直した）
  - 会話を続けると入力が増えていくので、月額は「1 回の質問」ではなく「会話の長さ」で大きく変わる。履歴を何往復まで送るかを決めると、費用の上限も決めやすい
  - 画面の URL は誰でも開けるが、API は認証で止まる。画面と API で公開範囲が違うことを、構成図だけでなく定義（`authorization = "COGNITO_USER_POOLS"`）でも確かめられた

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `simplechat/lambda/index.py` の `inferenceConfig` の `maxTokens` を 512 → 1024 に変えた（1 行だけ）
  - 理由：基礎で同じ質問を 6 回送ったところ、4 回が出力の上限 512 トークンで止まっていた（`stopReason: max_tokens`）。画面では分かりにくいが、回答が途中で切れていた。上限を上げて、回答が最後まで返るかを確かめる
- plan の差分（最後の行と、変わるリソース）：
  - `Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるのは `aws_lambda_function.chat`（update in-place）だけ。属性は `source_code_hash`（コードの中身の値）と `last_modified` だけが変わり、環境変数・権限・ほかのリソースは変わらない。削除・置き換えはない

```text
  # aws_lambda_function.chat will be updated in-place
      ~ last_modified                  = "2026-12-05T13:39:00.532+0000" -> (known after apply)
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "X58dg8qYfZn8ux+5wl9isnmggZ4zGeAg5rpLGRZPuEU="
```

  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：
  - Lambda を `aws lambda invoke` で直接呼び、変更前と同じ 6 回（同じ質問を 3 回＋3 往復の会話）を送って、ログの `Bedrock response` の `usage` と `stopReason` を比べた

    | 質問 | 変更前（512） | 変更後（1024） |
    |---|---|---|
    | 単発 1 回目 | 出力 512・max_tokens | 出力 410・end_turn |
    | 単発 2 回目 | 出力 415・end_turn | 出力 598・end_turn |
    | 単発 3 回目 | 出力 512・max_tokens | 出力 712・end_turn |
    | 会話 1 往復目 | 出力 512・max_tokens | 出力 461・end_turn |
    | 会話 2 往復目 | 入力 542・出力 512・max_tokens | 入力 490・出力 530・end_turn |
    | 会話 3 往復目 | 入力 1,073・出力 230・end_turn | 入力 1,038・出力 489・end_turn |

  - 上限で切れた回答が 6 回中 4 回 → 0 回になった。上限を超えていた回答は 598・712 トークンで、1024 までは届かなかった
  - 出力の平均は 449 → 533 トークンに増えた（前は上限で切られていた分が、最後まで出るようになった）。月額試算（20,000 回、入力 544）に当てはめると、出力 512 → 533 で $3.11 → 約 $3.21／月。費用の増え方は小さい
  - 変更後の実行時間は 2.8〜5.1 秒（最初の 1 回は新しいコードの初回起動を含む）。出力が長くなる分、待ち時間も少し延びる
  - 回答が長くなるので、会話を続けたときに次の質問の入力も増える。上限を上げると、1 回の費用だけでなく、その後の会話の費用も増える
- 戻し方と、戻した結果：
  - 戻し方：`git restore simplechat/lambda/index.py` でコードを元に戻し、もう一度 `terraform plan` → `apply` すれば、`source_code_hash` が元の値に戻る（plan は `1 to change` になるはず）
  - 実際には、この後すぐ片付け（`terraform destroy`）をすることにしたので、コードだけを `git restore` で元に戻し（`git status` で変更なしを確認）、AWS 側はアプリごと削除した。そのため、発展1・発展2 には進んでいない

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

- 片付けの状況：済（2026-12-05）。基礎と実装まで進めたところで片付けた（発展1・発展2 は行っていない）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=destroy.tfplan` で削除の対象が 36 件だけ〔`Plan: 0 to add, 0 to change, 36 to destroy.`〕であることを確かめてから、その計画を適用した）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（過去の版 11 件・削除マーカー 6 件も削除）
- 残っていないことの確認：管理画面の代わりに AWS CLI で、名前が `simplechat` で始まる S3 バケット・Lambda・API Gateway・Cognito のユーザープール、CloudFront のディストリビューション、`/aws/lambda/simplechat` のロググループが、すべて 0 件であることを確かめた
