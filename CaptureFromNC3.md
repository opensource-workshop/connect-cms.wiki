### Migration from NetCommons3 HTTP  
  
* Migration overview  
Import the HTML into Connect-CMS.  
  
* import procedure  
1. Batch execution  
[Description]  
$ php artisan command:ImportHtml {page_url} {page_id}  
[ex.]  
$ php artisan command:ImportHtml 10  
  
* data dir  
storage/app/migration/{page_id}/  
