# Android開発初心者講習第1回

Android開発環境を構築し、デバッグする

### モバイアルアプリ開発事情
- Android(Java→Kotlin)   
  JavaやもちろんC/C++でも開発は可能だが、Kotlinでしか使えないAPIもある
- iOS(Objective-c→Swift)
- クロスプラットフォーム(Dart/Flutter)  
　同じ開発環境でAndroid/iPhoneの両方で動作させることができる  
  OS差分が発生しにくいが、ネイティブ側のAPIを使用しなければいけないケースも多々あり、  
  OS独自部分はどうしても発生する  

### 開発環境の構築
1. gitクライアントツール  
   バージョン管理ツールは必須
   git for windows
   Sourcetree
   GitHub Desktop
2. Android studio  
   https://developer.android.com/studio  
   基本的には公式リリースの最新版を使用する  
   現場によっては古いバージョンを指定している場合もあるので、従うこと  
3. Emulator(Virtual Device)の作成  
   Android StudioのVirtual Device Managerから新規作成
   Pixel4 API32

### Projectの準備
  Project from Version Controlを使用することで、Clone可能  
  https://github.com/YukiKAMADA-topCloud/databinding-samples  
  ※このRepositoryには二つのProjectが含まれているので、  
  Clone完了後、BasicSampleを開くこと

### アプリのビルド、実行、デバッグ実行
  Run/Debug実行すれば自動的にビルドしてくれる  
- Run  アプリをDeviceにインストールし、起動する  
- Debug  Run + Breakポイントで止めてStep実行などができる(実行中の変数を確認、変更できる) 　
- Profile  https://developer.android.com/studio/profile
- Attach Debugger  実行中のアプリのプロセスに対し、デバッグ接続する  

### その他Android Studioの便利な機能
- grep
- inspect layout
- git 連携

### name, last nameを変更するPullRequestの作成

Refs:  
https://developer.android.com/courses/android-basics-kotlin/course