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
## 使用するライブラリをbuild.gradleに追加
今回は以下の3つのライブラリを使用します
- [Android Design Support Library](http://android-developers.blogspot.jp/2015/05/android-design-support-library.html) ([API](http://developer.android.com/reference/android/support/design/widget/package-summary.html))
- [Butter Knife](http://jakewharton.github.io/butterknife/)
- [Retrofit](http://square.github.io/retrofit/)


なので、app/build.gradleのdependenciesの中に以下を追記します。
``` gradle
compile 'com.android.support:design:22.2.0'
compile 'com.jakewharton:butterknife:6.1.0'
compile 'com.squareup.retrofit:retrofit:1.9.0'
```

