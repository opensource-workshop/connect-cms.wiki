Multi culumn plugin's structure design.  
Use session and form request.  
  
* Base array.  
plugin_name[frame_id][forms_id][row_no]  
  
* Row detail  
['columns_id']  DB Column-table Key (before database record is 0)  
['column_type']  group, text, textarea, radio, ....  
['column_name']  Input Name  
['required']  1:Required, 0:Null OK  
['delete_flag']  1:Before saving delete column  

* Overall example(plugin is forms)  
forms[frame_id][forms_id][row_no]['column_type']  
forms[frame_id][forms_id][row_no]['column_name']  
forms[frame_id][forms_id][row_no]['frame_col']  
