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





