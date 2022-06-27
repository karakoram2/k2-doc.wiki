売買のslack通知をする際のURL取得手順を記載する

# 1. slackをインストール・アカウント作成

# 2. 自動売買のslack通知用のチャンネルを作成

## 2-1. slackの左側のチャンネル一覧の「チャンネルを追加する」を押下し、「新しいチャンネルを作成する」を押下

<img width="282" alt="image" src="https://user-images.githubusercontent.com/29446299/175873641-458249a5-edaa-429b-a402-c6b7119cf4b0.png">

## 2-2. 名前と説明を記載し、「作成」を押下

<img width="504" alt="image" src="https://user-images.githubusercontent.com/29446299/175873892-e7344ee6-e2c1-42f5-9cd2-32e71ec31f71.png">

## 2-3. 以下のポップアップが表示されるが、追加不要なので、閉じる

<img width="599" alt="image" src="https://user-images.githubusercontent.com/29446299/175874001-9248223c-40e0-4947-a028-85360f49f498.png">

# 3. slackでIncoming Webhookの設定をする

[Incoming Webhookの設定ページ](https://my.slack.com/services/new/incoming-webhook/)へアクセスする

## 3-1. 投稿投稿先のチャンネルを選択

<img width="1016" alt="image" src="https://user-images.githubusercontent.com/29446299/175874423-df5dd217-2154-4040-9e52-27dc9d4ab417.png">

## 3-2. 「Incoming Webhookのインテグレーションを追加」を押下

<img width="960" alt="image" src="https://user-images.githubusercontent.com/29446299/175874568-3a16012b-fd79-4310-b831-730c49e3abee.png">

## 3-3. 正常に追加されると以下の画面に遷移するので、「Webhook URL」に、記載のURLをコピー
例) https://hooks.slack.com/services/xxxxxxx/xxxxxxxx/xxxxxxxxxxx

<img width="983" alt="image" src="https://user-images.githubusercontent.com/29446299/175874747-a07a72a2-9e7f-4acb-b157-f6552be181e3.png">


# 4. 「3-3」でコピーしたURLをシステム管理者へ連携する
