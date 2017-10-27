<a name="top">［目次］
* [EveryStampとは](#stamp)
* [EveryStampの設定](#sec1)
    * [各部の名称(Full Packの例)](#sec1-1)
    * [状態遷移図](#sec1-2)
    * [動作モードでの測定とデータ送信タイミング](#sec1-3)
    * [事前準備](#sec2)
    * [EveryStamp設定](#sec3)
        * [EveryStampにスマートフォンまたはPCを接続](#sec3-1)
        * [EveryStamp設定画面の表示](#sec3-2)
        * [無線LAN接続設定](#sec3-3)
        * [ファームウエアバージョンとネット接続の確認](#sec3-4)
        * [EveryStamp基本設定](#sec3-5)
        * [再起動（動作モードに移行）](#sec3-7)
* [参考資料](#sec4)
    * [メニューの表示](#sec4-1)
    * [状態](#sec4-2)
    * [センサーの状態](#sec4-3)
    * [ネットワーク設定](#sec4-4)
    * [ファームアップデート](#sec4-5)
    * [工場出荷状態](#sec4-6)
* [EverySenseサーバ側で必要なデバイスの設定](#sec5)
 <br> 

________

# <a name="stamp">EveryStampとは  
EveryStampは、米国シリコンバレーで数々の受賞歴を誇るインダストリアルデザインオフィスで設計された汎用環境センサーデバイスです。温度、湿度、気圧のみならず加速度、照度、紫外線、GPS など様々なセンサーを自由に組み合すことができるデバイスです。  
 <br> 
![01_stamp1_70](https://cloud.githubusercontent.com/assets/21324210/22918429/b2bcd238-f2cd-11e6-91a2-02c9afdeddf3.jpg)　
![00_stamp3_66](https://cloud.githubusercontent.com/assets/21324210/23240449/f76bbcc0-f9b0-11e6-9d0d-e607f6142458.jpg)  
最大９種類のセンサー搭載。  
EveryStampはコンパクトな手のひらサイズで軽量に作られていますが、  
・Basic packで３種類  
・Full packで９種類  
の環境センサーが搭載されています。  
 <br> 

[▲上に戻る](#top)  

 <br> 

__________

# <a name="sec1">EveryStampの設定  

## <a name="sec1-1">1-1.各部の名称（Full Packの例）  
![02_p02 _a](https://cloud.githubusercontent.com/assets/21324210/22918433/b69089fe-f2cd-11e6-9db5-3312aaa01845.jpg)  
![02_p02 _b](https://cloud.githubusercontent.com/assets/21324210/22920190/17673b5c-f2d7-11e6-8ebc-9bddb62d6438.jpg)  
 <br> 
本体のmicroUSBコネクタにUSB ACアダプタ(※1)から付属のUSB電源ケーブルを使って電源を接続します。  
電源スイッチは右側(I)でオン、左側(O)でオフになります。  
電源スイッチのオン/オフに関係なく内蔵のLi-ionバッテリーに充電ができます。  
充電中はLED2が点灯、充電が完了すると消灯します。  
 <br> 
(※1) USB ACアダプタは電圧5V±10%,電流容量500mA以上のものを使用してください。  
    EveryStampは内蔵バッテリーのみでも動作可能ですが、長時間使用する場合はUSB ACアダプタから電源を供給しながらご使用ください。  
 <br> 


## <a name="sec1-2">1-2.状態遷移図  
1. 初期状態(工場出荷状態)  
    設定が全て初期値になっています。電源を投入するとLED1が点灯して設定モードに移行します。  
 <br> 

2. 設定モード  
    無線LAN AP(アクセスポイント)として動作します。SmartPhone または PCのWebブラウザ によりネットワーク情報やEverySenseサーバのユーザ情報など必要な項目を設定します。設定モード時LED1は点灯します。  
    必要な項目を設定後、メニューから再起動で動作モードになります。  
 <br> 

3. 動作モード  
    動作モード時は5分ごとにセンサーの値を測定して、15分ごとに測定したデータをサーバに送信します(※1)。  
    データ測定時およびデータ送信時にLED1が点灯します(※2)。　動作モード時はEveryStampのAP動作は停止しています。  
    設定モードに移行する場合は電源投入後、LED1が点灯してからホームボタンを長押ししてLED1が消灯したら離してください。  
 <br> 

(※1) 設定により変更可能  
(※2) 取り付けるセンサーによってLED1が点灯したままの場合があります  
 <br> 
![03_p03](https://cloud.githubusercontent.com/assets/21324210/22918447/c4092c1c-f2cd-11e6-9fa7-5bb919a0e2ad.jpg)  
 <br> 


## <a name="sec1-3">1-3.動作モードでの測定とデータ送信タイミング  
動作モードでは5分ごとにセンサーのデータを収集して、15分ごとにまとめてサーバにデータを送信します(※1)。  
測定中、データ送信中以外はLED1が消灯(CPUが省電力モード)します。  
 <br> 

EverySenseサーバやEveryStamp Monitor(※2)で表示されるデータはデータ送信のタイミング以降に反映されます。  
 <br> 

(※1) 設定により変更可能  
(※2) iPhoneまたはAndroid用のアプリ(APP Store　または　Google Playからダウンロード可能)  
![04_p04](https://cloud.githubusercontent.com/assets/21324210/22918451/c8498952-f2cd-11e6-8279-6f95ae21d24e.jpg)  
 <br> 

[▲上に戻る](#top)  

 <br> 
 <br> 

## <a name="sec2">2. 事前準備  
EverySensesシステムやEveryStamp Monitorを利用するため、ログイン名とパスワードが必要になります。  
EverySenseサーバにユーザー登録されていない場合は、次のURLでユーザー登録をしてログイン名とパスワードを取得してください。  
 <br> 

EverySenseサーバのURL　https://service.every-sense.com/  
 <br> 

![05_p05](https://cloud.githubusercontent.com/assets/21324210/22918459/cdada1da-f2cd-11e6-8bc2-ae3efe044f14.jpg)  
ユーザー登録方法の詳細は[こちら](https://github.com/every-sense/UserDocument/wiki/%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E6%96%B0%E8%A6%8F%E7%99%BB%E9%8C%B2%E3%82%AC%E3%82%A4%E3%83%89)をご参照ください。  
 <br> 

[▲上に戻る](#top)  

 <br> 


## 3. <a name="sec3">EveryStamp設定  
### <a name="sec3-1">**3-1. EveryStampにスマートフォン または PCを接続**  
EveryStampの電源を投入するとAP(アクセスポイント)としてスマートフォンやPCから無線LANで接続することができます(※1)。  
EveryStampの初期SSID：everystampXXXX(XXXXは任意の数字)を選んで，初期パスワード:everystampを入力してください。  
（初期SSIDは製品のシリアルナンバーとは異なります）  
 <br> 

(※1) 設定モードの時のみAPとして無線LAN接続できます。  
![06_p06everystamp _a](https://cloud.githubusercontent.com/assets/21324210/22920198/1cedaac0-f2d7-11e6-8202-7951a73cb92d.jpg)  
 <br> 


### <a name="sec3-2">**3-2. EveryStamp設定画面の表示**  
接続したSmartPhoneまたはPCのWebブラウザで http://everystamp.local または http://192.168.10.1 を指定するとEveryStampの設定画面が表示されます。  
右上のメニューボタンをタップ(クリック)すると設定メニューが表示されます。  
![07_p07everystamp _a](https://cloud.githubusercontent.com/assets/21324210/22918469/deeeff16-f2cd-11e6-8915-193e5de56572.jpg)  
![07_p07everystamp _b](https://cloud.githubusercontent.com/assets/21324210/22918471/e2dabb7e-f2cd-11e6-9dd8-e28b24ecc9cc.jpg)  


### <a name="sec3-3">**3-3. 無線LAN接続設定**  
無線LAN設定でEveryStampを接続する無線LAN AP(お客様のネットワーク)の情報を設定します。  
![08_p08 lan](https://cloud.githubusercontent.com/assets/21324210/22918480/e9b61984-f2cd-11e6-8f43-d640fe5e211b.jpg)  
 <br> 

注意1：[接続]をクリックしてブラウザがエラー表示になった場合は、ブラウザを再読み込みしてください。  
注意2：「✔」が表示されない場合には、APとの無線LAN接続ができていません。  
 <br> 
 <br> 


### <a name="sec3-4">**3-4. 状態でファームウエアバージョンとネット接続の確認**  
ESSIDの横に「✔」が表示されていることを確認してください。  
NTPサーバーに接続されていれば、時刻が正しく校正されます。  
状態表示画面をスクロールすると、最下行にファームウェアのバージョンを確認してください。  
![09_p09](https://cloud.githubusercontent.com/assets/21324210/22918489/ee112398-f2cd-11e6-81ca-97badc15b9ec.jpg)  
 <br> 

<font color="Red">**注意：最新ファームウエアのリリース情報は次のURLでご確認ください。**</font>  
http://firmware.every-sense.com/everystamp/  
<font color="Red">**ファームウエアバージョンが古い場合には、「[4-5 ファームアップデート](#sec4-5)」の手順でアップデートしてください。**</font>  

 <br> 
 <br> 


### <a name="sec3-5">**3-5. EveryStamp基本設定**  
計測間隔とデータ送信間隔が設定できます。  
![10_p10everystamp _a](https://cloud.githubusercontent.com/assets/21324210/22920023/4b0a8a82-f2d6-11e6-8e85-a150bfcb3c67.jpg)  
 <br> 

SSID(EveryStampのSSID)、APパスフレーズ  
(EveryStampに接続するためのパスワード)を変更して更新をタップしてください。  
![10_p10everystamp _b](https://cloud.githubusercontent.com/assets/21324210/22918502/ff2b73ea-f2cd-11e6-9a73-656038a3f074.jpg)  
 <br> 


### **3-6. EveryStamp基本設定（続き）**  
EverySenseサーバにデバイス登録するための設定です。  
![11_p11everystamp _a](https://cloud.githubusercontent.com/assets/21324210/22918511/04aaa782-f2ce-11e6-9c4c-40d4aae19b37.jpg)  
 <br> 

ポスト先、ファームアップデートのURLです。  
<font color="red">**変更すると正常に動作しなくなる可能性がありますので変更しないでください。**</font>  
![11_p11everystamp _b](https://cloud.githubusercontent.com/assets/21324210/22918512/0923974c-f2ce-11e6-9a68-4ceaf4868c9b.jpg)  
 <br> 

(注1)EverySenseサーバにログイン、ファームオーナー画面からデバイス登録して取得したUUIDを入力することも可能ですが、初めて登録する場合は空白にしてEverySenseサーバから自動的に取得する方が簡単です。  
 <br> 


### <a name="sec3-7">**3-7. 再起動（動作モードに移行）**  
動作モード中は、APモードとして接続できなくなります。  
![12_p12](https://cloud.githubusercontent.com/assets/21324210/22918518/0ccfc384-f2ce-11e6-9e90-b8a7f585f1f1.jpg)  
 <br> 
 <br> 

EveryStampの設定が完了したら動作モードへ移行のためメニューから再起動を選択してください(注1)。  
 <br> 

(注1) EveryStamp本体の電源Off/Onでは動作モードに移行しません。  
 <br> 

LED1がいったん消灯してから、しばらく点灯して消灯します。  
動作モードでは約5分ごとにLED1が数十秒点灯(センサーのデータを収集)して消灯(CPUスリープ)が繰り返されます。  
 <br> 

設定モードに戻すにはEveryStampを起動させて<font color="Red">**LED1が点灯してから**</font>ホームボタンをLED1が消灯するまで押してください(注2)。  
ホームボタンを離してからLED1が点灯すると設定モードで起動します。  
 <br> 

 <font color="Red">(注2)**LED1が点灯する前にホームボタンを押すと工場出荷状態になります。**</font>  
 <br> 

[▲上に戻る](#top)  

 <br> 
 <br> 


## <a name="sec4">4. 参考資料  
EveryStampが設定モードの時にWebブラウザ経由で設定または表示できる内容です。  
 <br> 

### <a name="sec4-1">**4-1. メニューの表示**  
右上のメニューボタンをタップするとメニュー選択リストが表示されます。  
![13_p13](https://cloud.githubusercontent.com/assets/21324210/22920031/5576e20e-f2d6-11e6-872b-e268f6596724.jpg)  
 <br> 

|項目　　| 内容 |  
|:------|:-----|  
|状態　　|状態を表示します。|  
|センサー状態　|センサーの値を表示します。 |  
|無線LAN接続設定|接続する無線LANの設定をします。 |  
|ネットワーク設定|ネットワーク情報の設定をします。 |  
|EverySrtamp基本設定|基本的な情報を設定します。 |  
|再起動　|再起動して動作モードに移行します。 |  
|ファームアップデート|オンラインでファームウエアのアップデートを行います。 |


### <a name="sec4-2">**4-2. 状態**  
EveryStampが無線LAN APに接続されているか、現在インストールされているファームウエアのバージョンなどを確認することができます。  
![14_p14](https://cloud.githubusercontent.com/assets/21324210/22918533/176aa69c-f2ce-11e6-9ce8-e4445518b119.jpg)
 <br> 


### <a name="sec4-3">**4-3. センサーの状態**  
EveryStampに取り付けられているセンサーの値を確認することができます。  
(GPSの値は表示できません)  
 <br> 

注意：設定モード時はCPUが連続動作していますので温度、湿度などの値が実際の値から外れることがあります。  
![15_p15 _a](https://cloud.githubusercontent.com/assets/21324210/22920955/f9c638ba-f2da-11e6-9a0a-ba400d01ad7e.jpg)  

![15_p15 _b](https://cloud.githubusercontent.com/assets/21324210/22918543/224d65cc-f2ce-11e6-8b9f-716681bc5c39.jpg)
 <br> 


### <a name="sec4-4">**4-4. ネットワーク設定**  
通常は変更する必要はありません。  
![16_p16 _a](https://cloud.githubusercontent.com/assets/21324210/22918549/26ae6c9c-f2ce-11e6-944b-4e03a857b668.jpg)  
 <br> 

固定割当ての場合はネットワーク環境を適切に設定する必要があります。  
![16_p16 _b](https://cloud.githubusercontent.com/assets/21324210/22918557/2bb9f292-f2ce-11e6-8f95-e089f80942d8.jpg)  
 <br> 


### <a name="sec4-5">**4-5. ファームアップデート**  
ファームアップデートを選択するとネットワーク経由で最新のファームウエアにアップデートできます。  
![17_p17](https://cloud.githubusercontent.com/assets/21324210/22918560/2faa2390-f2ce-11e6-9f2c-aabd8e5a7bb0.jpg)  
 <br> 

ファームアップデートを開始すると、LED1がいったん消灯してから、しばらく点灯(ネットワーク環境にもよりますが数分間)して消灯、点灯(再起動)します。  
再起動後、メニューの状態にあるファームウエアバージョンで確認することができます。  
 <br> 

(注1) EveryStampの無線LAN設定が完了しインターネットに接続できる必要があります。  
 <br> 

(注2) ファームアップデート中は本体の電源を切らないようにしてください。  
 <br> 
 <br> 

動作モード中は1日に1回、ファームウエアのアップデート有無を確認して、更新の必要がある場合は自動でダウンロードしてアップデートします。  
(自動アップデートではEveryStampの設定や再起動などは必要ありません)  
 <br> 
 <br> 

最新ファームウエアのリリース情報は次のURLでご確認できます。  
http://firmware.every-sense.com/everystamp/  
 <br> 
 <br> 


### <a name="sec4-6">**4-6. 工場出荷状態**  
次のいずれかの方法で工場出荷状態に戻すことができます。  
(設定モード、動作モードどちらの状態でも実行できます)  
 <br> 

1. ホームボタンを押したまま電源を投入すると工場出荷状態になります。  
    (LED1が点灯したらホームボタンを離してください)
 <br> 

2. 電源投入時はLED1が点灯した状態で、ホームボタンを押したままリセットSWを押すと工場出荷状態になります。  
    (LED1がいったん消灯してから点灯するまでホームボタンを押したままにしてください)  
 <br> 
 <br> 

(注1) 工場出荷状態にすると設定した項目すべてが初期値になります。  
(注2) 工場出荷状態に戻してもファームウエアのバージョンは戻りません。  
 <br> 
 <br> 


## <a name="sec5">5. EverySenseサーバ側で必要なデバイスの設定  
EverySenseサーバのファームオーナーで、デバイス追加したEveryStampを確認すると設定が未完了になっています。  
デバイス名をクリックして、デバイス詳細画面からEveryStampに取り付けられているセンサーのON/OFF(有効/無効)、設置場所種別を設定してください。  
(取り付けられている全てのセンサーで設定する必要があります)  
![19_p19everysense _a](https://cloud.githubusercontent.com/assets/21324210/22921010/42daf9dc-f2db-11e6-8513-af1ff9cae1df.jpg)  
![19_p19everysense _b](https://cloud.githubusercontent.com/assets/21324210/22918573/39487014-f2ce-11e6-91fc-f7baaeacc95f.jpg)  
 <br> 

[▲上に戻る](#top)  

 <br> 
