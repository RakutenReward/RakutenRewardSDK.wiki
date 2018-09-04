# APIドキュメンテーション
バージョン2.2.1

([https://reward.rakuten.co.jp/documentation/apidocs/Android/2.2.1/javadoc/index.html](リンク))

バージョン2.3

([https://reward.rakuten.co.jp/documentation/apidocs/Android/2.3/javadoc/index.html](リンク))

# 詳細な機能について
## RakutenRewardクラス
アプリからSDK側の情報を取得する場合、RakutenRewardクラスの下記のプロパティにアクセスしてください。

| プロパティ  | 型 | 説明 |
|---|---|---|
| status  | Status  | リワード機能の状態  |
| user  | RakutenRewardUser  | ユーザの情報(ポイント、ログイン状態など)  |
| optedOut  | Boolean  | リワード昨日の opt-in/out 設定  |
| uiEnabled  | Boolean  | 通知UIの表示/非表示設定  |
| version  | String  | SDKのバージョン  |

## Status
Statusはリワード機能の状態を返す enum で、下記のように定義されています。

```
package jp.co.rakuten.reward.rewardsdk.api.status;

public enum Status {
    ONLINE,
    OFFLINE,
    APPCODEINVALID
}
```

| 値  | 説明 |
|---|---|
| ONLINE  | リワード機能は正常に動作しています |
| OFFLINE  | 通信またはその他の問題により、リワード機能は正常に動作していません |
| APPCODEINVALID  | AppCodeが不正のため、リワード機能は正常に動作していません |


RakutenRewardStatusの値は、下記のように取得することができます。
```
Status status = RakutenReward.getInstance().getStatus();
```

## Version
SDKのバージョンはString形式で定義されています。例) "1.0"
下記の方法でSDKのバージョンを取得することができます。

```
String sdkVersion = RakutenReward.getInstance().getVersion();
```

## OptedOut
ユーザはポータルの設定画面から、リワード機能をオプトアウト(無効化)


## uiEnabled



***

# RakutenRewardUser クラス
RakutenRewardUser クラスはユーザ情報を持つクラスで、下記のプロパティにアクセス可能です。

# その他の機能について
## 楽天会員のサインページの表示をコードから行う
```
RakutenReward.getInstance().openSignin();
```



