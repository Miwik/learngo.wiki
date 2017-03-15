# Ubuntu

Go to https://golang.org/dl/ and download the latest Linux version, then untar it to /usr/local:  
`sudo tar -C /usr/local -xzf goVERSION.linux-amd64.tar.gz`

Export the PATH to the Go binaries:  
`echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.profile && source ~/.profile`