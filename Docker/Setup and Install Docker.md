
https://docs.docker.com/

```shell

sudo apt-get remove docker docker.io docker-engine


# Verify your Ubuntu version
cat /etc/*release*

# Remove any older versions to ensure clean installation

sudo apt-get remove docker docker-engine docker.io containerd runc

# Update the Repository and install Prerequisites

sudo apt-get update

sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

# Add Docker's official GPG key

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# Verify the GPG Key Fingerpring

sudo apt-key fingerprint 0EBFCD88


docker run docker/whalesay cowsay boo
docker run docker/whalesay cowsay Hello-World!

```