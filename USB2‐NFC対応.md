## USB2-NFC 対応

IO-DATA の [USB2-NFC](http://www.iodata.jp/prod/mobile/nfc/2008/usb2-nfc/)には、現行の felicalib は対応していません。 USB2-NFC にアクセスするための方法は [PaSoRi](http://sourceforge.jp/projects/felicalib/wiki/PaSoRi) とは違うようです。

ですが、USB2-NFC には、felicatonfc.dll という API ラッパ DLL があります(USB2-NFC版[EdyViewer](http://sourceforge.jp/projects/felicalib/wiki/EdyViewer) に付属)。 これを使えば、felicalib から USB2-NFC にアクセスできるようになるはずです。

このため、以下の API を追加予定です (コミット済み)

```
pasori * pasori2_open(TCHAR *dllpath)

pasori をオープンする。dllpath には、デバイスにアクセスするための DLL のpathを指定する。
ここに felicatonfc.dll のパスを指定すれば、USB2-NFC にアクセスできる。
```

注意点: felicatonfd.dll には、polling_and_request_system_code など一部 API が欠けています。 このため、FelicaDump は動作しません。ID 読み取りとか、普通のブロックリードなどは動作するはずです。