* * * 
この記事では、CASるゲーム班に新しく入った人に簡単なゲーム制作を体験してもらうために、ブロック崩しの作り方を解説します
簡単に制作できるゲームなので、初心者でも問題なくゲームを制作できると思います。<br>
わからないことがあれば気軽に質問してください。<br><br>
全n回に分けて解説していきます。今回は壁、ボールとバーの挙動を実装していきます。

# 新規プロジェクトの作成方法
Unityの新規プロジェクトを作成する前に、Unityのバージョンを確認してください。今回、使用するバージョンは2022.3.6f1です。多少バージョンが違っていても問題ないとは思いますが、一応このバージョンに合わせてください。<br><br>
それでは、Unityの新規プロジェクトを作成していきます。まず、新しいプロジェクトと書かれたボタンをクリックしてください。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/711720f7-97a7-46d9-9ca8-d755a571757d" width="800">

テンプレートは、一番上の2D(Built-ln Render Pipeline)を選択してください。プロジェクト名、保存先は自分が好きなようにしてください。<br>
ここでは、プロジェクト名はBreakoutとします。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/d27f0413-7464-40be-acb1-5cc778fdd961" width="700">


# ウィンドウのレイアウト、解像度
UnityEditorには、プロジェクトウィンドウ、シーンビュー、ヒエラルキーウィンドウ、インスペクターウィンドウ、ゲームビュー、ツールバーという7つのウィンドウがあります。これらのウィンドウのレイアウトは各自使いやすいようにしておきましょう。<br><br>
次に、ゲームビューの解像度はFull HD(1920×1080)を選択してください。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/6eddab62-bca9-4dad-826f-c31f67f93fe6" width="500">

# カメラの設定
本格的にゲームを作成するまえに、カメラの設定を行います。TransformコンポーネントのPositonで位置、CameraコンポーネントのSizeで表示範囲を調整できますが、今回は変更する必要はありません。<br>
<p>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/332b1ea3-00d4-47f9-98d7-5df8f04e03c9" width="500">
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/0964d742-2d56-44a5-ac45-01bbb3f8e12f" width="500">
</p>
CameraコンポーネントのBackgroundのColorを変更することで、背景の色を変更できます。最初は紫色になっていますが、黒色に変更してみましょう。色はRGBで表現されるので、黒色にするためにこれらの項目を全部0にしてください。

# 壁の作成
壁を作成していきましょう。<br><br>
ヒエラルキーウィンドウで右クリックして、「2D Object → Sprites → Square」と選択して四角のオブジェクトを3つ作成します。
これらのオブジェクトの名前はそれぞれ、「Top_Wall」「Right_Wall」「Left_Wall」にします。<br><br>
次にヒエラルキーウィンドウから、それぞれのオブジェクトを選択して、インスペクターウィンドウを開いて、Transformコンポーネントのサイズと位置を調整します。<br>

　**上の壁のScaleは(9.5, 0.4, 1)**<br>
　**左右の壁のScaleは(0.4, 10.5, 1)**<br>

位置は以下の表の通り
| 名前 | x | y | z |
| :--: | :--: | :--: | :--: |
| Top_Wall | 0 | 4.6 | 0 |
| Right_Wall | 4.55 | -0.5 | 0 |
| Left_Wall | -4.55 | -0.5 | 0 |
<br>
これで、壁が作成できました。<br>
(Sprite RendererコンポーネントのSpriteに画像を設定することで見た目を変えることができます。今回は画像を用意していないので、デフォルトのままです。)<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/8721bc76-ae3a-4404-8f24-64d145e719dd" width = 800><br>

## 当たり判定
このままでは、当たり判定がなく、見かけだけのハリボテです。なので、当たり判定をつけるために壁のオブジェクトにBox Collider 2Dコンポーネントをアタッチします<br>コンポーネントはオブジェクトを選択して、インスペクター下部のAdd Componentから追加できます。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/891eda18-cda1-44b1-a285-2712fd419307" width = 250>

