## Setup
> Eventually, there will be a simpler method of installation for production deployment involving precompiled Windows binaries (and potentially a `.msi`), but the manual steps that work for now are listed below. The steps below manually simulate what the current Snap [`Makefile`](https://github.com/intelsdi-x/snap/blob/master/Makefile) does on Unix machines.

1. [Install Go](https://golang.org/doc/install) as documented on the official Go installation page
1. [Install git](https://git-scm.com/download/win)
1. Decide where you want your Go files to reside (a matter of personal preference) and set your [`GOPATH` environment variable](http://www.computerhope.com/issues/ch000549.htm) to reflect your choice
    - The path you choose will contain any Go source code, binaries, and packages involved in your development
1. [Edit the Windows `Path`](http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/) to include Go's `\bin` folder (contained within the path chosen above) so Go executables can be run from anywhere in the command prompt
1. `go get github.com/Masterminds/glide`
1. `go get -d github.com/Snap-for-Windows/snap`
1. `cd %GOPATH%\src\github.com\Snap-for-Windows\snap`
1. `glide install`
    - Installs specific versions of Snap's dependencies
> Note: At the time of this writing, BYU's networks currently have issue contacting some of the repositories for Snap's dependencies. If Glide errors out, try passing your connection through a VPN outside of BYU's networks.
1. `go install`
    - This will build the executable and place it inside Go's `\bin` folder.
1. `cd \cmd\snapctl`
1. `go install`

## Testing
Upon completion of the above commands, if you desire to test that your Go install is fully functional, run the following commands:

1. `go get github.com/golang/example/hello`
1. `hello`

If you see `Hello, Go examples!`, your installation is working.

## Next Steps
Run Snap as instructed [here](https://github.com/intelsdi-x/snap#running-snap) (under the "If you installed snap from binary" section) by running the following commands:

```
mkdir logs
snap --plugin-trust 0 --log-level 1 -o logs
```

Build and install the test plugins as described.

> Using this method produces executables called `snap` and `snapctl`. The `snap` executable is really `snapd`.