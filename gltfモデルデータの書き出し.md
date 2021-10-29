## gltfモデルデータの書き出し

## Blender GLUT ファイルの書き出し

書き出すオブジェクトを全て選択してしてからメニューの、`File >> Export >> glTF 2.0 (.glb/.gltf)` を選択

![0img](https://github.com/moxuse/ushio-3D-comic-icc/wiki/image/export_0.png "0img")

ファイルビューワーが出たら、右側の書き出し設定で

- Format `glTF Binary (.glb)` を選択

- `Limit to` : `Selected Objevcts` をチェック

- `+Y Up` をチェック

- Aplly Modifires をチェック

ファイル名を指定して保存します。

![1img](https://github.com/moxuse/ushio-3D-comic-icc/wiki/image/export_1.png "1img")

書き出した .glb ファイルは `/web/data/model/` に置きます。置いたら `data/config.json` の `fileName` に書き出したファイル名を指定しておきます。

## config.json の設定

config.json ではスクロールのスピード、カメラの始点終点座標、モデルファイル名などを設定しておけます。

| fileName ||| 読み込む.glbモデルファイルの名前 |
| - | - | - | - |
| camera ||||
|| speed || スクロールの速度 |
|| begin |||
||| x, y, z | カメラの開始点の座標 |
|| end |||
||| x, y, z | カメラの終点座標 |

