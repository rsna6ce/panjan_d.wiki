# PANJAN-Dの作り方
## 材料
### 空いたフィラメントリール
* 作者はANYCUBIC PLA のフィラメントリールを使用
  * https://amazon.co.jp/dp/B076ZMWVDY/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/86efd13c-dc5e-4e20-b943-4d9b76bbdc86)
  * リールのサイズが異なる場合はモデルの調整が必要 (後述)
### ESP32
* Aideepen 2個 ESP32 ESP-32S 開発ボード 2.4GHz
  * https://amazon.co.jp/dp/B07MH58JS2/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/378ce505-eb08-4a4d-9b58-72e77161d94e)
### モータードライバ
* VKLSVAN 5個セット DRV8833 DCモータードライブモジュール
  * https://amazon.co.jp/dp/B098Q24ZV9/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/6322818f-1831-464a-a63e-22078696fae5)
### 電池の端子
  * Fielect 電池プレート スプリングプレート バッテリースプリングプレート AAAバッテリー 9.5x9mm
    * https://amazon.co.jp/dp/B08S3NVQDH/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/6d7518d4-ece6-4c6b-9906-a590023f6960)
  * 同等品もおそらく使用可能
    * uxcell バッテリースプリングプレート AAA バッテリーコンタクト 9.5x9mm
    * https://amazon.co.jp/dp/B09ZLJY6WG/
### モーター
  * KILIGEN 8個 DC3V-12VDC スマートカー ギアモータTTモーター1:48 四輪駆動玩具車用
    * https://amazon.co.jp/dp/B0956N5BTR/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/4c9f4a77-b979-4c5a-8ba1-8d1de3c1baff)
  * 同等品もおそらく使用可能
    * KKHMF 2組 DC 3-6Vギヤードモーター
      * https://amazon.co.jp/dp/B0915NPRFY/
### ねじ
* ナベ頭小ネジ  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/982ac526-a3b2-423b-9b9d-92060eb6058f)
  * M3x8 x 11本
  * M3x30 x 4本
* M3ワッシャ x 11個  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/598ae44a-6418-417f-98d0-51803963564a)
* M2x6 タッピング皿ビス x 6本
    * ホームセンター等で購入
    * セットで購入がおすすめ
      * NUZAMAS 800pcs M2フィリップスヘッドクロスフラットヘッドセルフタッピングネジアソートメントキット
      * https://amazon.co.jp/dp/B076P2WZ8Z/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/e9b28f8a-2755-4326-b8c4-6605842f5fcf)
### ジャンパワイヤ
* KKHMF 3PCS 120P 1P-1P 20cm ブレッドボード・ジャンパーワイヤ
  * https://amazon.co.jp/dp/B072KH53HR/  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/cf65cc4d-c483-48f3-83ee-332a25913f6e)
  * 同等品も使用可
### 両面テープ
  * 紙製、同等品使用可    
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/5742b033-b37f-4bbd-9ecd-3a678da2dfa1)
### ガムテープ、ダクトテープ
* 同等品使用可  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/f1cd899f-a50e-4cca-aef5-3821fcb25e91)
### スポンジテープ、スキマテープ
* 厚さ3~5mm程度、同等品使用可  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/d1903c7f-ebab-42b3-9d01-0c8b31a7e171)
### ファスナー両面テープ
* 同等品使用可  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/bfbc27e8-5221-4a39-87c7-6eb4d9325094)
### 耐震マット
* エラストマージェル、同等品使用可能  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/8c1ae24a-1cbb-4be5-8ed6-d3a4ee636105)　
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/2d0c06b4-e6fb-43a5-b8f2-30fea6f2e74c)

### ロウソク
* 潤滑用  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/d70085c3-4560-421c-bb8a-f1ab38f38206)
### 木工用ボンド
* 同等品使用可  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/0fead866-dff1-4c7e-9029-e4172836d2d0)
 
## 3Dモデル
* Thingiverse
  * https://www.thingiverse.com/thing:5437127

## ESP32セットアップ
* ArduinoIDEセットアップ
   * 参考サイト：https://interface.cqpub.co.jp/esp32-arduino-ide-2/
* ESP32とWindowsPCをMicroUSBケーブルで接続
* ボード設定
    * Aideepen ESP32 DOIT ESP32 DEVKIT V1互換の場合  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/395a0459-ebc2-4cf6-9bf5-958569adaafb)
    * COMポート番号は環境に合わせて設定する
* PANJAN-DはWPSによりで2.4GHz Wifi接続に接続するようになっている
  * WPSを使用せず固定のSSIDに接続したい場合、panjan_d.ino 36行目の設定にSSIDとパスワードを入力しておく
    ```
    const char* ssid = "";
    const char* password = "";
    ```
* ツールメニューからシリアルモニタを起動しておく
* スケッチメニューからマイコンボードに書き込む
* 
* WifiルーターのWPS機能の接続受付を有効にする
```
hello. panjan_d.
WiFi.begin
................Failed to connect
Starting WPS
...
.WPS Successfull, stopping WPS and connecting to: (Wifi SSDI)

(ここで再起動...)

hello. panjan_d.
WiFi.begin
.......wifi connected.
192.168.0.196 ---------> (ip アドレス)
78:E3:6D:54:FA:EC -----> (mac アドレス)
start finished

(準備完了)
```

## 組み立て手順
### フィラメントリールを切る
### サイドカバー取り付け
### モータ駆動パーツ組み立て
### メインギヤ取り付け
### ステー取り付け
### バッテリーボックス組み立て
### ESP32/モータードライバ配線組み立て
### 外装カバー取り付け