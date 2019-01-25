The FIMFL RPC Wallet is a HTTP server which provides JSON 2.0 RPC interface for FIMFL payment operations and address management. The FIMFL RPC Wallet allows you to accept incoming payments, generate an address for each user via the FIMFL RPC Wallet JSON RPC API and much more.

## Generate a new wallet

To start using the RPC wallet you must first generate a container. The container file is the only file that stores all data required to run your service. It contains user addresses and private keys required to operate them. Make sure to backup this file regularly.

To generate a new wallet you should run the following command:

`$ ./walletd --config configs/fimfl_walletd.conf --container-password=<mypass> --generate-container`

where:

* \<mypass> is a secret password for the new wallet file.
* -–generate-container option tells RPC wallet to generate container file and exit.

If the operation was successful you will get a corresponding message with your new FIMFL address. At the same time the FIMFL RPC Wallet will save your container on the local disk (in the same folder where FIMFL RPC Wallet is located) and shut down.

## Start the FIMFL RPC Wallet
There are two ways to start FIMFL RPC Wallet: 

### Start with a remote connection to the Daemon
Remote connection allows you to bind your FIMFL RPC Wallet to a remote FIMFL daemon (fimfld). You may establish FIMFL daemon on both local and remote machines and connect to. Such type of connection allows you to start FIMFL RPC Wallet on a relatively slow machine while heavy loaded daemon is going to work on a separate powerful server.

* For local daemons use localhost or 127.0.0.1 as an IP address.
* For remote daemons specify the remote daemon's IP address.

Default FIMFL daemon ports is 7219.

Add the following lines to your configuration file to start FIMFL RPC Wallet with a remote connection:

```
daemon-host=<remote_ip>
daemon-port=7219
```

### Start as in-process node
You can also start the FIMFL RPC Wallet with an in-process node. This allows you to start the RPC Wallet out-of-box with no external daemon required. You will get a fully functional node for the network inside the FIMFL RPC Wallet. You don’t have to download or install anything besides the FIMFL RPC Wallet. This approach will help reduce the overheads required for infrastructure maintenance.

Use the following command to start the FIMFL RPC Wallet with an in-process node

` $ ./walletd --config configs/fimfl_walletd.conf --local`

## Configuration File
To configure the RPC wallet you can use both command line and config file. The config file allows you to configure your settings only once and use “–config” option further. The command below launches the FIMFL RPC Wallet with a specific config file:

` $ ./walletd --config configs/fimfl_walletd.conf`

To get help on available options run:

` $ ./walletd -h`

Please note, the FIMFL RPC Wallet config file may consist only of these options:

Option | Description 
--- | ---
bind-address | Which address to bind the FIMFL RPC Wallet to. Default value is 0.0.0.0
bind-port | Which port to bind the FIMFL RPC Wallet to. Default value is 7220
daemon-host | FIMFL daemon (fimfld) address for remote daemon connection infrastructure
daemon-port | FIMFL daemon (fimfld) port for remote daemon infrastructure. Default daemon port is 7219
container-file | The container file name
container-password | The container password
log-file | Log file filename. Default is walletd.log

## Run FIMFL RPC Wallet
The FIMFL RPC Wallet can be started in both daemon and console modes.

* Daemon mode - RPC Wallet is launched in the background, while you can continue to work with a console window.
* Console mode - RPC Wallet is launched and prints log messages on the screen.

The RPC wallet starts in console mode by default.

### Start as daemon (UNIX only)


To start RPC wallet as daemon just set “–daemon” (or short “-d”) option.

`./walletd --config configs/fimfl_walletd.conf --daemon`

Note: it’s a common practice for daemons to set server root directory.

Server root is the directory where RPC Wallet stores all its files. All relative paths in RPC Wallet configuration are relative to the server root directory.