# スタートガイド
こちらは、楽天リワードSDKをご利用の開発者様で、アプリネイティブ広告をご利用のためのガイドになります。
動作環境は楽天リワードSDKのドキュメントをご参照ください。([楽天リワードSDK](https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK-Android-%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86))
こちらの機能はSDK4.1バージョン以降になります。

## 導入手順 
1. アプリケーションを開発者ポータルに登録する([開発者ポータル](https://developer.reward.gl.rakuten.co.jp/main))  
2. SDKをダウンロードページよりダウンロードする([SDKダウンロード](https://reward.rakuten.co.jp/documentation/newsdk-download-links.php))
3. 開発者ポータルよりミッションを登録する(アプリごとにキーを取得する)
4. SDKをプロジェクトにインポートする
5. SDKを初期化する(初期化処理を行う)
6. Adのレイアウトをアプリに追加する

## SDKをAndroidのプロジェクトにインポートする
### SDK(aarファイル)をプロジェクトにコピーする

### build.gradle を修正する
楽天リワードSDKのAd機能では、いくつかの Google Play Service ライブラリを使用しています。
(バージョンは11以上を推奨します)
例)

```
implementation files('libs/rakutenreward-4.1.aar')
implementation 'com.android.support:appcompat-v7:26.0.0'
implementation 'com.google.android.gms:play-services-ads:11.8.0'
implementation 'com.google.android.gms:play-services-location:11.8.0'
```

Google のライブラリを使用する場合 maven のリポジトリを追加する必要があります。

```
repositories {
    maven { url "https://maven.google.com" }
}
```

もし gradle 3.x 以上をご利用の場合は以下になります。

```
repositories {
    google()
}
```

### AndroidManifest.xml の設定

```
```

加えて、SDKで使用するActivityの追加が必要です。

```
```

### Proguardの設定
SDKの一部のコードに対し、ProGuardの例外設定を行う必要があります。 下記をアプリケーションでご使用のProguard設定ファイル(例: proguard-rules.pro) に追記してください。

```
# Reward SDK
-keepattributes *Annotation*
-keepattributes Signature
-keep class jp.co.rakuten.reward.rewardsdk.api.** {
 public <fields>;
 public <methods>;
}

-keep public enum jp.co.rakuten.reward.rewardsdk.api.status.** {
 **[] $VALUES;
 public *;
}

# Ad SDK
-keep class jp.co.rakuten.reward.rewardsdk.ui.ads.** {
 public <fields>;
 public <methods>;
}
```

## SDK の初期化
SDKの初期化に関しましては、[楽天リワードSDK導入マニュアル](https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK-Android-%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86)を参照してください。

## Android 6 のパーミッションの設定について



## SDKが提供する広告のサイズ
SDKでは3つのバナータイプとインタースティシャルタイプの広告を提供いたします。

| プロパティ  | 型 | 説明 |
|---|---|---|
| status  | Status  | リワード機能の状態  |
| user  | RakutenRewardUser  | ユーザの情報(ポイント、ログイン状態など)  |


## バナータイプの広告を利用する
### XML レイアウトをご利用の場合

### コードで追加する場合



## インタースティシャルタイプの広告を提供する






