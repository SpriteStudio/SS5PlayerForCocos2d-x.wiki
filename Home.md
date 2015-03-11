==============================================================================

# SS5Player For Cocos2d-x　v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## 概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを Cocos2d-x 上で再生するためのプログラムです。

## 対応する Cocos2d-x のバージョン

v3.3 での動作検証をしています。

v2.2.6 での動作検証をしています。

**※上記以外のバージョン、および非正式版(アルファ、ベータ、rc 等)については動作保証していません。  
また、今後も基本的に正式版のみへの対応となりますのでご注意下さい。**  

## [既知の不具合](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues?labels=bug%2CCocos2d-x&page=1&state=open)

## [未対応の課題](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues?labels=Cocos2d-x&page=1&state=open)

## 取得場所

Players フォルダの Cocos2d-x フォルダの中にソースファイルとヘッダファイルがあります。

任意のプロジェクトに追加して使用してください。

[master 版](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/tree/master/Players/)

[develop 版](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/tree/develop/Players/)

## 使用手順

1. Ss5Converterを使ってアニメデータからsspbファイルを作製します。

 [Ss5Converterの使い方はこちらを参照してください](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

1. プログラム側へ組み込みます。

  例として sample.sspj を変換して作られた sample.ssbp に含まれるアニメーションを再生する場合は以下の様になります。
  ```
  #include "SS5Player.h"
 
  auto resman = ss::ResourceManager::getInstance();
  resman->addData("sample.ssbp");

  auto player = ss::Player::create();
  player->setData("sample");		// ssbpファイル名（拡張子不要）
  player->play("anime1");		// アニメーション名を指定(ssae名/アニメーション名も可能、詳しくは後述)
  player->setPosition(200, 200);
  this->addChild(player);
  ```

  その他の再生、制御方法については [SS5Player.h](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/blob/master/Players/Cocos2d-x/SS5Player.h) のPlayer クラスのコメントをご覧ください。

## サンプルプログラム

- SpriteStudio5-SDK\samples\cocos2d-xにcocos2d-x のサンプルプログラムが含まれています。
- v3.3で動作を確認しています。

## マルチ解像度対応について

- 解像度によって読み込むテクスチャを変更する

  director->setContentScaleFactor()を使用してリソースのスケールを変更した場合UVが変わり壊れたように見えます。  
  resman->addData()の第二引数にパスを指定する事によって、そのフォルダから画像を読み込む事ができます。  
  画像ファイル名はアニメで使用している名前と同じ名前で用意してください。  


## 制限される機能

- X回転、Y回転について

  cocos2d-x Ver2.x対応のSS5PlayerはX回転、Y回転に対応していません。
  
  cocos2d-x Ver3.x対応のSS5PlayerでX回転、Y回転を行う場合は、アプリケーションの初期化で平行投影を設定しないと描画結果がSS5と異なります。

  ```
  auto director = Director::getInstance();
  //平行投影の設定
  director->setProjection(kCCDirectorProjection2D);
  ```

  Z回転とX回転またはY回転を組み合わせると描画結果がSS5と異なります。

- 乗算ブレンドについて

  ブレンド方法に乗算を設定したパーツの描画結果がSS5と異なります。

- カラーブレンドについて

  カラーブレンドでアルファ値を変更しても反映されません。

- Ver.4互換について
  
  アニメーションのプロジェクトの設定＞互換性にあるVer.4の項目にチェックが付いている場合、SS5と描画結果が異なります。  
  すべてチェックを外した状態でアニメーションを作成してください。

- [対応している機能の一覧表](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/
)

## [リファレンス](http://spritestudio.github.io/SpriteStudio5-SDK/Player/cocos2d-x/index.html)

## [SSPlayer(旧バージョン) から移行する方へ](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki/PortingManualFromSSPlayerToSS5PlayerForCocos2dx)
