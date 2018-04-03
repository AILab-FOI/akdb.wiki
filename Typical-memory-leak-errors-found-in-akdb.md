Here is code example, written by me, that illustrates what causes memory leaks almost everywhere.  This code 

`

#include <stdio.h>

#include <stdlib.h>

char *F_test(int p)

{

    char *ptr = (char*)malloc(50*sizeof(char));

    if(p>5)

    {

        strncpy(ptr,"THIS IS EXAMPLE",16);

        return ptr;

    }

    else return NULL;

}

int main()

{

    int i;

    for(i=0; i<10; i++)

    {

        if(T_test(i) == NULL)

            printf("%d: I really don't understand\

                    what pointers are.\n",i+1);

        else

            printf("%d: Wish you were here.\n",i);

    }

    char * theySaySo;

    for(i = 0; i < 10; i ++)

    {

        theySaySo = F_test(i);

        if(theySaySo != NULL)

        {

            printf("Message from hater: %s\n", theySaySo);

            free(theySaySo);

        }

        else

            printf("Nothing from hater...\n");

    }

    return 0;

}

`