# スタートガイド

## 動作環境について
楽天リワードSDKは、iOS 8 およびXCode 9.0 以上をサポートしています。
SDKはSwiftのFrameworkとして実装されています。Swiftのバージョンによる問題や
Objective-C, Objective-C++をご利用の場合は別途Swift用の設定が必要になります。

| SDKのバージョン  | XCodeのバージョン | Swiftバージョン |
|---|---|---|
| 3.0.0  | 9.0  | 3.0  |
| 3.2.2 - 3.2.3  | 9.1, 9.2  | 4.0  |
| 3.3.0 - 3.3.1  | 9.3  | 4.1  |

3.0.0に関しましては、2018/5/9 に提供を終了いたしました。

## SDKをプロジェクトにインポートする
"RakutenRewardSDK.framework" を "Embed Framework"　に追加する。

## Objective-Cでアプリケーションを開発し散る場合
Swift の Framework を読み込むために”Build Settings”で Swift のコンパイルに関する設定をする必要が
あります。
“Always Embed Swift Standard Libraries” を Yes に設定します。

## Objective-C++ でアプリを開発している場合
Objective-C での設定に加えて、Objective-C++ で Swift のヘッダーを読み込むのに必要な場合があり ます。(RewardSDK.h ではなく RewardSDK-Swift.h)

```
#import <RakutenRewardSDK/RakutenRewardSDK-Swift.h>
```
## ATSの設定
SDK を使用する上で、いくつかのドメインに対して ATS の設定が必要になります。
下記のドメイン に対して、ATS の例外設定を追加してください。
(こちらに設定している理由は広告主様のページがSSL設定をしていないケースがあるからです)
* jp
* net

## リワードSDKの使用方法(SDKの初期化)
SDK を組み込んだら、AppDelegate クラスに下記のコードを記載してください。 
※“**YOUR_APP_CODE”**の部分を開発者ポータルで発行したアプリケーションのApp Key に置き換えてください。

### Swift
```
import RakutenRewardSDK
class AppDelegate: UIResponder, UIApplicationDelegate {
  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: 
    [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    RakutenReward.sharedInstance.startSession(appCode: "YOUR_APP_CODE")
    return true
  }
  func applicationWillEnterForeground(_ application: UIApplication) { 
    RakutenReward.sharedInstance.startSession(appCode: "YOUR_APP_CODE")
  } 
}
```

### Objective-C
```
#import <RakutenRewardSDK/RakutenRewardSDK.h> 

- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  [[RakutenReward sharedInstance] startSessionWithAppCode:@"YOUR_APP_CODE"]; return YES;
}
- (void)applicationWillEnterForeground:(UIApplication *)application { 
  [[RakutenReward sharedInstance] startSessionWithAppCode:@"YOUR_APP_CODE"];
}
```

## ミッションの達成について




