 Steps required to build Xenia application:
 
 
Install git                           	sudo yum –y install git
 
---
install GoLang
 
 
cd $HOME
wget https://storage.googleapis.com/golang/go1.5.2.linux-amd64.tar.gz
tar -xzf go1.5.2.linux-amd64.tar.gz
 
nano $HOME/.bash_profile
export GOPATH=$HOME/work
export GOROOT=$HOME/go
export GO15VENDOREXPERIMENT=1
export PATH=$PATH:$GOPATH/bin
 
source $HOME/.bash_profile
 
cd $HOME
mkdir work
cd work
mkdir src
 
cd src
mkdir github.com
cd github.com
mkdir coralproject
cd coralproject
 
git clone https://github.com/coralproject/xenia.git
 
 

 

 
 
cd $GOPATH/src/github.com/coralproject/xenia/cmd/xenia
 
go build
 
 
---
 
 
 
 
 
9) Copy the sample connection file into its own file
 
cp /usr/local/go/src/github.com/coralproject/xenia/config/dev.cfg /usr/local/go/src/github.com/coralproject/xenia/config/stage.cfg
 
edit the  /usr/local/go/src/github.com/coralproject/xenia/config/stage.cfg
 
vi /usr/local/go/src/github.com/coralproject/xenia/config/stage.cfg
 
set the following parameters for stage
 
export XENIA_MONGO_HOST=52.70.205.224:27017
export XENIA_MONGO_USER=coral-user
export XENIA_MONGO_AUTHDB=coral
export XENIA_MONGO_DB=coral
 
export XENIA_LOGGING_LEVEL=1
 
export XENIA_XENIA_HOST=:4000
 
# DO NOT PUSH TO REPO
export XENIA_MONGO_PASS=C0ra1Us3rR3adWr!t320071
 
 
 
Please not we will have the following possible environments
 
Dev
QA
Stage
Prod
 
Every file will have different connection strings , we might want to think about how to handle that on Jenkins
 
 
 
Next, Save the file, and source it
 
source $GOPATH/src/github.com/coralproject/xenia/config/stage.cfg
 
Now you can start the service by
 
 
./xenia