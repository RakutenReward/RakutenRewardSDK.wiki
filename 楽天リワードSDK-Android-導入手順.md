# スタートガイド

## 動作環境について
楽天リワードSDKは、Android 4.0 以上をサポートしています。
(2018/09/17) Android 4.x に対するサポートを終了いたします。
楽天リワードSDKバージョン2.3ではAndroid 4向けアプリの組み込みは可能ですが、ユーザはリワードサービスを利用できません。

***

## SDKをAndroidのプロジェクトにインポートする

### SDK(jarファイル　)をプロジェクトにコピーする
以下ではlibsフォルダーにコピーしています


### build.gradle を修正する
SDKは Google の appcompat-v7 ライブラリを使用しています。

```
dependencies {    
   implementation files('libs/rakutenreward-2.3.jar')      
   implementation 'com.android.support:support-v4:27.0.0'     
}
```
 
gradleに関する記述の詳細は[Gradle ユーザガイド](https://docs.gradle.org/current/userguide/userguide.html)をご覧ください。

#### 楽天リワードSDKバージョン2.0以上をご利用の方へ(オプショナル)
楽天リワードSDKバージョン2.0以上をご利用の場合、Google Mobile Ads を使用し広告ID を使用した広告配信を行なっております。
そのため以下の Google Play Service SDK のご利用をおすすめします。

```
dependencies {    
    compile 'com.google.android.gms:play-services-ads:xx.x.x'    
}
```

10以上のバージョンをサポート、Ad SDKの機能をご利用の場合11以上を推奨いたします。


### AndroidManifest.xml の編集
SDKはインターネットへのアクセスを必要とするため、下記のパーミッションを追記してください。
```
<!-- Network permission -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

またAd SDKの機能をご利用の場合は以下の位置情報に関するパーミッションを追加してください。
```
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_UPDATES" />
```

### Activity 及び App Key（AppCode） の設定
```
<application>
 <!-- Reward Related Activity -->
    <activity android:name="jp.co.rakuten.reward.rewardsdk.api.activity.RakutenRewardSDKActivity"></activity>
    <activity android:name="jp.co.rakuten.reward.rewardsdk.api.activity.RakutenRewardBrowserActivity"></activity>
    
 <!-- Reward SDK application key -->
    <meta-data android:name="jp.co.rakuten.rewardsdk.appcode" android:value="{YOUR_APPLICATION_KEY}" />
    ...
</application >
```

{YOUR_APPLICATION_KEY}の部分に開発者ポータルで発行したアプリケーションのApp Keyを使用します。

### Proguard の設定
SDKの一部のコードに対し、ProGuardの例外設定を行う必要があります。
下記をアプリケーションでご使用のProguard設定ファイル(例: proguard-rules.pro) に追記してください。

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
```
#### 楽天リワードSDKバージョン2.0以上をご利用の方へ
Google Play Service SDKをご利用でない場合は以下の記述が必要になります。
```
-dontwarn jp.co.rakuten.reward.rewardsdk.**
```

***

## リワードSDKの使用方法(SDKの初期化)
リワード機能の使用方法(SDKの初期化の方法)は2通りあります。
1つはActivityクラスを継承した**RakutenRewardBaseActivity**クラスを継承したActivityを利用する方法
もう1つはご利用のActivityなどに**RakutenRewardLifecycle**のメソッドを直接呼ぶ方法です。

### RakutenRewardBaseActivity　を継承する
```
import jp.co.rakuten.reward.rewardsdk.api.activity.RakutenRewardBaseActivity;

public class MainActivity extends RakutenRewardBaseActivity {
```

**RakutenRewardBaseActivity**クラスは、自身のonCreate, onStart, onResume, onPause, onDestroy メソッド
を利用して処理を行います。よってこれらのメソッドをオーバーライドする際は、下記のように親クラスのメソッドを呼ぶのを
忘れないでください。
※RakutenRewardBaseActivityは、リワード機能にアクセスする全てのActivityで継承する必要があります。

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    ...
}

@Override
public void onStart() {
    super.onStart();
    ...
}

@Override
public void onResume() {
    super.onResume();
    ...
}

@Override
public void onPause() {
    super.onPause();
    ...
}

@Override
public void onDestroy() {
    super.onDestroy();
    ...
}
```

### RakutenRewardLifecycle クラスを使用する
Activityがすでに他のクラスを継承しているなどの理由により継承が難しい場合は、下記のように
**RakutenRewardLifecycle**のメソッドを直接呼ぶことでリワード機能が使用可能になります。
※リワード機能にアクセスする全てのActivityで下記のメソッドを呼ぶ必要があります。

```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    RakutenRewardLifecycle.onCreate(this);
}

@Override
protected void onStart() {
    super.onStart();

    RakutenRewardLifecycle.onStart(this);
}

@Override
protected void onResume() {
    super.onResume();

    RakutenRewardLifecycle.onResume(this);
}

@Override
protected void onPause() {
    super.onPause();
    RakutenRewardLifecycle.onPause(this);
}

@Override
protected void onDestroy() {
    super.onDestroy();
    RakutenRewardLifecycle.onDestroy();
}
```

## ミッションの達成について

