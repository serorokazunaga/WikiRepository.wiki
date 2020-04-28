## 環境  
・Windows10  
・Unity 2019.3.11f1  
・UniversalRP 7.3.1  
・Visual Effect Graph 7.3.1  

## Visual Effect Graph構成
一つ一つがContextと呼ばれている。  
Visual Effect Graphは4種類の Context を組み合わせて 1 つの System で構成される。

* Spawn
* Initialize
* Update
* Output

## Context
### Spawn
パーティクルを生成する数など設定するコンテキスト  
### Initialize
パーティクルを生成する数を制御や初期位置座標など設定するコンテキスト  
### Update
### Output
パーティクルを構成する個の情報を出力設定するコンテキスト。  
テクスチャ一つでパーティクルにする。メッシュをパーティクルに出来たりする。  
Output系コンテキストは以下種類がある。  
![Output](https://user-images.githubusercontent.com/15104187/80468932-d6253700-897a-11ea-8120-0da34ab52fa0.png)

### Create Node  
#### Block
Set Color 任意の色を設定する。  
### Create Sticky Note