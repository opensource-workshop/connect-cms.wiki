## テストの実行
Github Actions でブラウザテスト`Dusk`は、[手動で実行](https://docs.github.com/ja/actions/managing-workflow-runs/manually-running-a-workflow)できます。<br />
手動実行時に`テストするphpバージョン`を指定できます。<br />

テスト完了後、[スクリーンショット等のダウンロード](https://docs.github.com/ja/actions/managing-workflow-runs/downloading-workflow-artifacts)ができます。

### Github ActionsのDusk設定
[.github/workflows/laravel_dusk.yml](https://github.com/opensource-workshop/connect-cms/blob/master/.github/workflows/laravel_dusk.yml) <br />

## 参考URL

* [GitHub Actionsのワークフロー構文](https://docs.github.com/ja/actions/using-workflows/workflow-syntax-for-github-actions)
* [Github Actions artifacts(成果物)の利用料金](https://docs.github.com/ja/actions/using-workflows/storing-workflow-data-as-artifacts#about-workflow-artifacts)<br>
  > Storing artifacts uses storage space on GitHub. GitHub Actions パブリックリポジトリとセルフホストランナーでは、どちらも利用は無料です。
* [Github Actions Expressions](https://docs.github.com/en/github-ae@latest/actions/learn-github-actions/expressions)
* [Laravel Dusk 6.x - #GitHub Actions](https://laravel.com/docs/6.x/dusk#running-tests-on-github-actions)
  * [参考：Laravel Dusk 9.x - #GitHub Actions](https://laravel.com/docs/9.x/dusk#running-tests-on-github-actions)
* [shivammathur/setup-php](https://github.com/shivammathur/setup-php)
* [GitHub Actions で真偽値を正しく扱う](https://note.sarisia.cc/entry/boolean-in-github-actions/)
