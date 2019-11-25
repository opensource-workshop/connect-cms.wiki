### Multi Language  
  
* Menu enabled  
DB Select where  
  
* View  language change (Default language is Japanese)  
ex. Japanese page to English page  
`<a href="/language/en/{{cc:permanent_link}}">English</a>`  
ex. English page to Default(Japanese) page  
`<a href="/language/{{cc:permanent_link}}">日本語</a>`  
  
* Implements
  * SiteManager（管理画面 ＞ サイト管理 ＞ 多言語設定）
  * Route = /language/{language_or_first_dir?}/{permanent_link_or_after_second_dir?}
