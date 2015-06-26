androidのアプリ作成の1歩目を書いてみました。

環境
- Mac OS X Yosemite
- android studio AI-141.2024585
 - SDK Tools Rev. 24.3.3
 - SDK Platform-tools 23 rc3
 - SDK Build-tools 23 rc2
 - SDK Platform (MNC, 22, 21, 20)
 - Android Support Repository 15
 - Android Support Library 22.2
 - Google Play Services 25
 - Google Repository 19
 - intel x86 Emulator Accelerator(HAXM installer) 5.3
2015/06/26現在最新


# 1. プロジェクト作成
## android studioで新規projectの作成
- company domainはなんでもいい
- Minimum SDKの設定も初期値で問題ないはず（理由がない限りAPI16以上でいいはず）
- Blank Activity with Fragmentを選択する

## gitignoreの作成
まず、何も考えず作成したディレクトリ内に .gitignoreを追加する
内容は[こちらの記事](http://qiita.com/amanoiverse/items/71b7dccf992b33930c35)を参照した

# 2. 使用ライブラリの設定
## 