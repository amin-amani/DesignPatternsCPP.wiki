### it all works inside the docker you need these 4 files:

1-ssh key  public and private files

2-integration yaml file

3-Docker file

to create ssh key files in your Linux run `ssh-keygen` it create a folder into your Linux home `/home/sorter1/.ssh` containing these two files

```
id_rsa.pub
id_rsa

``` 
![public key image](https://github.com/amin-amani/DesignPatternsCPP/blob/master/Docs/ssh.png)

add these two files to your repository. then open the .pub file and copy its content.in GitHub goto settings->ssh key add file content as 

public key.

```
FROM ubuntu:latest
MAINTAINER didi1364@gmail.com

ARG DEBIAN_FRONTEND=noninteractive 
RUN apt-get update
RUN apt-get upgrade -y -q
RUN apt -y install cmake git tree

# Create app directory
WORKDIR /usr/src/
COPY src/libs/* ./
COPY src/cpp/* ./
RUN git config --global user.email "email@gmail.com"
RUN git config --global user.name "username"
COPY id_rsa /root/.ssh/id_rsa
COPY id_rsa.pub /root/.ssh/id_rsa.pub

# Set the correct permissions on the private key
RUN chmod 600 /root/.ssh/id_rsa
RUN chmod 600 /root/.ssh/id_rsa.pub
RUN mkdir -p /root/.ssh && \
    chmod 0700 /root/.ssh && \
    ssh-keyscan github.com > /root/.ssh/known_hosts && \
    chmod 0644 /root/.ssh/known_hosts && \
    echo "    StrictHostKeyChecking no" >> /etc/ssh/ssh_config
WORKDIR /usr/Release
RUN git clone git@github.com:amin-amani/SorterUI.git
RUN cp /usr/src/build/UI /usr/Release/SorterUI/Deploy
WORKDIR /usr/Release/SorterUI
RUN git add .
RUN git commit -m "build skip"
RUN git push
```
now you can copy repository content to docker. so inside docker, you can build your application then copy the result into a specific 

folder then push it with "build skip" push comment.

To prevent loop we use this if command:
```
if [[ $(git log --format=%B -n 1 $GITHUB_SHA) == *"build skip"* ]]; then
          echo "Commit message contains 'build skip'. Exiting job."
          exit 0
        fi 
          docker build . --file Dockerfile --tag ubuntu-20.04-qt5.14:amin
```
and it is h whole action script you should put this yaml file in this path `.github/workflows/`
```
name: Build and Test

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v2
      
    - name: docker login
      env:
        DOCKER_USER: ${{secrets.DOCKER_USERNAME}}
        DOCKER_PASSWORD: ${{secrets.DOCKER_ACCESS_TOKEN}}
      run: |
        docker login -u $DOCKER_USER -p $DOCKER_PASSWORD 
    - name: Build the Docker image
      run:  |
        if [[ $(git log --format=%B -n 1 $GITHUB_SHA) == *"build skip"* ]]; then
          echo "Commit message contains 'build skip'. Exiting job."
          exit 0
        fi 
          docker build . --file Dockerfile --tag ubuntu-20.04-qt5.14:amin
      
      
    - name: Upload artifact
      uses: actions/upload-artifact@v2
      with:
        name: UI-binary
        path: Deploy  
```





