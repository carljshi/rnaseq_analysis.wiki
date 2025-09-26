1. Install basespace client. https://developer.basespace.illumina.com/docs/content/documentation/cli/cli-overview
# Linux
$ wget "https://launch.basespace.illumina.com/CLI/latest/amd64-linux/bs" -O $HOME/bin/bs
# Mac
$ wget "https://launch.basespace.illumina.com/CLI/latest/amd64-osx/bs" -O $HOME/bin/bs
# Windows
$ wget "https://launch.basespace.illumina.com/CLI/latest/amd64-windows/bs.exe" -O bs.exe

if in linux, change file permission
chmod u+x $HOME/bin/bs

Optionally: add bs to PATH

2. When in bs, run the following

bs auth

enter user name and password

bs list projects

identify the project you want to download and find the Project ID

bs download project -id $projectID -0 /directory/to/save