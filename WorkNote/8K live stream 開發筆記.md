## 硬體配置
 [[Insta360 Pro2]]  
[[AMD Ryzen9 5900]]  
[[Nvidia RTX 3080]] 

## 軟體
[[rtsp-simple-server]]  
[[VLC]]  
[[TouchDesigner]]  

## 其他相關技術
[[RTSP]]  
[[NDI]]  
[[FFMPEG]]

## 資料串流說明

```mermaid
graph TD;
	TD[Touchdesigner]
	insta360-->|Six camera 4k streams|RTSP-->VLC;
	VLC-->|GPU Encode|NDI-->|GPU Decode|TD;
	CubMap-->|CubeMap|HDMI;
	CubMap-->BM4K;
	CubMap-->|CubeMap|stream[RTSP];
	TD-->|CPU|Sticthing-->CubMap


```


## 操作步驟
1. 準備好雲端/本地端 rtsp server
2. 啟動 insta360
3. 使用控制 app 啟動 insta360 開始串流
4. 確認 rtsp server 有接收到串流
5. 本機啟動 vlc 接收 rtsp 串流(NDI已設定好)
6. 啟動 Touchdesigner

## 狀況排除
* [[Insta360 Pro2]] 的 live 有時候啟動失敗，[[Insta360 Pro2]] 如果亮紅燈需要重新啟動。
* 控制用 app 按下 live 的時候如果有卡住通常是在等攝影機回應，請勿關閉。
* [[VLC]] 轉換到 [[NDI]] 的過程有可能會出現攝影機順序錯誤的狀況，將所有 vlc 關閉後重新啟動通常可以修正（有寫好 bat 了）。

##  系統限制
* insta360 攝影機和控制用的 app 需要在同一個網域內
* [[RTSP]] 傳輸約須 120mb 的頻寬（六個攝影機*20MB bps）
