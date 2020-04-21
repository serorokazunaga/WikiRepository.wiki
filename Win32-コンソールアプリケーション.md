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

* パレット書き込み処理  
http://pinvoke.net/default.aspx/kernel32.SetConsoleScreenBufferInfoEx  
メソッド：SetConsoleScreenBufferInfoEx(HANDLE ハンドル,PCONSOLE_SCREEN_BUFFER_INFOEX コンソールスクリーンバッファ情報)  
>   
    // コンソール処理用変数
    CONSOLE_SCREEN_BUFFER_INFOEX csbi;
    csbi.cbSize = sizeof(CONSOLE_SCREEN_BUFFER_INFOEX);

    // コンソール情報取得
    ret = GetConsoleScreenBufferInfoEx(hCOut, &csbi);

    // オリジナルパレット書き換え
    memcpy(&csbi.ColorTable[0], cr, sizeof(COLORREF) * 16);

    // オリジナルパレット設定
    ret = SetConsoleScreenBufferInfoEx(hCOut, &csbi);`

* 描画  
**writeconsoleoutput**  
writeconsoleoutput を使用してダブルバッファリングを処理実装したところ  
ドローコール1回でも、一つのバッファにオブジェクト情報を書き込む際、  
描画セルが多ければ多いほど処理として重くなる。  
さらに毎フレーム呼び出されるので重い。  
描画バッファをオブジェクトサイズに合わせて描画行ったところ、初期よりは重くなく動作した。  
