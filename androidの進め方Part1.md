androidのアプリ作成の1歩目を書いてみました。

# 目次
- [0.環境] (#0環境)
- [1.プロジェクト作成] (#1プロジェクト作成)
- [2.使用ライブラリの設定] (#2使用ライブラリの設定)
- [3.style, viewの基本設定] (#3style-viewの基本設定)

# 0.環境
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


# 1.プロジェクト作成
## android studioで新規projectの作成
- company domainはなんでもいい
- Minimum SDKの設定も初期値で問題ないはず（理由がない限りAPI16以上でいいはず）
- Blank Activity with Fragmentを選択する

## gitignoreの作成
まず、何も考えず作成したディレクトリ内に .gitignoreを追加する
内容は[こちらの記事](http://qiita.com/amanoiverse/items/71b7dccf992b33930c35)を参照した

# 2.使用ライブラリの設定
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

# 3.style, viewの基本設定
## 配色を決定する
まずは仮置きでもいいので、アプリのメインカラーとアクセントカラーを決める。
[こういうところ](http://www.materialui.co/colors)を参考にRGB値を決めると良い

res/values/colors.xmlを作成する
``` xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Based on http://www.google.com/design/spec/style/color.html -->

    <!-- Theme & Accent -->
    <color name="theme400">#26A69A</color>
    <color name="theme600">#00897B</color>
    <color name="theme800">#00695C</color>
    <color name="accent500">#FFB300</color>

    <!-- Greyscales -->
    <color name="grey200">#EEEEEE</color>
    <color name="grey400">#BDBDBD</color>
    <color name="grey600">#757575</color>
    <color name="grey800">#424242</color>
    <color name="black">#000000</color>
    <color name="white">#FFFFFF</color>
</resources>
```
themeやaccentのあとの数字は、先ほどの[リンク先](http://www.materialui.co/colors)や[googleのマテリアルデザインの公式ページ](http://www.google.com/design/spec/style/color.html)の数字に準拠

## style(テーマ)を作成する
res/values/styles.xmlを修正する
``` xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <item name="android:windowBackground">@color/gray200</item>
        <item name="colorPrimary">@color/theme600</item>
        <item name="colorPrimaryDark">@color/theme800</item>
        <item name="colorAccent">@color/accent500</item>
        <item name="colorControlNormal">@color/gray800</item>
        <item name="colorControlActivated">@color/accent500</item>
    </style>

    <style name="AppTheme.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="windowActionModeOverlay">true</item>
    </style>
</resources>
```

manifests/AndroidManifetst.xml
9行目を今作成したAppTheme.NoActionBarに置き換える
```
android:theme="@style/AppTheme.NoActionBar">
```
先ほど作成した色を用いて配色を決定している。
これで、ツールバーなどに色がつくようになる

## viewの雛形の作成
### Navigation Drawerを使う場合

res/layout/activity_main.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<android.support.v4.widget.DrawerLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/drawer_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true">

    <FrameLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <RelativeLayout
            android:id="@+id/fragment_container"
            android:layout_width="match_parent"
            android:layout_height="match_parent">

        </RelativeLayout>

        <android.support.v7.widget.Toolbar
            android:id="@+id/tool_bar"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="?attr/colorPrimary"
            android:minHeight="?attr/actionBarSize"/>
    </FrameLayout>

    <android.support.design.widget.NavigationView
        android:id="@+id/navigation"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_gravity="start"
        app:headerLayout="@layout/drawer_header"
        app:menu="@menu/drawer_menu" />
</android.support.v4.widget.DrawerLayout>
```
ナビゲーションメニュー用の以下の2つのレイアウトも追加する
res/layout/drawer_header.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">
</LinearLayout>
```

res/menu/drawer_menu.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <group android:checkableBehavior="single">
        <item
            android:id="@+id/menu1"
            android:icon="@mipmap/ic_launcher"
            android:title="hoge"/>
        <item
            android:id="@+id/menu2"
            android:icon="@mipmap/ic_launcher"
            android:title="fuga"/>

        <!-- Sub Headerを作成 -->
        <item
            android:id="@+id/navigation_sub_header"
            android:title="setting">
            <menu>
                <item
                    android:id="@+id/menu3"
                    android:icon="@mipmap/ic_launcher"
                    android:title="piyo"/>
            </menu>
        </item>
    </group>
</menu>
```

MainActivityを修正
- fragmentの読み込み方を修正
- ツールバー等のセッティング
- 不要メソッド削除

MainActivity
``` java
package xxx.xxx.xxx;

import android.content.res.Configuration;
import android.os.Bundle;
import android.support.design.widget.NavigationView;
import android.support.v4.app.Fragment;
import android.support.v4.app.FragmentManager;
import android.support.v4.app.FragmentTransaction;
import android.support.v4.widget.DrawerLayout;
import android.support.v7.app.ActionBar;
import android.support.v7.app.ActionBarDrawerToggle;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.Toolbar;
import android.view.MenuItem;

import butterknife.ButterKnife;
import butterknife.InjectView;

public class MainActivity extends AppCompatActivity {

    @InjectView(R.id.drawer_layout) DrawerLayout mDrawerLayout;
    @InjectView(R.id.navigation) NavigationView mNavigationView;
    @InjectView(R.id.tool_bar) Toolbar mToolbar;
    private ActionBarDrawerToggle mDrawerToggle;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ButterKnife.inject(this);

        setSupportActionBar(mToolbar);

        mDrawerToggle = new ActionBarDrawerToggle(this, mDrawerLayout, mToolbar, R.string.app_name, R.string.app_name);
        mDrawerToggle.setDrawerIndicatorEnabled(true);
        mDrawerLayout.setDrawerListener(mDrawerToggle);

        final ActionBar actionBar = getSupportActionBar();
        if (actionBar != null) {
            actionBar.setDisplayShowHomeEnabled(true);
        }
        mNavigationView.setNavigationItemSelectedListener(new NavigationView.OnNavigationItemSelectedListener() {
            @Override
            public boolean onNavigationItemSelected(MenuItem menuItem) {
                int itemId = menuItem.getItemId();
                switch (itemId){
                    case R.id.menu1:
                        //TODO something
                        break;
                    case R.id.menu2:
                        //TODO something
                        break;
                    case R.id.menu3:
                        //TODO something
                        break;
                    default:
                        return false;
                }
                menuItem.setChecked(true);
                return true;
            }
        });

        FragmentManager fragmentManager = getSupportFragmentManager();
        FragmentTransaction transaction = fragmentManager.beginTransaction();
        Fragment fragment = new MainActivityFragment();
        transaction.replace(R.id.fragment_container, fragment);
        transaction.addToBackStack(null);
        transaction.commit();
    }

    @Override
    protected void onPostCreate(Bundle savedInstanceState) {
        super.onPostCreate(savedInstanceState);
        mDrawerToggle.syncState();
    }

    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);
        mDrawerToggle.onConfigurationChanged(newConfig);
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        if (item.getItemId() == android.R.id.home) {
            finish();
            return true;
        }
        return super.onOptionsItemSelected(item);
    }

}
```

### navigation Drawerを使わない場合
res/layout/activity_main.xml
``` xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <RelativeLayout
        android:id="@+id/fragment_container"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

    </RelativeLayout>

    <android.support.v7.widget.Toolbar
        android:id="@+id/tool_bar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="?attr/colorPrimary"
        android:minHeight="?attr/actionBarSize" />
</FrameLayout>
```

MainActivityを修正
- fragmentの読み込み方を修正
- ツールバー等のセッティング
- 不要メソッド削除

MainActivity
``` java
package xxx.xxx.xxx;

import android.content.res.Configuration;
import android.os.Bundle;
import android.support.v4.app.Fragment;
import android.support.v4.app.FragmentManager;
import android.support.v4.app.FragmentTransaction;
import android.support.v7.app.ActionBar;
import android.support.v7.app.ActionBarDrawerToggle;
import android.support.v7.app.AppCompatActivity;
import android.support.v7.widget.Toolbar;
import android.view.MenuItem;

import butterknife.ButterKnife;
import butterknife.InjectView;

public class MainActivity extends AppCompatActivity {

    @InjectView(R.id.tool_bar)
    Toolbar mToolbar;
    private ActionBarDrawerToggle mDrawerToggle;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ButterKnife.inject(this);

        setSupportActionBar(mToolbar);
        final ActionBar actionBar = getSupportActionBar();
        if (actionBar != null) {
            actionBar.setDisplayShowHomeEnabled(true);
        }

        FragmentManager fragmentManager = getSupportFragmentManager();
        FragmentTransaction transaction = fragmentManager.beginTransaction();
        Fragment fragment = new MainActivityFragment();
        transaction.replace(R.id.fragment_container, fragment);
        transaction.addToBackStack(null);
        transaction.commit();
    }


    @Override
    protected void onPostCreate(Bundle savedInstanceState) {
        super.onPostCreate(savedInstanceState);
        mDrawerToggle.syncState();
    }

    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);
        mDrawerToggle.onConfigurationChanged(newConfig);
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        if (item.getItemId() == android.R.id.home) {
            finish();
            return true;
        }
        return super.onOptionsItemSelected(item);
    }

}
```