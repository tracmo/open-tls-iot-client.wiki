<p align="center">
	<img src="https://github.com/tracmo/open-tls-iot-client/blob/main/images/tls_iot_tool.png" width="25%" alt="TLS-IoT-Tools"/>
</p> 

# open-tls-iot-client

### 關於本計畫

Open TLS IoT Client 開源計畫的是建立一個高度安全的點對點 MQTT 通信來控制終端物聯網裝置。 目標是建立一個手機 app 可以支援下列功能：

* 僅能透過 X.509 憑證金鑰組來驗證與通信加密 (不支援傳統非加密 MQTT)
* 可對 MQTT Broker 進行 Root CA 驗證
* 支援 Face ID / Touch ID
* 可防止中間人攻擊
* IoT 裝置無需透過 NAT Port Forward 來控制

![Conceptual Architecture](https://github.com/tracmo/open-tls-iot-client/blob/main/images/figures/Secured-MQTT-Page-1.png?raw=true)

本開源計畫由[串雲科技](https://mytracmo.com/)官方支持。

### 本計畫包含下列主要子計畫

| Folder     | Description                                                  |
|------------|--------------------------------------------------------------|
| [esp32](https://github.com/tracmo/open-tls-iot-client/tree/main/esp32)    | 以 ESP32 做為範例，可被控制的 IoT 裝置原始程式碼                  |
| [ios](https://github.com/tracmo/open-tls-iot-client/tree/main/ios)        | iOS app TLS IoT Tool 原始程式碼                               |
| [test_tools](https://github.com/tracmo/open-tls-iot-client/tree/main/test_tools) | 可模擬 IoT 裝置的測試工具原始程式碼                       |
| [ifttt_webhook](https://github.com/tracmo/open-tls-iot-client/tree/main/ifttt_webhook) | 可整合 IFTTT 用於 AWS IoT 的 Lambda 函數原始程式碼 |

### More Information

各子計畫皆有各自的 README, 請參考各自的頁面。版權與計畫貢獻者名單請參考計畫主頁。

[The project page (in English)](https://github.com/tracmo/open-tls-iot-client)

[Back to Open TLS IoT Wiki (in English)](https://github.com/tracmo/open-tls-iot-client/wiki)

### Example

When I tried to build a smartphone-based garage door control. I could not find a good alternative that can meet all I need, especially the security features. Most apps that support makers are Restful-based control. It is easy to use but lack of security. All I want is an end-to-end secured and easy-to-use app, so I decided to initiate a new one.

This is the app screen.

<img src="https://raw.githubusercontent.com/wiki/tracmo/open-tls-iot-client/images/app/app-main-screen-original.png" width="40%" alt="The app main screen"/>

The remote control box built with an ESP32-PICO-MINI-02 kit.

<img src="https://raw.githubusercontent.com/wiki/tracmo/open-tls-iot-client/images/demos/final_box.png" width="60%" alt="The remote control box"/>

This is the video to demonstrate how it works.

[![final testing](https://img.youtube.com/vi/s7u8p_ucmuI/0.jpg)](https://youtu.be/s7u8p_ucmuI "final testing")

For more information, please check [the full demo videos](https://github.com/tracmo/open-tls-iot-client/wiki/Demo).

#### 使用說明與技術資料

- [[App User Instructions]]
- [[How to create the AWS IoT device certificate?]]
- [[Where is AES key used and how to prevent a middle-man attack?]]
- [[Adding mobile notifications]]
- [[Demo]]

***

#### [[隱私政策|Privacy Policy]]
