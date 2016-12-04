apiの説明

https://api.particle.io/v1/devices/{photonのデバイスID}/{ほしいデータの名前}?access_token={photonのアクセストークン}

これを叩けばいけるはず

例
デバイスID=12345678
アクセストークン=abcdefg
ほしいデータの名前=hoge

https://api.particle.io/v1/devices/12345678/hoge?access_token=abcdefg

返り値

{
  "cmd": "VarReturn",
  "name": "hoge",
  "error": null,
  "result": "hideyasu",
  "coreInfo": {
    "last_app": "",
    "last_heard": "2016-11-11T04:27:37.443Z",
    "connected": true,
    "last_handshake_at": "2016-11-11T04:27:30.133Z",
    "deviceID": "12345678",
    "product_id": 6
  }
}

こんなjsonが返ってくる

#受信モードの切り替え方
POST https://api.particle.io/v1/devices/{photonのデバイスID}/irReceive
で受信モードに切り替えれます

#irSendData[50][1000]
こいつは赤外線情報を格納する配列です
基本的にここに赤外線情報を格納して
ここから赤外線情報を読み込む形で赤外線を送信します。

#今用意しているクラウドファンクション
* irAddData

こいつは引数に赤外線の情報を受け取ります。
ただデバイスに送れる情報量は63バイトと制限されているので
赤外線情報を分割で送る必要があります。
分割で送るときにどこの変数に格納するかを識別する必要があります。
なので赤外線情報の先頭に識別する記号を付与して送信します。
記号について
* : => 0
* ; => 1
* < => 2
* = => 3
* \> => 4
* ? => 5
* @ => 6
* A => 7
* B => 8
* C => 9
* D => 10
* E => 11
* F => 12
* G => 13
* H => 14
* I => 15
* J => 16
* K => 17
* L => 18
* M => 19
* N => 20
* O => 21
* P => 22
* Q => 23
* R => 24
* S => 25
* T => 26
* U => 27
* V => 28
* W => 29
* X => 30
* Y => 31
* Z => 32
* [ => 33
* \ => 34
* ] => 35
* ^ => 36
* _ => 37
* ` => 38
* a => 39
* b => 40
* c => 41
* d => 42
* e => 43
* f => 44
* g => 45
* h => 46
* i => 47
* j => 48
* k => 49
* l => 50
に対応しています
詳しくは
http://www9.plala.or.jp/sgwr-t/c_sub/ascii.html
こいつから
:が0は間違いないので確認お願いします

* irSend
こいつは引数にindexを受け取って
そのirSendDataを送信します

* irReceive
こいつは引数は特に受け取っていないのですが
""<=これだけ引数で渡してください
そうじゃないとエラーが出ます

5秒間赤外線情報を受信します
受信した赤外線情報は
irReceiveData1
irReceiveData2
に分けてクラウド変数に保存されます。
詳しくはparticleのlogをみたらわかると思います。

後はphotonチャンネルにhtmlおいてるので
それを見ると動かせると思います