# The Idiots Guide to AmityCoin
> With help from the community, we've managed to create this guide for new users

First off, you need to click your OS below to show a drop down menu of content what you need then proceed following the instructions.

<details>
    <summary><i>Ubuntu/Debian</i></summary>

***

<details>
    <summary><i>Building/Compiling</i></summary>

##### Ubuntu, using GCC

- `sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y`
- `sudo apt-get update`
- `sudo apt-get install aptitude -y`
- `sudo aptitude install -y build-essential g++-8 gcc-8 git libboost-all-dev python-pip`
- `sudo pip install cmake`
- `export CC=gcc-8`
- `export CXX=g++-8`
- `git clone -b master --single-branch https://github.com/calexcore/amitycoin`
- `cd amitycoin`
- `mkdir build`
- `cd build`
- `cmake ..`
- `make`

The binaries will be in the `src` folder when you are complete.

- `cd src`
- `./AmityCoind --version`

##### Ubuntu, using Clang

- `sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y`
- `wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key | sudo apt-key add -`

You need to modify the below command for your version of ubuntu - see https://apt.llvm.org/

* Ubuntu 14.04 (Trusty)
- `sudo add-apt-repository "deb https://apt.llvm.org/trusty/ llvm-toolchain-trusty 6.0 main"`

* Ubuntu 16.04 (Xenial)
- `sudo add-apt-repository "deb https://apt.llvm.org/xenial/ llvm-toolchain-xenial 6.0 main"`

* Ubuntu 18.04 (Bionic)
- `sudo add-apt-repository "deb https://apt.llvm.org/bionic/ llvm-toolchain-bionic 6.0 main"`

- `sudo apt-get update`
- `sudo apt-get install aptitude -y`
- `sudo aptitude install -y -o Aptitude::ProblemResolver::SolutionCost='100*canceled-actions,200*removals' build-essential clang-6.0 libstdc++-7-dev git libboost-all-dev python-pip`
- `sudo pip install cmake`
- `export CC=clang-6.0`
- `export CXX=clang++-6.0`
- `git clone -b master --single-branch https://github.com/calexcore/amitycoin`
- `cd amitycoin`
- `mkdir build`
- `cd build`
- `cmake ..`
- `make`

The binaries will be in the `src` folder when you are complete.

- `cd src`
- `./AmityCoind --version`

##### Generic Linux

Ensure you have the dependencies listed above.

If you want to use clang, ensure you set the environment variables `CC` and `CXX`.
See the ubuntu instructions for an example.

- `git clone -b master --single-branch https://github.com/calexcore/amitycoin`
- `cd amitycoin`
- `mkdir build`
- `cd build`
- `cmake ..`
- `make`

The binaries will be in the `src` folder when you are complete.

- `cd src`
- `./AmityCoind --version`


</details>

<details>
    <summary><i>Using AmityCoin</i></summary>

#### Loading a daemon & Start mining

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/load-daemon.png "Loading the daemon")

If you've pulled your source from the development  branch, our default branch, then you will have to load the daemon with `--dev-mode` on all the executable files. To begin then, you'll want to direct yourself to wherever you cloned `amitycoin` and within `amitycoin/build/src` is where your binaries will be if you compiled it yourself and then load the daemon with `sudo ./AmityCoind --dev-mode` - *Some machines may not need `sudo`*. 

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/dev-mode-warning.png "--dev-mode")

This is a nice little warning, not an error, that you've got the development binaries so things may not be perfect.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/syncing.png "Grab a coffee")

When you're syncing, our network will advise you to grab a coffee because this may take some time depending how long it has been since the time it was synced.
 
![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/full-sync.png "Fully synced")

Did you enjoy that coffee? Well done, you're fully synced with the AmityCoin network and you're now able to use it.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/mining.png "Mining")

