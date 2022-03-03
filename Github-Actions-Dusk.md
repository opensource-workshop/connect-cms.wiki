
Github Actions でブラウザテスト`Dusk`は、手動で実行するよう設定しています。<br />
手動実行時に`テストするphpバージョン`を指定できます。<br />

Github ActionsのDusk設定 [.github/workflows/laravel_dusk.yml](https://github.com/opensource-workshop/connect-cms/blob/master/.github/workflows/laravel_dusk.yml) <br />

[About workflow artifacts](https://docs.github.com/ja/actions/using-workflows/storing-workflow-data-as-artifacts#about-workflow-artifacts)<br>
> Storing artifacts uses storage space on GitHub. GitHub Actions パブリックリポジトリとセルフホストランナーでは、どちらも利用は無料です。


## 参考URL

* [ワークフローの手動実行](https://docs.github.com/ja/actions/managing-workflow-runs/manually-running-a-workflow)
* [ワークフローの成果物をダウンロードする](https://docs.github.com/ja/actions/managing-workflow-runs/downloading-workflow-artifacts)
* [Laravel Dusk 6.x - #GitHub Actions](https://laravel.com/docs/6.x/dusk#running-tests-on-github-actions)
* [参考：Laravel Dusk 9.x - #GitHub Actions](https://laravel.com/docs/9.x/dusk#running-tests-on-github-actions)
