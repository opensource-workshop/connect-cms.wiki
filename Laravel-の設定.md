Blade でInput:: を使用するために以下を追加  
~~~
config/app.php  
    'aliases' => [  
        'Input' => Illuminate\Support\Facades\Input::class,  
    ],  
~~~

Blade でリテラルと変数を合わせる場合に以下の波括弧1重はルール通り？  
~~~
$sampleform->column_radio)=="選択肢{$i}"
~~~
