FROM ubuntu:22.04

# install curl and Node.js 16 (from the README instructions)
run apt-get update && apt-get install -y ca-certificates curl gnupg
run mkdir -p /etc/apt/keyrings
run curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
run echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_16.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list
run apt-get update && apt-get install -y nodejs

#set the working directory
workdir /usr/src/app

#copy package files and install dependencies
copy package*.json ./
run npm install

# copy the rest of the app and build it
copy . .
run npm run build

#install the 'serve' package globally to serve the static files
run npm install -g serve

# expose port 5001
expose 5001

# the command to serve the build folder on port 5001
cmd ["serve", "-s", "build", "-l", "5001"]
