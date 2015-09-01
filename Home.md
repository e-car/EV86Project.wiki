

* testXBeeRouter

センサ情報を飛ばす。
Router(Sensor)側はCoordinator側からリクエストが来たらデータを送信。


* testXBeeCoordinator

センサ情報を送るように命令してセンサ情報を受け取る。
Coordinator側は起動時に、指定したRouterと接続を確認後、polling方式で各々のRouter側にリクエストを送って、センサーデータを受け取るようにしています。

(c):コーディネーダー / (R):ルーター
と以下から表わす。

1. (C)スイッチを押すと、リクエストコマンド"request"を送信
![](https://github.com/e-car/EV86Project/blob/master/images/algorithm2.JPG)

2. (R)Xbeeからデータを受信。内容が"request"か比較
![](https://github.com/e-car/EV86Project/blob/master/images/algorithm3.JPG)

3. (R)受け取ったデータが"request"なら、返信用データ"ROUTER"を送信
![](https://github.com/e-car/EV86Project/blob/master/images/%E3%82%B9%E3%83%A9%E3%82%A4%E3%83%895.JPG)

4. (C)Xbeeからデータを受け取ったら表示
![](https://github.com/e-car/EV86Project/blob/master/images/SerialMonitor.png)

