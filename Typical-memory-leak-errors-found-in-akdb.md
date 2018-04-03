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
The following example is checked by Valgrind and no errors have been detected.
It is here for your convenience.
Three dimensional array (two dimensional array of strings):

`

#include <stdio.h>

#include <stdlib.h>

#include <string.h>

int main()
{

    char ***ptrLevel3;

    int i,j;

    /* allocation */

    ptrLevel3 = (char ***)malloc(5*sizeof(char**));

    for(i=0; i<5; i++)

    {

        *(ptrLevel3+i) = (char**)malloc(12*sizeof(char*));

        for(j=0; j<12; j++)

            *((*(ptrLevel3+i))+j) = (char*)malloc(60*sizeof(char));

    }

    /* using like as ordinary array */

    for(i=0; i<5; i++)

        for(j=0; j<12; j++)

            sprintf( ptrLevel3[i][j],"I am string %d:%d.\n",i,j);

    /* using in pointer way */

    sprintf( *((*(ptrLevel3+2)+11)), "I am new string 2:11\n");

    /* read some of them */

    printf("2: 3 - %s",*((*(ptrLevel3+2))+3));

    printf("3:11 - %s",*((*(ptrLevel3+3))+11));

    printf("4: 0 - %s",ptrLevel3[4][0]);

    printf("4:11 - %s",ptrLevel3[4][11]);

    printf("4:11 - %s", *((*(ptrLevel3+4))+11));

    printf("2:11 - %s", *((*(ptrLevel3+2))+11));

    /* deallocation */

    for(i=0; i<5; i++)

    {

        for(j=0; j<12; j++)

            free(*((*(ptrLevel3+i))+j));

        free(*(ptrLevel3+i));

    }

    free(ptrLevel3);

    return 0;
}

`

And here is identical program using array notation:

`

#include <stdio.h>

#include <stdlib.h>

#include <string.h>

int main()

{

    char ***ptrLevel3;

    int i,j;

    /* allocation */

    ptrLevel3 = (char ***)malloc(5*sizeof(char**));

    for(i=0; i<5; i++)

    {

        ptrLevel3[i] = (char**)malloc(12*sizeof(char*));

        for(j=0; j<12; j++)

            ptrLevel3[i][j] = (char*)malloc(60*sizeof(char));
    }

    /* using in pointer way */

    for(i=0; i<5; i++)

        for(j=0; j<12; j++)

            sprintf( *((*(ptrLevel3+i)+j)),"I am string %d:%d.\n",i,j);


    /* using like as ordinary array */

    sprintf( ptrLevel3[2][11], "I am new string 2:11\n");

    /* read some of them */

    printf("2: 3 - %s",*((*(ptrLevel3+2))+3));

    printf("3:11 - %s",*((*(ptrLevel3+3))+11));

    printf("4: 0 - %s",ptrLevel3[4][0]);

    printf("4:11 - %s",ptrLevel3[4][11]);

    printf("4:11 - %s", *((*(ptrLevel3+4))+11));

    printf("2:11 - %s", ptrLevel3[2][11]);

    /* deallocation */

    for(i=0; i<5; i++)

    {

        for(j=0; j<12; j++)

            free(ptrLevel3[i][j]);

        free(ptrLevel3[i]);

    }

    free(ptrLevel3);

    return 0;

}

`