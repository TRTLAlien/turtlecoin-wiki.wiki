# Using SimpleWallet

## Screenshots

Here's a quick image of SimpleWallet in action-

![simplewallet](guides/wallets/images/screenshot_simplewallet.png)

## Downloading

Binary distributions can be found [here](https://github.com/turtlecoin/turtlecoin/releases/latest).

Select the appropriate file for the target platform (Windows, Mac, Linux). 

Windows binaries are provided in `.zip` format, while Mac and Linux are provided in `.tar.gz` format.

## Installing

### Installing on Windows

Extract the *.zip* file (`turtlecoin...-windows.zip`).

### Installing on Mac

Extract the *.tar.gz* file:

```bash
tar -xzf turtlecoin..-mac.tar.gz
```

### Installing on Linux

Extract the *.tar.gz* file: 

```bash
tar -xzf turtlecoin..-linux.tar.gz
```

## Synchronizing the Blockchain

Running `TurtleCoind` will start the *TurtleCoind* network daemon, which will connect to the network and begin downloading and verifying the TurtleCoin blockchain.  

Because the blockchain is constantly growing, the file size is always increasing, and *TurtleCoind* must verify each block (CPU intensive). 

To save time, consider downloading a cached 'bootstrap' of the blockchain (see [Bootstrapping the Blockchain](Bootstrapping-the-Blockchain) for more info).

#### Using Checkpoints

In versions 0.4.3+ you can sync a fresh chain from block 0 much quicker by using checkpoints. Follow [this guide](QuickSync.md) to find out how.