Next, you'll need to open up a new terminal and relocate to `amitycoin/build/src` (or right click your open daemon terminal and click `new window`). You'll also need to load the miner with `--dev-mode`. Assign your threads with ``--threads=` and run `--log-level=3` so you can what your miner is doing. You will be able to see submitted blocks from here too.

</details>

<details>
    <summary><i>Creating a transaction</i></summary>

#### Make a transaction with a payment ID

So first things first, **remember to keep your daemon running and fully synced with the AmityCoin network!**

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/load-zedwallet.png "Load up zedwallet")

As you can, I've directed myself to where I built the binaries for AmityCoin which is located within `amitycoin/build/src` and then I've loaded zedwallet with the `--dev-mode` flag because I've cloned the development branch which is why as soon as you load it, we have a warning saying things might be a little buggy but don't worry about your coins. As our very own Morpheus says "Thats the beautiful thing about the blockchain - Your funds have  either been sent or its not" so you wouldnt have to worry about *loosing coins* because that wont happen.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/open-wallet.png "Open a wallet")

Because I already have already imported my wallet - I can click `open` to get into my wallet. Newer users may have to import or create a new wallet to use. When your wallet is loaded, it will start syncing with AmityCoin network looking for the transactions (tx's) that belong to you. As you can see, I've not had a payment or mined a block since I last checked. Let the wallet finish syncing to proceed, this shouldn't take that long.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/check-balance.png "Are we rich or are we poor")

You can either type `3` or `balance` to view your balance, we're just making sure we have the funds in our wallet before we continue to send and work out the network fee we add to the amount we're sending (0.0010). As you can see I have 8,078.0777 AMIT so I have enough to send.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/transfer.png "Lets begin to send")

Now you type either `7` or `transfer` to begin with making your transaction.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/where-to-send.png "RAINNNN")

I'm going to fill my AmityCoin Discord TipJar up by depositing to it from zedwallet. As you can, we are provided an address and a payment ID. A payment ID is used in private cryptocurrencies so we/they know where the funds have come from, without this a transaction is untraceable.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/making-a-payment.png "Lets type some info")

Now we head back over to zedwallet and proceed filling in the correct information we need to make this payment successful. We start with an address we want to send to followed by the payment ID (You dont always have to use one - If one is provided then **you need to use it**). Once you've made sure that information is right, enter an amount that you want to send and decide on a network fee, as we're only sending a little tiny amount of AMITs we can use the default network fee of 0.0010. Once you confirm everything is right, you're given a transaction hash where you can check https://explorer.getamitycoin.org/ to see more information.

![alt text](https://github.com/Mitoshi-Jackamoto/docs/blob/master/images/recieved.png "Viola")

When you've made a payment, after a block has passed in the network (2 minutes) you're payment will be confirmed and sent to wherever you sent it too. 

Well done! You've completed the *nix tutorial. Now share that knowledge of AmityCoin. 

</details>
</details>

***

<details>
    <summary><i>Windows</i></summary>

***

<details>
    <summary><i>Building/Compiling</i></summary>

#### Windows 10

#### Prerequisites

- The first step is installing [Visual Studio 2017 Community Edition](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15&page=inlineinstall)
- When installing Visual Studio, it is **required an imperitive** that you install **Desktop development with C++** and the **VC++ v140 toolchain** when selecting features during setup. If you do not do this your build will fail. The option to install the v140 toolchain is found by expanding the "Desktop development with C++" option on the right. This item will be called something like `VC++ 2015.3 v14.00 (v140) toolset for desktop`
- The next step is installing [Boost 1.68.0](https://sourceforge.net/projects/boost/files/boost-binaries/1.68.0/), make sure you download the installer for MSVC 14.
</details>

<details>
    <summary><i>Using AmityCoin</i></summary>
</details>

<details>
    <summary><i>Creating a transaction</i></summary>
</details>
</details>

***

<details>
    <summary><i>MacOS</i></summary>

***

<details>
    <summary><i>Building/Compiling</i></summary>

#### Mac

##### Prerequisites

- Install [cmake](https://cmake.org/). Please see [here](https://stackoverflow.com/questions/23849962/cmake-installer-for-mac-fails-to-create-usr-bin-symlinks) if you are having issues using `cmake` from the terminal after installing.
- Install the [boost](http://www.boost.org/) libraries. Either compile boost manually or run `brew install boost`.
- Install XCode and Developer Tools.

#### Building

- `git clone https://github.com/CalexCore/AmityCoin.git`
- `cd AmityCoin`
- `mkdir build && cd $_`
- `cmake ..` or `cmake -DBOOST_ROOT=<path_to_boost_install> ..` when building
  from a specific boost install. If you used brew to install boost, your path is most likely going to be `/usr/local/include/boost.`
