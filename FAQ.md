#  よくある質問

## SDK 組み込みに関するよくある質問
- [iOS, Objective-Cでアプリを開発していますがSwiftの設定が必要なのはなぜですか？](#swiftsetting)
- [iOS, XCodeの対応バージョンはいくつですか？](#swiftversion)
- [iOSのATSの設定に関して、どうしてjp、comを例外に指定しているのですか？](#ats)
- [Unity Androidで、他のライブラリを使っていてActivityを継承できないのでリワードSDKを組み込むことができない](#unityactivity)
- [Objective-Cでアプリを開発していますが(dyld: Library not loaded: @rpath/libswiftCore.dylib Referenced from: /private/var/containers/Bundle/Application/5AF9EB03- 8E9D-400A-963E-130D4896BF6E/NewRewardSDKSampleAppObjC.app/Frameworks/ RakutenRewardSDK.framework/RakutenRewardSDK Reason: image not found)というようなエラーが出ます](#objcswift)
- [ミッションの達成状況をSDKから取得することはできますか？](#missionsdk)
- [ドキュメントにリワードポータルへのアクセスが必須とありますがどうしてでしょうか？また何をすればよいですか？](#portalaccess)
- [他のライブラリとの競合に関して](#otherlib)
- [Android 4.xのサポートに関して](#android4)
- [位置情報の取得について](#locationapi)
- [SDKの解除およびミッション停止について](#sdkstop)
- [組込みによって、アプリサイズに影響がありますか？アプリに追加で必要な容量はどれくらいですか？](#Size)
- [UnitのiOSでのシミュレータについて](#iossimulator)


***

<h3 id="swiftsetting"> iOS, Objective-Cでアプリを開発していますがSwiftの設定が必要なのはなぜですか？</h3>
楽天リワードSDKは最新版のSwiftで書かれたUniversal Frameworkです。
アプリをObjective-Cで開発されている場合はSwiftのコンパイル設定などが必要になります。詳しくはドキュメントをご参照ください。


<h3 id="swiftversion">iOS, XCodeの対応バージョンはいくつですか？</h3>
iOSは、8以上、9.1以上を対象としています。SDKではiOSは過去2バージョンを、XCode過去2バージョン(マイナーバージョンを含めて)をめどにサポートをする予定です。
(最新版のSwiftに対応させるため。)

<h3 id="#ats">iOSのATSの設定に関して、どうしてjp、comを例外に指定しているのですか？</h3>
楽天リワードのページは全てhttps対応をしているのですが広告主様のページ先や各種リンク先など対応していないページやページに埋め込まれているトラッキングツールなどが対応していないためこのような対応をお願いしております。

こちらは広告の対応を含めて鋭意対応してまいりますのでよろしくお願いします。
セキュリティ上どうしても必要な場合は別途お問い合わせください

<h3 id="#unityactivity">Unity Androidで、他のライブラリを使っていてActivityを継承できないのでリワードSDKを組み込むことができない</h3>
UnityのAndroidのプラグインをご利用の場合にすでに他のライブラリなどでActivityを使用していて楽天リワードのBaseNativeActivityを継承できない場合がございます。

その場合別途Activityを作っていただくかもしくはご利用のActivityに楽天リワードの機能を実装していただく必要があります。

こちらプラグインのソース例の[リンク](https://reward.rakuten.co.jp/documentation/newsdk-unity-plugin-source.php)です。こちらを参考に開発者様の方で既存のActivityとの統合などをしていただく必要があります。

<h3 id="#objcswift">Objective-Cでアプリを開発していますが(dyld: Library not loaded: @rpath/libswiftCore.dylib Referenced from: /private/var/containers/Bundle/Application/5AF9EB03- 8E9D-400A-963E-130D4896BF6E/NewRewardSDKSampleAppObjC.app/Frameworks/ RakutenRewardSDK.framework/RakutenRewardSDK Reason: image not found)というようなエラーが出ます</h3>

楽天リワードSDKはSwiftのFrameworkを Objective-CからSwiftを読み込む場合Swiftに関する設定を行う必要があります。詳しい設定の情報は組み込みのドキュメンテーションをご参照ください。

<h3 id="#missionsdk">ミッションの達成状況をSDKから取得することはできますか？</h3>
申し訳ありませんがこちらはSDKのAPIでは提供しておりません。

<h3 id="#portalaccess">ドキュメントにリワードポータルへのアクセスが必須とありますがどうしてでしょうか？また何をすればよいですか？</h3>
リワードSDKでは楽天リワードへのログインやミッションの達成状況、ポイント数などをユーザ様にお知らせするためにリワードポータルへのアクセスへのご対応をお願いしております。

開発者様には楽天リワードSDKが用意しておりますポータルボタンをご利用していた開くか開発者様ご自身で用意されたUIからリワードポータルへアクセスするAPIをコールしていただいてユーザ様がアクセスできるようにすることをお願いします。

<h3 id="#otherlib">他のライブラリとの競合に関して</h3>
リワードSDKではAndroid、iOSが提供しているライブラリに関しましては検証を行なっておりますが、他のサードパーティとのライブラリの競合に関しましては各開発者様の責任でご対応していただきますようお願いいたします。

<h3 id="#android4">Android 4.xのサポートに関して</h3>
SSL/TSLのサポートバージョンによるセキュリティリスクのため、2018/09/17 をもちましてAndroid4系のサービス提供を終了いたします。開発者様におかれましては, Android 4のアプリをサポートする場合 SDKは組み込むことができますが、Android 4をご利用のユーザ様はリワードサービスをご利用になることができません。

<h3 id="locationapi">位置情報の取得について</h3>
リワードSDKでは広告の最適化のため位置情報の取得を行なっていますが、ユーザ様のみならず開発社様側で位置情報のパーミッションやAPIを呼び出したくない場合、オフにすることができます。詳しくは iOSは(<a href="https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK-iOS-%E6%A9%9F%E8%83%BD%E8%A9%B3%E7%B4%B0">詳細機能(iOS)</a>)の(位置情報の設定について), Android は
(<a href="https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK-Android-%E6%A9%9F%E8%83%BD%E8%A9%B3%E7%B4%B0">詳細機能(Android)</a>),
Unity は(<a href="https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK-Unity-Plugin-%E8%A9%B3%E7%B4%B0%E6%A9%9F%E8%83%BD">詳細機能(Unity)</a>)
をご覧ください。
(iOS バージョン6.0.2 Android バージョン4.3.0　以降では自動的に取得する機能を廃止いたしました。広告機能でご利用の場合、アプリ側で取得し別途提供のAPIで送信していただく必要があります)

<h3 id="sdkstop">SDKの解除およびミッション停止について</h3>
御社サービス都合等で、SDKのご利用を終了ないしはミッションを停止したい場合につきましては、大変お手数ではございますが<b><u>遅くとも15営業日前までに</u></b>必ずご連絡ください。
詳しくは<a href="https://rak.box.com/s/g9u7om385f4n65olmnkhwwpiiqubakdf">ご利用規約</a>および<a href="https://rak.box.com/s/4u3m32csde8tburl1gd8rjphx6astggd">詳細なフロー</a>をご確認ください。

<h3 id="Size">組込みによって、アプリサイズに影響がありますか？アプリに追加で必要な容量はどれくらいですか？</h3>
楽天スーパーポイント SDKは、アプリに大きなサイズの追加を必要としません。開発時に関連ライブラリを含め、iOS SDKは23.3 MB、Android SDKは506 KBを必要としますが、アプリサイズがこのサイズになるわけではありません。ビルド時に楽天スーパーポイント SDKもコンパイル、圧縮されるため、導入先アプリのサイズに大きく影響を及ぼすことはございません。

<h3 id="iossimulator">UnitのiOSでのシミュレータについて
Unity では、現在シミュレーターは iOS 14以上をサポートしております。 iOS 12のシミュレーターでは GPUのサポート関係により適切に使用できません、また iOS 13では
オーディオの問題があり、こちらも適切に使用できません。詳しくは、Apple の[ウェブサイト](https://developer.apple.com/forums/thread/651659)でご確認ください。
実機では問題なく動作致します。


<h3>お問い合わせ先：</h3>**各営業担当**　または　<a href="https://reward.faq.rakuten.ne.jp/app/ask/">**弊社お問い合わせ窓口**</a>まで