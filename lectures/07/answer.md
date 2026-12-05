# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
- STEP 4 の `cloudfront_distribution_id`：E2XL38826KO2VD
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-05T09:33:42.150000+00:00 2026/12/05/[$LATEST]3f1a5c3af385461795ddd50bce2ce71c Using model: us.amazon.nova-lite-v1:0
2026-12-05T09:33:44.993000+00:00 2026/12/05/[$LATEST]3f1a5c3af385461795ddd50bce2ce71c Bedrock response: {"output": {"message": {"content": [{"text": "了解しました。`cloudfront_distribution_id` 自体は、公開情報であり、秘密情報ではないということを考慮に入れると、リスクは低くなります。ただし、セキュリティ上の問題を完全に排除するためには、以下の点を考慮すると良いでしょう。\n\n### 結論\n`cloudfront_distribution_id` は公開情報であり、Gitに含めても基本的に問題ありません。ただし、他の関連する機密情報と組み合わせて使用する場合は、その情報を保護する必要があります。\n\n### 注意点\n1. **関連する機密情報**:\n    - `cloudfront_distribution_id` は単体では問題ありませんが、APIキーや認証トークンなど他の機密情報と組み合わせて使用する場合は、それらを保護する必要があります。\n\n2. **環境変数の使用**:\n    - 環境変数を使用して機密情報を扱うことで、誤ってGitに公開してしまうリスクを軽減します。\n\n3. **適切なアクセス制御**:\n    - CloudFrontのアクセス制御を適切に行い、不正アクセスを防ぐために、オリジンやアクセス権限を適切に設定します。\n\n### 実践例\n```yaml\n#.gitignore\n.env\n\n# 環境変数設定例\n#.env\nCLOUDFRONT_DISTRIBUTION_ID=your_distribution_id\n\n# 設定ファイルの例\n# config.json\n{\n  \"cloudfront\": {\n    \"distribution_id\": \"${CLOUDFRONT_DISTRIBUTION_ID}\"\n  }\n}\n\n# CI/CDパイプライン設定例\n# 環境変数を設定する部分\nsteps:\n  - name: Set up CloudFront Distribution\n    env:\n      CLOUDFRONT_DISTRIBUTION_ID: ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }}\n```\n\n### 結論の再確認\n`cloudfront_distribution_id` 自体は公開情報であり、Gitに含めても基本的に問題ありません。ただし、他の機密情報と組み合わせて使用する場合は、それらを適切に保護する必要があります。環境変数やシークレットマネージャーを使用して、誤って機密情報が公開されないようにしましょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 571, "outputTokens": 480, "totalTokens": 1051, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T09:33:45.010000+00:00 2026/12/05/[$LATEST]3f1a5c3af385461795ddd50bce2ce71c REPORT RequestId: c7f001f5-a8f0-4ae5-893c-10819da04641 Duration: 4659.48 ms     Billed Duration: 5014 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 353.63 ms
```

- 気づき・疑問：  
AWSでは、CloudFront・S3・Cognito・API Gateway・Lambda・CloudWatch Logs・Bedrockのようにサービスが役割ごとに分かれており、それぞれの機能やつながりを理解しながら設計や確認を進めることが重要だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 
- やったこと：  
- 基礎の記録（動作・公開範囲・構成・月額試算）：  
terraform apply は Resources: 36 added, 0 changed, 0 destroyed. で完了。  
curl では認証なしでは API を利用できないことを確認。  

CloudFrontでチャットを使うには Cognito でのログイン認証が必要。  
未ログインでは API は 401 になり、公開 URL があっても認証なしでは使えない。  

ブラウザから CloudFront の URL にアクセスし利用。  
CloudFront が画面配信し、S3 が HTML・JS・画像を保存。  
Cognito が利用者認証を実施。  
API Gateway がトークンを検証して Lambda に渡す。  
Lambda が Bedrock で回答を生成。  
結果を CloudWatch Logs に記録。  

月額試算  
週末土日・1日3時間程度、チャット利用は開発のテストのみ、多くても1日20回のやりとりと仮定する。  
4週換算で約160回/月となり、1回あたり input 571 tokens・output 480 tokens は今回の STEP 5 のログに出ていた実測値を使用。  
リージョンは バージニア北部（us-east-1）。  

Bedrock（Amazon Nova Lite）: input $0.06 / 100万 tokens、output $0.24 / 100万 tokens → 約 $0.0239  
Lambda: 128MB・4.65948秒×160回（約93 GB秒）、$0.0000166667 / GB秒＋$0.20 / 100万リクエスト → 約 $0.0016  
API Gateway: REST API $3.50 / 100万リクエスト → 約 $0.00056  
S3: Standard $0.023 / GB-month（100MB保管）＋GET $0.0004 / 1,000 requests → 約 $0.0024  
CloudWatch Logs: 取り込み $0.50 / GB、保存 $0.03 / GB-month（1MB/月）→ 約 $0.00053  
CloudFront: Free プラン（$0/月、1M リクエスト・100GB 転送）の範囲内 → $0  
Cognito: 月 10,000 MAU まで無料 → $0  
合計：約 $0.029 / 月  

参照：  
Bedrock: https://aws.amazon.com/bedrock/pricing/  
Lambda: https://aws.amazon.com/lambda/pricing/  
API Gateway: https://aws.amazon.com/api-gateway/pricing/  
S3: https://aws.amazon.com/s3/pricing/  
CloudWatch: https://aws.amazon.com/cloudwatch/pricing/  
CloudFront: https://aws.amazon.com/cloudfront/pricing/  
Cognito: https://aws.amazon.com/cognito/pricing/  

- AI ツールを使った箇所と、自分で確かめた範囲：  
不明箇所や実装のアドバイスはAI、自分自身で動作確認、内容の理解。  

- 気づき・疑問：  
AWS はトークン・実行時間・リクエスト・保存・ログなど、課金単位が分かれているため、前提をそろえて見積もる必要がある。また、実際に稼働させるサービスの場合、想定以上の利用があった場合、どの程度の金額の負担増になるか、事前のいくつかのシミュレーションが必要ではないか。特に、LLMのチャットを使用する場合、回答にどのモデルが必要なのか、よく検証しておくことが、コスト面では重要になってくるのではないか。

### 実装 の記録

- 変更したところと理由：
回答にどのような変化があるのかを確認するため、simplechat/lambda/index.py の temperature を変更。

- plan の差分（最後の行と、変わるリソース）：  
Plan: 0 to add, 1 to change, 0 to destroy.   
変わるリソースは aws_lambda_function.chat 、source_code_hash が更新され、update in-place になった。

- 変更の前後の結果（同じ質問での違い）：  

変更前（temperature 0.7）：  
表現がやや緩やかで、一般的な注意書きとして答える傾向があった。  
（ただし、LLMの回答自体が正しいものだとは言えない）  

回答抜粋：  
CloudFront ディストリビューションIDを公開する際には、いくつかのセキュリティリスクが関連します。以下に主なリスクとその対策を示します。機密情報を環境変数に格納し、Gitに含めないようにすることが推奨されます。CI/CDパイプラインやローカル開発環境で環境変数を設定します。  

変更後（temperature 0.3）：  
やや断定的で、同じ内容でも言い切る形が増えた。  
（ただし、LLMの回答自体が正しいものだとは言えない）  

回答抜粋：  
`cloudfront_distribution_id` をGitに公開することは、潜在的なセキュリティリスクをもたらす可能性があります。`cloudfront_distribution_id` のような機密情報をGitに含めないでください。環境変数やシークレットマネージャー（例：AWS Secrets Manager、HashiCorp Vault、Travis CIのシークレット変数など）を使用して管理しましょう。  

- 戻し方と、戻した結果：  
git restore simplechat/lambda/index.py で temperature を 0.7 に戻し、再度 terraform plan -out=day7.tfplan と terraform apply day7.tfplan を実行。  
結果、Apply complete! Resources: 0 added, 1 changed, 0 destroyed. となった。

### 発展1 の記録

- 接続先と、使ったモデル：Gemini API （gemini-3.5-flash-lite）  
- API の仕様（認証・リクエストとレスポンスの形）：   
認証は x-goog-api-key を使う。  
リクエストは contents / role / parts の形で送り、レスポンスは candidates[0].content.parts[0].text に本文、usageMetadata にトークン数が入る。  
curl を実行し、candidates[0].content.parts[0].text と usageMetadata が返ることを確認した。 

- API キーの渡し方：  
curl では x-goog-api-key: $GEMINI_API_KEY として渡した。  
Lambda 側では aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY" で Secrets Manager に保存し、GEMINI_SECRET_ARN を Lambda の環境変数に渡して読み出した。

- 観測した失敗と、その原因・修正の根拠：  
途中で AWS の SSO トークンが期限切れになり、terraform plan が No valid credential sources found で失敗した。
aws sso login --use-device-code --profile lecture-practical-ai-engineering をやり直し、
export AWS_PROFILE=lecture-practical-ai-engineering を設定してから再実行したところ解消。

- 動作の結果（Lambda のログなど）：
```bash
aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Gemini usage" ?REPORT ?Error'
2026-12-05T13:53:59.474000+00:00 2026/12/05/[$LATEST]0bb3c2f49d69458c9a1a2e0b8d875000 Using model: gemini-3.5-flash-lite
2026-12-05T13:54:01.652000+00:00 2026/12/05/[$LATEST]0bb3c2f49d69458c9a1a2e0b8d875000 Gemini usage: {"promptTokenCount": 9, "candidatesTokenCount": 39, "totalTokenCount": 48, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 9}], "serviceTier": "standard"}
2026-12-05T13:54:01.655000+00:00 2026/12/05/[$LATEST]0bb3c2f49d69458c9a1a2e0b8d875000 REPORT RequestId: 92d3187e-5653-473c-817e-133660a7b867 Duration: 3972.84 ms     Billed Duration: 4312 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 338.86 ms
```
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）   
 Plan: 0 to add, 1 to change, 1 to destroy.  
 Using model: us.amazon.nova-lite-v1:0

```bash
aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT ?Error'
2026-12-05T14:14:03.598000+00:00 2026/12/05/[$LATEST]b5c5a0ee883a40e6b224da70aabbdd22 Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:14:04.573000+00:00 2026/12/05/[$LATEST]b5c5a0ee883a40e6b224da70aabbdd22 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！何か質問がありますか？お手伝いできることがあれば、どうぞお気軽に教えてください。例えば、勉強に関する質問、日常生活のアドバイス、技術的なサポート、趣味や興味に関する情報など、何でも構いません。具体的な質問をいただければ、より適切な回答を提供できるでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 80, "totalTokens": 82, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:14:04.579000+00:00 2026/12/05/[$LATEST]b5c5a0ee883a40e6b224da70aabbdd22 REPORT RequestId: 29fc9300-5b2d-4e23-93fe-dbdaee3f0af5 Duration: 2727.66 ms     Billed Duration: 3058 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 329.44 ms
```

### 発展2 の記録

実施しなかった。

## 片付け

- 片付けの状況：済

- `terraform destroy` の最後の行：  
Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：  
Versions: 31 件を削除しました。
DeleteMarkers: 19 件を削除しました。
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。