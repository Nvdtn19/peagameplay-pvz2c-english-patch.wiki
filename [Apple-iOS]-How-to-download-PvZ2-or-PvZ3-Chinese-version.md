# Important Notes
- **Do not try to switch your main account's region to China mainland or create a new China Apple ID:** Both now strictly require a `+86` Chinese phone number. Choose the method below that matches your Apple Account status.
- **Keep your main Apple ID in iCloud:** If you already have a secondary China-region Apple Account, only sign into it under **Media & Purchases** (App Store)—leave your main Apple ID signed into iCloud.
- **Downloaded apps remain functional (App Store method):** You can switch the App Store account back to your primary account at any time after downloading.

# Downloading

<details>
<summary><h2>Option 1: Your App Store region or secondary account is currently set to China mainland</h2></summary>

If you already have an Apple Account set to **China mainland**, sign into it through the App Store and download the game as normal.

1. Open **Settings** on your iPhone and tap your **User Profile** at the top.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/98d13a44-af95-4fcf-9e47-a816e88a915f" />

2. Tap **Media & Purchases**, then tap **Sign Out** in the popup.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/fbcc1d29-324c-4698-8868-b6ab1d52b0b1" />

3. While still in **Settings** > **[Your Name]**, tap **Media & Purchases** again.
4. When the popup asks to continue with your primary account, tap **Not [Your Name]?**.
5. Sign in with your China-region Apple Account.
6. Open the App Store and download the game:
   - **PvZ2 Chinese version:** https://apps.apple.com/cn/app/植物大战僵尸2/id639516529?l=en
   - **PvZ3 Chinese version:** https://apps.apple.com/cn/app/植物大战僵尸3/id6742597160?l=en
7. Once downloaded, you can switch **Media & Purchases** back to your primary account in **Settings**.

</details>

<details>
<summary><h2>Option 2: Your App Store region was previously switched to China mainland</h2></summary>

If your Apple Account previously switched to the China region and acquired **植物大战僵尸2** (even if your account is now on another region or if the Purchased tab on normal App Store does not show it), you can re-download it from your purchase history using **iPadn Lite** without switching your region back. Requires **iOS / iPadOS 16 or newer**.

