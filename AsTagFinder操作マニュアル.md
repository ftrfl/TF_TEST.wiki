# AsTagFinder
![image](../images/abc.png)


## 操作マニュアル
  タグの探索方法について説明します。  
### 　アプリの起動

　　　![image](https://github.com/ftrfl/TF_TEST/blob/master/AsTagFinderIcon.jpg)  
　　　上のアイコンからアプリを起動します。  
　　　iOS端末とAsReaderGun が接続されていない場合は画面下部に   
　　　「No reader connected」と表示されています。  
　　　接続方法についてはリーダーの説明書をご覧ください。  

### 　起動後画面  
　　　![image](../images/abc.png)

　　　図と異なる画面が表示されている場合は  
　　　下部メニューで「Search」を選択してください。  
　　　Top viewは水平方向の位置情報を表します。  
　　　Side viewは垂直方向の位置情報を表します。  

### 　探索 
#### 　　1. AsReaderGunのトリガーを引く または画面の [Search On] ボタンを押すと読取が開始します。  
　　　*読取設定を確認、変更するには初めに下部メニュー「Settings」で設定を行ってください。  

　　　タグからの応答があるとタグEPCコードの最後の１桁を記したマーク(丸印)が表示されます。  
　　　マークをタッチするとEPCコード全てを表示し、再度タッチで最後の１桁に戻ります。  

　　　特定のタグを探索したい場合は  
　　　ターゲットとするマークを長押し後表示される「Filter」を押してください。  
　　　(または 下部メニュー「TagList」でターゲットIDを長押し後「Filter」を押す。)  
　　　　　ターゲット以外のタグは表示されなくなります。  
　　　　　Filter有効中は画面左上のマークが赤くなります。  
　　　　　このマークをタッチするとFilterが無効となりマークの色は青に戻ります。  

　　　探索したいタグがレーダー外円上にある場合タグの方向はまだ未確定です。  
　　　マークは通常オレンジ色ですが、タグから離れる方向に向うと青色となります。  

　　　また下部メニューで「TagList」を選択すると
　　　読みとられたタグのEPCリストがRSSI,位相,読取周波数 とともに読取順に表示されています。  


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
　　　読取を開始するには各種設定完了後   
　　　[Start] を押してください。  
　　　読取開始後 [Stop]を押すと読取終了します。  

　　　これまでの読取表示結果をクリアするには [Clear]を押してください。  
　　　(読取中も操作可能)

### 　ログ
　　　実行ファイルがあるフォルダ直下のLOGフォルダに  
　　　yyyymmddhhmmss.csv のファイル名でログが作成されます。  
　　　(読取開始時刻)  

　　　先頭行に設定項目情報  
　　　以降は以下のフォーマットでログが記録されます。  

　　　　読取時刻　EPC　PeakRssi　PhaseAngle　ChannelIndex　Antennaポート番号  

　　　　例　2017/12/18 18:24:11.144,E28011700000020987DC4D86,-43.5,354.7,1,2