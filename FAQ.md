#  よくある質問

## SDK 組み込みに関するよくある質問
- [iOS, Objective-Cでアプリを開発していますがSwiftの設定が必要なのはなぜですか？](#swiftsetting)
- [iOS, XCodeの対応バージョンはいくつですか？](#swiftversion)
- [iOSのATSの設定に関して、どうしてjp、comを例外に指定しているのですか？](#ats)
- [Unity Androidで、他のライブラリを使っていてActivityを継承できないのでリワードSDKを組み込むことができない](#unityactivity)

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





