# Memory Leak List (Valgrind)

## Author Elvis Popović

==7174== 12 bytes in 1 blocks are definitely lost in loss record 1 of 531 

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x444D6F: AK_query_mem_AK_malloc (memoman.c:234)

==7174==    by 0x444EFF: AK_memoman_init (memoman.c:287)

==7174==    by 0x459E29: main (main.c:197)

***

==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 11 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)

==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)

==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)

==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)

==7174==    by 0x459EF8: main (main.c:240)

***

==7174== 

==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 76 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)

==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)

==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)

==7174==    by 0x4086FA: AK_create_test_tables (test.c:762)

==7174==    by 0x459EF8: main (main.c:240)

***

==7174== 

==7174== 400 bytes in 2 blocks are definitely lost in loss record 113 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)

==7174==    by 0x421548: AK_read_constraint_unique (unique.c:361)

==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)

==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)

==7174==    by 0x459F02: main (main.c:242)

***

==7174== 


==7174== 736 bytes in 1 blocks are definitely lost in loss record 181 of 531

==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F1C: AK_calloc (mempro.c:452)

==7174==    by 0x4562C4: AK_get_row (table.c:297)

==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)

==7174==    by 0x448776: Ak_update_row (fileio.c:517)

==7174==    by 0x41D68B: AK_get_id (id.c:47)

==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)

==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)

==7174==    by 0x459EF8: main (main.c:240)

***


==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 276 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)

==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)

==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)

==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)

==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)

==7174==    by 0x41D68B: AK_get_id (id.c:47)

==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)

==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)

==7174==    by 0x459EF8: main (main.c:240)

***


==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 361 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)

==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)

==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)

==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)

==7174==    by 0x41D68B: AK_get_id (id.c:47)

==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)

==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)

==7174==    by 0x459EF8: main (main.c:240)

***

==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 362 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x4059FC: AK_create_test_tables (test.c:311)

==7174==    by 0x459EF8: main (main.c:240)

***

==7174== 

==7174== 2,742 (32 direct, 2,710 indirect) bytes in 1 blocks are definitely lost in loss record 369 of 531

==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F1C: AK_calloc (mempro.c:452)

==7174==    by 0x40AFBB: dictionary_new (dictionary.c:132)

==7174==    by 0x420410: Ak_set_constraint_unique (unique.c:92)

==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)

==7174==    by 0x459F02: main (main.c:242)

***

==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 370 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x43E813: AK_create_header (dbman.c:1565)

==7174==    by 0x405838: AK_create_test_tables (test.c:292)

==7174==    by 0x459EF8: main (main.c:240)

***

==7174== 

==7174== 3,200 bytes in 2 blocks are definitely lost in loss record 408 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)

==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)

==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)

==7174==    by 0x455D5C: AK_get_header (table.c:180)

==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)

==7174==    by 0x42123A: AK_read_constraint_unique (unique.c:327)

==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)

==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)

==7174==    by 0x459F02: main (main.c:242)

***


==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 412 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)

==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)

==7174==    by 0x459EF8: main (main.c:240)

***

==7174== 

==7174== 4,416 (736 direct, 3,680 indirect) bytes in 1 blocks are definitely lost in loss record 426 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)

==7174==    by 0x446F7E: Ak_Insert_New_Element (fileio.c:75)

==7174==    by 0x408465: AK_create_test_tables (test.c:725)

==7174==    by 0x459EF8: main (main.c:240)

***


==7174== 7,360 (1,472 direct, 5,888 indirect) bytes in 2 blocks are definitely lost in loss record 446 of 531

==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F1C: AK_calloc (mempro.c:452)

==7174==    by 0x4562C4: AK_get_row (table.c:297)

==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)

==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)

==7174==    by 0x45A3FC: set_catalog_constraints (main.c:375)

==7174==    by 0x459F02: main (main.c:242)

***

==7174== 
==7174== 7,360 (1,472 direct, 5,888 indirect) bytes in 2 blocks are definitely lost in loss record 447 of 531

==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F1C: AK_calloc (mempro.c:452)

==7174==    by 0x4562C4: AK_get_row (table.c:297)

==7174==    by 0x4214EE: AK_read_constraint_unique (unique.c:354)

==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)

==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)

==7174==    by 0x459F02: main (main.c:242)

***


==7174== 8,496 bytes in 1 blocks are definitely lost in loss record 450 of 531

==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F1C: AK_calloc (mempro.c:452)

==7174==    by 0x455DB7: AK_get_header (table.c:188)

==7174==    by 0x456F28: AK_print_table (table.c:540)

==7174==    by 0x409E4D: AK_create_test_tables (test.c:1058)

==7174==    by 0x459EF8: main (main.c:240)

***


==7174== 36,800 (18,400 direct, 18,400 indirect) bytes in 25 blocks are definitely lost in loss record 488 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x456686: AK_get_tuple (table.c:356)

==7174==    by 0x456E30: AK_table_exist (table.c:515)

==7174==    by 0x456EE5: AK_print_table (table.c:536)

==7174==    by 0x40942A: AK_create_test_tables (test.c:899)

==7174==    by 0x459EF8: main (main.c:240)

***


==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 504 of 531

==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==7174==    by 0x402F36: AK_malloc (mempro.c:465)

==7174==    by 0x43BF90: AK_init_block (dbman.c:615)

==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)

==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)

==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)

==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)

==7174==    by 0x459EF8: main (main.c:240)

***


==7174== LEAK SUMMARY:

==7174==    definitely lost: 1,341,188 bytes in 1,185 blocks

==7174==    indirectly lost: 770,358 bytes in 1,054 blocks

==7174==      possibly lost: 0 bytes in 0 blocks

==7174==    still reachable: 18,254,554 bytes in 557 blocks

==7174==         suppressed: 0 bytes in 0 blocks

==7174== Reachable blocks (those to which a pointer was found) are not shown.

==7174== To see them, rerun with: --leak-check=full --show-leak-kinds=all

==7174== 
==7174== For counts of detected and suppressed errors, rerun with: -v

==7174== ERROR SUMMARY: 790023 errors from 463 contexts (suppressed: 0 from 0)