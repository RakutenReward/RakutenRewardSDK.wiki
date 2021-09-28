* iOS15 へのアップグレードに伴う問題について

|  SDK  |  アプリケーション  | ユーザーデバイス | 結果 |
| ---- | ---- | ---- | ---- |
|  Version 8.3.1(iOS14)  |  OS 15  | OS 14 | OK |
|  Version 8.3.1(iOS14)  |  OS 15  | OS 15 | NG |
|  Version 9.0.0(iOS15)  |  OS 15  | OS 15 | OK |

SDK を 8.x の状態でアプリケーションのビルドおよび、ユーザーガOSをアップデートすると、
UIに問題が生じます。

* 影響のあるUIについて
1. SDKポータルのナビゲーションバー
2. 広告ポータルのナビゲーションバー
3. ログインページのナビゲーションバー
4. ミニブラウザー(一部広告用)のナビゲーションバー
5. ミニブラウザー(一部広告用)のツールバー アニメーションの問題で透過され下のスクリーンが見える

![](https://raw.githubusercontent.com/wiki/RakutenReward/RakutenRewardSDK/iOS15/1.png)

![](https://raw.githubusercontent.com/wiki/RakutenReward/RakutenRewardSDK/iOS15/2.png)

![](https://raw.githubusercontent.com/wiki/RakutenReward/RakutenRewardSDK/iOS15/3.png)

![](https://raw.githubusercontent.com/wiki/RakutenReward/RakutenRewardSDK/iOS15/4.png)

![](https://raw.githubusercontent.com/wiki/RakutenReward/RakutenRewardSDK/iOS15/5.png)