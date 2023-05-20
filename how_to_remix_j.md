# Windows 3D builderを使ったリミックス
* Windows 3D builderを起動する
  * Windows10
    * 標準でプリインストールされている
    * スタートメニューのアプリから起動できる
  * Windows11
    * 標準でインストールされていない
    * Microsoft store から無料でインストールできる  
https://apps.microsoft.com/store/detail/3d-builder/9WZDNCRFJ3T6?hl=ja-jp&gl=jp
* リミックスしたい3mfファイルを開く
  * 4remix_panjan_gear.3mf
  * 4remix_panjan_parts1.3mf
  * 4remix_panjan_parts2.3mf
* 仮に、4remix_panjan_gear.3mf を例として、中央の穴を直径82mmにしたい操作をする
* 赤い円筒をクリックして選択する  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/c9765b87-8788-434f-b9c6-846322ed25a8)
* サイズメニューをクリックして、数値をクリックする
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/61384152-a097-4ae6-a9a1-992aade74d53)
* 82(mm)を入力する。この時、3D builderのバグで全角入力になってしまうので半角変換してからEnterする  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/f9cdd355-0751-48b3-b7fe-3dd22eaca8b4)
* 同様にY方向もサイズ入力する  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/2ded27b1-6344-4864-ac14-af0887a77064)
* 編集メニューから型抜きをクリックする  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/c85cb3d5-aa40-40b5-88c3-cccef810e064)
* ブーリアン演算によって直径82mmの穴が開く  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/d801c016-de8d-4e60-8fa2-eeb55142af35)
* 名前を付けて保存でstlファイルを保存する  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/fad09287-7a4d-467a-8ee5-7dee6bde3635)  
![image](https://github.com/rsna6ce/panjan_d/assets/86136223/a64b0db2-d83e-4fbc-a473-972ecf91239f)
* 保存したstlファイルをスライスして3Dプリントする

以上