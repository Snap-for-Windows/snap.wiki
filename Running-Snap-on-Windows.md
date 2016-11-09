## Setup
> Eventually, there will be a simpler method of installation for production deployment involving precompiled Windows binaries (and potentially a `.msi`), but the manual steps that work for now are listed below. The steps below manually simulate a portion of what the current Snap [`Makefile`](https://github.com/intelsdi-x/snap/blob/master/Makefile) does on Unix machines.

1. [Install Go](https://golang.org/doc/install) as documented on the official Go installation page
1. [Install git](https://git-scm.com/download/win)
1. [Install Python 2.7](https://www.python.org/downloads/release/python-2712/)
1. Decide where you want your Go files to reside (a matter of personal preference) and set your [`GOPATH` environment variable](http://www.computerhope.com/issues/ch000549.htm) to reflect your choice
    - The path you choose will contain any Go source code, binaries, and packages involved in your development
1. [Edit the Windows `Path`](http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/) to include Go's `\bin` folder (contained within the path chosen above) so Go executables can be run from anywhere in the command prompt
1. `go get github.com/Masterminds/glide`
1. `go get -d github.com/Snap-for-Windows/snap`
1. `cd %GOPATH%\src\github.com\Snap-for-Windows\snap`
1. `glide install`
    - Installs specific versions of Snap's dependencies
1. `go install`
    - This will build the executable and place it inside Go's `\bin` folder.
1. `cd \cmd\snapctl`
1. `go install`

> Note: At the time of this writing, BYU's networks currently have issue contacting some of the repositories for Snap's dependencies. If Glide errors out, try passing your connection through a VPN outside of BYU's networks.

## Testing
After installing and configuring Go, if you wish to test your Go install's functionality, run the following commands:

1. `go get github.com/golang/example/hello`
1. `hello`

If you see `Hello, Go examples!`, your installation is working.

## Next Steps
Run Snap as instructed [here](https://github.com/intelsdi-x/snap#running-snap) by running the following command in a PowerShell prompt:
```
snap -t 0 -l 1
```

In a new PowerShell prompt, run the following command to load a test plugin:
```
snapctl plugin load %GOPATH%\src\github.com\Snap-for-Windows\snap\plugin\snap-plugin-collector-psutil.exe
```

Build and install the test plugins as described.