# ボールの作成
「2D Object → Sprites → Cicle」から、オブジェクトを作成して、名前は「Ball」して、色は(250,70,10)、TransformコンポーネントのPositionを(0, -2.7,0)、Scaleを(0.3, 0.3, 1)にしてください。<br><br>
「Ball」にも壁と同じように当たり判定をつける必要があります。<br>
壁にはBox Collider 2Dをつけましたが、ボールは円形なので、Circle Collider 2Dをアタッチします。(Colliderをつけるときは、オブジェクトに合った形状のコライダーを選択するように注意しましょう。)<br>

## Rigidbodyの設定
ボールは壁、ブロック、バーと接触して跳ね返る必要があり、こういった挙動は物理演算によって実装できます。<br>
そこで、「ball」にRigidbody 2Dコンポーネントをアタッチします。<br><br>
Rigidbodyでは、mass(質量)、Linear Drag、Angular Drag(空気抵抗)、Gravity Scale(重力の大きさ)。Constraints(制約条件)などが設定できます。<br>
ここでは、空気抵抗、重力は必要ないので、それぞれの項目を0にしておきます。また、質量、制約条件は変更しないでください。<br><br>
これだけでは壁に接触した際うまく跳ね返らないので、プロジェクトウィンドウで右クリックして「Create → 2D → Physics Material 2D」と選択します。<br>
作成したPhysics Material 2Dの名前は、「Ball_Physics_Material」とします。<br><br>
Physics Material 2Dは、摩擦(Friction)、反発係数(Bounciness)を設定できます。今回は、摩擦は必要ないので、Frictionは0、Bouncinessを１にしてください。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/122c624f-5e78-470c-8a54-78d3438f5567" width = 400><br><br>
そして、これをRigidbodyコンポーネントのMaterialにドラッグ＆ドロップします。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/76415cce-6fe4-41c1-9164-28043a541c34" width = 750><br><br>

## ボールを動かしてみる
ボールを動かすためにスクリプトを書いてみましょう。<br><br>
スクリプトは、プロジェクトウィンドウを右クリックして、「Create → C# Sciript」を選択して作成できます。<br>
作成したスクリプトの名前は「Ball_Controller」とします。<br><br>
スクリプトはファイルにまとめておくと保管しやすくなります。<br>
プロジェクトウィンドウで右クリックして、「Create → Folder」でフォルダを作成して、名前を「Script」としておきましょう。スクリプトをこのフォルダにドラッグ＆ドロップして、中に入れておきましょう。このように、スクリプトはフォルダに入れて、まとめて管理するようにしましょう。<br><br>
そして、作成したスクリプトをダブルクリックして、コードエディタ上で開きましょう。（まだコードエディタを導入していない人は、「VisualStudio」、「VisualStudio Code」などを導入しましょう。）<br><br>
スクリプトを開いたら以下のコードを書いてください。
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Ball_Controller : MonoBehaviour
{   
    Vector2 speed = new Vector2 (5f,5f); //ボールの初速度
    Rigidbody2D rb;
    
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
        rb.velocity = speed;
    }
  
    void Update()
    {

    }
}
```
このスクリプトを「Ball」にドラッグ＆ドロップしてアタッチしましょう。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/db05ed6a-dc40-4b71-a671-887d84731c4a" width = 700>
<br><br>

このスクリプトについて解説していきます。
### 冒頭部分
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
```
まず、一番上のこれは、名前空間内に書かれたプログラムの機能を使用することを宣言しています。<br>
名前空間は、フォルダのようなものであり、以下のような階層構造になっています。
```
namespace Breakout
{
    namespace Ball
    {
        class Controller
        {
　　　　　 
        }  
    } 
}
```
また、同じ名前のクラスを定義することはできないため、エラーの原因となるのですが名前空間を使うことで避けることができます。(より詳しく名前空間に関して知りたい人は各自で調べてみてください)<br>

