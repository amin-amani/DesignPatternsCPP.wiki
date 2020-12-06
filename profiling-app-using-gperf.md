
### GPERF installation guid:

git clone https://github.com/gperftools/gperftools

cd gperftools

./autogen.sh

./configure

make

sudo make install


```
#include <gperftools/profiler.h>

ProfilerStart("app.prof");
//some code
ProfilerStop();
```

pprof --web /home/app t app.prof 


ref:
https://developer.ridgerun.com/wiki/index.php?title=Profiling_with_GPerfTools