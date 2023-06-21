Although your function uses the pass-by reference method, std::thread doesn't recognize it and makes a copy of the variable. After the thread finishes, the value remains unchanged.

```
#include <iostream>
#include <thread>
#include <functional>
int var=0;
void func(int &v)
{
    for(int i=0;i<100;i++)
    {
    std::cout<<"hoo !: "<<(v)--<<std::endl;
    std::this_thread::sleep_for(std::chrono::milliseconds(1000));
    }
}

// Main function for the program

int main() {

    std::thread t(func,var);
    t.detach();
        std::this_thread::sleep_for(std::chrono::milliseconds(2000));
    (var)++;
    std::this_thread::sleep_for(std::chrono::milliseconds(10000));
   return 0;
}

```

pass reference:

```
    std::thread t(func,std::ref(var));
```

Pass with binding method:

```
    auto bind= std::bind(func,std::ref(var));
    std::thread t(bind);
```

