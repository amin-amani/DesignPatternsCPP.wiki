# cmake configure file
if you want to have a auto generated header file contain some project variable.you can make a config.h.in file and write some commands into cmakeList.txt.with this tool u can talk with your code via cmake

add these lines into CMAKELIST.txt
```
##pleas add your project settings.these scripts generates config.h with your parameters
execute_process(
  COMMAND git rev-parse --abbrev-ref HEAD
  WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
  OUTPUT_VARIABLE GIT_BRANCH
  OUTPUT_STRIP_TRAILING_WHITESPACE
)

# Get the latest abbreviated commit hash of the working branch
execute_process(
  COMMAND git log -1 --format=%h
  WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
  OUTPUT_VARIABLE GIT_COMMIT_HASH
  OUTPUT_STRIP_TRAILING_WHITESPACE
)

set(SRC_DIRECTORY ${PROJECT_SOURCE_DIR})
set(myVAR 12.3)
set(CurrentBranch \"${GIT_BRANCH}\" )
set(CurrentCommit \"${GIT_COMMIT_HASH}\")


configure_file ("${CMAKE_CURRENT_SOURCE_DIR}/config.h.in"  "${CMAKE_CURRENT_SOURCE_DIR}/config.h" )


```
make config.h.in  file and add these lines:
```
#define SRC_DIRECTORY @SRC_DIRECTORY@
#define myVAR @myVAR@
#define CurrentBranch @CurrentBranch@
#define CurrentCommit @CurrentCommit@
```

