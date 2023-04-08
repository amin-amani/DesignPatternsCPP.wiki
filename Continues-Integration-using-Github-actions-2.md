imagine you have a ready-to-use container in docker hub. so you can use this script to build C++ application and share build artifact 

using github actions


```
name: Build Workflow
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Check Docker Image exists
        id: check_image
        run: echo "::set-output name=image_exists::$(docker manifest inspect ${{ secrets.DOCKER_USERNAME }}/ubuntu-qt5.14:latest >/dev/null 2>&1 && echo true || echo false)"

      - name: Login to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and Push Docker Image
        if: steps.check_image.outputs.image_exists == 'false'
        uses: docker/build-push-action@v2
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/ubuntu-qt5.14:latest

      # Pull the container from Dockerhub
      - name: Pull Docker image
        run: docker pull amiin1364/ubuntu-qt5.14
      
      # Run a command in the container
      - name: Build C++ application
        run: docker run --rm -v $PWD/src:/src -w /src amiin1364/ubuntu-qt5.14 sh -c 
             'mkdir build && cd build && cmake .. && make && rm Makefile *.txt *.cmake && mv cpp/UI . && rm cpp -r && rm CMakeFiles -r'
     # Get the latest release
      - name: Delete latest release
        uses: ame-yu/action-delete-latest-release@v2
        with:
          github_token: ${{ secrets.ACCESS_TOKEN }}


      # Create a release
      - name: Create Release
        uses: actions/create-release@v1
        id: create_release
        env:
          GITHUB_TOKEN: ${{ secrets.ACCESS_TOKEN }}
        with:
          tag_name: v1.0.0 # Replace with the tag name you want to use for the release
          release_name: Release 1.0.0 # Replace with the name you want to use for the release
          body: Release Notes # Replace with any release notes you want to include
          draft: false
          prerelease: false

      # Upload build artifacts to the release
      - name: Upload Build Artifacts
        uses: actions/upload-artifact@v2
        with:
          name: My Build
          path: src/build


# Create a zip archive of the build artifacts
      - name: Create Build Archive
        run: |
          cd src
          zip -r build.zip build

# Attach build artifacts to the release
      - name: Attach Build Artifacts to Release
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.ACCESS_TOKEN }}
        with:
          upload_url: ${{ steps.create_release.outputs.upload_url }}
          asset_path: src/build.zip
          asset_name: UI.zip
          asset_content_type: application/zip
          timeout-minutes: 10 # Increase the timeout value to 10 minutes

```

---------------------------------------------------------------------------------------------------------------------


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