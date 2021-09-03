Welcome to FAQ list of Ergo Wallet Android!

#### I restored my Yoroi wallet, but Android does not show my full balance

For the moment, Android wallet only uses the main address of your wallet while Yoroi can use and see more addresses (you see a list on the receive screen of Yoroi). As a workaround, you can add the addresses as read-only wallets until the [enhancement issue](https://github.com/MrStahlfelge/ergo-wallet-android/issues/10) is implemented.

#### I forgot my spending password

If you've forgot your spending password that you've defined when creating or restoring your wallet into the app, you need to restore the wallet from the mnemonic. Go back to the wallets overview screen, hit the + icon on the top right corner and select "Restore wallet". Enter your mnemonic and you can save the wallet with a new password or by using device authentication.

#### I try to make a payment, but I get a connection error

Android wallet directly connects to an Ergo node to issue your transaction. Because Ergo is a decentralized network, it can happen at any time that the node the wallet uses can't get connected. You can either wait for the situation to change, or you can go to the expert settings and change the node URL (version 1.1 and up). [Here is a list of known node URLs](https://github.com/ergoplatform/ergo/blob/e68ce6180b13bffb024cf9e26c7c16a7be70a22c/src/main/resources/mainnet.conf#L43) you can try to use.

#### GitHub lists a newer release than the Play Store
You can always sideload the release version published on GitHub and install it over the Play Store version. Most likely the new release is also already available on the Google Play Open Beta channel which you can join from the Play Store app.