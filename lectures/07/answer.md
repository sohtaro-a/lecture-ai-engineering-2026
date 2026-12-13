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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::XXXXXXXXXXXX:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E20ERFZLK9XX2A
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
```text
2026-12-13T22:53:19.765000+00:00 2026/12/13/[$LATEST]5dee6a91bdea4f6aa6492b8cb9d71117 Using model: us.amazon.nova-lite-v1:0
2026-12-13T22:53:23.399000+00:00 2026/12/13/[$LATEST]5dee6a91bdea4f6aa6492b8cb9d71117 Bedrock response: {"output": {"message": {"content": [{"text": "「デプロイ」とは、ソフトウェア開発において、アプリケーションやサービスを本番環境（またはステージング環境）にリリースするプロセスのことです。デプロイは、開発者がコードを完成させた後、ユーザーがアクセスできるようにするための重要なステップです。\n\nデプロイのプロセスには、以下のステップが含まれることが多いです：\n\n1. **コードのビルド**: ソースコードをコンパイルまたはビルドして、実行可能なファイルやアーティファクトを作成します。\n\n2. **テスト**: ビルドされたアーティファクトをテスト環境で動作確認し、バグや問題がないか確認します。\n\n3. **パッケージング**: ビルドされたファイルをパッケージとしてまとめます。これには、DockerコンテナやJARファイル、WARファイルなどが含まれる場合があります。\n\n4. **デプロイメント**: パッケージ化されたアプリケーションを本番環境やステージング環境に配置します。\n\n5. **モニタリング**: デプロイ後に、アプリケーションの動作やパフォーマンスを監視し、必要に応じて修正を行います。\n\nデプロイの自動化は、継続的インテグレーション/継続的デリバリー（CI/CD）ツールを使用して行われることが多く、これにより開発プロセスの効率化と品質向上が図られます。\n\n以下に、一般的なデプロイのツールやプラットフォームの例をいくつか挙げます：\n\n- **CI/CDツール**: Jenkins, GitLab CI, CircleCI, Travis CI\n- **コンテナオーケストレーション**: Kubernetes, Docker Swarm\n- **インフラストラクチャとしてコード**: Terraform, Ansible\n- **クラウドプロバイダー**: AWS, Google Cloud Platform, Azure\n\nこれらのツールは、開発プロセスの自動化や管理を支援し、エラーを最小限に抑え、迅速なデプロイを可能にします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 405, "totalTokens": 409, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T22:53:23.405000+00:00 2026/12/13/[$LATEST]5dee6a91bdea4f6aa6492b8cb9d71117 REPORT RequestId: 4fb28a94-b0e5-4351-915f-831edde853b7        Duration: 5371.17 ms    Billed Duration: 5724 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 352.61 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Codespaces で AWS SSO を設定し、フロントエンドをビルドした。Terraform の初回 plan で36件の新規作成を確認し、apply で AWS にデプロイした。適用後に再度 plan を実行し、差分がないことを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：認証情報を付けずにチャット API にアクセスすると HTTP/2 401 が返った。登録したメールアドレスでログインして質問を送ると、画面に回答が表示された。Lambda のログでも Amazon Nova Lite の呼び出しと Bedrock からの応答を確認した。
公開範囲：CloudFront の URL からログイン画面にアクセスできる。チャットを利用できるのは、allowed_emails に登録され、Cognito で認証されたユーザーに限られる。
構成：S3 に配置したフロントエンドを CloudFront で配信し、Cognito でユーザーを認証する。チャットのリクエストは API Gateway と Lambda を経由して Bedrock に届く。Lambda の実行ログは CloudWatch Logs で確認した。
月額試算：Amazon Nova Lite の単価を100万トークンあたり入力0.06ドル、出力0.24ドルとした。実測した1回分のログは入力4トークン、出力405トークンで、同程度のリクエストが月1,000回なら、Bedrock のモデル利用料は約0.10ドル／月となる。アプリ全体の月額には、Lambda、API Gateway、CloudFront、S3 などの利用料も加わる。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPT を使い、AWS SSO の設定や認証エラー、Terraform の実行ディレクトリと書式エラーの原因を整理した。修正後のコマンドは自分で実行し、plan と apply の結果、認証なしでの 401、ログイン後のチャットの応答、Lambda のログを確認した。
- 気づき・疑問：初回の plan では36件の作成が表示され、適用後に同じ設定で実行すると No changes になった。この違いから、Terraform が設定と実際の AWS 環境を比較していることを理解した。今後は、会話履歴が長くなった場合に、入力トークン数と利用料がどの程度増えるかを確かめたい。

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
