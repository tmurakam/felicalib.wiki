USB2-NFC 対応[¶](https://web.archive.org/web/20121223135859/http://sourceforge.jp/projects/felicalib/wiki/USB2-NFC%E5%AF%BE%E5%BF%9C#h1-USB2-NFC.20.E5.AF.BE.E5.BF.9C)
IO-DATA の [USB2-NFC](https://web.archive.org/web/20121223135859/http://www.iodata.jp/prod/mobile/nfc/2008/usb2-nfc/)には、現行の felicalib は対応していません。 USB2-NFC にアクセスするための方法は [PaSoRi](https://web.archive.org/web/20121223135859/http://sourceforge.jp/projects/felicalib/wiki/PaSoRi) とは違うようです。

ですが、USB2-NFC には、felicatonfc.dll という API ラッパ DLL があります(USB2-NFC版[EdyViewer](https://web.archive.org/web/20121223135859/http://sourceforge.jp/projects/felicalib/wiki/EdyViewer) に付属)。 これを使えば、felicalib から USB2-NFC にアクセスできるようになるはずです。

このため、以下の API を追加予定です (Subversion にはコミット済み)

pasori * pasori2_open(TCHAR *dllpath)

pasori をオープンする。dllpath には、デバイスにアクセスするための DLL のpathを指定する。
ここに felicatonfc.dll のパスを指定すれば、USB2-NFC にアクセスできる。
注意点: felicatonfd.dll には、polling_and_request_system_code など一部 API が欠けています。 このため、[FelicaDump](https://web.archive.org/web/20121223135859/http://sourceforge.jp/projects/felicalib/wiki/FelicaDump) は動作しません。ID 読み取りとか、普通のブロックリードなどは動作するはずです。