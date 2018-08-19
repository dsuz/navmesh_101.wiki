# NavMesh Agent を設定する
NavMesh を使って、ターゲットを自動追跡する部分を作る。

- Plane を原点に置く。名前を Floor に変える。Main Camera の Transform を調整して Floor 全体がだいたいカメラに収まるようにする。
- Standard Asset をインポートする
  - メニューの Assets > Import Package で Standard Asset の一覧が出てこない場合は [Download Archive](https://unity3d.com/jp/get-unity/download/archive) または Asset Store からダウンロード/インストールする
  - メニューの Assets > Import Package > Characters をインポートする
- /Standard Assets/Characters/ThirdPersonCharacter/Prefabs/AIThirdPersonController をシーンに置く。オブジェクトの名前を Player に変える
- Plane を原点に置く。名前を Target に変える。Transform - Scale を (0.1, 1, 0.1) に変える。
- Player オブジェクトの AICharacterControl コンポーネントの Target に Target オブジェクトをアサインする
- Navigation ウインドウを表示して、Object ボタンをクリックし、Floor の Mesh Renderer を Navigation Static (Walkable) に設定する
- Navigation ウインドウの Bake ボタンを押して Bake を行う
- シーンを実行して Target オブジェクトをシーンビューで動かし、Player がそれを追いかけることを確認する

# 障害物を置いて NavMesh に認識させる
現状ではまっすぐ移動するだけなので、障害物を置いてそれを回避させるようにする。

- Cube を置いて名前を Wall に変える。大きさを調整し、（例: Scale を (3, 1, 0.5), Position の Y を 0.5 にする）適当な場所に配置する。
- Wall を Duplicate して、移動したり回したりして適当に配置する。これを適当な回数繰り返して迷路状のものを作る
- 実行して Target オブジェクトを動かし、「壁に引っかかってしまう」ことを確認する
- Navigation ウインドウを表示して、Object ボタンをクリックし、Wall を全部選んで を Navigation Static (Not Walkable) に設定する
- Navigation ウインドウの Bake ボタンを押して Bake を行う
- シーンを実行して Target オブジェクトをシーンビューで動かし、Player が壁をよけながら移動することを確認する

# TargetPicker を作る
ここまでは Target をシーンビューで動かしていたが、それをゲーム画面でできるようにする。

- 新しい C# スクリプト TargetPickerController を作り、コードを追加する [（コード）](https://github.com/dsuz/navmesh_101/blob/75aca723103ab24b3b152afee1a99651e237fbe4/Assets/TargetPickerController.cs)
- Empty Object を作って名前を TargetPicker に変え、TargetPickerController コンポーネントを追加する
- TargetPickerController コンポーネントの Target に Target オブジェクトをアサインする
- Main Camera オブジェクト Tag を MainCamera に変える
- シーンを実行して Floor をクリックすると Target がそこに移動し、Player がそれを追いかけることを確認する。現時点では Wall をクリックすると空中や Wall にめり込んで Target が現れるが、それは現時点では無視する

# カメラを動かし、色を付ける
Standard Asset を使ってカメラが自動的にプレイヤーを追尾するようにする。また、アセットで床や壁を飾る。

- Asset をインポートする
  - メニューの Assets > Import Package > Cameras をインポートする
  - メニューの Assets > Import Package > Prototyping をインポートする
- Main Camera オブジェクトを無効化し、代わりに /Standard Assets/Cameras/Prefabs/MultipurposeCameraRig をシーンに置く
- Player オブジェクトの Tag を Player に変える
- 実行して画面をクリックし、プレイヤーの移動と共にカメラが動くことを確認する
- Floor オブジェクトの Mesh Renderer コンポーネントの Materials に NaviGrid を、Target オブジェクトには YellowSmooth を、Wall 達には PinkGrid をアサインする
- もうちょっとよい見た目にしたいならば Asset Store でマテリアルを探すとよい。以下のようなものがある。
  - https://assetstore.unity.com/packages/2d/textures-materials/abstract/early-prototyping-material-kit-51761
  - https://assetstore.unity.com/packages/2d/textures-materials/free-material-scan-samples-vol-1-100501
  - https://assetstore.unity.com/publishers/4986

# 調節してみる
以下のような調節をしてみよう。

- 例えば以下を変えて Navigation を変えてみる。これらを変えた時は Mesh を Bake しなおすこと。
  - Floor の大きさを変えてみる
  - 迷路を作り変えてみる
- 以下のような Player オブジェクトの NavMeshAgent コンポーネントの設定を調節してみる。
  - Steering - Speed で速さが変わる
  - Obstacle Avoidance の Radius で「どれくらい障害物と距離を取るか」を調整する
- Floor, Wall などに別のマテリアルをアサインしてみる
- MultipurposeCameraRig の画角や追いかける挙動を変えてみる
  - AutoCam コンポーネントの Move Speed, Turn Speed を変えると動く速さが変わる
  - MultipurposeCameraRig の子オブジェクトの Pivot の Transform - Position/Rotation を変えると画角が変わる

# Skybox を追加する
Skybox の仕組みを使って背景を追加する。

- Asset Store から https://assetstore.unity.com/packages/2d/textures-materials/sky/sky5x-one-6332 をインポートする
- メニューから Window > Rendering > Lighting Settings を選んでウインドウを出し、Skybox Material に sky5X3 をアサインする（メニューの場所は Unity のバージョンによって違うので要注意）
- 実行して動作確認し、Skybox が回ることを確認する
- Asset Store から好みの無料 Skybox をダウンロード・インポートして設定してみよう。無料の Skybox 一覧は [こちら](https://assetstore.unity.com/categories/2d/textures-materials/sky/?k=price%3A0&order_by=popularity&q=category%3A18&q=price%3A0&rows=42) からアクセスできます。

# モデルを変える
キャラクターを別のもの（別のモデル）に変更する。Mecanim を使って別のモデルにも同じアニメーションをさせるようにする。

- [ここ](http://unity-chan.com/download/releaseNote.php?id=SDUnityChan) から最新版の SD ユニティちゃんモデルデータをダウンロードし、インポートする
- Player オブジェクトの子オブジェクトである EthanBody, EthanGlasses, EthanSkeleton を無効化する
- /UnityChan/SD_unitychan/Prefabs/SD_unitychan_humanoid をシーン状に置き、SD_unitychan_humanoid オブジェクトの子オブジェクトをすべて Player オブジェクトの子オブジェクトに設定する。子オブジェクトを移動した後は SD_unitychan_humanoid は削除する。
- Player オブジェクトの Animator コンポーネントの Avatar を EthanAvatar > SD_unitychan_humanoidAvatar に変える
- 実行して SD ユニティちゃんのモデルが画面内を動くことを確認する。
- Unity に組み込まれた Mecanim という仕組みを使えば、別のモデルを同じようにゲーム内で動かすことができる。Asset Store から "mecanim ready" という検索キーワードでモデルを検索し、モデルの説明にそう書かれていたら大抵はこれと同じ要領でモデルを差し替えることができる。余裕があったらやってみましょう。

# ミニマップを作る
画面の隅にミニマップを表示させる。もう一台カメラを設置して上から撮影し、それを画面の隅に表示する。

- Camera オブジェクトを作り、Projection を Orthographic にする。Transform - Rotation - X を 90 にして真上から撮影するようにする。
- Camera オブジェクトの Camera コンポーネント Viewport Rect を調整し、右下などに小さく表示するように調整する。次のようにすると大体右下に表示されるので、あとは適宜調整する
  - X: 0.85
  - W: 0.1
  - Y: 0.05
  - H: 0.1
- 実行してミニマップが適切に動くことを確認する

# Raycast のレイヤマスクを設定して、Wall に Target が出ないようにする
Wall をクリックした場合に Wall にめり込んだ Target を表示させないようにする。そのためにレイヤーマスクを使って Wall には Ray が当たらないようにする。

- TargetPickerController に処理を追加する [（コード）](https://github.com/dsuz/navmesh_101/blob/4516760ed06723c61fc5c7fb7eadb2f7199fca70/Assets/TargetPickerController.cs)
- メニューから Edit > Project Settings > Tags and Layers を選び、空いている User Layer に Floor という名前を付ける
- TargetPicker オブジェクトの TargetPickerController コンポーネント - Mask に Floor を設定する
- Floor オブジェクトの Layer を Floor に設定する
- 実行して Wall には Ray が当たらなくなったことを確認する

# ミニマップのマーカーを作る
ミニマップにキャラクターが映っているので、キャラクターの代わりにマーカーを表示する。マーカーはキャラクターの頭上に設定するが、ミニマップにはキャラクターが映らないように、メイン画面にはマーカーが映らないようにする。そのためにレイヤーを利用する。

- Target オブジェクトを Duplicate して名前を Marker に変える
- Marker オブジェクトを Player オブジェクトの子オブジェクトにして、Transform - Position - Y を 1.5 にしてミニマップに Unity ちゃんが映らないようにする
- メニューから Edit > Project Settings > Tags and Layers を選び、空いている User Layer に MiniMap という名前を付ける
- Marker オブジェクトの Layer を MiniMap に変える
- MultipurposeCameraRig の子オブジェクトから MainCamera オブジェクトを探し、その Camera コンポーネントの Culling Mask の設定から MiniMap を外す。これで MainCamera には MiniMap レイヤーのオブジェクトは映らなくなる
- 実行してミニマップには Unity ちゃんが映らず、メイン画面には Marker が映らないことを確認する
