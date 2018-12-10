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
| 5.0 | 10.0 | 4.2 |
| 5.2 | 10.0| 4.2 |

3.0.0に関しましては、2018/5/9 に提供を終了いたしました。

[ダウンロードページリンク](https://github.com/RakutenReward/RakutenRewardSDK/wiki/%E6%A5%BD%E5%A4%A9%E3%83%AA%E3%83%AF%E3%83%BC%E3%83%89SDK%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)

## SDKをプロジェクトにインポートする
"RakutenRewardSDK.framework" を "Embed Framework"　に追加する。

![import](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/sdkimport.png)

## CocoaPodsを利用する場合
SDKを直接ダウンロードしてインポートする代わりに、CocoaPodsを利用することもできます。
(ただしバージョン5.2.2以降)

ソースとして[Reward-SDK-iOS](https://github.com/Rakuten-Reward-SDK/Reward-SDK-iOS.git)
'https://github.com/Rakuten-Reward-SDK/Reward-SDK-iOS.git' を追加していただき
下記のようにPodfileに記述します。

```
source 'https://github.com/Rakuten-Reward-SDK/Reward-SDK-iOS.git'
 
target 'NewRewardSDKSampleAppSwift' do
  use_frameworks!
  # Pods for NewRewardSDKSampleAppSwift
pod 'RakutenRewardSDK'
end
```

## Objective-Cでアプリケーションを開発する場合
Swift の Framework を読み込むために”Build Settings”で Swift のコンパイルに関する設定をする必要が
あります。
“Always Embed Swift Standard Libraries” を Yes に設定します。

![Always Swift](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/alwaysswift.png)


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

![ATS](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/ats.png)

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
ミッションを達成するにはアクションを送信する必要があります。 
またミッションが達成されると、通知UIが表示されます(通知UIは変更可能です)。

### アクション実行時
ユーザがアクションを行なったら、下記のメソッドを呼んでください。
その際、ミッションに関連 づけられた actionCode を引数として渡してください。

#### Swift
```
RakutenReward.sharedInstance.logAction(actionCode: "actionCode");
```

#### Objective-C
```
[[RakutenReward sharedInstance] logActionWithActionCode: @"actionCode"];
```

### 通知UI
ユーザがアクションを実行してミッションが達成されると、通知 UI が表示されます。 
SDK は モーダル及びバナーの通知 UI を用意しています。

![Modal](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/modal.png) ![Banner](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/banner.png)

### 通知タイプ
ミッション達成時の通知の方法は4通りあります。
上記のモーダル、バナーの通知 UI を表示するパ ターンに加えて、通知 UI を表示しない方式と、
アプリ側で任意の通知 UI を設定する方法があります。
これらは開発者ポータルでミッションを設定する際に定義することができます。

| 通知タイプ  | UI |
|---|---|
| モーダル | SDK が用意したモーダル UI が表示されます |
| バナー | SDK が用意したバナーUI が表示されます |
| カスタム | 開発者側で任意の UI を設定できます |
| 通知なし | 通知 UI は表示されません |

### ポータルボタン
ポータルボタンはリワードポータルへアクセスするためのボタンです。
SDK が用意した RewardPortalButton クラスを使用することで、アプリ内にポータルボタンを配置することが可能です。

#### カラータイプ
ポータルボタンには Dark と Light の二通りのカラータイプがあります。
背景が明るい色の場合は Dark を、背景が暗い場合は Light を使用してください。初期値は Light に設定されています。

Dark ![Dark](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/dark.png) 
Light ![Light](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/light.png)

#### ポイント未獲得件数を示すバッジ
ユーザがミッションを達成したもののポイントをまだ取得していない場合、未獲得となっている件
数が、ポータルボタン上に赤丸のバッジとして表示されます。バッジの位置はデフォルトでは右上
ですが、下記の方法で変更することも可能です。

#### ポータルボタンのカスタマイズ
ポータルボタンのカラータイプ、画像、バッジの位置は下記の方法で変更することが可能です。

#### Swift
```
@IBOutlet weak var rewardPortalButton : RewardPortalButton!
// Change color type of button
self.rewardPortalButton.colorType = RewardButton.ColorType.Dark
// Change image of button
self.rewardPortalButton.portalButton.setImage(UIImage(named: "sample_image"), forState: UIControlState.Normal)
// Change badge position of button
self.rewardPortalButton.badgePosition = RewardPortalButton.BadgePosition.TopRight
```

#### Objective-C
```
@property (weak, nonatomic) IBOutlet RewardPortalButton *rewardPortalButton;
// Change color type of button
self.rewardPortalButton.colorType = ColorTypeDark;
// Change image of button
[self.rewardPortalButton.portalButton setImage:[UIImage imageNamed:@"sample_image"] forState:UIControlStateNormal];
// Change badge position of button
self.rewardportalButton.badgePosition = BadgePositionTopRight;
```
### ポータル表示をコードから行う場合
#### Swift
```
RakutenReward.sharedInstance.openPortal()
```

#### Objective-C
```
[[RakutenReward sharedInstance] openPortal];
```

### ポイント未獲得件数を標準のポータルボタン以外の箇所で使用する
ポータルへの導線を独自に実装する場合は、下記の値を利用し、ポイント未獲得件数をユーザに示すようにしてください。
ユーザ自身にミッション機能に気づいてもらうために、必ず実装してください。
アプリのデザイン上などで難しい場合は、別途ご相談ください。

#### Swift
```
let unclaimedCount = RakutenReward.sharedInstance.getUser()?.getUnclaimed()
```


#### Objective-C
```
NSInteger unclaimeCount = [[[RakutenReward sharedInstance] getUser] getUnclaimed];
```
### ポイント未獲得件数の表示例

※ポータルボタンをご利用でない場合、
リワードへの導線文言は上記画像のように「楽天リワー ド」と置いてください。
変更をご希望の際は、別途ご相談ください。

## App Store へのアップロード時の設定について
SDK は実機及びシミュレータに対応した、ユニバーサルフレームワークの形式を取っています。
そのためアプリをアーカイブして iTunes Connect にアップロードする際、
simulator 用の architecture が 含まれていることによるエラーが発生する場合があります。
その際は下記のように simulator 用の architecture をビルドから除外する設定を追加してください。

1. **“Build Phases”** を選択
2. 左上の+ボタンから**New Run Script Phase** を選択
3. 下記のスクリプトを追加(サンプルアプリからコピー可能)

※スクリプト内で使用している${TARGET_BUILD_DIR}等の環境変数がセットされていることをご確認ください。

![script](https://mprewardsdk.blob.core.windows.net/sdk-portal/rewardsdk_doc/iOS/script.png)

```
# Create log to check environment variables
env > env.log

UNIVERSAL_OUTPUTFOLDER=${BUILD_DIR}/${CONFIGURATION}-universal
FRAMEWORK_NAME=RakutenRewardSDK

# Build Device and Simulator versions
xcodebuild -target "${PROJECT_NAME}" ONLY_ACTIVE_ARCH=NO -configuration ${CONFIGURATION} -sdk iphoneos  BUILD_DIR="${BUILD_DIR}" BUILD_ROOT="${BUILD_ROOT}" build
xcodebuild -target "${PROJECT_NAME}" -configuration ${CONFIGURATION} -sdk iphonesimulator ONLY_ACTIVE_ARCH=NO BUILD_DIR="${BUILD_DIR}" BUILD_ROOT="${BUILD_ROOT}" build

# make sure the output directory exists
mkdir -p "${UNIVERSAL_OUTPUTFOLDER}"

# 1. Copy the iphone device's framework structure to the universal folder
cp -R "${BUILD_DIR}/${CONFIGURATION}-iphoneos/${FRAMEWORK_NAME}.framework" "${UNIVERSAL_OUTPUTFOLDER}/"

# 2. Copy the Modules content from simulator's framework to universal folder
cp -R "${BUILD_DIR}/${CONFIGURATION}-iphonesimulator/${FRAMEWORK_NAME}.framework/Modules/${FRAMEWORK_NAME}.swiftmodule/x86_64.swiftmodule" "${UNIVERSAL_OUTPUTFOLDER}/${FRAMEWORK_NAME}.framework/Modules/${FRAMEWORK_NAME}.swiftmodule/"


# 3. Create universal binary file using lipo and place the combined executable in the copied framework directory
lipo -create -output "${UNIVERSAL_OUTPUTFOLDER}/${FRAMEWORK_NAME}.framework/${FRAMEWORK_NAME}" "${BUILD_DIR}/${CONFIGURATION}-iphonesimulator/${FRAMEWORK_NAME}.framework/${FRAMEWORK_NAME}" "${BUILD_DIR}/${CONFIGURATION}-iphoneos/${FRAMEWORK_NAME}.framework/${FRAMEWORK_NAME}"

# 4. Copy the framework to the project's directory
cp -R "${UNIVERSAL_OUTPUTFOLDER}/${FRAMEWORK_NAME}.framework" "${PROJECT_DIR}"

# 5. Open the project's directory in Finder
open "${PROJECT_DIR}"
```





