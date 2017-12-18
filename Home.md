# R3 Engine Demo  
  LLRPミドルウェア "R3 Engine" 上で作成されたデモアプリです。

![image](../images/riceDemo.png)


## 操作マニュアル  
### 　リーダーとの接続 / 切断  
　　　リーダーの IPアドレス を入力後 [Connect] を押してください。  
　　　＊ 設定ファイル(R3EngineDemo.exe.Config)に予め IPアドレス をセットしておく事も可能です。  
  
　　　接続が成功すると 「ReaderInfo」に リーダー情報が表示されます。  
　　　接続中に [disconnect] を押すとリーダ接続が解除されます。

　 ＊ リーダーと接続していない場合は以下の各操作ができません。


### 　設定 
#### 　・使用アンテナ設定  (ポート 1～4)
　　　使用するアンテナにチェック後 [SetAntenna]を押してください。  
　　　＊ 設定ファイル(R3EngineDemo.exe.Config)に予め IPアドレス をセットしておく事も可能です。

#### 　・アンテナ出力設定  (10.00～80.00dBm 0.25dBm毎)
　　　a) 全アンテナ共通設定  
　　　　　出力選択後 [SetPower]を押してください。

　　　b)アンテナ個別設定  
　　　　　アンテナ番号と出力を選択後 [SetAntennaPower] を押してください。

#### 　・周波数設定 (916.8  918.0  919.2  920.4MHz)
　　　使用周波数を選択後 [SetChannel] を押してください。

#### 　・InventorySession (S0 S1 S2 S3)
　　　Sessionを選択後 [SetSession] を押してください。

#### 　・読取モード
　　　モードを選択後 [SetModeIndex] を押してください。  

　　　Mode番号　　Mode  
　　　0　　　　　　Max Throughput  
　　　1　　　　　　Hybrid Mode (High throughput (M=2))   
　　　2　　　　　　Dense Reader (M=4)  
　　　3　　　　　　Dense Reader (M=8)  
　　　5　　　　　　Dense Reader 2 (M=4)  
　　　1000　　　　 AutoSet  
　　　1002　　　　 AutoSet Static  
　　　1003　　　　 AutoSet Static Fast  
　　　1004　　　　 AutoSet Static DRM  　　

#### 　・読取想定タグ数
　　　応答が見込まれるタグ数(フィルター後)を2のQ乗が近い値となるように  
　　　「0以上の整数値Q」で指定後 [SetTagPopulation] を押してください。

#### 　・サーチモード
　　　以下のタグ応答方法の中から適したものを選択し [SetSearchMode] を押してください。  
　　　Reader Selected  
　　　Single Target  
　　　Dual Target  
　　　Single Target With Suppression  
　　　Single Target BtoA  
　　　Dual_target_with_BtoASelect  

#### 　・読取メモリー領域指定
　　　読取を行いたいメモリ領域にチェック後[SetMemoryBank]を押してください。  
　　　下部ListViewの MemoryData列に表示されます。(先頭4byteのみ カンマ区切り)  
　　　□ TID  
　　　□ User  
　　　□ Reserved	(アクセスパスワードロックされている場合は 00000000 が表示されます。)  

#### 　・EPCフィルター指定  
　　　左欄：開始ビット (32がPCBitsの後のEPCエンコード領域の先頭)  
　　　右欄：フィルターデータ  
　　　を指定後 [SetEPCFilter]を押して設定します。  

　　　[ClearEPCFilter]で設定がクリアされます。(表示はそのまま残ります。)  

#### 　・Impinj拡張データ取得指定
　　　以下のチェックしたものを 下部のListViewの「ExtensionData」列 に(有効データとして)表示します。  
　　　(4項目 カンマ区切り)  
　　　□ Impinj SerializedTID  
　　　　　EPCと同時にTID取得  
　　　□ Impinj PeakRssi  
　　　　　RSSI値を0.5dBm単位で取得　(ログ出力も有効)  
　　　□ Impinj PhaseAngle  
　　　　　位相情報　　　　　　　　　 (ログ出力も有効)  
　　　□ ImpinjDopplerFrequency  
　　　　　ドップラー周波数    
  
