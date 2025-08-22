sourceforge.jp にあった Wiki は消えてしまいました。。。Waybackmachine から復旧中

# プログラムから felicalib を利用する方法 (開発者向け)

* [Cpp](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/Cpp) - C/C++での利用方法
* [CSharp](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/CSharp) - C#での利用方法
* [x64](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/x64) - Windows x64 環境での利用について

# メモ類

* [各カードの解析情報](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/%E5%90%84%E3%82%AB%E3%83%BC%E3%83%89%E3%81%AE%E8%A7%A3%E6%9E%90%E6%83%85%E5%A0%B1)
  * [nanaco](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/nanaco)
  * [suica](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/suica)
  * [Edy](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/Edy)
  * [WAON](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/WAON)
  * [QUICPay](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/QUICPay)
* [USB2-NFC対応](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/USB2-NFC%E5%AF%BE%E5%BF%9C)

# ToDo

* API のドキュメントを整備する
* 書き込み用の API
  - API はだいたいわかっているのですぐ作れるが、テスト環境がない。 誰かテストしてくれるなら作るけど。
  - と、思ったら、[DoCoMo](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/DoCoMo) のモバイルFelicaのフリー領域なら 普通に書き込みできることが判明。 ちゃんと書き込みできることを確認した。次バージョンには API 追加予定。
* .NET 向けライブラリも作る > 完了

あと、Edy とか Suica とか nanaco の読み込み用の API もあると便利？

# felicalib を使用しているソフト
* [http://moneyimport.sourceforge.jp](https://web.archive.org/web/20130128080928/http://moneyimport.sourceforge.jp/) : Felica2Money (同じ作者)
* [http://hp.vector.co.jp/authors/VA001911/freeware/doc_felica.html](https://web.archive.org/web/20130128080928/http://hp.vector.co.jp/authors/VA001911/freeware/doc_felica.html) : [FeliCa](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/FeliCa) Raw Viewer

# リンク

* [http://felicalib.tmurakam.org](https://web.archive.org/web/20130128080928/http://felicalib.tmurakam.org/) : プロジェクトWebページ
* [http://libpasori.sourceforge.jp](https://web.archive.org/web/20130128080928/http://libpasori.sourceforge.jp/) : [project:libpasori](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/libpasori/)
* [http://pc11.2ch.net/test/read.cgi/tech/1100532582/](https://web.archive.org/web/20130128080928/http://pc11.2ch.net/test/read.cgi/tech/1100532582/) : [FeliCa](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/FeliCa) でソフトを作りまくるスレ
* [http://www.tmurakam.org](https://web.archive.org/web/20130128080928/http://www.tmurakam.org/) : 作者のサイト
* [http://takanory.net/takalog/824](https://web.archive.org/web/20130128080928/http://takanory.net/takalog/824) : [FeliCa](https://web.archive.org/web/20130128080928/http://sourceforge.jp/projects/felicalib/wiki/FeliCa) の Id を python で読む