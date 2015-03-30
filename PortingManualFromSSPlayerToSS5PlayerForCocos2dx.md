# SSPlayer から SS5Player への移行マニュアル
---

## 概要

SSPlayer(旧バージョン)から SS5Player へ移行する際に知っておくべき変更点を説明します。

## 使用するアニメーションデータについて

SSPlayer では、.ssba および .c ファイルを使用していましたが、SS5Player では、プロジェクト単位でパッキングされた .ssbp という拡張子のファイルを使用します。

ssbp ファイルを作るためのコンバータと、ファイルフォーマットについては以下のページをご覧ください。

[コンバータの使い方](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

## プレイヤー側の変更点

クラス名の接頭辞 SS が名前空間 ss に変更されています。

宣言を以下のように修正してください。

```
SSPlayer* player;
↓
ss::Player* player;
```

### データの読み込みと再生準備

データの読み込みと再生準備に関する変更点については、下記 SSPlayer と SS5Player それぞれのコード例を参考にしてください。

- SSPlayerの場合

```cpp
    // SSImageListの読み込み
    const char* fileName[] = {"sample.png",0};
    SSImageList* ssImageList = SSImageList::create(fileName);
    
    // SSDataの読み込み(アニメーションごとに読み込む)
    unsigned char* data = SSPlayerHelper::loadFile("sample.ssba");
    SSData* ssData = reinterpret_cast<SSData*>(data);
    
    // SSPlayerの生成
    SSPlayer* ssPlayer = SSPlayer::create(ssData, ssImageList);
    this->addChild(ssPlayer);
```

- SS5Playerの場合

```cpp
    // SSDataをResourceManagerに登録
    ss::ResourceManager* resourceManager = ss::ResourceManager::getInstance();
    resourceManager->addData("sample.ssbp");
    
    // SSPlayerを生成
    ss::Player* ssPlayer = ss::Player::create();

    // ImageList(png名)の読み込み
    ssPlayer->setData("sample");

    // "ssae名/アニメーション名"で呼び出し可
    ssPlayer->play("sample/hoge");
    this->addChild(ssPlayer);
```

上記のようにResourceManagerにssbpデータを追加しておけば、

ssPlayer->setData("sample");

のようにいつでも呼び出すことができます

ssPlayer->play("sample");

で簡単にアニメーションの切り替えも行えます。


### アニメーションのコマ送り

SSPlayerのアニメーションをフレーム指定して切り替えるには、以下のようにコードを記述してください。

```
    // アニメーション停止
    ssPlayer->animePause(); // v2系は pause() になります。

    // フレームNoでアニメーション手動切り替え
    ssPlayer->setFrameNo( frameNo );

    //必要であればフレームの最大数を取得できる
    ssPlayer->getMaxFrame();
```

以上です。
