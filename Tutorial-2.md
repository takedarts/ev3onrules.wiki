# チュートリアル2 -フィルタの実装-
## フィルタの実装

このフレームワークでは、複数の制御プログラムで使用する共通機能を「フィルタ」もしくは「共通ライブラリ」として実装します。

1. フィルタとして実装  
Filterクラスを継承したフィルタクラスを src/rule 以下に作成します。
2. 共通ライブラリとして実装
通常の手順で作成した共通ライブラリを src/share 以下に保存します。

ルールオブジェクトから、フィルタクラスや共通ライブラリとして実装した機能を呼び出すことができます。
ただし、共通ライブラリと異なり、フィルタクラスには自動実行機能があります。
EV3onRulesでは、ルールが実行される前に、すべてのフィルタ機能が実行されれます。

フィルタを実装する手順は以下の通りです。

1. Filterクラスを継承したルールクラスを src/filter 以下に作成する。
    - クラス名は Filter で終わる名前（例： SampleFilter)とする。
    - ファイル名はクラス名と同じものにする。  
例： クラス名が SampleFilter なら、ファイル名は SampleFilter.h と SamleFilter.cpp とする。  
※ この作業は「make filter」コマンドを実行することで自動で行われる。
    - 作成したフィルタクラスの初期化関数 `init`、実行関数 `run` を実装する。

すべてのフィルタには「フィルタ番号」が設定されており、「フィルタ番号」を指定することでフィルタクラスの機能を呼び出すことができます。

## サンプルプログラム
### サンプルプログラムの動作
<img src="https://github.com/takedarts/ev3onrules/wiki/image/framework_filter.png" alt="Sample1" align="right">
ここでは、次のように動作するフィルタを開発します。

- タッチセンサが押されるとカウントを1つ増やす
- `getCount()` 関数が現在のカウントを返す
- `reset()` 関数がカウントを0に戻す

### フィルタの実装
タッチセンサの押された回数をカウントするため、次のフィルタを実装します。

- フィルタ番号: 0
- フィルタ名: TouchCount
- 動作:
    - タッチセンサの状態を確認
    - 以前の状態が「押されていない」状態で現在が「押されている」状態の場合はカウントを+1
    - 現在のタッチセンサの状態を保存

「make filter」コマンドを実行することでフィルタプログラムのファイルを作成できます。

* [TouchFilter.cpp](Tutorial-TouchFilter.cpp.1)
* [TouchFilter.h](Tutorial-TouchFilter.h.1)

このファイルを作成するためにフィルタ名(filter name)とフィルタ番号(filter number)を入力する必要があります。
ここでは、フィルタ名「TouchCount」とフィルタ番号「0」を入力します。

```
 % make filter
 filter name (e.g. Sample) : TouchCount
 filter number (e.g. 0) : 0
```

上記のコマンドを実行すると、以下のファイルが作成されます。

- [[rule/filter/TouchCountFilter.cpp>開発フレームワーク/チュートリアル2/TouchCountFilter.cpp.1]]
- [[rule/filter/TouchCountFilter.h>開発フレームワーク/チュートリアル2/TouchCountFilter.h.1]]

[[TouchCountFilter.cpp>開発フレームワーク/チュートリアル2/TouchCountFilter.cpp.1]]には以下の関数が含まれる。

- 実行関数: run
 void TouchCountFilter::run(FilterManager* filterManager, DeviceManager* deviceManager)
ルールが実行される前にすべてのフィルタの実行関数(run)が実行される。

まず、タッチセンサの「状態」と「押された回数」を保存する変数と、押された回数を「取得」「変更」するための関数を用意する。これらの変数を関数を定義するため、ヘッダファイル(TouchCountFilter.h)にあるTouchCountFilterクラスの定義に以下の変数と関数を追加する。
- タッチセンサの状態を保存する変数 : プライベート変数「pressed」
- 押された回数を保存する変数 : プライベート変数「count」
- 押された回数を取得するための関数 : パブリック関数「getCount()」
- 押された回数を変更するための関数 : パブリック関数「reset()」

 class TouchCountFilter: public etrobo::Filter
 {
 private:
   /**
    * タッチセンサが押された回数。
    */
   uint32_t count;
 
  /**
   * タッチセンサが押されていればtrue。
   */
  bool pressed;
  
 public:
   /**
    * タッチセンサが押された回数を返す。
    */
   uint32_t getCount();
 
   /**
    * タッチセンサの押された回数を0にする。
    */
   void reset();
 　...
 };

