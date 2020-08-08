NetCommons2 からの移行について  
  
--- NC2 からエクスポートの実行  
$ php artisan command:ExportNc2 all  
$ php artisan command:ExportNc2 uploads  
$ php artisan command:ExportNc2 categories  
$ php artisan command:ExportNc2 users  
$ php artisan command:ExportNc2 plugins all  
$ php artisan command:ExportNc2 plugins blogs  
$ php artisan command:ExportNc2 plugins databases  
$ php artisan command:ExportNc2 pages  
  
--- インポートの実行  
$ php artisan command:ImportSite all {redo}  
$ php artisan command:ImportSite uploads {redo}  
$ php artisan command:ImportSite categories {redo}  
$ php artisan command:ImportSite users {redo}  
$ php artisan command:ImportSite plugins all {redo}  
$ php artisan command:ImportSite plugins blogs {redo}  
$ php artisan command:ImportSite plugins databases {redo}  
$ php artisan command:ImportSite pages {redo}  
