# 第8回 解答

## 演習

- STEP 1〜3 の判定（合格／不合格）：  
STEP1 合格：退行ケースはすべて合格しました  
STEP2 不合格：退行ケースのうち 3 件が不合格です。  
STEP3 合格：退行ケースはすべて合格しました

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：  
不合格の原因は、回答に「第 N回・PDF p.N」という出典と根拠を明記する指示を削除したことで、回答が出典ルールに関する判定を満たせなくなったから。

Parameters 抜粋   
```
instructions_sha
出典の指示なし：f5b3ae3f5037
元の指示　　　：b922c00126d0
```
Artifacts 抜粋   
```
"checks": {
  "citation": false,
  "searched": true,
  "no_search_error": true,
  "expected_lecture": false
},
"search_errors": [],
"retrieved": [
  [1, 32],
  [1, 34],
  [1, 37],
  [1, 51],
  [1, 54]
]
```
- 気づき・疑問：  
pytestに加えて、実際のLLMを使った評価ゲートやMLflowによる比較・トレースの確認が重要。

## 宿題

- 発展

- やったこと：  
GitHub Actionsを利用して、PR作成時に品質ゲートを自動実行する仕組みの実装。  
検証用ブランチ lec08-gate-test を作成し、app/agent.py から出典に関する指示を1行削除してPRを作成。  
その後、GitHub Actionsによる自動検査を実施。  
不合格を確認した後、git revert --no-edit HEAD で変更を元に戻し、git push して同じPRで再検査を実施。  

- 結果：  

【変更前：出典の指示を削除】

段階0
```
[判定] 段階0は合格です（段階1は走らせていません）
```

段階1
```
[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
Error: Process completed with exit code 1.
```

【変更後：出典の指示を元に戻した】


段階0
```
[判定] 段階0は合格です（段階1は走らせていません）
```

段階1
```
[判定] 合格：退行ケースはすべて合格しました
```

- 気づき・疑問：  
通常のpytestでは検出できない回答品質の低下を、LLMによる評価ゲートで検出できる。  
GitHub Actionsを利用することで、PR作成時に品質検査を自動実行できる。  

ブランチ保護  
保護対象のブランチへの直接変更を制限し、PR経由での変更を必須にする。  
GitHub Actionsの品質ゲートを必須に設定し、合格しなければマージできないようにする。  
（Settings → Branches で設定）  

CODEOWNERS  
.github/CODEOWNERS を作成し、品質ゲートに関係するファイルの管理者を指定する。  
ブランチ保護設定で Require review from Code Owners を有効にする。  
CODEOWNERS自体も保護対象にし、変更時には管理者のレビューと承認を必須にする。  
（ .github/CODEOWNERS ファイルを作成し、管理者のGitHubユーザー名を記載、管理者のレビューを必須に設定）  
