## 目次

* [Sample](#sample)
  * [.env](#env)
  * [.env (ex gmail)](#env-ex-gmail)
  * [Plugin](#plugin)
* [（詳細）メールキュー送信の流れ](#詳細メールキュー送信の流れ)
  * [メールキュー参考](#メールキュー参考)
* [Reference(参照・参考)](#reference参照参考)

## Sample

### .env

// Setting to send mail with php mail() (php mail()でメール送信する設定)
```
MAIL_DRIVER=sendmail
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
MAIL_FROM_ADDRESS=hello@example.com
MAIL_FROM_NAME=Example
```

#### .env (ex gmail)
// Not G Suite.
```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_gmail@gmail.com
MAIL_PASSWORD=your_gmail_app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your_gmail@gmail.com
MAIL_FROM_NAME=LaravelGmailSample
```

### Plugin

```php
use Illuminate\Support\Facades\Mail;
use App\Mail\ConnectMail;

class HogePlugin extends UserPluginBase
{

    public function index($request, $page_id, $frame_id, $errors = [])
    {
        // メール送信
        $to_mail_address = 'hello@example.com';
        $mail_subject = 'テスト件名';
        $mail_text = "本文\n本文2";
        Mail::to(trim($to_mail_address))->send(new ConnectMail(['subject' => $mail_subject, 'template' => 'mail.send'], ['content' => $mail_text]));
    }
```

##  （詳細）メールキュー送信の流れ

2021/10/20時点<br />
<br />
データベースの投稿通知を例に説明。<br />
<br />
・データベースで記事を登録時にメール送信処理が呼ばれる<br />
　`DatabasesPlugin::publicStore()` 内<br />
　　`$this->sendPostNotice($databases_inputs, $before_databases_inputs, 'detail', $overwrite_notice_embedded_tags);`<br />
↓<br />
・親クラス UserPluginBase:: sendPostNotice() 呼ばれ、(キュー登録 ※1)と(キュー実行 ※2)が行われる。<br />
　`UserPluginBase:: sendPostNotice()`　内<br />
　　// キュー登録<br />
　　`PostNoticeJob::dispatch($this->buckets, $notice_embedded_tags);`<br />
　　 // 非同期でキューワーカ実行<br />
　　$this->asyncQueueWork();<br />
↓<br />
（※1 キュー登録）<br />
// dispatchメソッドへ渡す引数は、ジョブのコンストラクタへ渡されます。<br />
[App\Jobs\PostNoticeJob::__construct()](https://github.com/opensource-workshop/connect-cms/blob/master/app/Jobs/PostNoticeJob.php)<br />
・コンストラクタで、プライベートクラス変数に値をセットしています。<br />
・この時、ジョブクラスは `SerializesModels`トレイトを使っていて、ジョブ（キュー）は、DBの `jobs` テーブルに一度格納されます。<br />
　・キューに入っているジョブがコンストラクタで Eloquent モデルを受け入れる場合、モデルの識別子だけがキューにシリアル化されます。<br />
<br />
(※2 キュー実行)<br />
　・ジョブが実際に処理されると、キュー システムはデータベースからモデルインスタンス全体を自動的に再取得します。<br />
↓<br />
・キューを実行して、Mail::to()でメール送信する。メールの内容は`new PostNotice()`から取得。<br />
　`PostNoticeJob::handle()`　内<br />
　　`Mail::to($notice_address)->send(new PostNotice($this->notice_embedded_tags, $bucket_mail));`<br />
↓<br />
App\Mail\PostNotice::__construct() で値をセット<br />
[App\Mail\PostNotice::build()](https://github.com/opensource-workshop/connect-cms/blob/master/app/Mail/PostNotice.php) でメール内容をセット。定型文は 'mail.post.post_text‘。<br />
↓<br />
定型文 'mail.post.post_text‘。<br />
[resources\views\mail\post\post_text.blade.php](https://github.com/opensource-workshop/connect-cms/blob/master/resources/views/mail/post/post_text.blade.php)<br />
↓<br />
[BucketsMail::getFormatedNoticeBody()](https://github.com/opensource-workshop/connect-cms/blob/master/app/Models/Common/BucketsMail.php) 参照<br />
ここで埋め込みタグを使ってる。<br />
<br />

### メールキュー参考

[ジョブのディスパッチ- キュー 6.x Laravel](https://readouble.com/laravel/6.x/ja/queues.html#dispatching-jobs)
> dispatchメソッドへ渡す引数は、ジョブのコンストラクタへ渡されます。

[php - Laravelキューシリアライズモデル特性が関連する値を削除 - スタックオーバーフロー](https://stackoverflow.com/questions/58456283/laravel-queue-serializesmodels-trait-removes-related-values)
> キューに入っているジョブがコンストラクタで Eloquent モデルを受け入れる場合、モデルの識別子だけがキューにシリアル化されます。ジョブが実際に処理されると、キュー システムはデータベースからモデルインスタンス全体を自動的に再取得します。


## Reference(参照・参考)

* https://github.com/opensource-workshop/connect-cms/blob/master/app/Mail/ConnectMail.php
* [Laravel 6.x メール - メール送信](https://readouble.com/laravel/6.x/ja/mail.html#sending-mail)
