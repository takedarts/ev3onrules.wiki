# チュートリアル1 -ルールの実装-

## ルールの実装
<img src="https://github.com/takedarts/ev3onrules/wiki/image/framework_controller.png" alt="Controller" align="right">
このフレームワークでは、制御プログラムを「ルール」として実装します。このルールの実装手順を説明していきます。

 1. Ruleクラスを継承したルールクラスを src/rule 以下に作成します。
    * クラス名は Rule で終わる名前(例: SampleRule)とします。
    * ファイル名はクラス名と同じものにします。  
    例: クラス名が SampleRule なら、ファイル名は SampleRule.h と SamleRule.cpp 。
    + これらのファイルは「make rule」コマンドを実行することで自動で生成されます。
2. 作成したルールクラスの初期化関数(init)、実行関数(run)、終了判定関数(next)を実装します。

すべてのルールには「ルール番号」が設定されており、アプリケーション起動時にはルール番号「0」のルールが実行されます。実行中のルールの終了判定関数(next)が別のルール番号を返した場合、指定された番号のルールに処理が移ります。もし、存在しないルール番号が指定された場合、このアプリケーションの動作を終了します。

新しいルールが実行対象となった場合、最初にそのルールの初期化関数(init)を実行します。続いて、指定された間隔で実行関数(run)と終了判定関数(next)を実行します。もし、終了判定関数(next)が異なるルール番号を返した場合、指定されたルールを新しい実行対象のルールとします。

<img src="https://github.com/takedarts/ev3onrules/wiki/image/framework_rule.png" alt="Rule">

## サンプルプログラム
### サンプルプログラムの動作
<img src="https://github.com/takedarts/ev3onrules/wiki/image/framework_sample1.png" alt="Sample1" align="right">
次のように動作するサンプルプログラムを開発していきます。

* 【手順0】（ルール番号=0）
    * デバイスとライブラリの初期化を行う。
    * タッチセンサが押されたら【手順1】を実行する。
* 【手順1】（ルール番号=1）
    * 直進する。
    * 50cm進んだら【手順2】を実行する。
* 【手順2】（ルール番号=2）
    * 右に旋回する。
    * 25cm進んだら【手順1】を実行する。

### 【手順0】の実装
アプリケーション起動直後に動作するプログラムを実装します。

このフレームワークはルール番号が「0」のプログラムから実行するため、起動直後の動作をルール番号「0」のルールとして実装します。

* ルール番号: 0
* ルール名: Start
* 動作: 
    * ジャイロセンサを初期化
    * 倒立ライブラリを初期化
* 終了処理:
    * タッチセンサが押されたら【手順1】（ルール番号=1）に移行

「make rule」コマンドを実行することでルールプログラムのファイルを自動的に作成されます。
このファイルを作成するためにルール名(rule name)とルール番号(rule number)を入力する必要ががあります。ここでは、ルール名「Start」とルール番号「0」を入力しています。

    % make rule
    rule name (ex: Sample) : Start
    rule number (ex: 0) : 0

上記のコマンドを実行すると、以下のファイルが作成される。

* [StartRule.cpp](Tutorial-StartRule.cpp.1)
* [StartRule.h](Tutorial-StartRule.h.1)

作成された [StartRule.cpp](Tutorial-StartRule.cpp.1) には以下の関数の実装が含まれます。

* 初期化関数: init  
 `void StartRule::init(FilterManager* filterManager, DeviceManager* deviceManager)`  
このルールが実行される直前に１回だけ実行される関数。  
必要な初期化処理を実装する。
* 実行関数: run  
 `void StartRule::run(FilterManager* filterManager, DeviceManager* deviceManager)`  
このルールの処理を記述する関数。  
センサからの値の取得やモーターの制御などを実装する。
* 終了判定関数: next  
 `int32_t StartRule::next(FilterManager* filterManager, DeviceManager* deviceManager)`  
