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