Volant requires a prior installation of go, clang >= 12, libgc-dev, libBlocksRuntime-dev, libuv-dev.

## Linux:
```shell
sudo apt install golang clang libgc-dev libBlocksRuntime-dev libuv-dev
git clone https://github.com/volantlang/volant.git
export GOPATH=$PWD/volant
cd volant
go build -o ./bin/volant ./src
```