# Android開発初心者講習第3回

データ管理の基礎を理解する

### Android Jetpack
- Atchtecture
  https://developer.android.com/topic/architecture

- Work Manager
- Room
- Navigation
https://developer.android.com/jetpack/getting-started

### スレッド  
Androidにはメインスレッドとワーカースレッドが存在する
UIに関する処理（描画、クリック処理）等はメインスレッドで行う（そのため、UIスレッドと呼ばれる）  
データの準備など、UIに関する処理以外はなるべくワーカースレッドで行う  
通信処理はそもそもメインスレッドでは実行できない  
不揮発データへのアクセスはメインスレッドでも実行可能だが、ワーカースレッドのほうが推奨される  
メインスレッドで時間のかかる処理を実施してしまうと、UIイベントを処理できなくなり、  
画面のフリーズやANRが発生する  


### Jetpackのソフトウェアアーキテクチャ
基本的にはMVVM
- View
- ViewModel  
- Repository  
- Source/DAO
- Module
- Service


### 不揮発データ管理
不揮発/揮発　不揮発領域で管理するか、メモリ上で管理するデータの違い、  
メモリ上の場合、最長でもプロセスが死ぬとデータも消えるが、  
不揮発データの場合、プロセスが死んでもデータは維持できる  

Androidの代表的な不揮発データ管理方法  
- SharedPreference
- Database(SQLite)
- アプリ領域にファイルを保存する  

Database関連するクラス  
app/src/main/java/com/google/samples/apps/sunflower/data/PlantDao.kt
app/src/main/java/com/google/samples/apps/sunflower/di/DatabaseModule.kt
app/src/main/java/com/google/samples/apps/sunflower/data/AppDatabase.kt

app/src/main/java/com/google/samples/apps/sunflower/data/Plant.kt
`@Entity(tableName = "plants")`
と記載し、ColumnKeyと同じname/typeの変数を宣言することにより、Dataクラスに変換する  


### WebAPIの実行
https://unsplash.com/documentation#search-photos  

UnsplashServic.ktにRequestに沿ったParamtersを定義
```
@GET("search/photos")
    suspend fun searchPhotos(
        @Query("query") query: String,
        @Query("page") page: Int,
        @Query("per_page") perPage: Int,
        @Query("client_id") clientId: String = BuildConfig.UNSPLASH_ACCESS_KEY
    ): UnsplashSearchResponse
```

UnsplashSearchResponseにResponseのJSONに沿ったDataクラスを定義することにより、  
JSONデータをDataクラスに変換する
```
data class UnsplashSearchResponse(
    @field:SerializedName("results") val results: List<UnsplashPhoto>,
    @field:SerializedName("total_pages") val totalPages: Int
)
```
