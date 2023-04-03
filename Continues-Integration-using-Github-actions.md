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





