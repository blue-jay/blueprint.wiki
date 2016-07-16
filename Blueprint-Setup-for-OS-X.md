Thanks to [ralic](https://github.com/ralic) for these instructions.

```bash
################################################################################
# Install Go using Homebrew
################################################################################

# Install Go
brew install go

# Set PATH and GOPATH
# You could also add these to ~.bash_profile
export PATH=$PATH:/usr/local/opt/go/libexec/bin
export GOPATH=/usr/local/opt/go/libexec/bin

################################################################################
# Install Jay
################################################################################

# Clone Jay
go get github.com/blue-jay/jay

# Build Jay
cd jay
go build 
cp jay /usr/local/bin 

################################################################################
# Download Blueprint
################################################################################

# Clone Blueprint
go get github.com/blue-jay/blueprint

# CD to the blueprint folder

################################################################################
# Set Up MySQL Datbaase
################################################################################

# Create a new env.json configuration file
jay env make

# Export environment variable
export JAYCONFIG=./env.json

# Edit env.json to update the MySQL username and password values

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