このルールの終了判定を行う関数。  
このルールを継続実行する場合、このルールの番号を返す。  
このルールを終了する場合、次に実行するルールの番号を返す。  
この関数から返されたルール番号が存在しない場合、アプリケーションを終了する。  

ここではジャイロセンサと倒立ライブラリの初期化を行うので、初期化関数(init)に初期化処理を実装します。  
ジャイロセンサを初期化するためには、[DeviceManager](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_device_manager.html)オブジェクトの`getSensor()`関数を実行し、この関数から得られた[Sensor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_sensor.html)オブジェクトの`resetGyroAngle()`関数を実行します。
また、倒立制御ライブラリを初期化するためには`balance_init()`関数を実行します。

```c++
 void StartRule::init(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   deviceManager->getSensor()->resetGyro();
   balance_init();
 }
```

また、タッチセンサが押されると手順1(ルール番号=1)に遷移するように、終了判定関数(next)に判定処理を実装する。タッチセンサの観測値を取得するためには、[Sensor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_sensor.html)オブジェクトの`isTouchPressed()`関数を実行します。

```c++
 int32_t StartRule::next(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   if(deviceManager->getSensor()->isTouchPressed()){
     return StraightRule::NUMBER;
   }
   else{
     return StartRule::NUMBER;
   }
 }
```

### 【手順1】の実装
直進走行するプログラムを実装します。

* ルール番号: 1
* ルール名: Straight
* 動作: 
    * 直進走行
* 終了処理:
    * 50cm進んだら【手順2】（ルール番号=2）に移行

「make rule」コマンドを実行してルールプログラムのファイルを作成します。

```
 % make rule
 % rule name (ex: Sample) : Straight
 % rule number (ex: 0) : 1
```

以下のファイルが生成されます。

* src/rule/StraightRule.cpp
* src/rule/StraightRule.h

StraightRule.cppに以下の動作を実装します。

