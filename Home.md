# ETロボコン2023競技システムとは・・・

以下のサービスを提供するサーバです。

* IoT列車から送出されるIMU情報の提供
* IoT列車の速度設定
* 撮影したミニフィグ画像のアップロード

## 実行環境構築

### 必要機材

* Raspberry Pi  
	Model 3 以上のモデル  
	動作確認済みモデル  
	*	Raspberry Pi 4 Model B / 8GB
	*	Raspberry Pi 400 USキーボード / 4GB

* microSDカード	1枚  
	容量は16GB以上（32GB以上推奨）  
	容量だけでなく、読み書き速度等の品質も重要です。  
	（容量、速度、価格等を検討して購入することが望ましい。）  
	すでに、持っているmicroSDカードを再利用する場合は、必要な性能を満たしているかをチェックして使用してください。  
        以下のページが参考になるかもしれません。  
	[Raspberry Pi で使うmicroSDカードの選び方 ― 2023年版](https://blog.soracom.com/ja-jp/2023/04/10/microsd-selection-for-raspberry-pi-2023-spring/)  

* SDカードリーダー  
	microSDカードをPCに接続するために使用します。※デスクトップ機など読み書き手段が無い場合は、用意して下さい。  

* 有線LANケーブル  
	競技システムと開発用PCを接続するために使用します。  


### 使用するツール

* Raspberry Pi Imager  Version 1.7.5  
	https://www.raspberrypi.com/software/  
	microSDカードにOSイメージを書き込む時に使用します。  

* TeraTerm Version 4.106  
	https://ttssh2.osdn.jp/  
	競技システムのサーバと通信するためのターミナル エミュレータ  