　 [Save Config] を押すと以下が設定ファイルに保管され次回起動時に自動設定されます。
　　　使用アンテナ設定、アンテナ出力設定、周波数設定、InventorySession、読取モード、  
　　　読取想定タグ数、サーチモード

### 　読取
### 　ログ


//////////////////////////////////////////////////////





Welcome to the TF_TEST wiki!

プロジェクト・タイトル
====================
ここにプロジェクトの概要を書きます。
行末にスペースを2つ入れると
改行されます。
 
段落を分けるには、[空行](http://example.com/) を入れます。
 
使い方
-
### インライン
インラインのコードは、**バッククォート** (`` ` ``) で囲みます。


### ブロックレベル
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
 

`monospace`.

Horizontal rule:

---

Bullet list:

  * apples
  * oranges
  * pears

or

  - apples
  - oranges
  - pears

Numbered list:

  1. apples
  2. oranges
  3. pears



//////////////////////////////////////////////////////  
#RICE(RAIN RFID Readers' Interface Control Engine) SDK for .NET
RICE SDK for .NETはLLRPリーダーとの通信サービスを提供するための .NETライブラリ (DLL)です。

---

##Quickstart

###LLRPリーダを制御するために、下記のクラスを提供します。
- [RFLocus.rfid.LlrpReader](xref:RFLocus.rfid.LlrpReader)

  汎用LLRPリーダを制御します。
- [RFLocus.rfid.Impinj.ImpinjReader](xref:RFLocus.rfid.Impinj.ImpinjReader)

  Impinjリーダを制御します。

---

###次のサンプルコードはLLRPリーダを制御して、タグを読取する方法を示しています。
####1. インスタンスを作成します。

LlrpReaderクラスのインスタンスを作成します。
 
```C#
LlrpReader llrpReader = new LlrpReader();
```

ImpinjReaderクラスのインスタンスを作成します。 

```C#
ImpinjReader llrpReader = new ImpinjReader();
```

リーダのタイプをわからない場合、LlrpReader.GetInstanceを利用して、適切なクラスのインスタンスを作成します。 

```C#
string readerIp = "192.168.1.11";
LlrpReader llrpReader = LlrpReader.GetInstance(readerIp);
if(llrpReader is ImpinjReader)
{
　　ImpinjReader impinjReader = llrpReader as ImpinjReader;
}
```

####2. イベントをハンドルします。

```C#
llrpReader.TagReport += LlrpReader_TagReport;
llrpReader.EventReport += LlrpReader_EventReport;
```

####3. プロパティを設定します。

```C#
llrpReader.ReaderIp = "192.168.1.11";
llrpReader.AntennaIds = "1,2";
llrpReader.ConvertToPCTime = true;
llrpReader.KeepAliveTime = 3000;
llrpReader.Timeout = 5000;

//RFパラメータ
llrpReader.TransmitPower = 81;
llrpReader.ChannelIndex = 1;
llrpReader.SessionId = Session.S1;
llrpReader.TagPopulation = 1;
llrpReader.ModeIndex = 1;
```

####4. リーダと接続します。

```C#
llrpReader.Connect();
```

####5. 読取を開始します。

```C#
llrpReader.StartInventory();
```

####6. 読取タグ情報を処理します。

```C#
void LlrpReader_TagReport(TagReportData tagData)
{
  string epc = tagData.Epc;
  int rssi = tagData.Rssi;
  DateTime readTime = tagData.ReadTime;
  //...
}

```

####7. 読取を終了します。

```C#
llrpReader.StopInventory();

```

####8. リーダとの接続を切断します。

```C#
llrpReader.Disconnect();
```

---
ライセンス
----------
Copyright &copy; 2011 xxxxxx
Licensed under the [Apache License, Version 2.0][Apache]
Distributed under the [MIT License][mit].
Dual licensed under the [MIT license][MIT] and [GPL license][GPL].
 
[Apache]: http://www.apache.org/licenses/LICENSE-2.0
[MIT]: http://www.opensource.org/licenses/mit-license.php
[GPL]: http://www.gnu.org/licenses/gpl.html