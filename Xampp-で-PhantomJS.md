# 手順

## Xampp インストール
実行ファイルを置くだけなので、インストールはありません
 

## Git インストール
後ほど、 composer install で使うので入れておきましょう
 

## composer インストール
### composer って？
composer は PHP のパッケージ管理ソフトです！

https://getcomposer.org/　から　Composer-Setup.exe をダウンロード
インストールセットアップを進める

## Xampp のコントロールパネルを開く
 
## php.ini 編集

# コメント解除
`;extension=php_openssl.dll`

## Apache 再起動
 
## htdocs/composer.json 作成
```
{
    "scripts": {
        "post-install-cmd": [
            "PhantomInstaller\\Installer::installPhantomJS"
        ],
        "post-update-cmd": [
            "PhantomInstaller\\Installer::installPhantomJS"
        ]
    },
    "require": {
        "jonnyw/php-phantomjs": "4.*"
    }
}
```

## 必要なライブラリをインストール

## CMD 立ち上げる
```
> cd xxx\htdocs
 
> composer install
```

## test ファイルを作成
```
<?php
require_once( './vendor/autoload.php' );
 
use JonnyW\PhantomJs\Client;
 
$client = Client::getInstance();
$client->getEngine()->setPath('C:\Users\{{各自設定してね}}\xampp\htdocs\vendor\bin\phantomjs.exe');
 
// キャプチャをとるURL
$request  = $client->getMessageFactory()->createCaptureRequest('http://yahoo.co.jp');
$response = $client->getMessageFactory()->createResponse();
 
// ファイルの保存先
$file = 'C:/Users/{{各自設定してね}}/Desktop/file.jpg';
$request->setOutputFile($file);
$client->send($request, $response);
 
echo '撮影完了';
```
  
ブラウザからアクセス or コマンドで実行して、キャプチャが生成されるか試してね