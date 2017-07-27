## Overview

![Overview](https://cloud.githubusercontent.com/assets/1621293/6752939/4c535ae4-cf4d-11e4-930e-7ccef10edaa0.png)

1. Authentication code, click to copy
2. Time, showing remaining effective time for current code
3. QR code button, click to show QR code for scanning with smart phone
4. Menu button, click to open menu with more features
5. Edit button, click to edit account, and long press to scan QR code in current web page

## Edit Account

![Edit Account](https://cloud.githubusercontent.com/assets/1621293/6753836/e472f87e-cf53-11e4-8585-bf5e8e906ffe.png)

1. Remove button, click to remove account
2. Move handle, drag to sort account
3. Issuer field, click to edit issuer name
4. Account field, click to edit account name
5. Add account button, click to open add account menu
6. Finish button, save changes and return to home, changes will not be saved without click this button

## Add Account

![Add Account](https://cloud.githubusercontent.com/assets/1621293/6754010/dd0a1d3c-cf54-11e4-8a03-deefc431943b.png)

1. Scan QR code, add account by scanning QR code in current web page
2. Input secret, add account by inputing account and secret manually
3. Close button, close add account menu and return to edit account view

## Share Account with another authenticator app

You may want to generate your authentication codes for your account with other authenticator apps.  For example if you don't have access to this **authenticator** chrome extension, but you do have your phone you may want to be able to get authentication codes for your account via the Google's Authenticator app installed on your phone.

1. Access QR code for the account by hovering cursor over top right of account to see QR button
2. Click QR code button
3. Scan QR code in an alternate authenticator app such as `Google Authenticator` on your phone

## Settings

![Settings](https://cloud.githubusercontent.com/assets/1621293/6754134/afcc6824-cf55-11e4-8331-5b1bbbbc0118.png)

1. Return button, click to return home
2. About menu, show credit and license
3. Export / Import, export and import data, generally, Chrome can sync user data automatically (need login with Google account in Chrome)
4. Security, set passphrase used for encrypting secret
5. Feedback, feedback an issue
6. Source code, get source code on GitHub, the source code is released under Apache License 2.0
7. Version, extension's version

## Export & Import

![Export Import](https://cloud.githubusercontent.com/assets/1621293/6754352/f2c75192-cf56-11e4-87c8-2677d614c15f.png)

1. Data textarea, for edit or copy user data
2. Updata button, save changes, new data will append after current user data, but not overflow, to remove data, see edit account

## Import Encrypted Data

If your data is encrypted with a couple of passphrase, input passphrase and click OK button one by one, you may see a message says some accounts and passphrase do not match, it is normal.