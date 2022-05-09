# Android開発初心者講習第2回

第2回
Androidアプリの基本的な構造を理解する

### 開発環境の構造の説明
- build.gradle  
  SDKバージョン、アプリのバージョン、取り込む外部ライブラリ、ビルド方法の指定等を書くところ  

```
  defaultConfig {
          applicationId "com.example.android.databinding.twowaysample"
          minSdkVersion rootProject.minSdkVersion
          targetSdkVersion rootProject.targetSdkVersion
          versionCode 1
          versionName "1.0"
          testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
          vectorDrawables.useSupportLibrary = true
      }
```

- AndroidManifest.xml  
  静的クラスを定義する  
  Activity  
  Service  
  Broadcast Receiver  
  Content Provider  
  Permission  ネットワークやカメラ、位置情報の使用など

- コード  
　Java/Kotlin

- リソースファイル  
  画像、レイアウトファイル、文言ファイル、など、端末の設定によって変更する必要があるものを配置する  
  端末の画素数により、使用する画像を分けられる  
  レイアウトはアプリの画面のサイズや、向き（アラビア語などはRTL）  
  言語設定により、表示する文言を切り分ける
  JavaやKotlin側から変更することはとても困難なので、リソース側に定義することでOS側で制御させる  

### UIに関する代表的なクラスの説明
- Application/Context  
  一つのアプリとして動作させるために必ず必要なクラス
  https://developer.android.com/reference/android/app/Application

- Activity
  画面上でアプリを動かすために必要なクラス  
  Intentで起動する  
  https://developer.android.com/reference/android/app/Activity  
  一画面につき一つのActivityというわけではない   

- Fragment
  タブやページャーなどある一部分のみ変更が必要な場合に、ActivityにAttachし、切替ながら使用する

以下代表的なUI部品
- TextView
- ImageView
- FrameLayout
- LinerLayout
- RelativeLayout
- ConstraintLayout
- CompoundButton


### layoutとData Bindingの説明
昔は動的に変わる値をUIに表示させるためにはJava/Kotlin側からViewを制御する必要があったが  
Data Bidingにより不要になり、Java/KotlinではBindingしているデータを用意するのみになった

LayoutファイルでBindingするためのDataを宣言する  

```
<data>

    <import type="com.example.android.databinding.basicsample.R"/>
    <import type="com.example.android.databinding.basicsample.util.ConverterUtil"/>
    <variable
        name="user"
        type="com.example.android.databinding.basicsample.data.ObservableFieldProfile" />
</data>
```
Layout内での参照方法  
`android:text="@{user.name}"`

Java/Kotlin内でのデータの用意  
`private val observableFieldProfile = ObservableFieldProfile("Ada", "Lovelace", ObservableInt(0))`
```
val binding: ObservableFieldProfileBinding
                DataBindingUtil.setContentView(this, R.layout.observable_field_profile)
        binding.user = observableFieldProfile
        val binding: ObservableFieldProfileBinding =
                DataBindingUtil.setContentView(this, R.layout.observable_field_profile)
        binding.user = observableFieldProfile
```

### Kotlinの特徴
Javaの上位互換  
null safety  
Scope function  


### ボタンを追加しクリックした際に画面を更新するPullRequestを提出

Refs:  
https://developer.android.com/courses/pathways/android-basics-kotlin-unit-2-pathway-1
