# C/C++ での利用方法

C/C++ から felicalib を利用するには以下のようにします。 どちらでもお好きな方法で。

API については、[http://felicalib.tmurakam.org/refdoc/](https://web.archive.org/web/20150327174417/http://felicalib.tmurakam.org/refdoc/) を見てください。

## felicalib.dll を使う場合

まず、felialib.h を #include してください。 そして felicalib.lib (インポートライブラリ) を一緒にリンクします。

実行プログラムを同じディレクトリに felicalib.dll を置いて実行してください。

## ソースをそのまま使う場合

felicalib.h, felicaint.h, felicalib.c をあなたのプログラムと一緒に コンパイル、リンクしてください。この場合、felicalib.dll は必要ありません。