
### XRP Faucets

Source: [XRP Ledger Dev Tools: XRP Faucets](https://xrpl.org/xrp-testnet-faucet.html)

>Ripple runs [a] Testnet ... to provide a testing platform for any software products built on the XRP Ledger without using real funds.

>These funds are intended for testing only. **_The Testnet ledger and balances will be reset approximately every 90 days, or when otherwise necessary._** ...

>Testnet and Devnet balances are separate. _As a precaution, do not use the Testnet or Devnet credentials on the Mainnet_.


### Generate Testnet Credentials

Clicking the Generate Testnet Credentials button on the XRP Faucets page returns;

```Your Testnet Credentials

Address <Address (begins with 'r')>
Secret  <Address (begins with 's')>
Balance 1,000 XRP
```

>Testnet Servers

>Use the following URLs to connect to the XRP Testnet and send transactions, or connect your own rippled server to the Testnet.
>Websockets and Ripple API
>wss://s.altnet.rippletest.net:51233

### Switching Toast Wallet to Testnet

1. Click The gear icon in the bottom-right corner of any screen in Toast Wallet to bring up the settings page

![Toast Wallet Settings Menu](https://user-images.githubusercontent.com/5115007/86402195-6b91bf80-bc79-11ea-9bc7-8cac562ba195.png)

The default server is shown on the last line underneath the menu (begins with 'wss')

2. Select 'Add Gateway'

3. Paste in Testnet Gateway Address


## Importing Testnet Account(s) to Toast Wallet

1. Select the '+' button in the Accounts Screen in Toast

![Add-Existing-Account-Menu](https://user-images.githubusercontent.com/5115007/86402994-d1cb1200-bc7a-11ea-8f2d-23d21a244dae.png)

2. Select 'Add Existing Account' to bring up the screen shown below

3. Paste in the secret provided from generating Testnet credentials

4. Paste in the Address provided from generating Testnet credentials

5. Input the wallet passphrase

6. Click 'Import Account'

7. Repeat with a second set of Testnet credentials to have two accounts in one wallet




