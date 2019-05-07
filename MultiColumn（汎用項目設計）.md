Multi culumn plugin's structure design.  
Use session and form request.  
  
* Base array.  
plugin_name[frame_id][forms_id][row_no]  
  
* Row detail  
['column_type']  型  
['column_name']  項目名  
['frame_col']    幅  

* Overall example(plugin is forms)  
forms[frame_id][forms_id][row_no]['column_type']  
forms[frame_id][forms_id][row_no]['column_name']  
forms[frame_id][forms_id][row_no]['frame_col']  
