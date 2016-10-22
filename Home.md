Welcome to the zcash miner with tromp's solver wiki!


# To start standalone miner

> sudo apt-get install \
> build-essential pkg-config libc6-dev m4 g++-multilib \
> autoconf libtool ncurses-dev unzip git python \
> zlib1g-dev wget bsdmainutils automake

> git clone https://github.com/sarath-hotspot/zcash.git zminer

> cd zminer/

> git checkout standalone-miner

> ./zcutil/build.sh -j$(nproc)

then chose the pool and follow their connection instruction

http://zmine.io/

www2.coinmine.pl/

https://zec.suprnova.cc/

Pool list is not complete. 


Update: 
DO NOT USE THIS FORK.
Changes in this fork are integrated into official zcash build. 
Use following command with official build to run tromp solver for mining. 
> zcashd -daemon -equihashsolver=tromp


 

---
Dev's BTC address: 1PqPwYC8u2XCQxJv6qu3HwCRdQkdsqhXRS