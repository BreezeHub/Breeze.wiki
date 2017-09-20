
_DISCLAIMER: This is an Alpha release and still a work in progress. Mostly this version is to show you how tumbling is working. The devs are still fine tuning the software. This is a very CPU stressed piece of art, so bear with us when something is not going right. If you have questions, please join Slack to get some help._

To get Breeze up and running on a Mac OS X system, please follow the steps written down below.

## Install Homebrew

Open up a Terminal and paste the follow into the Terminal

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Wait until it is finished.

## Install Tor

Now it is time to install the Tor client. When we use Breeze with the TumbleBit feature you need to have Tor running, otherwise it cannot connect to the Tumbler.
So, to install Tor, simply do this

```
brew install tor
```

When it is done you can connect Tor by doing the following command

```
tor -controlport 9051 -cookieauthentication 1
```

When everything goes ok, you should see something like

```
Sep 20 08:47:05.702 [notice] Tor 0.3.1.7 (git-6babd3d9ba9318b3) running on Darwin with Libevent 2.1.8-stable, OpenSSL 1.0.2l, Zlib 1.2.5, Liblzma N/A, and Libzstd N/A.
Sep 20 08:47:05.703 [notice] Tor can't help you if you use it wrong! Learn how to be safe at https://www.torproject.org/download/download#warning
Sep 20 08:47:05.703 [notice] Configuration file "/usr/local/etc/tor/torrc" not present, using reasonable defaults.
Sep 20 08:47:05.709 [notice] Opening Socks listener on 127.0.0.1:9050
Sep 20 08:47:05.709 [notice] Opening Control listener on 127.0.0.1:9051
Sep 20 08:47:05.000 [notice] Parsing GEOIP IPv4 file /usr/local/Cellar/tor/0.3.1.7/share/tor/geoip.
Sep 20 08:47:05.000 [notice] Parsing GEOIP IPv6 file /usr/local/Cellar/tor/0.3.1.7/share/tor/geoip6.
Sep 20 08:47:05.000 [notice] Bootstrapped 0%: Starting
Sep 20 08:47:06.000 [notice] Starting with guard context "default"
Sep 20 08:47:06.000 [notice] Bootstrapped 80%: Connecting to the Tor network
Sep 20 08:47:07.000 [notice] Bootstrapped 85%: Finishing handshake with first hop
Sep 20 08:47:07.000 [notice] Bootstrapped 90%: Establishing a Tor circuit
Sep 20 08:47:08.000 [notice] Tor has successfully opened a circuit. Looks like client functionality is working.
Sep 20 08:47:08.000 [notice] Bootstrapped 100%: Done
```

## Install Breeze

Now we want to welcome you to the future. We have made a package which you can download from the following location. Only for Mac OS X 10.11 & 10.12

https://github.com/BreezeHub/Breeze/tree/tumblebit-alpha

Unzip it and you will find some files in there as also "breeze-ui". Click it and you will see this image after it is done.

[[https://s26.postimg.org/tldeczhmh/Screen_Shot_2017-09-20_at_14.20.56.png|alt=breeze]]

You need to create 2 wallets. One input (Alice) wallet and one output (Bob) wallet. So click on create and make you first wallet. Bes ure you use the Testnet version.

![wallet](https://s26.postimg.org/zc3kqppmh/Screen_Shot_2017-09-20_at_14.27.25.png)

When you create the wallet it will give you a 12 word sentence which you need to write down. This is for restoring your wallet.

![sentence](https://s26.postimg.org/r95efe515/Screen_Shot_2017-09-20_at_14.31.36.png)

When you are done, create another wallet with the link below. This will be your output (Bob) wallet. Here will flow the tBTC's in it after Tumbling. Also write down the 12 word sentence.

![output](https://s26.postimg.org/5vsk218mx/Screen_Shot_2017-09-20_at_14.36.14.png)

When yo have done that, login to your input wallet and click on Receive

![receive](https://s26.postimg.org/kt6305s6x/Screen_Shot_2017-09-20_at_14.39.18.png)

Copy your wallet address and go to https://testnet.manu.backend.hamburg/faucet to pick up some testcoins. 

![testcoins](https://s26.postimg.org/nr7n7lp89/Screen_Shot_2017-09-20_at_14.41.43.png)

Now that we have received them we need to wait until they are confirmed. And when they are, we can go to the Privacy tab to do some tumbling. Be sure you have your Tor client running. Click as destination your output wallet and click on Start. Fill in your password and click Confirm.

![tumbling](https://s26.postimg.org/en9875nnd/Screen_Shot_2017-09-20_at_14.46.14.png)

![confirm](https://s26.postimg.org/as5u4l4hl/Screen_Shot_2017-09-20_at_14.48.40.png)

![tumblingbusy](https://s26.postimg.org/lg9l3fegp/Screen_Shot_2017-09-20_at_14.49.26.png)

And now we wait. It takes around 37 blocks until tumbling is finished. In this early stage we don't have a check where you can see where they are at the moment, but overall it takes 6.17 hours to tumble your coins.

When tumbling is over you will see a balance appearing at the right side. Check the destination column or log into your output wallet.

## Tips

When you have received coins from the faucet, but they are not getting confirmed in Breeze, please shutdown Breeze and open your browser and paste this line into it: http://localhost:5000/api/notifications/sync?from=1196490 after that, start Breeze up and wait until the blocks are synced (down right under the wallet).

_DISCLAIMER: This is an Alpha release and still a work in progress. Mostly this version is to show you how tumbling is working. The devs are still fine tuning the software. This is a very CPU stressed piece of art, so bear with us when something is not going right. If you have questions, please join Slack to get some help._