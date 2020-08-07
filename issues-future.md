# 今後の課題について
色々と修正しないといけない課題の一覧（上から優先度が高い）

## セキュリティについて
* sshのポート変更する
* CloudFront, WAFの導入もしたい
* CloudWatchメトリクスやCloudWatch LogsからのSNSを用いたアラート実装

## CodeDeploy Blue/Greenデプロイへの変更が必要
本番環境は、CodeDeployのデプロイ方式をBlue/Greenデプロイにすることで、ダウンタイムを減らす。

## CodePipelineの本番環境のデプロイについて
現状はブランチにプッシュされたときにデプロイまで自動で行われる。
そのため本番環境では意図しない変更内容がデプロイされる可能性もある。

解決方法は、CodePipelineのステージに承認(Approval) ステージを追加すること。デプロイ前にSNSで管理者に通知を送り、管理者が承認することでデプロイが続行されるという仕組み。


## 自動デプロイに少し時間がかかる
CodeDeployによるデプロイが数分くらい時間がかかる。
Webpackのビルドが無い場合はもう少し早くなるかもしれない。
デプロイが終わったらSNSで通知を飛ばすなどの実装が必要。

## ミドルウェアの変更に手間がかかる
現状ApacheやPHPの設定が商用環境向けになってない

チューニングしたり設定変更したりする場合、

1. `init-ec2.cf.yaml`のユーザーデータを編集するか、直接SSH接続してEC2内で操作する
ユーザーデータを編集した場合、既存のCFnスタック（EC2ForProvisioning）がある場合は削除→スタック再作成が必要。
2. 変更したEC2からAMIを新しく登録する。`.env`の`LatestAmiId`も更新をする
3. 既存のCFnスタックを更新する（`php cli/run stack:update <target>`）

という流れで作業するので、少し手間がかかる

## ユーザーデータ変更時のAMI作成を自動化したい
init-ec2.cf.yamlのユーザーデータ変更後に、スタック作成してAMI作成するまでに少し時間がかかるので、一連の作業を自動化したい

自動化プロセスの流れ（メモ）

- Symfony Processで `$ aws cloudformation list-stacks --stack-name DonfaiEC2ForProvisioning-test` 実行
- 実行したjson結果を`json_decode()`
- OutputsにあるEC2インスタンスIDを取得
- Symfony Processの`waitUntil()`メソッドで `$ aws ec2 describe-instance-status --instance-id <EC2インスタンスID>` 実行（その実行した結果を`json_decode()`）
- `waitUntil()`のコールバック関数により、EC2の`SystemStatus`がokになった時点で、`$ aws ec2 create-image --instance-id <EC2インスタンスID> --name "ac-donfai-image"` でAMIを作成する

[Symfony Processの参考リンク](https://symfony.com/doc/current/components/process.html#running-processes-asynchronously)
[EC2のステータスを取得するCLIコマンドの参考リンク](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-status.html)
[AMI作成するCLIコマンドの参考リンク](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-image.html)

## CloudFormationテンプレートのCI実装したい
CloudFormationテンプレートをテストするためのCI環境が無いので、スタックを作成して実際に環境作ってからじゃないと確認ができない

## テンプレートが複雑になってきてるので、Terraformへ移行も検討した方が良い
CFnだと下記のようなデメリットがある

* CIの構築が別途必要
* スタックポリシーをしっかり設定しないと誤って環境を更新してしまうリスクなどもある
* ファイルを分割して分かりやすくしたとしても、渡す環境変数が増えたりリソースが増えると、yamlテンプレートが冗長で若干分かりづらい内容になる

Terraformへ移行すると下記のようなメリットがある

* 拡張性が高い（柔軟な文法 & AWS以外のサービスにも対応）
* テンプレートを適用する前に`plan`の実行で変更内容を確認することができる → 環境を誤って更新したり消したりといったことを防げる
* Terraform Cloudを使うことで、CI連携が簡単にできる