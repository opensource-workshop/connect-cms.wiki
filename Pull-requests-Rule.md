# このページの目的

リリースノート作成にかかる手間を減らすため、プルクエストのルールを定めます。<br />
GitHubのリリースノート自動作成では、リリースノートがプルクエストから作成されます。
<br />
人の手をなるべく介さず、リリースノートを作成できるようにします。<br />

**master直プッシュはリリースノートに載らなくなるので避けてください。** 

# わかりやすいタイトルを付ける

リリースノートに記載される文言は、プルリクエストのタイトルより生成されます。
<br />
ユーザーからして、どのような変更であるかわかりやすい文言にしてください。

簡潔に、わかりやすく。<br />

## Bad👎
Update: 解凍機能

❌ prefixはいらない（自動で分類される）<br />
❌ アップデートされた内容がよくわからない<br />
❌ どこの画面？機能？なのか特定できない

## Good👍
[キャビネット]ZIPファイルを解凍してアップロードする機能を追加しました

🔵 ですます調<br />
🔵 どこのプラグインかわかる
<br />
🔵 どういう機能追加かわかる<br />
🔵 先頭にプラグイン名や、管理機能名を[]付で記述する

# ラベルを付ける

リリースノートの分類は、プルリクエストのラベルによって行われます。<br />
**プルリクエスト作成時には、必ずラベルを設定してください。** 

ラベルはプルリクエストの右カラムにはLabelsから選択できます。<br />
ラベルの選び方は以下を参考に決めてください。<br />
**迷ったときは、有識者で相談しましょう。**

## 機能を追加した

プラグインの追加、機能の追加、項目の追加等を行った

タグ : `new feature`

## 機能を改善した

ユーザがより使いやすくするため、既存の機能を変更した

タグ : `enhancement`

## 互換性のない変更を行った
機能を廃止する、項目を削除する等、後方互換の無い変更を行った<br />
PHP7から8への移行対応を行った

タグ : `breaking change
`

## 不具合を修正した

正常に機能しない箇所を修正した

タグ : `bug`

## 開発に関わる内容を修正した

プラグイン開発で利用するコアの関数を直した
<br />
Dockerの設定を直した
<br />
開発者向けに通知したい情報

タグ : `developer update
`

## リリースノートに載せたくない

リファクタリングなど、ユーザーにとって関係ない変更を行った
<br />
機能一覧に載せていない隠し機能を変更した

タグ : `ignore for release
`

# プルリクエストで行わないこと

**脆弱性対応は非公開で行う必要があるため、プルリクエストは作成しないでください。
**

GitHubのセキュリティアドバイザリ機能を用いて、脆弱性対応を行ってください。

[リポジトリの GitHub セキュリティ アドバイザリについて - GitHub Docs](https://docs.github.com/ja/code-security/repository-security-advisories/about-github-security-advisories-for-repositories) 

# 参考資料
[Automatically generated release notes - GitHub Docs](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes) 

[Movable Type 6.8.6 リリースノート - Movable Type リリースノート | CMSプラットフォーム Movable Type ドキュメントサイト](https://www.movabletype.jp/release-notes/686.html)