- `make`

The binaries you just built will be located in the `./src` directory after completing compilation.

You can run `./src/AmityCoind` and the daemon will fire up and begin to sync with the Network. Please not that depending on how large the Blockchain is this may take some time.

</details>

<details>
    <summary><i>Using AmityCoin</i></summary>
</details>

<details>
    <summary><i>Creating a transaction</i></summary>
</details>
</details>

***

<details>
    <summary><i>CentOS</i></summary>

***

<details>
    <summary><i>Building/Compiling</i></summary>

#### CentOS

##### Installing Dependencies

Before we can build/download the project, we will need to install the dependecies. Below are some short summarization to install them using the terminal on _CentOS_. If you already installed one of them feel free to skip.

###### CMake

```bash
sudo yum remove cmake -y
wget https://cmake.org/files/v3.6/cmake-3.6.2.tar.gz
wget https://cmake.org/files/v3.12/cmake-3.12.4.tar.gz
tar -zxvf cmake-3.6.2.tar.gz
cd cmake-3.6.2
sudo ./bootstrap --prefix=/usr/local
sudo make install
vi ~/.bash_profile
PATH=/usr/local/bin:$PATH:$HOME/bin
cmake --version
cmake version 3.6.2
```

###### GCC
```bash
sudo yum install centos-release-scl
sudo yum install devtoolset-7-gcc*
scl enable devtoolset-7 bash
```

###### GIT
```bash
yum install git
```

###### Boost

```bash
yum install python-devel
yum install bzip2-devel
yum install zlib-devel

wget https://cfhcable.dl.sourceforge.net/project/boost/boost/1.65.1/boost_1_65_1.tar.gz
tar -xzf boost_1_65_1.tar.gz
cd boost_1_65_1

./bootstrap.sh --prefix=/opt/boost
./b2 --prefix=/usr --with=all
./b2 install --prefix=/usr --with=all

mkdir build
cd build

cmake ..
make
```

#### Downloading AmityCoin

Next we can download the current _AmityCoin_ project. Stay in your terminal and execute the following command.

```bash
git cone -b master --single-branch https://github.com/CalexCore/AmityCoin.git
```

##### Building AmityCoin

Now we are ready to build. We will switch into the _AmityCoin_ project and create a binary version.

```bash
mkdir -p AmityCoin/.build
cd AmityCoin/.build
cmake ..
make
# Optional make -j <number_of_threads>
```

If all worked out you successfully built _AmityCoind_. Binaries are located in `./AmityCoin/.build/source`. Thus in order to execute them switch to the source folder.

```bash
cd source
./AmityCoind #deamon
./zedwallet  #wallet
./miner      # miner
```

##### Installing AmityCoin
In order to start _AmityCoin_ wherever you want you will need to install this, assuming you are still within the build directory `./AmityCoin/.build`, start the install script using
```
sudo make install
```
. Now you can user _AmityCoin_ from your terminal wherever you are.

</details>

<details>
    <summary><i>Using AmityCoin</i></summary>
</details>

<details>
    <summary><i>Creating a transaction</i></summary>
</details>
</details>
