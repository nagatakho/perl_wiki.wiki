# Introduction
This is my private memo of perl.

# Perlの環境構築
Windows10ではStrawberry Perlを使用。  
[http://strawberryperl.com/](http://strawberryperl.com/)

古いバージョンのPerlも選択できる。

これで、
* シェルからperlコマンドが使えるようになる。  
e.g. カレントディレクトリのexample.pl ファイルの実行
```
$ perl ./example.pl
```
* CPANを使ったパッケージ管理ができるようになる。  
e.g. Time::Pieceのインストール
```
$ cpan install Time::Piece
```

## CPANのプロキシ認証設定
```
$ cpan

cpan> o conf ftp_proxy http://プロキシ名:port番号/
cpan> o conf http_proxy http://プロキシ名:port番号/
cpan> o conf proxy_user ユーザー名
cpan> o conf proxy_pass パスワード
cpan> o conf commit
```

e.g.
```
$ cpan

cpan> o conf ftp_proxy http://proxy.xxx:8080/
cpan> o conf http_proxy http://proxy.xxx:8080/
cpan> o conf proxy_user user_name
cpan> o conf proxy_pass my_password
cpan> o conf commit
```

ただし、初回は初期設定を対話モードでするよう強制される。
断るには、質問毎に「no」または「空のままEnter」を適切に使い分けてひたすら断り続けるしかない。  
[http://takeanote.blog.jp/archives/1072578939.html](http://takeanote.blog.jp/archives/1072578939.html)

最後まで徹底的に繰り返し断ると、対話モードは終了し、自分の好きなようにCPANの設定ができるようになる。

# Perlの統合開発環境構築
Visual Studio Code、Intellij IDEAが候補。


