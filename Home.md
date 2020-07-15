Welcome to the RoastBeaf_slow_Coocker_RobotDyn_M5StickC wiki!

Roast Beaf slow Coocker RobotDyn_M5StickC
=
M5StickC,RobotDyn,DS18B20を使った低温調理器

M5StickCで*57℃の一定の温度*を作り出し、###柔らかくうま味のあるローストビーフを作る###システム。  

構成要素  
-------
・温度センサー：DS18B20  
・AC電力コントローラー：RobotDyne Zero-Cross Ditect PWM AC Power Controller  
・攪拌用水中ポンプ  
・カップヒーター  
・AC100V-5V電源  


### 配線図  

1. ![回路図](img/M5StickC低温調理器_ブレッドボード_書込みスイッチ付き.png)  

2. ![PWM50%の時の波形](img/50%Power.png)


使い方
------
### インライン ###
インラインのコードは、**バッククォート** (`` ` ``) で囲みます。
 
### ブロックレベル ###
    function f () {
        alert(0);  /* 先頭に4文字のスペース、
                      もしくはタブを挿入します */
    }
 
パラメータの解説
----------------
リストの間に空行を挟むと、それぞれのリストに `<p>` タグが挿入され、行間が
広くなります。
 
    def MyFunction(param1, param2, ...)
 
+   `param1` :
    _パラメータ1_ の説明
 
+   `param2` :
    _パラメータ2_ の説明
 
関連情報
--------
### リンク、ネストしたリスト
1. [リンク1](http://example.com/ "リンクのタイトル")
    * ![画像1](http://github.com/unicorn.png "画像のタイトル")
2. [リンク2][link]
    - [![画像2][image]](https://github.com/)
 
  [link]: http://example.com/ "インデックス型のリンク"
  [image]: http://github.com/github.png "インデックス型の画像"
 
### 引用、ネストした引用
> これは引用です。
>
> > スペースを挟んで `>` を重ねると、引用の中で引用ができますが、
> > GitHubの場合、1行前に空の引用が無いと、正しくマークアップされません。
 
ライセンス
----------
Copyright &copy; 2011 xxxxxx
Licensed under the [Apache License, Version 2.0][Apache]
Distributed under the [MIT License][mit].
Dual licensed under the [MIT license][MIT] and [GPL license][GPL].
 
[Apache]: http://www.apache.org/licenses/LICENSE-2.0
[MIT]: http://www.opensource.org/licenses/mit-license.php
[GPL]: http://www.gnu.org/licenses/gpl.html