```
public class Ball_Controller : MonoBehaviour
```
ここでは、クラス名を定義しています。Ball_Controllerがクラス名となっていて、:の後ろが継承しているクラス名です。<br>
継承とは、クラス内の変数、メソッドなどを共有するための機能であり、MonoBehaviourというクラスが継承されていることがわかると思います。
現状では、MonoBehaviourというクラスがどういったものであるかを理解せず、スクリプトを書くときはMonoBehaviourを継承させておけばいいという認識で大丈夫です。

### 変数
```
Vector2 speed = new Vector2 (5f,5f); //ボールの初速度
Rigidbody2D rb;
```
変数の宣言を行っています。基本的に変数は```<型名> <変数名> = <初期値>```のように宣言します。<br>
ここで、使用しているVector2、Rigidbody2Dという型を簡単に説明していきます。<br><br>
Vector2は、引数に指定したfloat型の2つの変数の値を保管するクラスです。<br>
クラスであるため、new演算子を用いて、インスタンス化をしています。<br>
また、引数を指定できるので、インスタンス化するさいに、(5f,5f)を引数として渡しています。<br><br>
Rigidbody2Dは、Rigidbody2Dコンポーネントを格納することができる型です。<br><br>
これら二つ以外にもよく使う型を表にまとめておきます。
| 型名 | 扱うデータの種類 |
| ---- | ---------------|
| int | 整数を扱う　整数型|
| float | 単精度浮動小数点数を扱う　小数型　<br> 数字の後にfをつける(1.5f)|
| bool | true,falseの2つ値のうちどちらか1つを持つ  論理型|
| char | 一つの文字を扱う　文字型 |
| string | 複数の文字を扱う　文字列型 |
|GameObject| Unityにおけるゲームオブジェクトを扱う型 <br> ゲームオブジェクトが持つコンポーネントなどにアクセスすることができる|

「//」についても解説しておきます。これはコメントアウトといい、この後に書かれているものはプログラムから無視されます。プログラム中の変数、メソッドがどういったものであるかを説明するために使います。一人でゲーム制作を行うときは、使う必要はありませんが、複数人で作るときは、自分のプログラムをほかの人が見てもわかるようにコメントを書くようにしましょう。

### Start()
```
void Start()
{
rb = GetComponent<Rigidbody2D>();
rb.velocity = speed;
}
```
Start()メソッドは開始直度に一度だけ実行されます。<br><br>
GetComponetはコンポーネントを取得するための関数です。オブジェクト名.GetComponet<コンポーネント名>()で指定したオブジェクトのコンポーネントを取得できます。
ここでは、Rigidbody2Dコンポーネントを取得して、「rb」に代入しています。<br><br>
velocityはオブジェクトの速度をVector2型で保持しています。このvelocityに「speed」を代入することで、「Ball」に初速度(5,5)を与えて斜め45°に飛んでいくようにしています。

### Upadate()
```
void Update()
{

}
```
Update()メソッドはスクリプトがアクティブになっているとき、毎フレーム実行されます。
このスクリプトでは、何も処理を記述していません。<br><br>
これでゲームを開始するとボールが動くようになりました。では、画面上部の再生ボタンを押して、ボールが動くのを確認してみましょう。<br>

https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/b463eaea-3bf3-4a18-a217-4f172c87e251

# バーの作成
ボールが動くようになったので、そのボールを跳ね返させるためのバーを作成していきましょう。<br>
「Square」を作成して、名前は「Bar」、色は(0,30,250)、TransformコンポーネントはPositionを(0,-3,0)、Scaleを(1.7,0.3,1)に設定しておいてください。<br>
バーが壁、ボールと接触できるようにBox Collider2Dをアタッチして当たり判定をつけましょう。
<br><br>
また、このバーは動かす必要があるので、Rigidbodyコンポーネントもアタッチして物理演算を実装します。ボールと同様に、空気抵抗、重力の項目をそれぞれ0にしておいてください。<br><br>
次に、Constraints(制約条件)の設定を行います。Constraintsでは、オブジェクトの座標移動、回転を制限できます。<br>
 <table>
    <tr>
      <td>Freeze Position X</td>
      <td>X軸方向に移動させない</td>
    </tr>
    <tr>
      <td>Freeze Position Y</td>
      <td>Y軸方向に移動させない</td>
    </tr>
    <tr>
      <td>Freeze Rotation Z</td>
      <td>Z軸の回転をさせない</td>
    </tr>
 </table> 