### Step 1: Sideload iPadn Lite
1. Download **`iPadn-2.3.5-lite-unsigned.ipa`** from the official GitHub Releases page: https://github.com/mengangs/ipadn/releases/latest
2. Sign and install the unsigned IPA onto your device with your preferred signing tool, either with [AltStore](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows), [iLoader](https://iloader.app)/[iLoaderX](https://github.com/iamgasgass/iLoaderX), [BariStore](https://github.com/barismd/BariStore), LiveContainer, your own certificate, etc.
   - *If running inside LiveContainer:* Long-press iPadn in LiveContainer and enable **Fix File Picker** so importing/exporting and one-click install work properly.

### Step 2: Log In to iPadn
1. Open **iPadn** and go to the **Account** tab (`账号`).
2. Sign in with the Apple Account that previously switched to the China region.
3. If two-factor authentication is prompted, enter the 6-digit code sent to a trusted Apple device signed into the same account (**not** SMS). If no popup appears on that device, go to **Settings > [Your Name] > Sign-In & Security > Get Verification Code** to retrieve it manually.

### Step 3: Download 植物大战僵尸2 or 植物大战僵尸3 from Purchased
1. Go to the **Purchased** tab (`已购`).
   - Wait for your purchase history to finish syncing (the first full sync scans across previous years; you can also trigger a manual full sync from the top-right menu if needed).
2. Find **植物大战僵尸** and tap to download.
<img width="300" alt="image" src="https://github.com/user-attachments/assets/49161cf0-596d-4eb9-baac-2316023ee4b0" />

3. Monitor download progress in the **Downloads** tab (`下载`).
4. Once the download completes, tap **Install** on the download card in the **Downloads** tab.

</details>

<details>
<summary><h2>Option 3: Your App Store region never switched to China mainland</h2></summary>

Because creating a new China Apple Account or switching an existing account's region to China mainland now strictly requires a `+86` Chinese phone number, use a decrypted IPA and sideload it directly:

1. Download the decrypted IPA from either site below:
   - **Decrypt.day:** [PvZ2 Chinese](https://decrypt.day/app/id639516529), [PvZ3 Chinese](https://decrypt.day/app/id6742597160)
   - **ARMConverter:** [PvZ2 Chinese](https://armconverter.com/store/cn/app/-2-/id639516529?bundleId=com.popcap.ios.chs.PVZ2), [PvZ3 Chinese](https://armconverter.com/store/cn/app/-3/id6742597160?bundleId=com.plantsvszombies3.mengxing)
2. Sideload the downloaded `.ipa` file onto your iPhone or iPad using your preferred signing/sideloading tool, either with [AltStore](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows), [iLoader](https://iloader.app)/[iLoaderX](https://github.com/iamgasgass/iLoaderX), [BariStore](https://github.com/barismd/BariStore), LiveContainer, your own certificate, etc.
   - **Note:** If installing the game inside LiveContainer, you will not have progress syncing via WeChat (see `Account binding and transferring to a new device` section below).

</details>

Once the game is installed, follow the setup guides below:

# Chinese ID Verification
<details>
<summary><h2>PvZ2 Chinese version</h2></summary>

<h3>Part 1: Setting Up Text Replacements</h3>
Given the game won't allow you to paste the Chinese ID directly, you will need to set up the Text Replacements feature so don't have to manually type complex Chinese characters or long ID numbers later.

- Open your devive Settings app.
- Pull down to reveal the search bar and type "Text Replacement", or go to General > Keyboard > Text Replacement.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b7780511-a50e-44b7-95a5-36bff799304f" />

- Tap the + (Plus) icon in the top right corner, to add a new shortcut.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/ef5608a5-565c-4def-a1c8-b00fe4395ae6" />

- Create Name Shortcut:
  - Phrase: Copy and paste this Chinese name: 王天祺
  - Shortcut: Type cnid
  - Tap Save.
- Create ID Shortcut:
  - Tap the + icon again.
  - Phrase: Copy and paste this ID number: 339005199809123329
  - Shortcut: Type cnidd
  - Tap Save.

Alternatives, you can get another Chinese ID from these documentation:
* [ID list 1](https://web.archive.org/web/20261015030939/https://cdn.discordapp.com/attachments/1049001144074125354/1560123515791736904/ID_list_1.txt?ex=6ad191bf&is=6ad0403f&hm=b361d4b373fe81e35e06a26c148523c9df335dd243807ee59ff1c8d02f3ac9f2&) ([alternative link](https://drive.google.com/file/d/1ArG0A4WSkvlYAtXUraypbuEKQEfAEJUD/view?usp=drivesdk))
* [ID list 2](https://web.archive.org/web/20261015031117/https://cdn.discordapp.com/attachments/1049001144074125354/1560123352646164500/ID_list_2.xlsx?ex=6ad19198&is=6ad04018&hm=e2e61be6900d868fbbffa2b565a0ce706b7de000cfe9aa1991d2c59336b70279&) ([alternative link](https://docs.google.com/spreadsheets/d/18Fhzg19RgUuN1JhkTWHLZvXqjQdnG1F9))
* [ID list 3](https://web.archive.org/web/20261015030709/https://cdn.discordapp.com/attachments/1049001144074125354/1560126595727888474/ID_list_3.xlsx?ex=6ad1949e&is=6ad0431e&hm=1384b755b4070893ffc3569370a0b5d7ce6e8d912d705f391116c1a6de7fe581&) ([alternative link](https://docs.google.com/spreadsheets/d/1kFuZp3Qgz9dyW1eMFc2asE0uqkq9XGm6))

<img width="300" alt="image" src="https://github.com/user-attachments/assets/79845379-5da4-4bdb-bb6b-3c5b53ea9f8f" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/242597cb-e5e3-4ce3-b1f8-3c5f0fa6748a" />

<h3>Part 2: Verification</h3>
Now launch the game and follow these steps to bind your account and verify the identity. You might also want to sync your progress first before playing (see `Account binding and transferring to a new device` below).

Step 1: Tap the large purple button 开始游戏 (Start Game) in the center of the screen.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/b27ddd77-ae84-41d8-b6d4-4440cb7fdcfc" />

Step 2: Real-Name Verification

A green pop-up titled 实名认证 will appear. This is required to play. Use the shortcuts you created in Part 1:
- Name Field (姓名): Tap the box, type cnid on your keyboard, and press Space. It will automatically change to 王天祺.
- ID Field (身份证号): Tap the box, type cnidd, and press Space. It will automatically fill in the long ID number.
- Submit: Tap the green button 认证 (Verify) to finish.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6cb8361a-ff32-4d15-bcf5-342cc615d847" />

You should now be able to enter the game!
</details>

<details>
<summary><h2>PvZ3 Chinese version</h2></summary>

Step 1: On the main title screen, tap the large green button 登录 (Login/Start).

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0f5c2084-75cf-41a0-acec-09c9761e1be2" />

Step 2: On the login screen showing the "Mobile Login" pop-up:
- Check the Box: Tap the small checkbox next to the agreement text (Terms of Service/Privacy Policy) at the bottom.
- Select Apple Login: Tap the Apple icon labeled "apple" to sign in with your Apple ID.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/022213d5-f6e4-4182-b640-5777a53122a6" />

Step 3: A "Game Health Warning" pop-up will appear stating that real-name verification is required. Tap the orange button 前往认证 (Go to Verify).

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c7856261-79eb-4945-a33e-e7e2d8791216" />

Step 4: Real-Name Verification

You will see a simple white pop-up with two grey input fields. You can use the same credentials as before:
- Name (姓名): Paste or type the name: 王天祺
- ID (身份证): Paste or type the ID number: 339005199809123329
- Submit: Tap the grey bar at the bottom labeled 提交 (Submit).

Alternatives, you can get another Chinese ID from these documentation:
- [Link 1](https://1drv.ms/x/c/63e14c4b80d66ab8/Ebhq1oBLTOEggGOPAAAAAAAB89n1-21vcmrqwOesWPRz4Q) ([alternative link](https://docs.google.com/spreadsheets/u/0/d/1bmXHa0zeUf9yFkIAHJSAIUmVwFmXZ7sPiCn9wKtC7eo/htmlview))
- [Link 2](https://pastebin.com/PB1SBcMi) ([alternative link](https://web.archive.org/web/20260225085119/https://pastebin.com/PB1SBcMi))

This version is more user-friendly and allows you to paste the ID directly without needing the text replacement trick (though if you already set up the shortcuts, they will still work here too).

<img width="500" alt="image" src="https://github.com/user-attachments/assets/1e69e179-49e9-43ea-9d94-f2d1f9cde628" />

Once submitted, you should be fully verified and able to play PvZ3C!
</details>

# Account binding and transferring to a new device
<details>
<summary><h2>PvZ2 Chinese</h2></summary>

> **⚠️ Important Warnings:**
> - **Apple ID (Option 1 and Option 2 only):** Progress binding or syncing via **Apple ID** only works if you installed the game using **Option 1** or **Option 2**. It does not work with **Option 3** (sideloaded decrypted IPA).
> - **WeChat:** If installing the game inside **LiveContainer**, you will not have progress binding or syncing via **WeChat**.

The current possible way to save your progress is using Apple ID, Weibo or WeChat and this only works on iOS. **You can't transfer your progress to an Android device.** You must complete these steps in your device settings or apps before attempting to Bind or Transfer:

- For Apple ID: Go to your device Settings and ensure you are logged into iCloud.
- For WeChat/Weibo: You must have the official WeChat or Weibo app installed on your device and be logged into your account within that app.

<h3>Account Binding (Syncing Your Save)</h3>
Use this to link your current local progress to a cloud account.

- Access Menu: Tap the shield-and-arrows icon ("账号绑定") at the bottom-left of the main screen.
- Select Platform: Choose Weibo, WeChat or Apple ID.
  - Note: You can bind to both Weibo, WeChat and Apple ID at the same time for extra security.
  - ⚠️ The 3-Time Lifetime Limit: Each individual social account (e.g., one specific WeChat ID) has a limit of 3 binding actions in its lifetime; if you reach the limit, you must use a different social account to bind. Binding to another platform when you're currently binding to one (eg. binding WeChat/Weibo while you're binding Apple) does not use up your main platform limit; they are independent. 

<img width="600" style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/e55d94f2-b06d-40cb-9395-8fa97f0fe378" />

- Confirm: Tap the purple "确定" (Confirm) button.

<img width="600" style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/4d7945cf-342d-4694-9af5-94fb121a37f6" />

<h3>Progress Transfer (Moving Progress to a New Device)</h3>
Use this to "pull" a saved game from the cloud onto your current device. Read every step carefully to avoid data loss.

- **Navigate to Transfer Tab**: Open the account menu and select the second tab at the top: "账号转移" (Account Transfer).
- Check Your Current Status (The Pre-Bound Block):
  - If the device you're going to transfer to is currently binding to an account at the first tab, the "Transfer" buttons may be locked or inactive.
  - STOP: Do not unbind your current account just to try and transfer a different save. If you unbind, your current progress is no longer backed up. When the new save is transferred in, your previous save will be nuked (permanently deleted) with no way to recover it.
- **Select Your Source:** If you are ready to proceed, tap the "账号转移" button for the platform where your target save is stored. **There's no limit on how many transferring times you can do, unlike when binding.**

<img width="600" style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/d55f431a-445e-488e-a5b3-cbf516739ea8" />

- A final confirmation popup will appear.
  - ⚠️ FINAL WARNING: Tapping the purple "确定" (Confirm) button will permanently erase any local progress currently on this device and replace it with the cloud save. Ensure you are moving the correct data before clicking.

<img width="600" style="max-width: 100%; height: auto;" alt="image" src="https://github.com/user-attachments/assets/9d53a445-d2e7-477a-9d33-ef9b43956fba" />
</details>

# Notes about paying in the game

> **⚠️ Option 1 Only:** In-game purchases and top-ups **only apply if you downloaded the game using Option 1** (your App Store region or secondary Apple Account is currently set to **China mainland**). If you used **Option 2** (iPadn Lite on an account no longer set to China mainland) or **Option 3** (sideloaded decrypted IPA), in-game payments are not available.

<details>
<summary><h2>Used Option 1 to download the game? Click here.</h2></summary>

Chinese versions of PvZ offer plenty of free rewards, making top-ups largely unnecessary compared to the international version. However, if you must top up:
- Account Management: Absolutely do not change your primary Apple ID region to China. Instead, use a separate Apple ID dedicated to the China region and sign in only through the App Store (do not sign into iCloud). *(Note: creating a new China Apple ID now strictly requires a `+86` phone number, so this only applies if you already have one.)* This ensures the safety of your photos, messages, and backups on your main account.
- Payment via Alipay/WeChat Pay/Douyin Pay: This method requires a verified Passport or Chinese ID card, along with a linked local bank card. This is nearly impossible for foreigners.
- Payment via China iTunes Gift Cards: This is currently the possible method for payments in the game for foreigners, but when redeeming codes, the system requires verification using a Chinese ID and a real Chinese phone number at the time of entry (virtual numbers are not accepted).

If you choose the iTunes Gift Card method but lack Chinese verification info, you can use a middleman service. In this post, I suggest using ["Activate Chinese Apple ID Redeem Feature" service on the OBTGAME website](https://www.obtgame.com/verify-activate-china-apple-id-redeem-feature.html?p=3). This service helps bypass the step so you can top up. The cost for this service is $13.99.

How it works:
- When placing an order, you must provide your Chinese Apple ID and password to the service.
- The OBTGAME team will log into your Apple ID to proceed with the verification.
- If the system requests a security verification code (during login), you must provide it to them via email or their Telegram account.
- Once verification is bypassed, your account's "redeem" feature will be activated, and then you can buy the iTunes Chinese gift cards via a third-party service, then you can top up in the game.

Important Notes:

- This is a one-time activation; once completed, you can use China iTunes gift card codes normally.
- You must use a separate Chinese Apple ID as mentioned above. If you switch the account region back to your home country, Apple will require you to reactivate the verification from scratch.
</details>