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
Here is concrete example from AKDB code (test.c):

```

temp = (AK_header*) AK_create_header("id_prof", TYPE_INT, FREE_INT, FREE_CHAR, FREE_CHAR);

memcpy(t_header2, temp, sizeof ( AK_header));

temp = (AK_header*) AK_create_header("firstname", TYPE_VARCHAR, FREE_INT, FREE_CHAR, FREE_CHAR);

memcpy(t_header2 + 1, temp, sizeof ( AK_header));

temp = (AK_header*) AK_create_header("lastname", TYPE_VARCHAR, FREE_INT, FREE_CHAR, FREE_CHAR);

memcpy(t_header2 + 2, temp, sizeof ( AK_header));

temp = (AK_header*) AK_create_header("tel", TYPE_INT, FREE_INT, FREE_CHAR, FREE_CHAR);

memcpy(t_header2 + 3, temp, sizeof ( AK_header));

temp = (AK_header*) AK_create_header("email", TYPE_VARCHAR, FREE_INT, FREE_CHAR, FREE_CHAR);

memcpy(t_header2 + 4, temp, sizeof ( AK_header));

temp = (AK_header*) AK_create_header("web_page", TYPE_VARCHAR, FREE_INT, FREE_CHAR, FREE_CHAR);

memcpy(t_header2 + 5, temp, sizeof ( AK_header));

memset(t_header2 + 6, 0, MAX_ATTRIBUTES - 6);

```

But function AK_create_header allocates memory that is never deallocated:

```

AK_header* AK_create_header(char* attribute_name, int type, int integrity, 
char *constr_name, char *contr_code)

{

  AK_PRO;
  
  AK_header *catalog_header = (AK_header *)AK_malloc(sizeof (AK_header)); <--- allocation

  memset(catalog_header, 0, sizeof (AK_header));

  //AK_archive_log("AK_create_header", name, type, integrity, constr_name, contr_code); //ARCHIVE_LOG

  Ak_dbg_messg(HIGH, DB_MAN, "AK_create_header: Header: %s, %d\n", attribute_name, strlen(attribute_name));    

  catalog_header->type = type;

  int name_length = strlen(attribute_name);

  memcpy(catalog_header->att_name, attribute_name, name_length);

  ...

  AK_EPI;

  return catalog_header; <--- pointer returned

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

```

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

```