Y軸方向の移動、Z軸の回転をなくしておいてください。<br><br>
このままだと、ボールが跳ね返った時、バーが横に移動してしまいます。<br>

https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/168faec1-c300-42bd-a8aa-85002a9267db

こうなってしまうのは、バーの質量がボールの質量と同じであるためです。バーの質量が小さいため、ボールとの衝突で受ける力によって横に移動してしまいます。<br>
これを改善するために、Massの値を100にして、バーの質量を大きくしておきましょう。<br><br>
<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/525023ca-8e96-43b1-ad48-6f55b1e89b48" width = 350>

## バーを操作できるようにする
スクリプトを作成して、バーを左右に移動できるようにしましょう。Bar_Controllerスクリプトを作成して、アタッチしたら、以下のコードを書いてください。
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Bar_Controller : MonoBehaviour
{
    Rigidbody2D rb;
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        if(Input.GetKey(KeyCode.D))
        {
            rb.velocity = new Vector2(7f,0f);
        }
        else if(Input.GetKey(KeyCode.A))
        {
            rb.velocity = new Vector2(-7f,0f);
        }
        else
        {
            rb.velocity = Vector2.zero;
        }
    }
}
```
Update()メソッド内の処理を解説していきます。
```
if(Input.GetKey(KeyCode.D))
{
    rb.velocity = new Vector2(7f,0f);
}
```
if文は()内の条件式がtrueのとき、{}内の処理が実行されます。<br>
この条件式のInput.GetKey(KeyCode.D)はDキーが押されている間ずっとtrueを返します。<br>
そして、RigidbodyのvelocityというパラメータにVector2(7f,0f)を代入して、右方向に一定の速度を与えています。<br><br>
```
else if(Input.GetKey(KeyCode.A))
{
   rb.velocity = new Vector2(-7f,0f);
}
else
{
   rb.velocity = Vector2.zero;
}
```
else ifは上のifが満たされなかったときに条件式がチェックされ、trueなら処理が実行されます。<br>
else ifは何個でも連続して使うことができます。<br><br>
elseは上のif、else ifの条件式がすべて満たされなかったときに実行されます。<br>
Vector2.zeroは、x、y成分が0の2次元ベクトルです。<br><br>
これで、バーを動かして、ボールを跳ね返せるようになったので、ブロックを作っていきます。

# ブロックを作る
「Square」を作成して、名前は「Block」、色は好きな色にしておいてください。ブロックは、バーやボールを違い、複数個作る必要があります。<br>
こういったときは、プレハブを使うことで、簡単に実装できます。

## プレハブとは
プレハブは、オブジェクトのテンプレートのようなもので、簡単にオブジェクトを複製することができます。<br><br>
では、ヒエラルキーウィンドウの「Block」をプロジェクトウィンドウにドラック＆ドロップして、プレハブを作ってみてください。<br><br>
プレハブが出来たら、シーンウィンドウにドロップ＆ドラッグしてオブジェクトを複製してみてください。<br>
このように、プレハブから複製したオブジェクトをインスタンスと呼びます。<br><br>
次に「Block」のプレハブを編集していきます。<br>
色を(210,255,0)、Scaleを(1.2,0.4,1)に変更しましょう。<br>
当たり判定も必要なので、Box Collider 2Dコンポーネントをアタッチしておきましょう。<br><br>
そうすると、シーンウィンドウ上のインスタンスの色、サイズも変わり、コンポーネントもアタッチされます。<br>
このようにプレハブでは、元のプレハブを編集すると、すべてのインスタンスに変更が反映されます。

## ブロックの配置
プレハブからブロックを複製して、15個配置してください。<br>
配置する座標は以下の表のとおりです。
| 名前 | x | y | z | 名前 | x | y | z | 名前 | x | y | z |
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| Block | -3.3 | 4 | 0 | Block(5) | -3.3 | 3.3 | 0 | Block(10) | -3.3 | 2.6 | 0 |
| Block(1) | -1.65 | 4 | 0 | Block(6) | -1.65 | 3.3 | 0 | Block(11) | -1.65 | 2.6 | 0 |
| Block(2) | 0 | 4 | 0 | Block(7) | 0 | 3.3 | 0 | Block(12) | 0 | 2.6 | 0 |
| Block(3) | 1.65 | 4 | 0 | Block(8) | 1.65 | 3.3 | 0 | Block(13) | 1.65 | 2.6 | 0 |
| Block(4) | -1.65 | 4 | 0 | Block(9) | 3.3 | 3.3 | 0 | Block(14) | 3.3 | 2.6 | 0 |

<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/aedfbd43-7338-482d-8369-e6e7b070bb1a" width = 450>

## ブロックを破壊できるようにする
ボールがブロックと接触したら、ブロックが壊れるようにします。<br>
そのためには、ボールとブロックの接触を検知するスクリプトを作成する必要があります。<br><br>
スクリプトを作る前に、どちらのオブジェクトで接触検知をするかを考えてみましょう。<br>
ブロックは15個もシーンに存在するため、ブロックで接触検知を行うと処理が重くなってしまいます。そのため、今回はボールに接触検知機能を実装します。

## タグの設定
スクリプトを書く前に「Block」オブジェクトに「Block」タグをつけましょう。タグは、オブジェクトの識別に用いられます。<br>
タグは、「Block」のプレハブのインスペクターウィンドウ上部の「Tag」のプルダウンから選択できます。デフォルトでいくつかのタグが用意されていますが、「Block」タグは新規で作成する必要があります。プルダウンの「Add Tag」を選択してください。

<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/609fc556-f174-4a6a-8ac1-55b749fed959" width = 300><br>
以下のようなものが表示されるので、「Tags」の＋マークをクリックして、「Block」と入力して、Saveしましょう。<br>
これで、プルダウンから「Block」タグを選択できるようになるので、プレハブに「Block」タグを設定しておいてください。

<img src="https://github.com/ryuukitomi/CASru-BreakOut/assets/139540839/63a3c23f-d886-4c33-8ed4-5e18180ea366" width = 650>

## スクリプトを書き足す
先ほど設定したタグを用いて、衝突検知を行えるように「Ball_Controller」スクリプトに以下のコードを書き足します。
```
void OnCollisionEnter2D(Collision2D other) 
{
    if(other.gameObject.CompareTag("Block"))
    {
        Destroy(other.gameObject);
    } 
}
```
OnCollisionEnter2D(Collision2D other)メソッドはコライダーを持つオブジェクトが別のコライダーと接触した際に一度呼ばれます。<br>
このメソッドが呼ばれたとき、引数に衝突に関する情報(衝突地点、衝突したオブジェクト)を管理するCollision2Dクラスのインスタンスが渡されます。<br><br>
最初にother.gameobject.CompareTag("Block")でタグが「Block」がどうかをチェックしています。<br>
other.gameobjectは衝突したオブジェクトの情報を保管しており、これを取得することで、衝突したオブジェクトのタグが「Block」かどうかを調べることができています。<br><br>
接触したオブジェクトのタグが「Block」だったら、そのオブジェクトはDestoryメソッドによって、シーンから削除されます。<br>
Destoryメソッドは引数に指定されたオブジェクトを削除します。<br><br>

これで、ブロックが壊れるようになり、ブロック崩しとしてとりあえずは遊べるようになりました。<br>
次のページでは、よりゲームとして楽しめるように、ボールを落としたときの処理、ブロックをすべて壊してクリアしたときの処理の実装を行っていきます。






