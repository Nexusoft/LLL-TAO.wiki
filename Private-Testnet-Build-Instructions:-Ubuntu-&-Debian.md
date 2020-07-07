# Private Testnet Build Instructions: Ubuntu & Debian


Dependency Build Instructions: Ubuntu & Debian. 

​

1. First, ensure you have build essentials installed:       

```sh

sudo apt-get install git build-essential libssl-dev libdb-dev libdb++-dev

```

2. Complete the build process.

## Build Instructions (Daemon): Ubuntu & Debian

```sh 

    cd ~

    git clone -b master https://github.com/Nexusoft/LLL-TAO

    cd LLL-TAO 

    git checkout master

    make -j 4 -f makefile.cli 

```

3. Execute. Arguments proivided create private network preferrable for testing. 

```sh 

./nexus -private -generate=<password> -nodns -manager=false -testnet=XXX -apiauth=0

```