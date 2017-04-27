# 開発環境の構築

## EV3RTのダウンロードと設定
EV3onRulesは、Toppersプロジェクトで開発されているEV3RTの上で動作します。  
まず、EV3RTのWebサイトから、EV3RTのソースファイルをダウンロードしてください。  
また、Webサイトの説明にしたがってEV3RTの開発環境を構築してください。

Toppers/EV3RT:  
http://dev.toppers.jp/trac_user/ev3pf/wiki/WhatsEV3RT

## 開発環境の構築
[EV3onRulesをダウンロード](https://github.com/takedarts/ev3onrules/releases)し、ダウンロードしたファイルを任意のディレクトリに展開します（対応するEV3RTのバージョンがありますので注意してください）。
このアーカイブを展開したディレクトリ内でプログラムを開発することになります。

展開したファイルの中に「Makefile」が含まれています。
この「Makefile」内の変数`EV3RT_DIR`にToppers/EV3RTのソースファイル(hrp2)のパスを設定します。
例えば、`/opt/hrp2`以下にEV3RTのソースファイルを展開している場合、Makefileの10行目は以下のようになります。
```
EV3RT_DIR := /opt/hrp2
```

上記の設定を行い、`make`コマンドを実行すると「何もしないアプリケーション」が構築されます。
もし、アプリケーションの構築に失敗した場合、ここまでの設定のどれかが間違っていますので、修正してください。

## アプリケーションの開発
プログラムを作成し、アプリケーションを構築します。

プログラムの作成方法については、[Wikiのチュートリアル](https://github.com/takedarts/ev3onrules/wiki)や[APIドキュメント](https://takedarts.github.io/ev3onrules/apidoc/1.0/)を参考にしてください。

次に、作成したプログラムをコンパイルし、アプリケーションを構築します。
cygwin-terminalなどのコマンド入力画面から`make`を実行してください。
`make`に成功すると、アプリケーションファイル「app」が生成されます。
これはEV3RTアプリケーションとなっていますので、Toppers/EV3RTのWebサイトにある説明に従ってLEGO Mindstorms EV3にインストールしてください。
```
% make
perl /workspace/EV3onRules/util/list.pl
perl /workspace/EV3onRules/util/factory.pl
perl /workspace/EV3onRules/util/include.pl
perl /workspace/EV3onRules/util/config.pl
make[1]: Entering directory '/workspace/EV3onRules/build'
  CFG[1]  module_cfg.h
  CFG[2]  module_cfg.h
make[1]: Leaving directory '/workspace/EV3onRules/build'
make[1]: Entering directory '/workspace/EV3onRules/build'
  CC      module_cfg.c
  CC      ev3api_cfg.c
  CXX     ../src/app.cpp
  CXX     ../src/Controller.cpp
...
  LD      app
make[1]: Leaving directory '/workspace/EV3onRules/build'
cp -f build/app app

```

