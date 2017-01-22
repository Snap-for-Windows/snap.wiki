Because of the way Go handles import paths, you can't simply clone this repo expecting to build the code without issue. Instead, the sanctioned method is to clone down the official `intelsdi-x` version of Snap and add this fork as a remote. Follow the steps below to accomplish this.

```
go get -d github.com/intelsdi-x/snap
cd $GOPATH/src/github.com/intelsdi-x/snap
git remote add fork https://github.com/Snap-for-Windows/snap.git
git fetch fork
git checkout -b fork fork/master
```