# TLS IoT Tool App 使用手冊

這個 app 透過 X.509 憑證金鑰組來跟 MQTT broker 進行通訊，是各類 MQTT 通訊中安全等級最高的方法。App 同時也支援 Face ID/Touch ID 做為手機端的安全控管。如果 MQTT 端的資料都設定完成，app 本身的使用應該是非常的直覺與簡單。

### 這個計畫到底怎麼開始的

最初的源頭，只是想要找一個方法可以讓手機控制車庫大門，這樣就不用多帶一個遙控器。然而因為控制的是大門，對於安全的要求就必需非常高，然而找遍了各種通用型的 app 沒有一個可以符合簡單好用但是超級安全，幾乎所有的 IoT app 都採用 Restful 的控制方法，MQTT 有只有使用 username/password 的版本，遍尋不到後，決定乾脆自己重新啟動一個專案，除了自己能用，也希望可以造福到創客社群。

App 主畫面.

<img src="https://raw.githubusercontent.com/wiki/tracmo/open-tls-iot-client/images/app_zh/app-main-screen-original.png" width="40%" alt="The app main screen"/>

物聯網控制器是用 ESP32-PICO-MINI-02 kit 所搭建出來的。

<img src="https://raw.githubusercontent.com/wiki/tracmo/open-tls-iot-client/images/demos/final_box.png" width="60%" alt="The remote control box"/>

完成後的使用示範影片。

