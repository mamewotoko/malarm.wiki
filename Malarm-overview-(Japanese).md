# Malarm - Good-morning with your favorite tunes
## 概要
Androidのアラームアプリケーションです。 アラームの音はSDカードに入った音楽ファイルを使います。プレイリストを(現状Javaで..)定義して鳴らすことができます。  
アラームONボタンを押したときに

1. 一時間、スリープ用のプレイリストの音楽を鳴らして止まります
2. 指定した時間に起床用のプレイリストの音楽を鳴らします。設定次第でバイブレーションが動作します

## スクリーンショット
![Japanese screen shot](https://github.com/mamewotoko/malarm/raw/master/doc/alarm_ja.png)
![english screen shot](https://github.com/mamewotoko/malarm/raw/master/doc/alarm_en.png)
![Preference](https://github.com/mamewotoko/malarm/raw/master/doc/malarm_pref.png)

## 注意
現状、Playlist.java を作成してプレイリストを構築出来るようにする必要があります。サンプル [Playlist_tmpl.java](https://github.com/mamewotoko/malarm/raw/master/Playlist_tmpl.java) があります。

***
Takashi Masuyama < mamewotoko@gmail.com >  
http://www002.upp.so-net.ne.jp/mamewo/