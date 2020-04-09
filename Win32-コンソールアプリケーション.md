**■システム**  
* フォントサイズ変更  
メソッド：SetCurrentConsoleFontEx(HANDLE ハンドル,BOOL bMaximumWindow,PCONSOLE_FONT_INFOEX フォント情報)
> ※bMaximumWindow  
> このパラメーターがTRUEの場合、最大ウィンドウサイズのフォント情報が設定されます。  
> このパラメータがFALSEの場合、フォント情報は現在のウィンドウサイズに設定されます。  
* ウィンドウバッファサイズ変更  
メソッド：SetConsoleScreenBufferSize(HANDLE ハンドル,COORD バッファサイズ)
* ウィンドウサイズ変更  
メソッド：SetConsoleWindowInfo(HANDLE ハンドル,BOOL bAbsolute,CONST SMALL_RECT* ウィンドウサイズ)  
> ※bAbsolute  
> このパラメーターがTRUEの場合、座標はウィンドウの新しい左上隅と右下隅を指定します。  
> もしそうであればFALSE、座標は、現在のウィンドウコーナー座標を基準にしています。  

* 描画  
**writeconsoleoutput は個々のオブジェクト単位で描画するほうが良い**  
writeconsoleoutput を使用してダブルバッファリングを処理実装したところ  
ドローコール1回でも、一つのバッファにオブジェクト情報を書き込む際、  
描画セルが多ければ多いほど処理として重くなる。  
さらに毎フレーム呼び出されるので重い。  
対応として描画バッファをオブジェクトサイズに合わせて描画行ったところ、初期よりは重くなく動作した。  
