### Scenario
今まで個人に集まっていた問い合わせメールを代表メールにして、受信したらkintoneアプリ（問い合わせアプリ）に登録する。※問い合わせアプリの作り方は[こちら](https://github.com/ushiront/kintoneCRM/wiki/kintone-Inquiry)
<img width="600" src="https://user-images.githubusercontent.com/10201686/28452257-ad224e12-6da6-11e7-872b-2f849778b2dd.png">

## Zapier
### [What's Zapier](https://zapier.com/help/what-is-zapier/)
* 750 connect apps [Zapier Books](https://zapier.com/zapbook/)
* [3 Plans](https://zapier.com/pricing/)
* Trigger - Action

### Make a ZAP
[Zapier Explore](https://zapier.com/app/explore) に移動し、Appを追加  
<img width="600" src="https://user-images.githubusercontent.com/10201686/28452328-1681c9fa-6da7-11e7-99c4-34feaf419089.png">

## Gmail
### Choose a Trigger App
Input "Gmail"  
<img width="600" src="https://user-images.githubusercontent.com/10201686/28473852-36217eb4-6dfb-11e7-9bdd-4fb662416c62.png">

### Select Gmail Trigger
**New Email** 
* Triggers when you receive a new email.

### Select Gmail Account
* Connect an Account
* Google Sign in
* Test  
<img width="400" src="https://user-images.githubusercontent.com/10201686/28474228-a4b22bc0-6dfc-11e7-920d-50d8b343fe1e.png">

### Test Gmail
"Test Successful!" > Continue

## Kintone
### Choose an Action App
Input "kintone" or "Kintone"

### Select Kintone Action
**Create Record**  
Creates a new record.

### Select Kintone Account
* Connect an Account
* Allow Zapier to access your Kintone Account?  
<img width="400" src="https://user-images.githubusercontent.com/10201686/28474683-648bba32-6dfe-11e7-9e3a-9543a0cd5f5d.png">

### Get a setting information
"問い合わせアプリ"のSettingsを開いて、"API Token" に移動。  
<img width="600" src="https://user-images.githubusercontent.com/10201686/28474829-e238f076-6dfe-11e7-9996-26b6dbc59e3c.png">

1. "Generate" をクリックして、API Tokenを発行  
2. kintoneアプリのレコードを登録するので、"Add record" にチェックを入れる
3. "Allow Zapier to access your Kintone Account?" のDomain, Sub Domain, Application ID, API Tokenに設定する
4. 設定後には、"Yes, Continue"をクリックする
<img width="800" src="https://user-images.githubusercontent.com/10201686/28475365-a7fbfd98-6e00-11e7-8328-5cc72bc0f002.png">

### Select Kintone Account
Test > Success! > Save + Continue

### Set up Kintone Record
<img width="500" src="https://user-images.githubusercontent.com/10201686/28475941-0f7c207c-6e03-11e7-865a-d0c150e82e12.png">

| kintone field   | Gmail           |
| --------------- | --------------- |
| Email           | From Email      |
| Title           | Subject         |
| Body            | Body Plain      |

### Test Kintone
"Test Successful!" > Finish

### Awesome! Your Zap is working.
ZAP name を入れて、OFF → ON に切り替える。  
<img width="400" src="https://user-images.githubusercontent.com/10201686/28476242-20467b5e-6e04-11e7-93df-3af30abc2ea9.png">

### Let's try
スマートフォンなどから、Zapierで設定したGmailに何か送ってみましょう。  
<img width="700" src="https://user-images.githubusercontent.com/10201686/28476418-cf46762c-6e04-11e7-95a1-73ab0d2ef37e.png">



