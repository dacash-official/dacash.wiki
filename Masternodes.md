### Do you have a masternode setup guide?
Yes, here: https://github.com/dacash-official/dacash/wiki/Masternode-setup-guide

### Can I run masternode now, before the block 10000?
In DACash blockchain, masternodes may be set up and enabled at any time. But to provide fair slow start not allowing few nodes to grab all rewards, masternode payments will be started only at block 10000 (around 17 days since blockchain start). Block reward will be increased to 100 at block 10000, so 50 coins will be paid to a miner, and another 50 to a masternode. We like miners heavily invested into ASIC hardware, and we aren't going to take their part from the total reward.

### Can I run 5-6 masternodes on the same server with 60GB SSD and 4GB RAM?
If coins are new and blockchains are not yet huge, you can run even up to 5-6 masternodes on a server with 512MB RAM, 20GB SSD, 2-4GB swap space and single CPU core. And with 4GB of RAM you can run much more. But if you run the same coin like DACash, you need different IP addresses for different masternodes, see the question below.

### Can I run few masternodes on the same VPS server?
Yes, but only using different IP addresses. Every masternode must have own IP address. So you have two options to run 2 masternodes: either you use two VPS servers with own IP addresses, or you can rent a single VPS, buy extra IP address for it and run both masternodes on the same machine, but using different IP addresses.

### What VPS do you recommend for masternode?
It is up to you, but we like [Vultr](https://www.vultr.com/?ref=7373697). You can rent up to 2 VPS servers in USA at $2.5/month (unlimited number in different countries starting from $5/month). You can also use templates to migrate or clone your servers, use any operating systems including your own ISO images, and many more. You pay on the 1st or each month and only for the time used. It's possible to install new server, play with it few hours and destroy it. You pay only for those hours, that makes it an ideal playground. You can get free bucks to play just for twitting about them. Try it, you will like it!

### I can run N masternodes for coin XXX on the same IP and different ports. Why DACash can't do this?
Yes, some coins based on old codebase allow to run many masternodes on the same IP address. But we are based on new Dash code that disallows to run a masternode on a non-default port in the main network. Since the port must be the same, no way other than use different IP addresses. More details are in the [Dash documentation](https://www.dash.org/masternodes/): "a dedicated IP address" is the answer. We just follow Dash practices.

### Can I use the same (Windows, Mac, Linux) wallet for many masternodes?
Sure. You can use the same wallet to control as many masternodes as you like. Just make sure that every line in the `masternode.conf` file has own alias, IP:port, private-key and tx hash+index. Actually, you may even send few 1000 collaterals with a single transaction to few DACash addresses. They will have the same hash but different numeric indexes. That works just fine.

### My masternode started, but then expired. Why?
After masternode started using a wallet, it must respond to external requests on IP:56000 address and port. You can check that the port is open using any port checker, for example, https://networkappers.com/tools/open-port-checker. Check port 56000 of your masternode IP. It must be open.

### My masternode port is open, but it still does not start.
To successfully start, a masternode first connects to itself. If you use router with port forwarding via [NAT](https://en.wikipedia.org/wiki/Network_address_translation), your externally forwarded IP:port may be unreachable from the internal network. That is, connection from outside will work, but from the inside (from masternode itself) won't. In this case the masternode won't start. It depends on the router and not always easy fixable. One of tricks in that case may be to connect external Ethernet directly to the machine with masternode to give it a real IP, and after start put a cable back to the router. Not convenient but at least something. Still, the best way is, of course, to use a VPS with a real IP.

### My masternode says ENABLED in the wallet, but missing on explorer and never get paid?
If something is/was wrong with the masternode parameters, the node may do not work. A wallet may think that all is fine, and masternode may even be enabled for long time, but it never receives rewards and is not in the list on the explorer. It may be due to invalid (mismatched) masternode signatures (masternode private keys), or wallet or VPS computer time is/was not perfectly in sync with the global time (maybe at the time of masternode start). In this case the masternode will be rejected by the network.

To diagnose the issue you should ask someone to search their debug.log file and see if anything suspicious is there for your IP or transaction hash. For example, it could be like this:

```
CMasternodeBroadcast::CheckOutpoint -- Bad sigTime 1529468922 (15 conf block is at 1529470114) for Masternode 64b48...-1 12.34.56.78:56000
```
or
```
ERROR: CMasternodePaymentVote::CheckSignature -- Got bad Masternode payment signature, masternode=4acfa...-1, error: Keys don't match: pubkey=37d9d..., pubkeyFromSig=5f4958..., hash=f8d194..., vchSig=HLyBxX...9Srcg=
```

If others see such messages in their logs for your masternode, then you have to fix it. Check that your node time is set correctly and start it again. If still there are issues or you had bad signature, then redo `masternode genkey`, update on both sides and restart the masternode.
