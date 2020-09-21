# Unity Android 10 での ビルド方法について
Googleからのアナウンスより11月以降 Androidのアプリケーションを提出する場合
Android アプリケーションのTarget APIを29 以上にする必要があります。　
(Unityではない、アプリケーションの場合は[こちら](https://github.com/RakutenReward/RakutenRewardSDK/wiki/Android-10-%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6))

Android 10への以降に伴いリワードSDKにおきましてもAndroid 10用のライブラリを使用しておりまして、別途依存関係を入れていただく必要がございます。


# 依存関係の解消方法
リワードSDKでは以下のAndroidライブラリを追加で入れる必要があります

`
implementation 'androidx.appcompat:appcompat:1.0.0'
`
必須ではないが入れると広告の最適化などに有効です  
`
implementation 'com.google.android.gms:play-services-ads-identifier:17.0.0'
`


## UnityよりAndroid Studio用のプロジェクトへエクスポートして build.gradle に依存関係を


## gradle template を利用して依存関係を解消し、UnityでのAndroidのアプリケーション(.apk)を作成する　
こちらの方法では一度、Android Studioのプロジェクトにエクスポートしていただく必要はありません。



## Unity Plugin Unity External Dependency Manager を使う
詳細はこちらです([Unity Plugin Unity External Dependency Managerを使った Google ライブラリの依存関係解消について](https://github.com/RakutenReward/RakutenRewardSDK/wiki/Unity-Plugin---Unity-External-Dependency-Manager%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F-Google-%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E4%BE%9D%E5%AD%98%E9%96%A2%E4%BF%82%E8%A7%A3%E6%B6%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6))