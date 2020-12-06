
### GPERF installation guid:

git clone https://github.com/gperftools/gperftools

cd gperftools

./autogen.sh

./configure

make

sudo make install


```
#include <gperftools/profiler.h>

ProfilerStart("myprofile.gpf");
//some code
ProfilerStop();
```

pprof --web /home/amin/build-SorterNew-Desktop_Qt_5_14_1_GCC_64bit-Debug/tst/Torch_test TorchTest.prof 


ref:
https://developer.ridgerun.com/wiki/index.php?title=Profiling_with_GPerfTools