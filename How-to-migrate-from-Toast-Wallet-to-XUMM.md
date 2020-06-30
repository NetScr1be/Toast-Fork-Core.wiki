# How to migrate from Toast Wallet to [XUMM](https://xumm.app/)


## This works without transfering funds or paying a new XRP account reserve. You even keep your r.. address.



### For EVERY account in Toast, open the account details screen and select 'Show Secret'.


![Toast Account Details Screen](https://user-images.githubusercontent.com/5115007/86066923-7b26c380-ba41-11ea-94c8-b8c4e296877c.png)

---


### Enter the passphrase and select 'Reveal Secret'.


![Toast Show Secret Dialog](https://user-images.githubusercontent.com/5115007/86066925-7bbf5a00-ba41-11ea-8e19-e005be004ec3.png)

---


### Copy the Account Secret string (starting with 's')


![Masked Account Secret](https://user-images.githubusercontent.com/5115007/86066924-7b26c380-ba41-11ea-9091-eb4cdf58a464.jpg)

---

XUMM developers don't allow screenshots on Android for reasons of security. Bypassing this via Google Assistant 'What's on my screen?' feature also does not work (Pixel 3a XL running Android 10).

- Open [XUMM](https://xumm.app/)
- Select "Switch account" in the home screen (upper right corner). If this is the first account then proceed to next step
- Select "Add Account"
- Select "Import existing" » "Full access" » "Family Seed"
- Enter the s... code copied from Toast.
- Done. (Please clear your clipboard)

It is possible to use the XUMM camera function by restoring the backup code to a browser version of Toast revealing the secret there and scanning the QR code by selecting the rectangle on the left of the Account Seed input field in XUMM.
