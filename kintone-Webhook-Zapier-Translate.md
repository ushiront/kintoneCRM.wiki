## kintone Webhookを使って問い合わせ内容を翻訳しよう
### Scenario
kintoneの"問い合わせアプリ"にある内容を翻訳して上司にメール送信する。上司は日本語がわからず、日本のお客様の生の声をすぐに知りたいという想定です。
※こちらの体験でできたアプリを使います

<img width="800" src="https://user-images.githubusercontent.com/10201686/28486006-b1846bac-6e32-11e7-9bb1-df65bc112b9e.png">

※Zapierについては、[こちら](https://github.com/ushiront/kintoneCRM/wiki/from-mail-to-kintone-by-zapier#zapier)を参照ください。

### Make a ZAP
[Zapier Explore](https://zapier.com/app/explore) に移動し、Appを追加  
<img width="600" src="https://user-images.githubusercontent.com/10201686/28452328-1681c9fa-6da7-11e7-99c4-34feaf419089.png">

## Webhook
### Choose a Trigger App
Input "Webhook"

### Select Webhooks by Zapier Trigger
**Catch Hook**  
Wait for a new POST, PUT, or GET to a Zapier URL.

### Set up Webhooks by Zapier Hook
Input this JSON String to "Pick off a Child Key".

```json
{  
    "$schema": "http://json-schema.org/draft-04/schema#",
    "type": "object",
    "properties": {
    "record": {
      "type": "object",
      "properties": {
        "Body": {
          "type": "object",
          "properties": {
            "value": {
              "type":"string”
            }
          }
        }
      }
    }
  }
}
```

### Connect Webhooks by Zapier
Copy to Clipboard

<img width="600" src="https://user-images.githubusercontent.com/10201686/28486212-e2cff030-6e34-11e7-9676-c5f8cb70fab2.png">

### 問い合わせアプリの"Webhook"
"問い合わせアプリ"の設定 > Webhooks を選択

### New Webhook
"Webhook Endpoint" にコピーしたURLを貼り付ける。 ※「https://」が重複するのでこの部分を削除
<img width="600" src="https://user-images.githubusercontent.com/10201686/28486481-ff119e22-6e36-11e7-99f6-d183849c0ff6.png">

### Settings
Update App をクリックして、設定を反映する。

### Edit & Save
レコード編集画面で保存する。  
<img width="500" src="https://user-images.githubusercontent.com/10201686/28486551-ae05949c-6e37-11e7-893c-3a2f86c72ac3.png">

### Test Webhooks by Zapier
"Test Successful!"ならOK  

<img width="600" src="https://user-images.githubusercontent.com/10201686/28486578-12becbb0-6e38-11e7-96a9-e1ae9c6ea009.png">

## Translate
### Choose an Action App
Input "Translate"

### Select Translate by Zapier Trigger
**Translate Text**  
Translates text you provide into another language. Text is capped at 1000 characters.

### Set up Translate by Zapier Text

| Translate field | Value           |
| --------------- | --------------- |
| Source Language | Japanese        |
| Text            | Record Body Value |
| Target Language | English         |

### Test Translate by Zapier
"Test Successful!"ならOK  

## Gmail
### Choose an Action App
Input "Gmail"

### Select Gmail Action
**Send Email**  
Create and send a new email message.

### Select Gmail Account
Gmailアカウントがある場合には選択し、ない場合には作成する。

### Set up Gmail Email
<img width="600" src="https://user-images.githubusercontent.com/10201686/28486758-b256de40-6e3a-11e7-88db-879018394c3d.png">

### Test Gmail
"Test Successful!"ならOK  

### Awesome! Your Zap is working.
ZAP name を入れて、OFF → ON に切り替える。  

<img width="600" src="https://user-images.githubusercontent.com/10201686/28486789-0eb481e2-6e3b-11e7-8c7d-70d844bc3556.png">

## Try

<img width="800" src="https://user-images.githubusercontent.com/10201686/28486006-b1846bac-6e32-11e7-9bb1-df65bc112b9e.png">