次に、変数countと変数pressedの初期化処理をTouchCountFilter.cppにあるTouchCountFilterクラスのコンストラクタに追加する。

 TouchCountFilter::TouchCountFilter() :
         Filter(TouchCountFilter::NUMBER)
 {
   count = 0;
   pressed = false;
 }

さらに、タッチセンサの状態を確認して変数conutを増やす処理を実行関数(run)に追加する。

 void TouchCountFilter::run(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   bool touch = deviceManager->getSensor()->isTouchPressed();
 
   if (pressed == false && touch == true) {
     count += 1;
   }
 
   pressed = touch;
 }

最後に、変数countの値を取得する関数(getCount)とリセットする関数(reset)の実装をTouchCountFilter.cppに追加する。

 /**
  * タッチセンサが押された回数を返す。
  */
 uint32_t TouchCountFilter::getCount()
 {
   return count;
 }
 
 /**
  * タッチセンサの押された回数を0にする。
  */
 void TouchCountFilter::reset()
 {
   count = 0;
 }

*** フィルタの利用 [#h1b86eda]
[[チュートリアル1>開発フレームワーク/チュートリアル1]]で作成したStartRuleを変更し、以下のような初期化動作を行うようにする。

+ タッチセンサが1回押された時
++ 初期化処理の実行フラグがfalseならば
+++ ジャイロセンサを初期化する
+++ 倒立ライブラリを初期化する
+++ 音を鳴らす
+++ 初期化処理の実行フラグをtrueにする
++ 初期化処理の実行フラグがtrueならば
+++ 何もしない
+ タッチセンサがもう1回押された時
++ StraightRuleに移行する(走行開始)

まず、初期化処理の実行フラグをStartRuleクラスのプライベート変数として定義する。src/rule/StartRule.hにStartRuleクラスの定義があるので、この定義にプライベート変数 initialized を追加する。

 class StartRule: public etrobo::Rule
 {
 private:
   /**
    * 初期化処理が行われていればture。
    */
   bool initialized;
 ...
 };

また、この変数 initialize をStartRule.cppにあるのStartRuleクラスのコンストラクタで初期化する(falseに設定する)。

 StartRule::StartRule() :
         Rule(StartRule::NUMBER)
 {
   initialized = false;
 }

次に、StartRuleの初期化関数(init)で、TouchCountFilterのカウントを0に設定する。FilterクラスにはgetFilter(FilterManager*)関数(static関数)が定義されており、この関数を使うことでFilterクラスのオブジェクトを取得することができる。

 void StartRule::init(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   TouchCountFilter::getFilter(filterManager)->reset();
 }

さらに、StartRuleの実行関数(run)にタッチセンサが１回押された時の処理を記述する。また、初期化処理を２回以上実行しないようにするため、初期化処理の実行フラグ initialized の確認と設定を行う。

 void StartRule::run(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   TouchCountFilter* filter = TouchCountFilter::getFilter(filterManager);
 
   if (initialized == false && filter->getCount() == 1) {
     deviceManager->getSensor()->resetGyro();
     balance_init();
     deviceManager->getBody()->playSpeakerTone(480, 200, 80);
     initialized = true;
   }
 }

最後に、タッチセンサがもう1度押された(2回目が押された)ときに、StraightRuleに処理を移すように終了判定関数(next)に判定処理を記述する。

 int32_t StartRule::next(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   TouchCountFilter* filter = TouchCountFilter::getFilter(filterManager);
 
   if (filter->getCount() == 2) {
     return StraightRule::NUMBER;
   }
   else {
     return StartRule::NUMBER;
   }
 }

以上で、タッチセンサが1回押された時に初期化処理を行い、2回目が押された時に走行を開始するプログラムとなる。

*** サンプルプログラムの完成版 [#k6a21a3f]
- [[rule/filter/TouchCountFilter.cpp>開発フレームワーク/チュートリアル2/TouchCountFilter.cpp.2]]
- [[rule/filter/TouchCountFilter.h>開発フレームワーク/チュートリアル2/TouchCountFilter.h.2]]
- [[rule/rule/StartRule.cpp>開発フレームワーク/チュートリアル2/StartRule.cpp.3]]
- [[rule/rule/StartRule.h>開発フレームワーク/チュートリアル2/StartRule.h.3]]
