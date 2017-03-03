# 土壌センサー(仮)　※ナイスな名前カモンヌ！
## 目的
物理的に離れた建屋にある観葉植物の、水遣り時期を把握したい。

## 機能
* 1時間毎に植物の土壌の湿度を取得しWebでグラフ表示
* Web画面では過去1週間分の湿度を表示する

## 構成
### フロントエンド
* 言語：HTML5、JavaScript、CSS3

### バックエンド
* OS：CentOS (最新版？)
* Webサーバ：Apache (最新版？)
* 言語：PHP (最新版？)
* DB：PostgreSQL (最新版？)

### センサー
* ボード：Raspberry Pi 2 Model B
* 土壌センサー：SEN0114
* A/Dコンバータ：MCP3208-CI/P
* OS：Rasbian (最新版？)
* 言語：Python 3

## 開発ツール
### フロントエンド
* eclipse 4.6 (Java or Ultimate)  
  http://mergedoc.osdn.jp/

### バックエンド
* XAMPP (Apache + MariaDB + PHPのオールインワン開発環境) ※hoshiおすすめ  
  https://www.apachefriends.org/jp/index.html

## 参考
* Raspberry Pi 2 向け A/D 変換 : Node.js で土壌湿度センサーを制御してみた  
http://dev.classmethod.jp/server-side/node-js-server-side/raspberry-pi-2-ad-convert-nodejs/  
* MarkDown記法 - Qiita  
http://qiita.com/Blueman81/items/72ca43681d16d44e21ad