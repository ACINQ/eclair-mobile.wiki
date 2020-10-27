# Summary

This tutorial will help you recover funds from Eclair Wallet in case of an unilateral close (Local Commit). Due to a bug in Eclair Wallet 0.3.0, in some cases funds are not returned back to the on-chain wallet and channel is stuck in `CLOSING` state indefinitely.

The [bug](https://github.com/ACINQ/eclair-wallet/issues/17) is due to Eclair Wallet sending a malformed request to Electrum servers, preventing the refund transaction to be published. This would be very easy to fix if we could update the app, but that is unfortunately [not an option](https://twitter.com/acinq_co/status/982749521447936005).

As a workaround, we have modified an Electrum server so that it understands Eclair Wallet's malformed request, and we use DNS spoofing to make Eclair Wallet use our modified Electrum server instead of the regular ones.

# Step-by-step tutorial
1. Change your phone's main DNS server to `52.87.166.165` using one of the two methods below
2. Open `http://eclair.dns` in your browser (use *http*, not *https*), you should see this:
```
Eclair Wallet recovery DNS Configuration OK 
```
3. Restart Eclair Wallet and enter your PIN
4. You should see an incoming transaction shortly
5. At this point you can switch back to your normal DNS
6. When the refund transaction reaches 3 confirmations, the corresponding channel will move to state `CLOSED` and disappear from the list

## Method #1 (easier, using a third party app)

1. Install this app: [DNS Changer](https://play.google.com/store/apps/details?id=com.frostnerd.dnschanger)
2. Open the app and set `DNS1`=`52.87.166.165`

## Method #2 (more involved, no third party app)

* First connect to any Wi-Fi Hotspot (note: some users had to deactivate IPv6 on their network) 
* Navigate to `Settings > Wi-Fi` from you Android phone
* Press and hold on the Wi-Fi zone name that you wish to connect to ; then choose `Modify Network`

![Modify Network](https://i.imgur.com/q16ztRv.png)

* Scroll down and tap/check `Advanced Options` ; it will bring two more settings

![Advanced Options](https://i.imgur.com/B3vkPfd.png)

* Tap on `DHCP` and choose `Static`
* Scroll down, and find DNS 1 ; edit the value to `52.87.166.165`

![Change DNS 1 value](https://i.imgur.com/nUFvDqd.png)

* You might need to disable and re-enable Wi-Fi to take changes into account
* Restart your phone to clear the DNS cache