まず、実行関数(run)に直進動作のプログラムを実装します。  
ジャイロセンサの観測値は[Sensor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_sensor.html)オブジェクトから取得できます。[DeviceManager](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_device_manager.html)オブジェクトの`getSensor()`関数を実行すると[Sensor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_sensor.html)オブジェクトが得られ、このオブジェクトの`getGyroRate()`関数を実行することでジャイロセンサの観測値を取得できます。  
モーターの状態値は[Motor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_motor.html)オブジェクトから取得できます。[DeviceManager](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_device_manager.html)オブジェクトの`getLeftMotor()`関数を実行すると左モーターの[Motor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_motor.html)オブジェクトを取得できます。この[Motor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_motor.html)オブジェクトの`getCount()`関数を実行することにより、左モーターの現在の回転角度を取得できます。また、同様に、[DeviceManager](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_device_manager.html)オブジェクトの`getRightMotor()`関数を実行すると右モーターの[Motor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_motor.html)オブジェクトが取得でき、このオブジェクトから右モーターの回転角度を取得できます。  
バッテリの電圧は、[Body](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_body.html)オブジェクトから取得できます。[DeviceManager](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_device_manager.html)オブジェクトの`getBody()`関数を実行すると[Body](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_body.html)オブジェクトを取得できます。この[Body](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_body.html)オブジェクトの`getBatteryVoltage()`関数を実行することにより現在のバッテリの電圧値を取得できます。  
上記の得られた値を`balance_control()`関数に渡すと倒立させるために必要なモーターの回転力が計算できます。モーターの制御を行うためには、[DeviceManager](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_device_manager.html)オブジェクトの`getLeftMotor()`か`getRightMotor()`関数を実行し、これらの関数から得られた[Motor](https://takedarts.github.io/ev3onrules/apidoc/1.0/classetrobo_1_1_motor.html)オブジェクトの`setPower()`関数の引数に「回転力」を設定することで、各モーターの回転力を設定できます。

```c++
 void StraightRule::run(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   float speed = 50;
   float turn = 0;
   float gyro = deviceManager->getSensor()->getGyroRate();
   float left_count = deviceManager->getLeftMotor()->getCount();
   float right_count = deviceManager->getRightMotor()->getCount();
   float battery = deviceManager->getBody()->getBatteryVoltage();
   signed char left_pwm;
   signed char right_pwm;
 
   balance_control(speed, turn, gyro, 0, left_count, right_count, battery, &left_pwm, &right_pwm);
 
   deviceManager->getLeftMotor()->setPower(left_pwm);
   deviceManager->getRightMotor()->setPower(right_pwm);
 }
```

次に、50cm進んだら【手順2】に移行するプログラムを実装します。

ロボットが進んだ距離は左右モーターの回転角度から計算します。そのためには、ルール開始時のモータの回転角度を記録しておく必要があります。そこで、まず、角度を保存する変数`start`をStraightRuleクラスのプライベート変数として定義します。  
ヘッダファイルStraightRule.hにStraightRuleクラスの定義が記述してあるので、このクラス定義にプライベート変数`start`を追加します。

```c++
 class StraightRule: public etrobo::Rule
 {
 private:
   /**
    * モーターの回転角度の基準値。
    */
   int32_t start;
 ...
 };
```

また、StraightRuleクラスのコンストラクタに、プライベート変数`start`の初期化処理を追加します。

```c++
StraightRule::StraightRule() :
        Rule(StraightRule::NUMBER)
{
  start = 0;
}
```

次に、ルール開始時のモーターの回転角度をプライベート変数`start`に記録する処理を初期化関数`init`に実装します。ここでは、左右のモーターの回転角度の平均を記録しています。

```c++
 void StraightRule::init(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   int32_t left_count = deviceManager->getLeftMotor()->getCount();
   int32_t right_count = deviceManager->getRightMotor()->getCount();
 
   start = (left_count + right_count) / 2;
 }
```

最後に、50cm進むと【手順2】に移行する処理を終了判定関数`next`に実装します。車輪の周囲の長さが約25cmなので、各モーターが2周(720度)回転すると50cm進んだことになります。

```c++
 int32_t StraightRule::next(FilterManager* filterManager, DeviceManager* deviceManager)
 {
   int32_t left_count = deviceManager->getLeftMotor()->getCount();
   int32_t right_count = deviceManager->getRightMotor()->getCount();
   int32_t count = (left_count + right_count) / 2;
 
   if(count - start > 720){
     return CurveRule::NUMBER;
   }
   else{
     return StraightRule::NUMBER;
   }
 }
```

### 【手順2】の実装
旋回走行するプログラムを実装します。

* ルール番号: 2
* ルール名: Curve
* 動作: 
    * 右に旋回しながら走行
* 終了処理:
    * 25cm進んだら【手順1】（ルール番号=1）に移行

まず、「make rule」コマンドを実行してルールプログラムのファイルを作成します。

```
 % make rule
 % rule name (ex: Sample) : Curve
 % rule number (ex: 0) : 2
```

上記のコマンドを実行すると、以下のファイルが生成されます。

* src/rule/CurveRule.cpp
* src/rule/CurveRule.h

StaightRuleと同様に、CurveRule.cppに旋回動作と終了判定を実装します。
基本構造はStraightRuleと同じであり、`balance_control`関数に渡す旋回値を変化させることで、ロボットの旋回方向を変更することができます。

### サンプルプログラムの完成版
- [[src/rule/StartRule.cpp>開発フレームワーク/チュートリアル1/StartRule.cpp.2]]
- [[src/rule/StartRule.h>開発フレームワーク/チュートリアル1/StartRule.h.2]]
- [[src/rule/StraightRule.cpp>開発フレームワーク/チュートリアル1/StraightRule.cpp.2]]
- [[src/rule/StraightRule.h>開発フレームワーク/チュートリアル1/StraightRule.h.2]]
- [[src/rule/CurveRule.cpp>開発フレームワーク/チュートリアル1/CurveRule.cpp.2]]
- [[src/rule/CurveRule.h>開発フレームワーク/チュートリアル1/CurveRule.h.2]]

