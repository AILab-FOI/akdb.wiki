Here is code example, written by me, that illustrates what causes memory leaks almost everywhere.  This code contains at least 3 common pointer manipulation mistakes that cause these memory leakings during application execution.

```

#include <stdio.h>

#include <stdlib.h>

char *F_test(int p)

{

    char *ptr = (char*)malloc(50*sizeof(char)); <=== memory is allocated here

    if(p>5)

    {

        strncpy(ptr,"THIS IS EXAMPLE",16); 

        /*it is resposibility of caller to deallocate memory */
        return ptr; <=== O.K. function returns pointer to caller 

    }

    else return NULL; <== returns NULL but memory remains allocated

}

int main()

{

    int i;

    for(i=0; i<10; i++)

    {

        if(F_test(i) == NULL) <=== checks NULL but never gets pointer to deallocate memory

            printf("%2d: I really don't understand what pointers are.\n",i+1);

        else

            printf("%2d: Same here.\n",i);

    }

    char * theySaySo;

    for(i = 0; i < 10; i ++)

    {

        theySaySo = F_test(i); <=== O.K. Function call returns pointer.

        if(theySaySo != NULL)

        {

            printf("Message from test: %s\n", theySaySo);

            free(theySaySo); <=== O.K. the memory allocated in function is deallocated

        }

        else

            printf("Nothing from test...\n"); <=== but here is still allocated

    }

    return 0;

}

```