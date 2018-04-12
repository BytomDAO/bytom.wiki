# Installation Instructions

Follow the appropriate link below to find installation instructions for your platform.

* [Installation Instructions for Mac OS X](Build-and-install#installation-instructions-for-mac-os-x)
* [Installation Instructions for Windows](Build-and-install#installation-instructions-for-windows)
* Installation Instructions for Linux
  * [ubuntu](Build-and-install#installation-instructions-for-ubuntu)  

* [Usage instructions for Docker](Build-and-install#Usage-instructions-for-Docker)

# Installation Instructions for Mac OS X

## Binaries

Download the tgz, [release](https://github.com/Bytom/bytom/releases)

open terminal

```bash
> ./bytom-0.4.5-darwin_amd64 init --chain_id testnet  
> ./bytom-0.4.5-darwin_amd64 node --mining
```
You will see the dashboard open,It work!

# Installation Instructions for Windows

## Binaries

Download the zip, [release](https://github.com/Bytom/bytom/releases)

Unzip the file "bytomd-windows.exe"

Open the cmd.exe(if you double click the exe,it will prompt you to open cmd.exe)

```bash
> bytomd-windows.exe init --chain_id testnet  
> bytomd-windows.exe node --mining
```
You will see the dashboard open,It work!

# Installation Instructions for ubuntu

## Build from source

### Requirements

- [Go](https://golang.org/doc/install) version 1.8 or higher, with `$GOPATH` set to your preferred directory

### Installation

Ensure Go with the supported version is installed properly:

```bash
$ go version
$ go env GOROOT GOPATH
```

#### Get the source code

``` bash
$ git clone https://github.com/Bytom/bytom $GOPATH/src/github.com/bytom
```

#### Build

``` bash
$ cd $GOPATH/src/github.com/bytom
$ make bytomd    # build bytomd
$ make bytomcli  # build bytomcli
```

When successfully building the project, the `bytom` and `bytomcli` binary should be present in `cmd/bytomd` and `cmd/bytomcli` directory, respectively.

# Usage instructions for Docker
