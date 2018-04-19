# Memory Leak List (Valgrind)

## Author Elvis Popović

## Using Valgrind
valgrind --leak-check=full --track-origins=yes ./akdb test 0

## Verbose option
valgrind -v --leak-check=full --track-origins=yes ./akdb test 0

## Current memory leaks - complete list

==23833== 

==23833== HEAP SUMMARY:

==23833==     in use at exit: 18,456,874 bytes in 824 blocks

==23833==   total heap usage: 3,888 allocs, 3,064 frees, 37,119,599 bytes allocated

==23833== 

==23833== 3,060 bytes in 255 blocks are definitely lost in loss record 18 of 38

==23833==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==23833==    by 0x402F36: AK_malloc (mempro.c:465)

==23833==    by 0x44525F: AK_query_mem_AK_malloc (memoman.c:248)

==23833==    by 0x4453F3: AK_memoman_init (memoman.c:300)

==23833==    by 0x45A3DA: main (main.c:197)

==23833== 

==23833== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 19 of 38

==23833==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==23833==    by 0x402F36: AK_malloc (mempro.c:465)

==23833==    by 0x44730C: Ak_Insert_New_Element_For_Update (fileio.c:39)

==23833==    by 0x44748A: Ak_Insert_New_Element (fileio.c:75)

==23833==    by 0x407857: AK_create_test_tables (test.c:607)

==23833==    by 0x45A4A9: main (main.c:240)

==23833== 

==23833== 39,340 bytes in 1 blocks are definitely lost in loss record 26 of 38

==23833==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==23833==    by 0x402F36: AK_malloc (mempro.c:465)

==23833==    by 0x43C470: AK_init_block (dbman.c:615)

==23833==    by 0x43E908: AK_new_extent (dbman.c:1462)

==23833==    by 0x43EC7B: AK_new_segment (dbman.c:1537)

==23833==    by 0x446DE1: AK_initialize_new_segment (files.c:43)

==23833==    by 0x405A1E: AK_create_test_tables (test.c:311)

==23833==    by 0x45A4A9: main (main.c:240)

==23833== 

==23833== 

==23833== 

==23833== LEAK SUMMARY:

==23833==    definitely lost: 279,176 bytes in 263 blocks

==23833==    indirectly lost: 2,944 bytes in 4 blocks

==23833==      possibly lost: 0 bytes in 0 blocks

==23833==    still reachable: 18,174,754 bytes in 557 blocks

==23833==         suppressed: 0 bytes in 0 blocks

==23833== Reachable blocks (those to which a pointer was found) are not shown.

==23833== To see them, rerun with: --leak-check=full --show-leak-kinds=all

==23833== 