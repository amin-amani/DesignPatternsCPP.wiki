# cmake configure file
if you want to have a auto generated header file contain some project variable.you can make a config.h.in file and write some commands into cmakeList.txt.with this tool u can talk with your code via cmake

add these lines into CMAKELIST.txt
```
##pleas add your project settings.these scripts generates config.h with your parameters
set(SRC_DIRECTORY ${PROJECT_SOURCE_DIR})
set(myVAR 12.3)
```
make config.h.in  file and add these lines:
```
#define SRC_DIRECTORY /home/Sorter
#define myVAR 12.3
```

