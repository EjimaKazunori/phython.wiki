# 「Python」によるシステム開発

## １. 準備
### 環境構築  
オンライン環境のCloud9 IDEを検討していましたが、バージョンが古く2019年いっぱいを持って使用できなくなりました。
継続サービスはAWSの一部となっているAWS Cloud9がありましたが、有料のため除外しました。
また、同じうようなサービスで[Visual Studio Online](https://visualstudio.microsoft.com/ja/services/visual-studio-online/)がありましたが、本サービス開始され、実行する場合に課金が必要でありオンライン環境は断念しました。  
今回はローカルPCに[Anaconda](https://www.anaconda.com/)というディストリビューションを使用することで簡単にPyhonの実行環境が作成できました。  
AnacondaはWindows、macOS、Linuxのインストーラが準備されており、Anacondaに関する機能をGUIで管理できます。  
  
![Anaconda Navigator](https://github.com/EjimaKazunori/phython/blob/master/Anaconda_Navigator.png)
Anaconda Navigatorの画面   

このAnaconda Navigatorから  

* Python アプリケーションの起動  
* 個別に設定した環境の作成  
* 上記環境のPythonのバージョン及びパッケージ管理  

がGUIででき、より簡単でかなり便利に環境構築ができました。

### フレームワークなど
Visual Studio Onlineを調査中、[Django Tutorial in Visual Studio Code](https://code.visualstudio.com/docs/python/tutorial-django)をMicrosoftが公開していたのでこちらを実施することにしました。  

以下、今回使用しているまとめです。

|  | 使用したもの |
| ------------- | ------------- |
| 言語 | Python3.7 |
| フレームワーク | Django |
| エディタ | Visual Studio Code |

## ２. 実装
このDjangoチュートリアルで完成するコードプロジェクトは、GitHub:[python-sample-vscode-django-tutorial](https://github.com/Microsoft/python-sample-vscode-django-tutorial)にあります。

チュートリアルは英語ですが、わかりやすく記述されているので記載されている通りに進めることができました。  

サーバーを実行し、アプリケーションをブラウザで開くとログインページが表示されます。
![ログイン](https://github.com/EjimaKazunori/phython/blob/master/login.png)

ユーザーとパスワードを入力し、ログインすると管理ページが表示されます。
![管理](https://github.com/EjimaKazunori/phython/blob/master/admin.png)

## ３. デプロイ
GitHubと同じような日本語対応した[Heroku](https://jp.heroku.com/home)へデプロイする予定でした。  
環境などは揃っているので今後対応する予定です。  
