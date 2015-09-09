==============================================================================

# SS5Player For Cocos2d-x　v1.0.7

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## <a name="abut">概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを Cocos2d-x 上で再生するためのプログラムです。

## <a name="taiou">対応バージョン
過去バージョンについては[対応バージョン一覧](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7
)を参照してください。  
- 対応するCocos2d-xのバージョン  
v3系プレイヤー：v3.7 での動作検証をしています。  
v2系プレイヤー：v2.2.6 での動作検証をしています。  

- 対応するSpriteStudio 5 SDKのバージョン  
OPTPiX SpriteStudio 5 SDK v1.4.6に含まれるSs5Converterで動作確認をしています。

**※上記以外のバージョン、および非正式版(アルファ、ベータ、rc 等)については動作保証していません。  
また、今後も基本的に正式版のみへの対応となりますのでご注意下さい。**  

## （重要）SpriteStudio5.5の対応について
SpriteStudio5.5では機能追加に伴いアニメーションファイルのフォーマットが変更（新機能分の情報が追加）となります。  
  
SSDK v1.4.5では新機能エフェクト機能を使用したアニメーションを使用した場合に、Ss5Converterからssbpファイルを作成するとワーニングの表示を行い、NULLパーツへ変換し出力する事でssbpの互換性を維持します。  
事故を防ぐためにもOPTPiX SpriteStudio 5 SDK v1.4.5に付属されているSs5Converterへ更新していただきますようにお願いいたします。
  
SpriteStudio5.5の新機能に対応したSSDKをv1.5.0、SS5Player For Cocos2d-xをv1.1.0として、sspbファイルの互換性のない形で作成する予定です。  
プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合はSSDK v1.4.5とSS5Player For Cocos2d-x　v1.0.Xを継続して使用する事を検討してください。  

## <a name="use">使用手順

1. Ss5Converterを使ってアニメデータからsspbファイルを作製します。
  Ss5ConverterはSpriteStudio5SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

1. プログラム側へ組み込みます。

  例として sample.sspj を変換して作られた sample.ssbp に含まれるアニメーションを再生する場合は以下の様になります。
  ```
  #include "SS5Player.h"
 
  auto resman = ss::ResourceManager::getInstance();
  resman->addData("sample.ssbp");

  auto player = ss::Player::create();
  player->setData("sample");		// ssbpファイル名（拡張子不要）
  player->play("anime1");		// アニメーション名を指定(ssae名/アニメーションの形で指定してください)
  player->setPosition(200, 200);
  this->addChild(player);
  ```


## <a name="reference">リファレンス
再生、制御方法については[SS5Player.h](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/blob/master/Players/Cocos2d-x_v3/SS5Player.h) のPlayer クラスのコメントをご覧ください。

## <a name="sample">サンプルプログラム
- samples\cocos2d-xにcocos2d-x のサンプルプログラムが含まれています。

## <a name="multitex">マルチ解像度対応について
- 解像度によって読み込むテクスチャを変更する  
  director->setContentScaleFactor()を使用してリソースのスケールを変更した場合UVが変わり壊れたように見えます。  
  resman->addData()の第二引数にパスを指定する事によって、そのフォルダから画像を読み込む事ができます。  
  画像ファイル名はアニメで使用している名前と同じ名前で用意してください。  

- UVをスケールに合わせて補正する  
  Playerクラスのメンバ関数setContentScaleEneble()にtrueを設定すると、cocosに設定されたスケールからUVを補正して表示します。  

## <a name="seigen">制限される機能

- X回転、Y回転について  
  cocos2d-x Ver2.x対応のSS5PlayerはX回転、Y回転に対応していません。  
  cocos2d-x Ver3.x対応のSS5PlayerでX回転、Y回転を行う場合は、アプリケーションの初期化で平行投影を設定しないと描画結果がSS5と異なります。  
　  
  ```
  auto director = Director::getInstance();
  //平行投影の設定
  director->setProjection(kCCDirectorProjection2D);
  ```
　  
  X回転、Y回転、Z回転の２つを組み合わせて回転する場合、パーツの原点を中央から変更していると描画結果がSS5と異なります。  

- 乗算ブレンドについて  
  ブレンド方法に乗算を設定したパーツの描画結果がSS5と異なります。  

- カラーブレンドについて  
  カラーブレンドでアルファ値を変更しても反映されません。  
  カラーブレンドを使用する場合、パーツのαブレンド方法をミックスにしてください。  
  パーツのαブレンド方法をミックス以外にした場合は、カラーブレンドが適用された段階でSS5と結果が異なります。  

- Ver.4互換について  
  アニメーションのプロジェクトの設定＞互換性にあるVer.4の項目にチェックが付いている場合、SS5と描画結果が異なります。    
  すべてチェックを外した状態でアニメーションを作成してください。  

- [対応している機能の一覧表](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/
)

## <a name="ikou">SSPlayer(旧バージョン) から移行する方へ
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki/PortingManualFromSSPlayerToSS5PlayerForCocos2dx)

## <a name="download">ダウンロード

Players フォルダの Cocos2d-x フォルダの中にソースファイルとヘッダファイルがあります。  
任意のプロジェクトに追加して使用してください。  
[master 版](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/tree/master/Players/)  
[develop 版](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/tree/develop/Players/)  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/question" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/bug" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用のSS5Player のバージョンを記載
  - 同じ欄に、ご利用のcocos2d-x のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5PlayerForCocos2dx]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 先頭にプレイヤーのバージョン番号をvX.X.Xとつけて概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。