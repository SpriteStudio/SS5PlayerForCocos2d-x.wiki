========================================================

# SS5Player For Cocos2d-x　v1.3.5

  Copyright(C) Web Technology Corp. All rights reserved.

========================================================

## <a name="abut">概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを Cocos2d-x 上で再生するためのプログラムです。  
[更新内容はこちらのIssueを参照してください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues)  
### SS5Player For Cocos2d-xは開発を終了しました。  
[現在開発中のSS6Player For Cocos2d-xはこちらです。](https://github.com/SpriteStudio/SS6PlayerForCocos2d-x/wiki)  
  
## <a name="taiou">対応バージョン
過去バージョンについては[対応バージョン一覧](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7
)を参照してください。  
- 対応するCocos2d-xのバージョン  
v3系プレイヤー：v3.15.1 での動作検証をしています。  
v2系プレイヤー：v2.2.6 での動作検証をしています。  
Visual Studio Communityで動作を確認しています。  
**※上記以外のバージョン、および非正式版(アルファ、ベータ、rc 等)については動作保証していません。  
また、今後も基本的に正式版のみへの対応となりますのでご注意下さい。**  

- 対応するSpriteStudio 5 SDKのバージョン  
対応するssbpファイルのフォーマットバージョンは4です。  
OPTPiX SpriteStudio 5 SDK v1.7.0に含まれるSs5Converterで動作確認をしています。  

- 対応するSpriteStudio 5 のバージョン  
OPTPiX SpriteStudio 5.7.0のエフェクトの挙動と同等になります。    
プレイヤーをアップデートする場合はOPTPiX SpriteStudio 5.7.0でエフェクトファイルの調整、確認を行ってください。  
  
## （重要）SS5PlayerとSpriteStudioSDKの互換性について  
SpriteStudioSDKに付属されているSs5converterで出力するssbpファイルにはフォーマットバージョンが存在します。  
[フォーマットバージョンの一覧はこちら](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  
SS5Playerの対応しているフォーマットバージョンを確認し、対応したSs5converterを使用してください。  
フォーマットバージョンが異なる場合ssbpファイル読み込み時にエラーとなります。  
プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合は動作している組み合わせを継続して使用する事を検討してください。  

## <a name="use">使用手順

1. Ss5Converterを使ってアニメデータからsspbファイルを作製します。
  Ss5ConverterはSpriteStudio5SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。  
 ※SpriteStudio5本体からエクスポートするssbaファイルはSSPlayer用ファイルとなります。SS5Playerでは使用できませんのでご注意ください。  

1. プログラム側へ組み込みます。

  [Visual Studioの場合はこちらのFAQを参考にしてみてください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/35)  
  [Xcodeの場合はこちらのFAQを参考にしてみてください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/42)  
  例として sample.sspj を変換して作られた sample.ssbp に含まれるアニメーションを再生する場合は以下の様になります。  
  [v1.1.3以前をお使いの方はこちらの記事も参照してください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/32)  
  ```
  #include "SS5Player.h"

  //---- 
  //プレイヤーが共有するエフェクトバッファを作成します。
  //バッファは常駐されますのでゲーム起動時等に1度行ってください。
  auto ss5man = ss::SS5Manager::getInstance();
  ss5man->createEffectBuffer(1024);			//エフェクト用バッファの作成
  //---- 

  auto resman = ss::ResourceManager::getInstance();
  resman->addData("sample.ssbp");

  auto player = ss::Player::create();
  player->setData("sample");		// ssbpファイル名（拡張子不要）
  player->play("sample/anime1");	// アニメーション名を指定(ssae名/アニメーションの形で指定してください)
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
  [カラーブレンドとパーツのαブレンド方法を組み合わせた結果についてはこちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/53)  

- Ver.4互換について  
  アニメーションのプロジェクトの設定＞互換性にあるVer.4の項目にチェックが付いている場合、SS5と描画結果が異なります。    
  すべてチェックを外した状態でアニメーションを作成してください。  

- モーションブレンドについて  
  モーションブレンド再生を行うためには遷移前、遷移先のアニメーションの条件を満たす必要があります。  
  必要な条件は[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/43)  

- X、Y座標の最大値
  X、Y座標の最大値は-3276～3276までとなっています。

- [対応している機能の一覧表](https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/
)

## <a name="ikou">SSPlayer(旧バージョン) から移行する方へ
[こちらを参照してください。](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki/PortingManualFromSSPlayerToSS5PlayerForCocos2dx)

## <a name="download">ダウンロード

Players フォルダの Cocos2d-x フォルダの中にソースファイルとヘッダファイルがあります。  
任意のプロジェクトに追加して使用してください。  
[各バージョンのダウンロードはこちら](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/releases)  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5PlayerForCocos2d-x]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

========================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。