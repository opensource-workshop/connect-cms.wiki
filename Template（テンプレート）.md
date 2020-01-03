### 一般ユーザ向けテンプレート  
  
* 継承（最初に指定）  
@extends('core.cms_frame_base')  

* 画面内容を@section で囲む。セクション指定は "plugin_contsnts_$frame->id"  
@section("plugin_contsnts_$frame->id")  
※ 画面内容  
@endsection  
  
### 設定画面用設定メニューテンプレート  
  
* 継承（最初に指定）  
@extends('core.cms_frame_base_setting')  
  
* 設定メニューを@section で囲む。セクション指定は "core.cms_frame_edit_tab_$frame->id"  
@section("core.cms_frame_edit_tab_$frame->id")  
    {{-- プラグイン側のフレームメニュー --}}  
    @include('plugins.user.******.******_frame_edit_tab')  <-- ****** はプラグイン名  
@endsection  

* 画面内容を@section で囲む。セクション指定は "plugin_setting_$frame->id"  
@section("plugin_setting_$frame->id")  
    画面内容  
@endsection  
