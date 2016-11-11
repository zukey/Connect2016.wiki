Welcome to the Connect2016 wiki!

Connect 2016 in Koriyama
FCS チームZ用のプロジェクトです。

WebApi確認方法
=====
swaggerで確認。
↓AzureにデプロイされてるWebAPIを確認する場合のURL
http://picturestamprallywebapi.azurewebsites.net/swagger/ui/index

ローカルでデバッグするときは、デバッグ実行で立ち上がったURLに/swaggerを付ける


めも
======
現状実装予定ないけど足りない機能あげとく。
* ログイン
ユーザ特定できてない。

* 結果表示・検索
運営側が結果のチェックをする方法が提供できてない


OpenCV
-----
WebAPIで使う場合はx86以下に配置されるdllをbin直下にコピーしないと動かない


WebAPI
-----
WebAPIでファイルアップロード

http://gooner.hateblo.jp/entry/2014/04/23/multipart/

http://qiita.com/volpe28v@github/items/fd78d70d73e5e26404eb

http://blog.shibayan.jp/entry/20150319/1426750361

swagger
-----
WebAPIでファイルアップロードするときのsuwwager定義いじる方法

http://gooner.hateblo.jp/entry/2016/09/26/060154

概念モデル
-----
![](https://work0523.blob.core.windows.net/connect2016/model.png)

構成
-----
![](https://work0523.blob.core.windows.net/connect2016/composition.png)


ソリューション構成抜粋
=========

    PictureStampRally               : ソリューションディレクトリ
        PictureStampRally           : UWPアプリプロジェクト
            Models                  : UWPアプリモデルクラス群
                xxxx.cs
            PictureStampRallyWebApi : REST Client群
                xxxx.cs
            ViewModels              : UWPアプリビューモデルクラス群
                xxxx.cs
            Views                   : UWPアプリビューファイル群
                xxxx.xaml
            MainPage.xaml           : メインページView

        PictureStampRally.WebApi    : WebAPIプロジェクト
            Controllers             : コントローラ群
                xxxx.cs
            Models                  : モデルクラス群
                DB                  : EntityFrameworkマップクラス群
                    xxxx.edmx
                    xxxx.cs
                ImageApproximate    : 画像スコア化演算用クラス群
                    xxxx.cs
                xxxx.cs

        PictureStampRally.Test      : テストプロジェクト
            UnitTest.cs             : テストクラス


画像メタデータ
=====

https://msdn.microsoft.com/ja-jp/windows/uwp/audio-video-camera/image-metadata

