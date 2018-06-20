### Can I run masternode now, before the block 10000?
In DACash blockchain, masternodes may be set up and enabled at any time. But to provide fair slow start not allowing few nodes to grab all rewards, masternode payments will be started only at block 10000 (around 17 days since blockchain start). Block reward will be increased to 100 at block 10000, so 50 coins will be paid to a miner, and another 50 to a masternode. We like miners heavily invested into ASIC hardware, and we aren't going to take their part from the total reward.

### Can I run 5-6 masternodes on the same server with 60GB SSD and 4GB RAM?
If coins are new and blockchains are not yet huge, you can run even up to 5-6 masternodes on a server with 512MB RAM, 20GB SSD, 2-4GB swap space and single CPU core. And with 4GB of RAM you can run much more. But if you run the same coin like DACash, you need different IP addresses for different masternodes, see the question below.

### Can I run few masternodes on the same VPS server?
Yes, but only using different IP addresses. Every masternode must have own IP address. So you have two options to run 2 masternodes: either you use two VPS servers with own IP addresses, or you can rent a single VPS, buy extra IP address for it and run both masternodes on the same machine, but using different IP addresses.

### I can run N masternodes for coin XXX on the same IP and different ports. Why DACash can't do this?
Yes, some coins based on old codebase allow to run many masternodes on the same IP address. But we are based on new Dash code that disallows to run a masternode on a non-default port in the main network. Since the port must be the same, no way other than use different IP addresses. More details are in the [Dash documentation](https://www.dash.org/masternodes/): "a dedicated IP address" is the answer. We just follow Dash practices.

### Can I use the same (Windows, Mac, Linux) wallet for many masternodes?
Sure. You can use the same wallet to control as many masternodes as you like. Just make sure that every line in the `masternode.conf` file has own alias, IP:port, private-key and tx hash+index. Actually, you may even send few 1000 collaterals with a single transaction to just one DACash address. They will have the same hash but different numeric indexes. That works just fine.

