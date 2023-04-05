imagine you have a ready-to-use container in docker hub. so you can use this script to build C++ application and share build artifact 

using github actions


```
name: My Workflow
on:
  push:
    branches:
      - main

jobs:
  my-job:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      # Pull the amiin1364/ubuntu-qt5.14 container from Dockerhub
      - name: Pull Docker image
        run: docker pull amiin1364/ubuntu-qt5.14

      
      # Run a command in the container
      - name: Run container
        run: docker run --rm -v $PWD/src:/src -w /src amiin1364/ubuntu-qt5.14 sh -c 'mkdir build && cd build && cmake .. && make'
      - name: Upload build artifacts
        uses: actions/upload-artifact@v2
        with:
          name: My Build
          path: src/build
```