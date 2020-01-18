Welcome to the command-origin-dictionary wiki!  


## はじめに
wikiというものの作法というか運用方法はよくわからないのですが、使ったコマンドとかを書きなぐるだけでもやったほうがいいという[記事](https://solodev.io/solo-wiki/)を見た記憶があるので書きなぐってみる。

## マークダウン記法攻略
### ソースコード
` ``` `  
` 「```」で上下を囲んでソースコードを中に入れる！`  
` ``` `  
1行の場合は、  
`` ` 「` `」でソースコードを囲む。` ``

#### 参考
【Markdown】ソースコードを貼り付けるとき - My Blog  
http://s-takumi.hatenablog.com/entry/2014/05/18/000959  

## 環境(確認方法も)
### MySQL
`mysql --version`
`mysql -V`    
`mysql  Ver 14.14 Distrib 5.7.27, for Linux (x86_64) using  EditLine wrapper`  
### Laravel 
`php artisan -V`  
`Laravel Framework 6.9.0` 

### Linux
`cat /etc/issue`  
 or  
`vagrant@homestead:~/code/command-origin-dictionary$ lsb_release -a`  
`Ubuntu 18.04.3 LTS \n \l`  



他になんの情報が必要なのだろう。。





# 環境構築
## リポジトリ名について
- アンダースコアよりもダッシュの方がキーストロークが節約できるという理論に納得してダッシュでつなぐ方式にしました。(https://stackoverflow.com/questions/11947587/is-there-a-naming-convention-for-git-repositories)

## Githubリポジトリの作成
- 適当に。

## Laravel プロジェクトの作成
リポジトリ名と同じにした。そこそこ時間かかる。10分!(18:01~11)  
`composer create-project --prefer-dist laravel/laravel command-origin-dictionary`  
現在のディレクトリ直下にcommand-origin-dictionaryディレクトリが作られます。  
バージョンを指定する場合はこちら。  
`composer create-project --prefer-dist laravel/laravel=5.2.* command-origin-dictionary`  
`composer create-project --prefer-dist laravel/laravel command-origin-dictionary "5.2.*"`  

（バージョン確認してみる。）  
`php artisan -V`  
`Laravel Framework 6.9.0`  


## GitHubとの接続
`echo "# command-origin-dictionary" >> README.md`  
`git init`  
`git add -A`  
`git commit -m "first commit"`  
`git remote add origin git@github.com:SANOHIKARU/command-origin-dictionary.git`  
`git push -u origin master`  

#### GitHubとのSSH接続に使うと便利な(?)ssh-agentの起動、設定。  
``eval `ssh-agent` ``  
``ssh-add ~/.ssh/id_rsa``  

## 環境設定
`php artisan key:generate`

### config/app.php
` 'timezone' => 'Asia/Tokyo',`  
`    'locale' => 'ja',`  

### ここまでの参考文献
(インストール 6.x Laravel https://readouble.com/laravel/6.x/ja/installation.html)  
(Laravel 5.6 のインストール – ララ帳
https://laravel10.wordpress.com/2015/02/13/laravel%e3%81%ae%e3%82%a4%e3%83%b3%e3%82%b9%e3%83%88%e3%83%bc%e3%83%ab/)  

## ローカルでLaravel アプリの実行、表示確認
### Homestead.yaml
```
sites:
    - map: cod.local  
      to: /home/vagrant/code/command-origin-dictionary/public  
```
仮想マシンのNginx設定を更新するため、vagrant reload --provisionを再実行する必要があります。 5分くらい(17:39~44)。
`vagrant reload --provision`

### C:\Windows\System32\drivers\etc\hosts
`192.168.10.10  cod.local`

#### 参考
Laravel Homestead 6.x Laravel  
https://readouble.com/laravel/6.x/ja/homestead.html

## herokuにアプリ作成！
はやめにherokuアプリ作ってきます。(フリーダイノの使いすぎで、来月にならないと機能不可)  
### herokuアプリ作成　
`heroku create command-origin-dictionary --buildpack heroku/php`
### gitにherokuのリポジトリを登録
`heroku git:remote -a command-origin-dictionary`
### Heroku Procfileを作成する
`touch Procfile`  
以下の内容を追記します。
`web: vendor/bin/heroku-php-apache2 public/`  
### [MySQL 要注意] varchar型の文字数を191に制限する  
これを設定していないとherokuでmysqlを使ってマイグレーションするときにエラーが発生して解決させるために非常に労力がかかります。  
#### app/Providers/AppServiceProvider.php
`use Illuminate\Support\Facades\Schema;`  
`public function boot()`  
`{`  
`    Schema::defaultStringLength(191);`  
`}`  
### herokuのアドオンにcleardbを作成する
アドオンとしてcleardbを追加します。  
`heroku addons:add cleardb`  
### 環境変数の設定
#### 一括設定(まだ試していません)
個別設定、いちいちメモったり面倒だったからこれでいけるならハッピーですね。  
`heroku config:set DB_CONNECTION=pgsql $(heroku config:get DATABASE_URL | awk '{print gensub(/postgres:\/\/(.+):(.+)@(.+):5432\/(.+)/, "DB_USERNAME=\"\\1\" DB_PASSWORD=\"\\2\" DB_HOST=\"\\3\" DB_DATABASE=\"\\4\"", "g")}')`  

#### 個別設定(今までのやり方)
`heroku config | grep CLEARDB_DATABASE_URL`  
`# 結果: メモしよう`  
`CLEARDB_DATABASE_URL: mysql://[ユーザー名]:[パスワード]@[ホスト名]/[データベース名]?reconnect=true
環境変数の設定`  
上記の結果を使って環境変数を設定していく。
`heroku config:set DB_USERNAME=[ユーザー名]`  
`heroku config:set DB_PASSWORD=[パスワード]`  
`heroku config:set DB_HOST=[ホスト名]`  
`heroku config:set DB_DATABASE=[データベース名]`  

### その他の設定。
`heroku config:set APP_KEY=$(php artisan key:generate --show)`  
`heroku config:set APP_ENV=heroku`  
`heroku config:set LANG=ja_JP.UTF-8`  
`heroku config:set TZ=Asia/Tokyo`  

### マイグレーションも実行しちゃえ
まだデフォルトのマイグレーションファイルしかないですが、テストだと思って、マイグレーションしちゃおう。(まだpushしてない段階だからデフォルトのやつもないかもしれない。pushしたあとに移動検討。)  
`heroku run php artisan migrate`  
結果、  
` ▸    Free app running time quota exhausted`  
来月やります。  

#### 来月やりました。
無事成功です。  

### herokuのログ確認
`heroku logs -t`  
`heroku logs --tail`  
オプションをつけると、”ストリーミング状態のログが見れる”、”ログ待機状態に出来る”、そうです。なんじゃそりゃ！


### githubとherokuにpushしてみる
`git add -A`  
`git commit -m "config"`  
`git push origin master`  
`git push heroku master`  
#### githubとの接続がうまく行かないとき
``eval `ssh-agent` ``  
`ssh-add ~/.ssh/id_rsa`  
### サイトを確認する
`heroku open`  

### composer installの実行
composer installの実行が必要かもしれません。これは.gitignoreに/venderが設定されているため、/venderの役割をcomposer.jsonを軸にcomposerに任せようという形みたいです。  
これやらんとheroku上のアプリがうまく動かないってことな気がします。ローカルは普通に動いています。  
`composer install`  
もしくは  
`composer update`  
#### 参考
Laravelをherokuにデプロイする(データベースはMySQL) - Qiita  
https://qiita.com/tamappe/items/a175596e9aec725e1d2d  
Laravelをherokuにデプロイする(データベースはPostgreSQL) - Qiita  
https://qiita.com/tamappe/items/14a4e6890ecef4d49d1f#%E5%90%84%E7%A8%AE%E8%A8%AD%E5%AE%9A  
ssh-agentの使い方 - Qiita  
https://qiita.com/isaoshimizu/items/84ac5a0b1d42b9d355cf  
heroku のログを見る方法 - Qiita  
https://qiita.com/pugiemonn/items/c4077958b480eb29878d  
Herokuでのログ確認方法 - Qiita  
https://qiita.com/ywatanabe358/items/ba9008bd77872781c91a  


## データベースの構築
まさかのローカルより先にheroku上のデータベース設定をしてしまった気がする。

MYSQL コマンド データベース, ユーザ作成, 権限付与など - HackMD https://hackmd.io/75EA8EvKTXOp-wZUmkro1A?both  

MySQLの命名規則についても調べる。  
→ データベースオブジェクトの命名規約 - Qiita https://qiita.com/genzouw/items/35022fa96c120e67c637  
MySQLのコマンドまとめ
→ よく使うMySQLコマンド集 - Qiita  https://qiita.com/CyberMergina/items/f889519e6be19c46f5f4  
### MySQLへのログイン
`mysql -u root`  
### データベース作成
`` CREATE DATABASE `command_origin_dictionary` DEFAULT CHARACTER SET utf8; ``  
### ユーザ作成
`CREATE USER command_origin_dictionary@localhost IDENTIFIED BY 'command_origin_dictionary';`  
### 権限付与
`GRANT ALL ON command_origin_dictionary.* TO command_origin_dictionary@localhost;`  
### データを見る
`SELECT * FROM emp;`  

### MySQLに登録されているユーザ情報の取得
`SELECT Host, User, Password FROM mysql.user;`  
### データベース一覧の取得
`show databases;`  
### データベースの選択
`use command_origin_dictionary;`  
### テーブル一覧の取得(データベース選択後)
`show tables;`  
`show table status;`  
### カラムの取得
`show columns from テーブル名;`  
### テーブルの削除
`DROP TABLE commands;`  

---  

### .env ファイルを編集する  
`DB_DATABASE=command_origin_dictionary`  
`DB_USERNAME=command_origin_dictionary`  
`DB_PASSWORD=command_origin_dictionary`  

## データベースマイグレーション

`php artisan make:migration create_commands_table --create=commands`  
`php artisan make:migration create_categories_table --create=categories`  
### テーブルの設計的な
- コマンド テーブル (commands)
    - コマンドID (id)
    - コマンド名 (name)
    - 語源の説明 (origin)
    - コマンドの説明 (description)
    - カテゴリーID (category_id)
    - 作成時間 ()
- カテゴリー テーブル (categories)
    - カテゴリーID (category_id)
    - カテゴリー名 (name)
    - 作成時間 ()

#### 注意点
- テーブル名は複数形。  
- スネークケースを使う。
- 主キーの名前は基本的にはid。でも、テーブルのプライマリ・キーが他のテーブルの ID への外部キーである場合は、xxx_idにします。
    -※外部キー：コマンドテーブルのcategory_idにはカテゴリーテーブルのcategory_idの中に存在する値しか入れてはいけない(の中から選んで入れてください)。っていう制約。がついている項目が外部キーです。外部キー制約とか。  

NOT NULLについても。

#### 参考
Laravel5 チュートリアル ブログもどきを作る(8) カテゴリー機能を追加する - Qiita  
https://qiita.com/yumgoo17/items/f27fd138bf2e59715e48  
DB スキーマ設計のガイドライン - Qiita  
https://qiita.com/softark/items/63e68a0172a1d2f92b5c  
データベースオブジェクトの命名規約 - Qiita  
https://qiita.com/genzouw/items/35022fa96c120e67c637  
外部キー (foreign key)とは｜「分かりそう」で「分からない」でも「分かった」気になれるIT用語辞典  
https://wa3.i-3-i.info/word1992.html  

### マイグレーションファイルの作成
`php artisan make:migration create_commands_table --create=commands`  
`php artisan make:migration create_categories_table --create=categories`  

モデルを同時に作る方法のほうがいいかも。  
２つテーブル作るから、両方使ってみましょう！。  
`php artisan make:model Category --migration`  

### マイグレーションファイルの編集
 categoryがcommandの親になるため、最初にcategoriesテーブルから準備する。
#### database/migrations/2020_01_05_191330_create_categories_table

        `Schema::create('categories', function (Blueprint $table) {`  
            `$table->bigIncrements('category_id');`  
            `$table->string('name');`  
            `$table->timestamps();`  
        `});`  

#### database/migrations/2020_01_05_192501_create_commands_table

        `Schema::create('commands', function (Blueprint $table) {`  
            `$table->bigIncrements('id');`  
            `//string()はVARCHAR型である。2つ目の引数でサイズを指定できる。`  
            `$table->string('name');`  
            `$table->text('origin');`  
            `$table->string('description');`  
            `$table->bigInteger('category_id')->unsigned();`  
            `$table->timestamps();`  
  
            `// 外部キー制約設定`  
            `$table->foreign('category_id')`  
                  `->references('category_id')`  
                  `->on('categories')`  
                  `->onDelete('restrict') //削除拒否`  
                  `->onUpdate('cascade'); //更新同行`  
        `});`  


### マイグレーションの実行
`php artisan migrate`  
特定のマイグレーションのみを実行したり、マイグレーションファイルの実行の順番を選ぶことは不可能みたいです。順番を大事にしていることがファイル名にタイムスタンプが押されていることからもわかりますね。  
今回は間違えて、外部キー制約の子供側であるcommandsテーブル用のファイルを先に作ってしまったので、コピペで作り直しました。

### マイグレーションのロールバック
最後のマイグレーション操作をロールバックしたい場合は、rollbackコマンドを使います。  
このロールバックは、最後に「一度に」実行したマイグレーションをまとめて元に戻します。  
`php artisan migrate:rollback`  
### マイグレーションの完全リセット  
migrate:resetコマンドはアプリケーション全部のマイグレーションをロールバックします。  
`php artisan migrate:reset`  
### リフレッシュ
マイグレーションのresetと実行を一度に行うコマンドもあります。
`php artisan migrate:refresh`  
### seedオプション
データベースに再度シーディングをかけるには--seedオプションが利用できます。  
`php artisan migrate:refresh --seed`  

#### 参考
マイグレーションまとめ(Laravel5) - Qiita  
https://qiita.com/hththt/items/ae871f59b337f209d1ad  
Laravel5 チュートリアル ブログもどきを作る(8) カテゴリー機能を追加する - Qiita  
https://qiita.com/yumgoo17/items/f27fd138bf2e59715e48  
Laravel で外部キー制約の onDelete / onUpdate をマイグレーション後に設定する + 論理削除でハマったこと - Qiita  
https://qiita.com/takf-jp/items/c28c1f7955a804b658f0  
Laravel Recipes日本語版 | 全てのマイグレーションを再実行・リセットしたい  
http://recipes.laravel.jp/recipe/46  

## Eloquentモデル
読みはエロクエントで良さそうです。
### モデルの作成
categoryはマイグレーションファイルと一緒に作ったのでCommandモデルだけ作ります。頭文字を大文字にするのを忘れないようにしましょう;。
`php artisan make:model Command`  
  
ここではモデルの編集はせず、作成しただけで終了です。  
しかし何者かよくわからず終わるのは微妙なので、モデルの役割を考えてみる。思い出してみる。  
モデルの役割：データベースとの橋渡し的な存在。データベースを操ってくれている様に見える。  
→Laravel 学習帳より
>一般的にプログラミングにおいてのモデルとは、MVCアーキテクチャの「M」にあたる部分で、データベースとの連携を行う機能を指します。  

#### 参考になりそう
モデルについて - Laravel学習帳  
https://laraweb.net/knowledge/2324/  
Eloquent：利用の開始 6.x Laravel  
https://readouble.com/laravel/6.x/ja/eloquent.html  

## テストデータ入れてみる。
ファクトリはダミーデータの設計書みたいな感じですね。
### 
`php artisan make:factory CategoryFactory`  
#### database/factories/CategoryFactory  

### 
最初にカテゴリーを作って、そのデータからcategory_idを取ってきて使う！
`php artisan make:factory CommandFactory`  
#### database/factories/CommandFactory  

### seeder
ここではいくつレコードを用意したいか書けばいいだけみたいです。ダミーデータの内容はファクトリの方で書きましたね。
`php artisan make:seeder CategoriesTableSeeder`  
`php artisan make:seeder CommandsTableSeeder`  
#### /database/seeds/CategoriesTableSeeder

#### /database/seeds/CommandsTableSeeder

### DatabaseSeeder.php
このファイルに書いたseederファイルが実行されます。ここにまとめましょう。
#### \database\seeds\DatabaseSeeder.php

### シーダの実行
公式ドキュメントに書いてあるので一応書いておきます。意味はよくわかっていない。
>シーダクラスを書き上げたら、Composerのオートローダを再生成するために、dump-autoloadコマンドを実行する必要があります。  
`composer dump-autoload`  
#### seeder実行  
`php artisan db:seed`  
テストデータの用意出来たあ！

#### マイグレーションのリセットとシーディングの実行(再掲)
`php artisan migrate:refresh --seed`  


##### 参考
はじめてのLaravelアプリケーションガイド - Qiita  
https://qiita.com/Fendo181/items/dece727ea402552fee19  
データベース：シーディング 6.x Laravel  
https://readouble.com/laravel/6.x/ja/seeding.html  
[Laravel5.1]Fakerチートシート - Qiita  
https://qiita.com/tosite0345/items/1d47961947a6770053af  
[PHP] Fakerでランダムなフェイクデータを作成する - Qiita  
https://qiita.com/Sa2Knight/items/fb82be7551cc84764267  
  
[外部キーのseeding方法]：  
laravel seederの方法: ディレクトリ構成 | たきもと.com  
https://kengotakimoto.com/post-2794/  


## ルーティング&コントローラ編
ルーティングとコントローラの設計がわからん。むずい。  
そのままCategoryControllerとCommandControllerでいいものなのか。  
管理者用のコントローラは別に作るのか、ごちゃまぜなのか。
おーん。


### ガイドライン ルーティング編 ルール的な
- ルーティング(?)には原則的にコントローラーを使いましょう  
- ルートには名前をつけましょう(エイリアス。name())  
- ひとつのコントローラーに複数のアクションメソッドがある場合は '名詞.動詞' のルールで名前をつけましょう( name('category.index') )  

### ガイドライン コントローラ編
- アクションメソッド名は動詞にしましょう( public function show() )  
- 単一のアクションメソッドは index にしましょう  

#### コントローラ名を複数形にするか単数形にするかについて。
Viesファイルは複数刑らしいので、それに合わして複数形にしましょう。  
複数形派は結構いるっぽいのでまあいいでしょう。  
やっぱり、複数形をいちいち考えるのだるすぎるので単数形で統一したい気持ち。
viewディレクトリのディレクトリ名見てると、views, layoutsとか複数形ばっかで困っています。
結論出ます。
### routes/web.php
`Route::get('/', 'CategoryController@index')->name('category.index');`  

### コントローラ作成
`php artisan make:controller CategoryController`  
Categoryモデルからデータを取得して、そのデータをつけてcategory.indexのViewを呼び出す感じを書いた。

### View作成
artisanコマンドで作れないらしい。調べてみましょう。  
手作りするしかないみたいです。  
`resources/views/layouts/index.blade.php`  

とりあえず適当にmyblogのコードを見ながら、Categoryの内容を表示出来るように書きなぐった。見た目はお粗末。  
layoutsディレクトリにdefault.blade.phpを作ったり、継承の仕組みは使ってみました。

#### URL生成の書き方
url()ではなく、route()で書きました。ガイドライン ルーティング編でエイリアス設定してるのを活かす形。  
route()の場合、実際のURLが変更されても、エイリアスのおかげでで生きるのが強い、って感じかな。簡単そうだが理解微妙なところ。
(参考)：[URL生成 5.5 Laravel ](https://readouble.com/laravel/5.5/ja/urls.html)
`      <a href="{{ route('category.create') }}">`  


#### indexとshowの違い、使い分け。
index: 一覧表示  
show: 個別のページを表示  
[参考]  
CRUDの基礎とindexアクション  
http://igarashikuniaki.net/rails_textbook/crud.html  


### モデル！
hasmanyとかを使うとデータの取得が便利になる！他のモデルと紐付けることで、そのモデルから他のモデルのデータまで取得することが出来るようになる。  
>Eloquentリレーション入門 - Qiita  
>https://qiita.com/mtakehara21/items/3cef9d12869d162e1ce9  

上記サイトを参考にCategoryモデルとCommandモデルにhasMany, belongsToを設定。  

## 結果
cod.local/でCategory一覧の表示に成功。  

#### 参考
Laravelでウェブアプリケーションをつくるときのベストプラクティスを探る (1) ルーティング編 - Qiita  
https://qiita.com/nunulk/items/b95543f5083b73e2f117  
Laravelでウェブアプリケーションをつくるときのベストプラクティスを探る (2) コントローラー編 - Qiita  
https://qiita.com/nunulk/items/bcf16e653b9993d85de4  
Laravel5 チュートリアル ブログもどきを作る(2) ブログ記事投稿フォームの作成 - Qiita  
https://qiita.com/yumgoo17/items/55152da02372dd203bcb  
URL生成 5.5 Laravel  
https://readouble.com/laravel/5.5/ja/urls.html  

## category.createページを作成！
→ カテゴリーデータを保存する、store が必要になることを忘れていました。  
どうする？
### 新しいページを作る際の手順参考。
1. ルーティング  
2. マイグレーション(済)  
3. モデル(済)  
4. コントローラ  
5. ビュー

### ルーティング
`Route::get('category/create','CategoryController@create')->name('category.create');`  
### コントローラ

```
    public function create()
    {
        return view('category.create');
    }
```  
### モデル
追記必要だったかもしれない。モデル作った時点でかけそうな設定な気がした。！
#### 割り当て許可の設定
Eloquent の create で割り当てようとする値は、あらかじめ Eloqunet 側で割り当て許可を与えなくてはいけません。  
割り当て許可の方法はホワイトリスト方式とブラックリスト方式があります。  
- ホワイトリスト方式  
モデルがその属性以外を持ちません。  

`protected $fillable = ['name'];`  

- ブラックリスト方式  
モデルからその属性が取り除かれます。  
この場合、存在しないカラムを入力してしまった場合、取り除かれないので、エラーになります。ホワイトリスト方式ならエラーにならず無視されますね。[(参考)](https://qiita.com/takaday/items/74b6891493f587cc6599)  
`protected $guarded = ['id', 'created_at', 'updated_at'];`  




### ビュー
[こちらの記事](https://qiita.com/yumgoo17/items/55152da02372dd203bcb)を参考に書く！  
  
とりあえずbladeファイルを作成。  
`touch resources/views/category/create.blade.php`  

CSSの置き場所探しなう。myblogの方はpublicの直下にあった。




#### 参考
Laravel5 チュートリアル ブログもどきを作る(2) ブログ記事投稿フォームの作成 - Qiita  
https://qiita.com/yumgoo17/items/55152da02372dd203bcb  
Laravel 5.6 で新しいページを作成する手順メモ - uemonのプログラムの忘備録  
http://fushigi.hatenadiary.com/entry/2018/02/23/094123  
モデルについて - Laravel学習帳  
https://laraweb.net/knowledge/2324/  
[Laravel 5.7] Eloquent Modelのfillableとguardedの違い - Qiita
https://qiita.com/takaday/items/74b6891493f587cc6599

