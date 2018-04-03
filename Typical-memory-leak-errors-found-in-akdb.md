Here is code example, written by me, that illustrates what causes memory leaks almost everywhere.  

`

#include <stdio.h>

#include <stdlib.h>

char *I_hateValgrind(int p)

{

    char *ptr = (char*)malloc(50*sizeof(char));

    if(p>5)

    {

        strncpy(ptr,"ABACABA",8);

        return ptr;

    }

    else return NULL;

}

int main()

{

    int i;

    for(i=0; i<10; i++)

    {

        if(I_hateValgrind(i) == NULL)

            printf("%d: I really don't understand\

                    what pointers are.\n",i+1);

        else

            printf("%d: Wish you were here.\n",i);

    }

    char * theySaySo;

    for(i = 0; i < 10; i ++)

    {

        theySaySo = I_hateValgrind(i);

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