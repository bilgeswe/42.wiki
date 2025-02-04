# Library Elements

1. #include <stdio.h> → inside here lies printf function<br/>
2. “” → using a non standart library that is manually created<br/>
3. <> → used in standart libraries (unistd.h or stdio.h)<br/>
4. .h file → header file<br/>
5. #include “library.h” → include the header file<br/>
6. we can have a library inside a library.<br/>
7. ***gcc -o*** app main.c library.c → this line will give us an executable file called app.
8. ./app → runs app
9. gcc -o app library.c main.c → works the same way.

## Practice Code
### main.c
```
#include <stdio.h>
#include "library.h"
int main(void)
{
    printf("%d + %d = %d\n", 4, 5, add(4,5));
    printf("%d - %d = %d\n", 10, 7, sub(10,7));
    return  (0);
}
```

### library.h
```
int add(int x, int  y);
int sub(int x, int  y);
```
### library.c
```int add(int x, int  y)
{
    return  (x + y);
}

int sub(int a, int  b)
{
    return  (a - b);
}
```
Source: https://www.youtube.com/watch?v=x8gsHFBW7zY

# Header Files
**1. Include guard**<br/>
An include guard prevents a header file from being included multiple times in a single compilation unit, which can lead to errors.<br/>
**Example:**
```
#ifndef MYLIBRARY_H
#define MYLIBRARY_H
// Header file content
#endif // MYLIBRARY_H
```
