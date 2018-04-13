# Memory Leak List (Valgrind)

## Author Elvis Popović

## Using Valgrind
valgrind --leak-check=full --track-origins=yes ./akdb test 0

## Verbose option
valgrind -v --leak-check=full --track-origins=yes ./akdb test 0

## Current list of memory leaks

Probable current function: main

akdb: auxi/mempro.c:134: AK_debmod_signal_callback: Assertion `mprotect_sigsegv' failed.

==8025== 

==8025== Process terminating with default action of signal 6 (SIGABRT)

==8025==    at 0x508C428: raise (raise.c:54)

==8025==    by 0x508E029: abort (abort.c:89)

==8025==    by 0x5084BD6: __assert_fail_base (assert.c:92)

==8025==    by 0x5084C81: __assert_fail (assert.c:101)

==8025==    by 0x4023F6: AK_debmod_signal_callback (mempro.c:134)

==8025==    by 0x4E4B38F: ??? (in /lib/x86_64-linux-gnu/libpthread-2.23.so)

==8025== 
==8025== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 81 of 254

==8025==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==8025==    by 0x402F36: AK_malloc (mempro.c:465)

==8025==    by 0x44716F: Ak_Insert_New_Element_For_Update (fileio.c:39)

==8025==    by 0x447E4F: Ak_update_row_from_block (fileio.c:285)

==8025==    by 0x4488CB: Ak_delete_update_segment (fileio.c:451)

==8025==    by 0x448B9E: Ak_update_row (fileio.c:535)

==8025==    by 0x41D981: AK_get_id (id.c:47)

==8025==    by 0x4209B9: Ak_set_constraint_unique (unique.c:148)

==8025==    by 0x45AC45: set_catalog_constraints (main.c:406)

==8025==    by 0x45A2E7: main (main.c:242)

==8025== 

==8025== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 90 of 254

==8025==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==8025==    by 0x402F36: AK_malloc (mempro.c:465)

==8025==    by 0x44716F: Ak_Insert_New_Element_For_Update (fileio.c:39)

==8025==    by 0x4472ED: Ak_Insert_New_Element (fileio.c:75)

==8025==    by 0x407857: AK_create_test_tables (test.c:607)

==8025==    by 0x45A2DD: main (main.c:240)

==8025== 

==8025== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 96 of 254

==8025==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==8025==    by 0x402F36: AK_malloc (mempro.c:465)

==8025==    by 0x446CB3: AK_initialize_new_segment (files.c:52)

==8025==    by 0x40A1F4: AK_create_test_tables (test.c:1128)

==8025==    by 0x45A2DD: main (main.c:240)

==8025== 

==8025== 22,656 bytes in 2 blocks are definitely lost in loss record 198 of 254

==8025==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==8025==    by 0x402F1C: AK_calloc (mempro.c:452)

==8025==    by 0x456172: AK_get_header (table.c:188)

==8025==    by 0x4562BF: AK_get_attr_index (table.c:231)

==8025==    by 0x421574: AK_read_constraint_unique (unique.c:335)

==8025==    by 0x420420: Ak_set_constraint_unique (unique.c:54)

==8025==    by 0x45AC45: set_catalog_constraints (main.c:406)

==8025==    by 0x45A2E7: main (main.c:242)

==8025== 
==8025== 29,440 (5,888 direct, 23,552 indirect) bytes in 8 blocks are definitely lost in loss record 208 of 254

==8025==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==8025==    by 0x402F1C: AK_calloc (mempro.c:452)

==8025==    by 0x45668B: AK_get_row (table.c:297)

==8025==    by 0x41951C: Ak_check_constraint_name (constraint_names.c:56)

==8025==    by 0x41D0D7: AK_set_constraint_not_null (nnull.c:73)

==8025==    by 0x45A897: set_catalog_constraints (main.c:384)

==8025==    by 0x45A2E7: main (main.c:242)

==8025== 

==8025== 52,992 (26,496 direct, 26,496 indirect) bytes in 36 blocks are definitely lost in loss record 245 of 254

==8025==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==8025==    by 0x402F36: AK_malloc (mempro.c:465)

==8025==    by 0x456A5C: AK_get_tuple (table.c:357)

==8025==    by 0x457434: AK_print_table (table.c:561)

==8025==    by 0x408E6B: AK_create_test_tables (test.c:848)

==8025==    by 0x45A2DD: main (main.c:240)

==8025== 
==8025== 191,360 (95,680 direct, 95,680 indirect) bytes in 130 blocks are definitely lost in loss record 249 of 254

==8025==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)

==8025==    by 0x402F36: AK_malloc (mempro.c:465)

==8025==    by 0x456A5C: AK_get_tuple (table.c:357)

==8025==    by 0x457434: AK_print_table (table.c:561)

==8025==    by 0x407875: AK_create_test_tables (test.c:610)

==8025==    by 0x45A2DD: main (main.c:240)

==8025== 

==8025== LEAK SUMMARY:

==8025==    definitely lost: 920,328 bytes in 850 blocks

==8025==    indirectly lost: 774,272 bytes in 1,052 blocks

==8025==      possibly lost: 0 bytes in 0 blocks

==8025==    still reachable: 18,297,874 bytes in 557 blocks

==8025==         suppressed: 0 bytes in 0 blocks

==8025== Reachable blocks (those to which a pointer was found) are not shown.

==8025== To see them, rerun with: --leak-check=full --show-leak-kinds=all

==8025== 

==8025== For counts of detected and suppressed errors, rerun with: -v

==8025== ERROR SUMMARY: 1995700 errors from 185 contexts (suppressed: 0 from 0)