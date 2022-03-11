### SamplesPlugin.php（プラグイン・プログラム）
```
namespace App\PluginsOption\User\Samples;

use Illuminate\Support\Collection;
use Illuminate\Support\Facades\Validator;

use App\Models\Common\Buckets;
use App\Models\Common\Frame;
use App\ModelsOption\User\Samples\Sample;
use App\ModelsOption\User\Samples\SamplePost;

use App\PluginsOption\User\UserPluginOptionBase;
```
* namespace はディレクトリと合わせて定義
* Illuminate\Support\Collection  アクションメソッドの戻り値に使用します。
* Illuminate\Support\Facades\Validator  入力エラー定義に使用します。
* App\Models\Common\Buckets  共通バケツ
* App\Models\Common\Frame  フレーム
* App\ModelsOption\User\Samples\Sample  サンプルプラグインのバケツ
* App\ModelsOption\User\Samples\SamplePost  サンプルプラグインの記事
* App\PluginsOption\User\UserPluginOptionBase  オプションプラグインを開発する場合の継承元
