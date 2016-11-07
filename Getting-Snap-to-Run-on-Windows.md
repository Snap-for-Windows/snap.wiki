## Initial Setup
(For a video explanation of the Go folder structure, visit: https://www.youtube.com/watch?v=XCsL89YtqCs) 

1. [Install Go](https://golang.org/doc/install) as documented on the official Go installation page.
1. [Install git](https://git-scm.com/download/win)

1. Create a Go Workspace. Basically, create a folder where all your Go projects will be. This can be anywhere on the computer and have any name. Create an environment variable on your machine called GOPATH, and make its value the path to your Go Workspace. For example, mine is: C:\Users\mathe\GoWorkspace.
2. Inside the "Workspace" folder, create \bin and \src directories. The \bin folder is where the compiled executables will be stored, and the \src folder is where the source code will go.
3. Download the snap code from the Github repo and place it inside of the \src folder. The "snap" folder it comes in serves as the project 'namespace', or the uniquely named folder inside the \src folder. 

## Building and "Installing" snapd and snapctl
4. Go inside the \src folder and run the command: go get snap
      - This will download all the dependencies needed to build snapd.go. It may take some time.
5. Cd into the snap folder and run the command: go install
      - This will build the executable and then "install" it by placing it inside the \bin folder created in step #2.
6. Go inside of \cmd\snapctl and do the same thing, using 'go get' and 'go install' to install the snapctl executable.
7. It is a good idea to add the path to the \bin folder to the system's %PATH% environment variable so that the executables can be run from anywhere in the command prompt.

## Next Steps
Run snap as instructed at https://github.com/intelsdi-x/snap#author-a-plugin. You'll have to build and install the test plugins in the same way as described above in order to run them, but the process is the same. 

Note: Using this method produces executables called "snap" and "snapctl". The "snap" executable is really "snapd".