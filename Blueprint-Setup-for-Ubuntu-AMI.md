Tested on AWS with Ubuntu 14.04.

```bash
################################################################################
# Install Go
################################################################################

# Download Go (use any of the latest versions)
curl -O https://storage.googleapis.com/golang/go1.6.3.linux-amd64.tar.gz

# Extract Go
tar -xvf go*.tar.gz

# Install Go
sudo mv go /usr/local

# Create a workspace folder
mkdir -p ~/godev/workspace
cd ~/godev/workspace

# Set PATH and GOPATH
# You should also add these to ~/.bash_profile
export GOPATH=$HOME/godev/workspace
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin

################################################################################
# Install Jay
################################################################################

# Install git
sudo apt-get update
sudo apt-get install git

# Download and build Jay
go get github.com/blue-jay/jay

################################################################################
# Download Blueprint
################################################################################

# Download and build Blueprint
go get github.com/blue-jay/blueprint
cd $GOPATH/src/github.com/blue-jay/blueprint

################################################################################
# Set Up MySQL Database
################################################################################

# Download the latest version of mysql-apt-config from: http://repo.mysql.com/
wget http://dev.mysql.com/get/mysql-apt-config_0.7.3-1_all.deb

# Install the package and choose the MySQL version (5.6 or 5.7)
sudo dpkg -i mysql-apt-config*.deb

# Delete the file from disk
rm mysql-apt-config*.deb

# Update the package index
sudo apt-get update

# Install MySQL (and set your root password when prompted)
sudo apt-get install mysql-server

# Secure MySQL
sudo mysql_secure_installation

# Create a new env.json configuration file
jay env make

# Export environment variable
export JAYCONFIG=$GOPATH/src/github.com/blue-jay/blueprint/env.json

# Open env.json in an editor and change the MySQL.Password to match
# the password you created for the MySQL root user

# You may also want to change the Server.HTTPPort in env.json from 80 to 8080
# if you don't want to execute the run command below with sudo

# Apply the initial migration to the database
jay migrate:mysql all

################################################################################
# Start Blueprint Webserver
################################################################################

# Build Blueprint
go build

# Run Blueprint
sudo ./blueprint

# Open browser
open http://localhost
```
