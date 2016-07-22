Tested with Ubuntu 14.04.

```bash
################################################################################
# Install Go
################################################################################

# Download Go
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
cd ~/godev/workspace/src/github.com/blue-jay/blueprint

################################################################################
# Set Up MySQL Database
################################################################################

# Install MySQL (and set your root password when prompted)
sudo apt-get install mysql-server-5.6

# Secure MySQL
sudo mysql_secure_installation

# Create a new env.json configuration file
jay env make

# Export environment variable
export JAYCONFIG=$HOME/godev/workspace/src/github.com/blue-jay/blueprint/env.json

# Open env.json in an editor and change the Database.MySQL.Password to match
# the password you created for the MySQL root user

# You may also want to change the Server.HTTPPort in env.json from 80 to 8080
# if you don't want to execute the run command below with sudo

# Apply the initial migration to the database
jay migrate all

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
