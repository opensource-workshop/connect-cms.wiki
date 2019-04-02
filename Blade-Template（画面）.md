* 画面でtrimしたいとき。  
以下はデータ中の両端にある | を除去  
{{trim($sampleform->column_checkbox, "|"}}  

* 画面で文字列置換したいとき  
{{str_replace('|', ', ', $sampleform->column_checkbox)}}  

* 画面でTrimして文字列置換したいとき  
{{str_replace('|', ', ', trim($sampleform->column_checkbox, "|"))}}  
