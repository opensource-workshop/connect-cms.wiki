一般画面URLは `/plugin/{plugin_name}/{action}/{page_id?}/{id?}` で統一する方向

迷いがあってプラグインによっては、末尾`{id?}`をpost内に含めて送っているものもあったけど、<br>
アクセスログ調査などで何が処理されたか判別をつけられる事から、上記に統一する方向。

https://github.com/opensource-workshop/connect-cms/blob/master/routes/web.php#L10-L13
```
     [URL ルール]
    コアURL          /core/{action_type(frame等)}/{action}/{page_id?}/{frame_id?}
    管理画面URL      /manage/{plugin_name}/{action?}/{id?}
    一般画面URL      /plugin/{plugin_name}/{action}/{page_id?}/{id?}
```
