##Through install  

The install command will put an executable named `hello` inside the bin directory of our workspace (~/go):  
```~/go/src$ go install github.com/miwik/learngo/hello```  

It can be executed with:  
```~/go/src$ $GOPATH/bin/hello ```  

##Through build

A go program can directly be build with:  
```~/go/src/github.com/miwik/learngo/hello$ go build hello.go```  

It can then be executed with:  
```~/go/src/github.com/miwik/learngo/hello$ ./hello```  

##Build & Execute in one command line

```~/go/src/github.com/miwik/learngo/hello$ go run hello.go```