[![final testing](https://img.youtube.com/vi/s7u8p_ucmuI/0.jpg)](https://youtu.be/s7u8p_ucmuI "final testing")

更多的資料在本[開源計畫專頁](https://github.com/tracmo/open-tls-iot-client)中。

***

## The Main Screen

<img src="images/app_zh/app-main-screen.png" width="40%" alt="The main screen"/>

This app supports maximum 4 buttons. Each button can be defined with its own MQTT message and the topic for the message to be sent to. The main screen is the first screen to open when the app is opened. If Face ID/Touch ID is enabled, the main screen will be opened after the Face ID/Touch ID authentication is passed. With the 4 buttons, you can send 4 different MQTT messages to the same broker. To configure the buttons and their message/topic, go to button editing. To setup the broker, go to the system settings.

***

## Setting Buttons

<img src="images/app_zh/app-button-settings.png" width="40%" alt="The button settings"/>

In the button setting mode, you can choose the button you want to edit.

## Editing A Button

<img src="images/app_zh/app-button-editing.png" width="40%" alt="The button Editing"/>

### Title

The title to use displayed in the main screen for this button.

### MQTT Topic

Topic to send the message to when this button is triggered.
For example,

```text
mycontrol/ctrl
```

The topic requires the permission from the policy attached to the certificate used in the clients, including this app and the ESP32 client.

### Message

The message to be sent to the MQTT broker. The message can be anything. The sample message is for the ESP32 client. JSON is an easier choice for the control message.

```JSON
{
    "otp-auth":"%T",
    "command":1,
    "sender":"samson"
}
```

**%T** is a meta keyword. When the message is about to be sent out, '%T' will be replaced with the encrypted OTP message. Please refer to [[Where is AES key used and how to prevent a middle-man attack?]].
"command" is different for each button. In this example, 1 is open, 2 is stop, 3 is close, 4 is auto. "sender" will be used by the AWS IoT rule engine for a log, so you can find who did what from the log.

### Trashcan Icon

You can reset the settings of this button by clicking the trashcan icon.

***

## NFC 標籤觸發 (NFC Tag Triggers)

此 app 支援透過 NFC 標籤觸發動作，只需將手機靠近 NFC 標籤即可執行 MQTT 命令。由於 NFC 標籤本身作為實體驗證因素，此功能可繞過生物識別驗證 (Face ID/Touch ID)。

<img src="images/app_zh/nfc_trigger.png" width="40%" alt="The NFC trigger configuration"/>

### 系統需求

- **iOS 版本**：iOS 14.0 或更高版本，需具備 NFC 功能的 iPhone（iPhone 7 或更新機型）
- **NFC 標籤**：必須使用具有足夠儲存容量的標籤。最低需求為 **NTAG215** (504 bytes) 或更大容量（如 NTAG216 具有 888 bytes）。較小的標籤如 NTAG213 (144 bytes) 無法儲存簽名的 URL。

> **注意：** 在不支援 NFC 的裝置上，NFC 設定選項會自動隱藏。

### NFC 觸發運作方式

1. 每個動作按鈕最多可設定 3 個 NFC 密鑰
2. 當您寫入 NFC 標籤時，app 會產生一個包含以下內容的簽名 URL：
   - 動作索引（要觸發哪個按鈕）
   - 時間戳記（標籤寫入時間）
   - HMAC-SHA256 簽名（證明標籤由此 app 寫入的加密證明）
   - 注意：密鑰不會寫入標籤（安全地儲存在手機的 Keychain 中）
3. 當您觸碰 NFC 標籤時，iOS 會開啟 app 並傳入簽名的 URL
4. App 驗證簽名後顯示 **3 秒確認對話框**
5. 您可以在倒數期間點選「取消」來取消動作
6. 倒數結束後，MQTT 動作會自動執行
7. 雙重震動回饋確認執行成功

### 安全機制

- **HMAC-SHA256 簽名**：每個標籤都使用唯一的 32 byte 密鑰進行加密簽名。只有您的 app 寫入的標籤才會生效。
- **按鈕專屬密鑰**：每個按鈕最多可有 3 個不同的密鑰，允許同一動作使用多個 NFC 標籤。
- **無到期時間**：標籤永久有效。簽名（而非時間戳記）提供安全保障。
- **撤銷機制**：從 app 移除密鑰會使所有使用該密鑰寫入的 NFC 標籤失效。

### 設定 NFC 標籤

在按鈕編輯畫面中，您會看到「NFC Tag Trigger」區塊：

1. **Write New Tag（寫入新標籤）**：建立新的 NFC 密鑰並寫入標籤
   - 可選擇輸入標籤（如「廚房」、「臥室」）以識別標籤
   - 將 NTAG215 或更大容量的標籤靠近手機
   - 標籤將會設定簽名的 URL

2. **Import via QR Code（透過 QR Code 匯入）**：使用 QR Code 掃描從其他手機匯入 NFC 密鑰
   - 適合在信任的裝置間分享 NFC 存取權限
   - 兩支手機都可以使用相同的密鑰寫入各自的 NFC 標籤
   - 需要相機權限以掃描 QR Code

3. **Manage Secrets（管理密鑰）**：檢視和移除已設定的 NFC 密鑰
   - 每個密鑰顯示其標籤和建立日期
   - 移除密鑰會使所有使用該密鑰的標籤失效

### 跨手機分享

NFC 密鑰可以透過 QR Code 在信任的裝置間分享：

**分享密鑰：**
1. 手機 A 開啟動作的編輯畫面
2. 點選任何已設定 NFC 密鑰旁的 QR Code 圖示
3. 全螢幕顯示 QR Code 及安全警告
4. 手機 B 掃描此 QR Code

**匯入密鑰：**
1. 手機 B 開啟相同動作的編輯畫面
2. 點選「Import via QR Code」按鈕
3. 掃描手機 A 顯示的 QR Code
4. 輸入匯入密鑰的標籤
5. 兩支手機現在都可以使用共享的密鑰寫入各自的 NFC 標籤

**安全注意事項：**
- QR Code 包含密鑰 - 僅與您自己的信任裝置分享
- 顯示 QR Code 時會出現警告訊息
- 每支手機應該寫入自己的 NFC 標籤（標籤是裝置專屬的）
- 一支手機的實體 NFC 標籤無法在另一支手機上使用（標籤僅包含簽名，不含密鑰）
- 在一支手機上撤銷密鑰不會影響已匯入該密鑰的其他手機

<img src="images/demos/nfc_tags.jpg" width="40%" alt="The NFC tags on car"/>

### 回饋

- **雙重震動**：NFC 動作執行成功（與一般按鈕按壓不同）
- **單次錯誤震動**：動作失敗（如 MQTT 連線問題）

### 技術細節

供開發者和進階使用者參考的技術規格：

- **NFC URL 格式**：`smp://action?idx={index}&ts={timestamp}&sig={hmac}`
  - `idx`：動作按鈕索引 (0-3)
  - `ts`：標籤寫入時的 Unix 時間戳記（用於簽名計算，不會驗證是否過期）
  - `sig`：HMAC-SHA256 簽名（小寫十六進位）
  - 注意：基於安全考量，密鑰不會儲存在 NFC 標籤中
- **QR Code URL 格式**：`smpshare://secret?idx={index}&key={secret}&label={label}`
  - 用於透過 QR Code 在信任裝置間分享密鑰
  - `idx`：動作按鈕索引 (0-3)
  - `key`：32 byte 密鑰（小寫十六進位）
  - `label`：可讀的密鑰標籤
- **密鑰大小**：32 bytes (256 bits)，以 64 字元十六進位字串儲存
- **簽名演算法**：對 `idx={index}&ts={timestamp}` 進行 HMAC-SHA256
- **儲存位置**：NFC 密鑰與其他 app 設定一起儲存於 iOS Keychain
- **確認機制**：3 秒倒數對話框，可在執行前取消動作

***

## System Settings

System setting is the place to configure the MQTT broker information and some app features. Currently, this app supports single MQTT broker only. If you are interested in making it support multiple brokers, please contact us.

<img src="images/app_zh/app-system-settings-1.png" width="40%" alt="The system settings"/>

### MQTT Endpoint

The MQTT Endpoint is from the setting of your AWS IoT account. (If you are using non-AWS, this is the address of your broker.) The TCP port number is 8883. The current app cannot use another port number, so please set your broker on 8883 only.

<img src="images/aws/endpoint.png" width="90%" alt="The MQTT endpoint"/>

For AWS IoT, it something like

```text
axxxxxxxxxxxxx-ats.iot.xx-xxxx-x.amazonaws.com
```

### Client ID

Client ID is for the broker to identify the MQTT client. It can be any string value. The most important rule is each client requires a unique client ID. If you are going to use multiple phones with this app and/or multiple ESP32 clients to communicate with the same MQTT broker, make sure each client has its own client ID. Just like the message topics, the client ID also requires the permissions from the policy attached to the certificate you are using with this app.

A client ID can be something like this, but you can invent your own:

```text
Client-c65b5995-cac7-4f73-846e-ccf40c357729
```

(The above is actually an 128-bit UUID.)

### Certificate

This is the X.509 certificate downloaded from AWS IoT. There is a security policy attached to this certificate. The policy shall grant the permissions to the client ID and the topics of the messages you are going to use.

Please refer to [[How to create the AWS IoT device certificate?]] for more information.

The certificate looks like this:
(Do not use my sample, you need to prepare your own certificate.)

```text
-----BEGIN CERTIFICATE-----
MIIDWjCCAkKgAwIBAgIVAOA/9ypgBEuGEcvjrewIM3+1wr2IMA0GCSqGSIb3DQEB

...partially deleted so you don't use mine....

OmN/Z6B7YWJ2jKKiFS9X/Ov3bOz8CdNbbePpZjfY8LlXKCqC8aQhQOEdqQbxfViG
tm+9GVYCs+FSbYlAHW24wgcnPXe3H05tL93rm7vjVaZfCJlhNbDkgrl6ZuSOtcl9
4mZXi+jlUzRh0LvSqAXml4iTuSKOqOz7dHYsAv2iPXmlEjU6D9A5ynEgpq5xiQ==
-----END CERTIFICATE-----
```

### Private Key

The private key comes with the certificate you created. It is also downloaded from AWS IoT.

The private key looks like this:
(Again, do not use mine!)

```text
-----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAp7W+S4i/MFLqn6phLPD1OHDC5t4VB1BTqXspEJ4Lq2uPB5zA

...partially deleted so you don't use mine....

DYCjAoGAHZ2UDk3DLBmjjPdJJpv9aDqZxfIpyi15f4XQdj7/VfJjaaNtPgf8rdm5
nQBFaj02zm/C/39vluXC4bIbtO6TEFGo8lktXRVItwg+L53ezMmZKDsyhTdNelNc
/QmClNpjxg2rbrf99rskL+k4PURQofAoqMN2o7Fs9Xcb8ed8VcA=
-----END RSA PRIVATE KEY-----
```

<img src="images/app_zh/app-system-settings-2.png" width="40%" alt="certificate and private key"/>

You can have different X.509 certificate-key pairs for each client, so you can activate them or deactivate them separately. However, all the certificates require the same policy attachment to have the permissions.

### ROOT CA

The ROOT CA certificate is used to certify that your client is talking to the trusted broker, so you will not be hijacked by a fake service. You can leave it blank if you don't want to do a Root CA authentication against the broker you are talking to. Since our example is talking to AWS IoT, we will use the AWS Root CA1. Here is the information:

[AWS Server Authentication](https://docs.aws.amazon.com/iot/latest/developerguide/server-authentication.html)

This is AWS Root CA1:
(Ok, this one you can use mine, which is a public information from AWS.)

```text
-----BEGIN CERTIFICATE-----
MIIDQTCCAimgAwIBAgITBmyfz5m/jAo54vB4ikPmljZbyjANBgkqhkiG9w0BAQsF
ADA5MQswCQYDVQQGEwJVUzEPMA0GA1UEChMGQW1hem9uMRkwFwYDVQQDExBBbWF6
b24gUm9vdCBDQSAxMB4XDTE1MDUyNjAwMDAwMFoXDTM4MDExNzAwMDAwMFowOTEL
MAkGA1UEBhMCVVMxDzANBgNVBAoTBkFtYXpvbjEZMBcGA1UEAxMQQW1hem9uIFJv
b3QgQ0EgMTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALJ4gHHKeNXj
ca9HgFB0fW7Y14h29Jlo91ghYPl0hAEvrAIthtOgQ3pOsqTQNroBvo3bSMgHFzZM
9O6II8c+6zf1tRn4SWiw3te5djgdYZ6k/oI2peVKVuRF4fn9tBb6dNqcmzU5L/qw
IFAGbHrQgLKm+a/sRxmPUDgH3KKHOVj4utWp+UhnMJbulHheb4mjUcAwhmahRWa6
VOujw5H5SNz/0egwLX0tdHA114gk957EWW67c4cX8jJGKLhD+rcdqsq08p8kDi1L
93FcXmn/6pUCyziKrlA4b9v7LWIbxcceVOF34GfID5yHI9Y/QCB/IIDEgEw+OyQm
jgSubJrIqg0CAwEAAaNCMEAwDwYDVR0TAQH/BAUwAwEB/zAOBgNVHQ8BAf8EBAMC
AYYwHQYDVR0OBBYEFIQYzIU07LwMlJQuCFmcx7IQTgoIMA0GCSqGSIb3DQEBCwUA
A4IBAQCY8jdaQZChGsV2USggNiMOruYou6r4lK5IpDB/G/wkjUu0yKGX9rbxenDI
U5PMCCjjmCXPI6T53iHTfIUJrU6adTrCC2qJeHZERxhlbI1Bjjt/msv0tadQ1wUs
N+gDS63pYaACbvXy8MWy7Vu33PqUXHeeE6V/Uq2V8viTO96LXFvKWlJbYK8U90vv
o/ufQJVtMVT8QtPHRh8jrdkPSHCa2XV4cdFyQzR1bldZwgJcJmApzyMZFo6IQ6XU
5MsI+yMRQ+hDKXJioaldXgjUkK642M4UwtBV8ob2xJNDd2ZhwLnoQdeXeGADbkpy
rqXRfboQnoZsG4q5WTP468SQvvG5
-----END CERTIFICATE-----
```

### Timestamp Key

<img src="images/app_zh/app-system-settings-3.png" width="40%" alt="AES key of the timestamp"/>

If you are using %T meta word in the message configured in the button settings, this is the AES key to encrypt the timestamp. The encrypted timestamp is for the ESP32 client to verify to avoid the middle-man attach. Please refer to [[Where is AES key used and how to prevent a middle-man attack?]] for more information.

The AES key is the 128-bit long AES-128 key in hex format (32 hexadecimal characters). It looks like this:
(Definitely don't use mine.)

```text
23557A788EDFA8AA88328CC7D87DDB11
```

***

### APP Features

<img src="images/app_zh/app-system-settings-feature.png" width="40%" alt="The app features"/>

#### Touch ID/Face ID

You can enable the touch ID or Face ID features. Once it is enabled, you need to pass the Touch ID/Face ID authentication before you can reach the main screen of the app. Please be aware, unlike the other app, there is no backup method to bypass Touch ID/Face ID if it is enabled and you are unable to pass the authentication.

<img src="images/app_zh/app-faceid.png" width="40%" alt="faceid"/>

#### Hide Unused Buttons

You may not have used all 4 buttons on the main screen. If you enable this feature, the main screen will not show the button(s), which has an empty configuration.

***

### What if Face ID/Touch ID authentication fails?

The current implementation does not have the app-side PIN to be the alternative unlocking method. Phone master PIN easily gets peeked since it is frequently used. To make a better security with this app, once Face ID/Touch ID fails, there is no alternative way to unlock it.

***

## More information

For more information, please check [the wiki page of this project](https://github.com/tracmo/open-tls-iot-client/wiki).
