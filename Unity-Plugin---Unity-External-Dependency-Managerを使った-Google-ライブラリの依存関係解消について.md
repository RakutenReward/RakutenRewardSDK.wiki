# 背景
楽天リワードSDKのAndroid版ではGoogle の appcompat-v7 ライブラリを使用しています。 
この依存関係を解消するのに gradle の build.gradle に([Androidの導入手順](https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK-Android-%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86))と同様の記述をすることでappcompatを導入することが可能です。
その場合、

# External Dependency Manager for Unity
こちらのプラグイン([リンク](https://github.com/googlesamples/unity-jar-resolver)) を使って Unity
の設定のみで上記のライブラリの依存を解消することが可能です。(こちらの方法だと、直接Googleのライブラリを取り込むので、
Unity 2018で選択可能な "Internal" の方法でもビルドが可能です。

## 手順
External Dependency Manager for Unity の詳細な使い方に関しては上記のリンクをご確認ください。

### ダウンロード　
こちらは Unity のパッケージとなっております。
Githubのリリースのタブのバージョン情報の[ページ](https://github.com/googlesamples/unity-jar-resolver/releases/tag/v1.2.153)からダウンロード情報が記載されております。
例([ダウンロードリンク](https://github.com/googlesamples/unity-jar-resolver/raw/v1.2.153/external-dependency-manager-1.2.153.unitypackage))
こちらの Unity パッケージを取り込みます。　(パッケージのインポートはダブルクリックで可能です)

## 設定の追加
External Dependency Manager for Unity の設定ファイル（.xml）を以下のように作成します(名前は*Dependencies.xmlとします)。
```xml
<dependencies>
  <androidPackages>
    <androidPackage spec="com.android.support:appcompat-v7:28.0.0" />
  </androidPackages>
</dependencies>
```
28.0.0 のところはご利用のAndroid SDKのバージョンに依存します。
Unity のメニュー
"Edit" -> "Project Setting" -> "Android Target API Level" でご確認ください

![Unity Android Target API Level](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc%2FUnity%2FUnityAndroidResolver.png)


作成したファイル例えばGoogleServiceDependencies.xml
をUnity プロジェクトの Assets/Editor/ の下に入れます。

## 依存関係の解消
Unity のメニューより"Assets" -> "External Dependency Manager for Unity" -> "Android Resolver" -> "Resolve"
を選択します。
これにより自動的に上記のライブラリおよび必要な依存関係すべてを Assets/Plugins/Android/ の下にすべてダウンロードします。

これで通常通りのビルド方法でビルドが可能になります。　
















