We can also format the output by using the iomanip library.

for example, you can use std::setw to allocate space for what you want to print on standard output

```
std::cout<<"Ints"<<std::setw(15)<<"Floats"<<std::setw(15)<<"Doubles"<< "\n";
```

output:

```
Ints         Floats        Doubles
```