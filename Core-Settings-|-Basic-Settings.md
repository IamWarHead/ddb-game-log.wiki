### The Core Settings panel

![Core setup](http://ddbgamelog.datapoint.hu/images/tutorial/core_config_empty_basic.png?1)

---

### Basic settings step by step

#### 1. Setting up Cobalt Cookie

You have to enter D&D Beyond Cobalt Cookie value into this field. The module will use this data to connect to the API endpoints of D&D Beyond.

**[ ! ]** It is very important to mention that **DO NOT SHARE this data with anyone**, because you will give him/her access to your purchased content on D&D Beyond.

#### How to get your D&D Beyond Cobalt Cookie?
> - **Method #1: With DDB Data Grabber**
>    - This field will be filled automatically if you are using the <a href="https://github.com/IamWarHead/ddb-data-grabber" target="_blank">DDB Data Grabber Chrome Extension</a>. You have to paste the generated JSON string from your clipboard into its dedicated input field (see the image above (Enter DDB Data Grabber string here...)).
> - **Method #2: Getting it manually**
>    - If you would like to get your Cobalt Cookie manually please follow the instructions here: <a href="https://cdn.discordapp.com/attachments/761196994898165781/781176499155238942/manually-find-cookie.png" target="_blank">How to get D&D Beyond Cobalt Cookie manually</a>

&nbsp;

#### 2. Setting up your User ID

You have to enter your D&D Beyond User Id (You must be the game master of the campaign) into this input. We need this to be able to pull roll events from D&D Beyond.

#### How to get your D&D Beyond User ID?

> - **Method #1: With DDB Data Grabber**
>    - This field will be filled automatically if you are using the <a href="https://github.com/IamWarHead/ddb-data-grabber" target="_blank">DDB Data Grabber Chrome Extension</a>. You have to paste the generated JSON string from your clipboard into its dedicated input field (see on the image above (Enter DDB Data Grabber string here...)).
> - **Method #2: Getting it manually**
>    - If you would like to get your D&D Beyond user id manually, you can do it on dndbeyond.com with sending the following code into the browser's debug console: `console.log(Cobalt.User.ID);`

&nbsp;

#### 3. Setting up your Campaign ID

You have to enter your D&D Beyond Campaign ID or its URL into this field. We need this to know which campaign do we have to pull the rolls from.

#### How to get your Campaign ID?
> 1. Go to <a href="https://www.dndbeyond.com/my-campaigns" target="_blank">https://www.dndbeyond.com/my-campaigns</a> and select the campaign you would like to get the rolls from.
> 2. Copy the URL of the campaign (eg.: `https://www.dndbeyond.com/campaigns/1823178`) into this field in the settings. It will automatically extract your campaign id (which is the number in the last part of the url: `1823178`)

&nbsp;

---


**[ ! ] Attention:**

**This functionality below is working only if you install the <a href="https://github.com/IamWarHead/ddb-data-grabber" target="_blank">DDB Data Grabber Chrome Extension</a>.** 

---

### What is the `DDB Data Grabber` input field?

If you have downloaded and you are using the DDB Data Grabber Chrome Extension you have to paste the generated JSON string from your clipboard into this dedicated input field. If you succeed, the value of the Cobalt Cookie and User ID input fields will be automatically filled.

### How to grab data with `DDB Data Grabber`?

1. You have to go to www.dndbeyond.com
2. Click on the icon of the extension next to your browser's url bar
3. Paste the generated JSON string into the dedicated input field in Foundry VTT

### Demo: Grabbing the data

![DDB Data Grabber](https://github.com/IamWarHead/ddb-data-grabber/blob/master/docs/grabdata.gif)

&nbsp; 

### Demo: Pasting the generated JSON string into the dedicated field

![DDB Data Grabber Paste](https://github.com/IamWarHead/ddb-data-grabber/raw/master/docs/pasteData_gamelog.gif)