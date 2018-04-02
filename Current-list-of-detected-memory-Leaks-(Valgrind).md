# Memory Leak List (Valgrind)
==7174== 12 bytes in 1 blocks are definitely lost in loss record 1 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x444D6F: AK_query_mem_AK_malloc (memoman.c:234)
==7174==    by 0x444EFF: AK_memoman_init (memoman.c:287)
==7174==    by 0x459E29: main (main.c:197)
==7174== 
==7174== 12 bytes in 1 blocks are definitely lost in loss record 2 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x444D7D: AK_query_mem_AK_malloc (memoman.c:235)
==7174==    by 0x444EFF: AK_memoman_init (memoman.c:287)
==7174==    by 0x459E29: main (main.c:197)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 11 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 12 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405B5C: AK_create_test_tables (test.c:328)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 13 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405B5C: AK_create_test_tables (test.c:328)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 14 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405C82: AK_create_test_tables (test.c:339)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 15 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405C82: AK_create_test_tables (test.c:339)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 16 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405DA8: AK_create_test_tables (test.c:350)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 17 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405DA8: AK_create_test_tables (test.c:350)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 18 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405ECE: AK_create_test_tables (test.c:361)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 19 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405ECE: AK_create_test_tables (test.c:361)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 20 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405FF4: AK_create_test_tables (test.c:372)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 21 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x405FF4: AK_create_test_tables (test.c:372)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 22 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40611A: AK_create_test_tables (test.c:383)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 23 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40611A: AK_create_test_tables (test.c:383)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 24 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406240: AK_create_test_tables (test.c:394)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 25 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406240: AK_create_test_tables (test.c:394)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 26 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406366: AK_create_test_tables (test.c:405)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 27 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406366: AK_create_test_tables (test.c:405)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 28 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40648C: AK_create_test_tables (test.c:416)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 29 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40648C: AK_create_test_tables (test.c:416)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 30 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4065B2: AK_create_test_tables (test.c:427)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 31 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4065B2: AK_create_test_tables (test.c:427)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 32 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4066D8: AK_create_test_tables (test.c:438)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 33 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4066D8: AK_create_test_tables (test.c:438)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 34 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4067FE: AK_create_test_tables (test.c:449)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 35 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4067FE: AK_create_test_tables (test.c:449)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 36 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406924: AK_create_test_tables (test.c:460)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 37 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406924: AK_create_test_tables (test.c:460)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 38 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406A4A: AK_create_test_tables (test.c:471)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 39 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406A4A: AK_create_test_tables (test.c:471)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 40 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406B70: AK_create_test_tables (test.c:482)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 41 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406B70: AK_create_test_tables (test.c:482)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 42 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406C96: AK_create_test_tables (test.c:493)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 43 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406C96: AK_create_test_tables (test.c:493)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 44 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406DBC: AK_create_test_tables (test.c:504)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 45 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406DBC: AK_create_test_tables (test.c:504)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 46 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406EE2: AK_create_test_tables (test.c:515)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 47 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x406EE2: AK_create_test_tables (test.c:515)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 48 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407008: AK_create_test_tables (test.c:526)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 49 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407008: AK_create_test_tables (test.c:526)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 50 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40712E: AK_create_test_tables (test.c:537)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 51 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40712E: AK_create_test_tables (test.c:537)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 52 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407254: AK_create_test_tables (test.c:548)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 53 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407254: AK_create_test_tables (test.c:548)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 54 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40737A: AK_create_test_tables (test.c:559)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 55 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40737A: AK_create_test_tables (test.c:559)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 56 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4074A0: AK_create_test_tables (test.c:570)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 57 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4074A0: AK_create_test_tables (test.c:570)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 58 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4075C6: AK_create_test_tables (test.c:581)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 59 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4075C6: AK_create_test_tables (test.c:581)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 60 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4076EC: AK_create_test_tables (test.c:592)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 61 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4076EC: AK_create_test_tables (test.c:592)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 62 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407812: AK_create_test_tables (test.c:603)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 63 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407812: AK_create_test_tables (test.c:603)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 64 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 65 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407B7C: AK_create_test_tables (test.c:646)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 66 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407C9B: AK_create_test_tables (test.c:656)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 67 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407DBA: AK_create_test_tables (test.c:666)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 68 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407ED9: AK_create_test_tables (test.c:676)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 69 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407FF8: AK_create_test_tables (test.c:686)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 70 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408117: AK_create_test_tables (test.c:696)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 71 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408236: AK_create_test_tables (test.c:706)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 72 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408355: AK_create_test_tables (test.c:716)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 73 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408474: AK_create_test_tables (test.c:726)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 74 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 75 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4086FA: AK_create_test_tables (test.c:762)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 76 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4086FA: AK_create_test_tables (test.c:762)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 77 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4087C9: AK_create_test_tables (test.c:770)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 78 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4087C9: AK_create_test_tables (test.c:770)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 79 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408898: AK_create_test_tables (test.c:778)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 80 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408898: AK_create_test_tables (test.c:778)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 81 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408967: AK_create_test_tables (test.c:786)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 82 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408967: AK_create_test_tables (test.c:786)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 83 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408A36: AK_create_test_tables (test.c:794)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 84 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408A36: AK_create_test_tables (test.c:794)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 85 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408B05: AK_create_test_tables (test.c:802)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 86 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408B05: AK_create_test_tables (test.c:802)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 87 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408BD4: AK_create_test_tables (test.c:810)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 88 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408BD4: AK_create_test_tables (test.c:810)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 89 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408CA3: AK_create_test_tables (test.c:818)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 90 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408CA3: AK_create_test_tables (test.c:818)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 91 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408D72: AK_create_test_tables (test.c:826)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 92 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408D72: AK_create_test_tables (test.c:826)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 93 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 94 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4090CD: AK_create_test_tables (test.c:867)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 95 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4091E7: AK_create_test_tables (test.c:877)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 96 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409301: AK_create_test_tables (test.c:887)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 97 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40941B: AK_create_test_tables (test.c:897)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 98 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 99 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 100 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409BC0: AK_create_test_tables (test.c:1012)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 101 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409BC0: AK_create_test_tables (test.c:1012)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 102 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409C58: AK_create_test_tables (test.c:1019)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 103 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409C58: AK_create_test_tables (test.c:1019)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 104 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409CFF: AK_create_test_tables (test.c:1026)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 105 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409CFF: AK_create_test_tables (test.c:1026)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 106 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409D97: AK_create_test_tables (test.c:1041)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 107 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409D97: AK_create_test_tables (test.c:1041)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 108 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409E3E: AK_create_test_tables (test.c:1048)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 109 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409E3E: AK_create_test_tables (test.c:1048)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 200 bytes in 1 blocks are definitely lost in loss record 110 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414420: AK_add_to_redolog (redo_log.c:51)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 400 bytes in 2 blocks are definitely lost in loss record 113 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x421548: AK_read_constraint_unique (unique.c:361)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 400 bytes in 2 blocks are definitely lost in loss record 114 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x421568: AK_read_constraint_unique (unique.c:365)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 400 bytes in 2 blocks are definitely lost in loss record 115 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x421548: AK_read_constraint_unique (unique.c:361)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A846: set_catalog_constraints (main.c:404)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 400 bytes in 2 blocks are definitely lost in loss record 116 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x421568: AK_read_constraint_unique (unique.c:365)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A846: set_catalog_constraints (main.c:404)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 119 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407B7C: AK_create_test_tables (test.c:646)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 120 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407C9B: AK_create_test_tables (test.c:656)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 121 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407DBA: AK_create_test_tables (test.c:666)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 122 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407ED9: AK_create_test_tables (test.c:676)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 123 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x407FF8: AK_create_test_tables (test.c:686)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 124 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408117: AK_create_test_tables (test.c:696)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 125 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408236: AK_create_test_tables (test.c:706)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 126 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408355: AK_create_test_tables (test.c:716)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 127 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x408474: AK_create_test_tables (test.c:726)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 128 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4090CD: AK_create_test_tables (test.c:867)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 129 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x4091E7: AK_create_test_tables (test.c:877)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 130 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x409301: AK_create_test_tables (test.c:887)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 131 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x414A3C: AK_check_attributes (redo_log.c:151)
==7174==    by 0x414644: AK_add_to_redolog (redo_log.c:81)
==7174==    by 0x44745C: Ak_insert_row (fileio.c:159)
==7174==    by 0x40941B: AK_create_test_tables (test.c:897)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 132 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x421548: AK_read_constraint_unique (unique.c:361)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A860: set_catalog_constraints (main.c:406)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 600 bytes in 3 blocks are definitely lost in loss record 133 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x421568: AK_read_constraint_unique (unique.c:365)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A860: set_catalog_constraints (main.c:406)
==7174==    by 0x459F02: main (main.c:242)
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
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 182 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 183 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 184 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x405B5C: AK_create_test_tables (test.c:328)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 185 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x405C82: AK_create_test_tables (test.c:339)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 186 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x405DA8: AK_create_test_tables (test.c:350)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 187 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x405ECE: AK_create_test_tables (test.c:361)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 188 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x405FF4: AK_create_test_tables (test.c:372)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 189 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x40611A: AK_create_test_tables (test.c:383)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 190 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406240: AK_create_test_tables (test.c:394)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 191 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406366: AK_create_test_tables (test.c:405)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 192 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x40648C: AK_create_test_tables (test.c:416)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 193 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4065B2: AK_create_test_tables (test.c:427)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 194 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4066D8: AK_create_test_tables (test.c:438)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 195 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4067FE: AK_create_test_tables (test.c:449)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 196 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406924: AK_create_test_tables (test.c:460)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 197 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406A4A: AK_create_test_tables (test.c:471)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 198 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406B70: AK_create_test_tables (test.c:482)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 199 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406C96: AK_create_test_tables (test.c:493)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 200 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406DBC: AK_create_test_tables (test.c:504)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 201 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x406EE2: AK_create_test_tables (test.c:515)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 202 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407008: AK_create_test_tables (test.c:526)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 203 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x40712E: AK_create_test_tables (test.c:537)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 204 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407254: AK_create_test_tables (test.c:548)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 205 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x40737A: AK_create_test_tables (test.c:559)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 206 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4074A0: AK_create_test_tables (test.c:570)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 207 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4075C6: AK_create_test_tables (test.c:581)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 208 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4076EC: AK_create_test_tables (test.c:592)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 209 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407812: AK_create_test_tables (test.c:603)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 210 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)
==7174==    by 0x448776: Ak_update_row (fileio.c:517)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 211 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 212 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 213 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407B7C: AK_create_test_tables (test.c:646)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 214 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407C9B: AK_create_test_tables (test.c:656)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 215 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407DBA: AK_create_test_tables (test.c:666)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 216 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407ED9: AK_create_test_tables (test.c:676)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 217 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x407FF8: AK_create_test_tables (test.c:686)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 218 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408117: AK_create_test_tables (test.c:696)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 219 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408236: AK_create_test_tables (test.c:706)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 220 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408355: AK_create_test_tables (test.c:716)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 221 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408474: AK_create_test_tables (test.c:726)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 222 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)
==7174==    by 0x448776: Ak_update_row (fileio.c:517)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 223 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 224 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 225 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4086FA: AK_create_test_tables (test.c:762)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 226 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4087C9: AK_create_test_tables (test.c:770)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 227 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408898: AK_create_test_tables (test.c:778)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 228 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408967: AK_create_test_tables (test.c:786)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 229 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408A36: AK_create_test_tables (test.c:794)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 230 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408B05: AK_create_test_tables (test.c:802)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 231 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408BD4: AK_create_test_tables (test.c:810)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 232 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408CA3: AK_create_test_tables (test.c:818)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 233 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x408D72: AK_create_test_tables (test.c:826)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 234 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)
==7174==    by 0x448776: Ak_update_row (fileio.c:517)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 235 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 236 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 237 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4090CD: AK_create_test_tables (test.c:867)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 238 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4091E7: AK_create_test_tables (test.c:877)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 239 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409301: AK_create_test_tables (test.c:887)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 240 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x40941B: AK_create_test_tables (test.c:897)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 241 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)
==7174==    by 0x448776: Ak_update_row (fileio.c:517)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 242 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 243 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 244 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4095C9: AK_create_test_tables (test.c:929)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 245 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409659: AK_create_test_tables (test.c:936)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 246 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4096E9: AK_create_test_tables (test.c:943)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 247 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409779: AK_create_test_tables (test.c:950)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 248 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409809: AK_create_test_tables (test.c:957)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 249 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409899: AK_create_test_tables (test.c:964)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 250 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409929: AK_create_test_tables (test.c:971)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 251 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4099AA: AK_create_test_tables (test.c:979)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 252 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)
==7174==    by 0x448776: Ak_update_row (fileio.c:517)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 253 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 254 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 255 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409BC0: AK_create_test_tables (test.c:1012)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 256 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409C58: AK_create_test_tables (test.c:1019)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 257 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409CFF: AK_create_test_tables (test.c:1026)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 258 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409D97: AK_create_test_tables (test.c:1041)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 259 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x409E3E: AK_create_test_tables (test.c:1048)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 260 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419EE4: AK_reference_check_restricion (reference.c:177)
==7174==    by 0x448776: Ak_update_row (fileio.c:517)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 261 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x419C52: AK_reference_check_if_update_needed (reference.c:142)
==7174==    by 0x4487C0: Ak_update_row (fileio.c:527)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 736 bytes in 1 blocks are definitely lost in loss record 262 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41AA81: AK_reference_check_entry (reference.c:372)
==7174==    by 0x44746B: Ak_insert_row (fileio.c:161)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 800 bytes in 4 blocks are definitely lost in loss record 263 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x420521: Ak_set_constraint_unique (unique.c:112)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 800 bytes in 4 blocks are definitely lost in loss record 264 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x420533: Ak_set_constraint_unique (unique.c:112)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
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
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 277 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 278 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x405B5C: AK_create_test_tables (test.c:328)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 279 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x405C82: AK_create_test_tables (test.c:339)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 280 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x405DA8: AK_create_test_tables (test.c:350)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 281 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x405ECE: AK_create_test_tables (test.c:361)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 282 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x405FF4: AK_create_test_tables (test.c:372)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 283 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x40611A: AK_create_test_tables (test.c:383)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 284 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406240: AK_create_test_tables (test.c:394)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 285 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406366: AK_create_test_tables (test.c:405)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 286 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x40648C: AK_create_test_tables (test.c:416)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 287 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4065B2: AK_create_test_tables (test.c:427)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 288 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4066D8: AK_create_test_tables (test.c:438)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 289 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4067FE: AK_create_test_tables (test.c:449)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 290 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406924: AK_create_test_tables (test.c:460)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 291 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406A4A: AK_create_test_tables (test.c:471)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 292 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406B70: AK_create_test_tables (test.c:482)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 293 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406C96: AK_create_test_tables (test.c:493)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 294 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406DBC: AK_create_test_tables (test.c:504)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 295 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x406EE2: AK_create_test_tables (test.c:515)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 296 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407008: AK_create_test_tables (test.c:526)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 297 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x40712E: AK_create_test_tables (test.c:537)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 298 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407254: AK_create_test_tables (test.c:548)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 299 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x40737A: AK_create_test_tables (test.c:559)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 300 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4074A0: AK_create_test_tables (test.c:570)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 301 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4075C6: AK_create_test_tables (test.c:581)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 302 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4076EC: AK_create_test_tables (test.c:592)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 303 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407812: AK_create_test_tables (test.c:603)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 304 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x407821: AK_create_test_tables (test.c:605)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 305 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 306 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 307 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407B7C: AK_create_test_tables (test.c:646)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 308 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407C9B: AK_create_test_tables (test.c:656)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 309 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407DBA: AK_create_test_tables (test.c:666)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 310 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407ED9: AK_create_test_tables (test.c:676)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 311 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x407FF8: AK_create_test_tables (test.c:686)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 312 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408117: AK_create_test_tables (test.c:696)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 313 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408236: AK_create_test_tables (test.c:706)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 314 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408355: AK_create_test_tables (test.c:716)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 315 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408474: AK_create_test_tables (test.c:726)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 316 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x408483: AK_create_test_tables (test.c:728)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 317 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 318 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 319 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4086FA: AK_create_test_tables (test.c:762)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 320 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4087C9: AK_create_test_tables (test.c:770)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 321 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408898: AK_create_test_tables (test.c:778)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 322 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408967: AK_create_test_tables (test.c:786)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 323 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408A36: AK_create_test_tables (test.c:794)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 324 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408B05: AK_create_test_tables (test.c:802)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 325 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408BD4: AK_create_test_tables (test.c:810)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 326 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408CA3: AK_create_test_tables (test.c:818)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 327 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x408D72: AK_create_test_tables (test.c:826)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 328 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x408D81: AK_create_test_tables (test.c:828)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 329 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 330 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 331 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4090CD: AK_create_test_tables (test.c:867)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 332 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4091E7: AK_create_test_tables (test.c:877)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 333 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409301: AK_create_test_tables (test.c:887)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 334 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x40941B: AK_create_test_tables (test.c:897)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 335 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x40942A: AK_create_test_tables (test.c:899)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 336 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 337 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 338 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4095C9: AK_create_test_tables (test.c:929)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 339 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409659: AK_create_test_tables (test.c:936)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 340 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4096E9: AK_create_test_tables (test.c:943)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 341 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409779: AK_create_test_tables (test.c:950)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 342 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409809: AK_create_test_tables (test.c:957)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 343 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409899: AK_create_test_tables (test.c:964)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 344 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409929: AK_create_test_tables (test.c:971)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 345 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4099AA: AK_create_test_tables (test.c:979)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 346 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x4099B9: AK_create_test_tables (test.c:981)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 347 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 348 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 349 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409BC0: AK_create_test_tables (test.c:1012)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 350 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409C58: AK_create_test_tables (test.c:1019)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 351 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409CFF: AK_create_test_tables (test.c:1026)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 352 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409D97: AK_create_test_tables (test.c:1041)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 353 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x409E3E: AK_create_test_tables (test.c:1048)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 354 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x409E4D: AK_create_test_tables (test.c:1058)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 355 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44843C: Ak_delete_update_segment (fileio.c:428)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 1 blocks are definitely lost in loss record 356 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x44754A: Ak_insert_row (fileio.c:179)
==7174==    by 0x4469E4: AK_initialize_new_segment (files.c:60)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 1,600 bytes in 8 blocks are definitely lost in loss record 357 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x4204D3: Ak_set_constraint_unique (unique.c:106)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 1,600 bytes in 8 blocks are definitely lost in loss record 358 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x45698D: AK_tuple_to_string (table.c:402)
==7174==    by 0x4204F3: Ak_set_constraint_unique (unique.c:110)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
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
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 362 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x4059FC: AK_create_test_tables (test.c:311)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 363 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)
==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 364 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)
==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 365 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)
==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 366 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)
==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 367 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)
==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,208 (736 direct, 1,472 indirect) bytes in 1 blocks are definitely lost in loss record 368 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x447AA6: Ak_update_row_from_block (fileio.c:280)
==7174==    by 0x448522: Ak_delete_update_segment (fileio.c:447)
==7174==    by 0x4487E6: Ak_update_row (fileio.c:530)
==7174==    by 0x41D68B: AK_get_id (id.c:47)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,742 (32 direct, 2,710 indirect) bytes in 1 blocks are definitely lost in loss record 369 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x40AFBB: dictionary_new (dictionary.c:132)
==7174==    by 0x420410: Ak_set_constraint_unique (unique.c:92)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 370 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x405838: AK_create_test_tables (test.c:292)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 371 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x40587C: AK_create_test_tables (test.c:294)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 372 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x4058C6: AK_create_test_tables (test.c:296)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 373 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x405910: AK_create_test_tables (test.c:298)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 374 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x40595A: AK_create_test_tables (test.c:300)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 375 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x407840: AK_create_test_tables (test.c:613)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 376 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x407884: AK_create_test_tables (test.c:615)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 377 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x4078CE: AK_create_test_tables (test.c:617)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 378 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x407918: AK_create_test_tables (test.c:619)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 379 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x407962: AK_create_test_tables (test.c:621)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 380 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x4079AC: AK_create_test_tables (test.c:623)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 381 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x4084A2: AK_create_test_tables (test.c:735)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 382 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x4084E6: AK_create_test_tables (test.c:737)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 383 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408530: AK_create_test_tables (test.c:739)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 384 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x40857A: AK_create_test_tables (test.c:741)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 385 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408DA0: AK_create_test_tables (test.c:836)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 386 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408DE4: AK_create_test_tables (test.c:838)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 387 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408E2E: AK_create_test_tables (test.c:840)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 388 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408E78: AK_create_test_tables (test.c:842)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 389 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408EC2: AK_create_test_tables (test.c:844)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 390 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x408F0C: AK_create_test_tables (test.c:846)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 391 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409449: AK_create_test_tables (test.c:907)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 392 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x40948D: AK_create_test_tables (test.c:909)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 393 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x4099D8: AK_create_test_tables (test.c:989)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 394 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409A1C: AK_create_test_tables (test.c:991)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 395 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409A66: AK_create_test_tables (test.c:993)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 396 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409E6C: AK_create_test_tables (test.c:1070)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 397 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409EB0: AK_create_test_tables (test.c:1072)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 398 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409EFA: AK_create_test_tables (test.c:1074)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 399 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409F44: AK_create_test_tables (test.c:1076)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,832 bytes in 1 blocks are definitely lost in loss record 400 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43E813: AK_create_header (dbman.c:1565)
==7174==    by 0x409F8E: AK_create_test_tables (test.c:1078)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 2,944 (736 direct, 2,208 indirect) bytes in 1 blocks are definitely lost in loss record 407 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x446F7E: Ak_Insert_New_Element (fileio.c:75)
==7174==    by 0x408D63: AK_create_test_tables (test.c:825)
==7174==    by 0x459EF8: main (main.c:240)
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
==7174== 
==7174== 3,200 bytes in 2 blocks are definitely lost in loss record 409 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x420381: Ak_set_constraint_unique (unique.c:80)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,200 bytes in 2 blocks are definitely lost in loss record 410 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x42123A: AK_read_constraint_unique (unique.c:327)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A846: set_catalog_constraints (main.c:404)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,200 bytes in 2 blocks are definitely lost in loss record 411 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x445578: AK_get_segment_addresses_internal (memoman.c:526)
==7174==    by 0x4454AF: AK_get_segment_addresses (memoman.c:501)
==7174==    by 0x445B8C: AK_get_table_addresses (memoman.c:618)
==7174==    by 0x455D5C: AK_get_header (table.c:180)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x42123A: AK_read_constraint_unique (unique.c:327)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A860: set_catalog_constraints (main.c:406)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 412 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 413 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x446F7E: Ak_Insert_New_Element (fileio.c:75)
==7174==    by 0x407803: AK_create_test_tables (test.c:602)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 414 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 415 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 416 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 417 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 418 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 419 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446944: AK_initialize_new_segment (files.c:52)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 420 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A3E2: set_catalog_constraints (main.c:374)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 421 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x421041: AK_read_constraint_unique (unique.c:313)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 422 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x4201B7: Ak_set_constraint_unique (unique.c:67)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 423 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x421041: AK_read_constraint_unique (unique.c:313)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A846: set_catalog_constraints (main.c:404)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 424 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x4214EE: AK_read_constraint_unique (unique.c:354)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A846: set_catalog_constraints (main.c:404)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 3,680 (736 direct, 2,944 indirect) bytes in 1 blocks are definitely lost in loss record 425 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x421041: AK_read_constraint_unique (unique.c:313)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A860: set_catalog_constraints (main.c:406)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 4,416 (736 direct, 3,680 indirect) bytes in 1 blocks are definitely lost in loss record 426 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x446F7E: Ak_Insert_New_Element (fileio.c:75)
==7174==    by 0x408465: AK_create_test_tables (test.c:725)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 4,416 (736 direct, 3,680 indirect) bytes in 1 blocks are definitely lost in loss record 427 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x446E00: Ak_Insert_New_Element_For_Update (fileio.c:39)
==7174==    by 0x446F7E: Ak_Insert_New_Element (fileio.c:75)
==7174==    by 0x40940C: AK_create_test_tables (test.c:896)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,664 bytes in 1 blocks are definitely lost in loss record 435 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x4099B9: AK_create_test_tables (test.c:981)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 439 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 440 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 441 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 442 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 443 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 444 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 5,888 (736 direct, 5,152 indirect) bytes in 1 blocks are definitely lost in loss record 445 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41D5EC: AK_get_id (id.c:41)
==7174==    by 0x4468C3: AK_initialize_new_segment (files.c:38)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 7,360 (1,472 direct, 5,888 indirect) bytes in 2 blocks are definitely lost in loss record 446 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A3FC: set_catalog_constraints (main.c:375)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 7,360 (1,472 direct, 5,888 indirect) bytes in 2 blocks are definitely lost in loss record 447 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x4214EE: AK_read_constraint_unique (unique.c:354)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 7,360 (1,472 direct, 5,888 indirect) bytes in 2 blocks are definitely lost in loss record 448 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x4214EE: AK_read_constraint_unique (unique.c:354)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A860: set_catalog_constraints (main.c:406)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 8,496 bytes in 1 blocks are definitely lost in loss record 450 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x409E4D: AK_create_test_tables (test.c:1058)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 11,040 (2,208 direct, 8,832 indirect) bytes in 3 blocks are definitely lost in loss record 452 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A416: set_catalog_constraints (main.c:376)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 11,328 bytes in 1 blocks are definitely lost in loss record 453 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x408D81: AK_create_test_tables (test.c:828)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 14,160 bytes in 1 blocks are definitely lost in loss record 455 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x407821: AK_create_test_tables (test.c:605)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 14,720 (2,944 direct, 11,776 indirect) bytes in 4 blocks are definitely lost in loss record 458 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A430: set_catalog_constraints (main.c:378)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 16,992 bytes in 1 blocks are definitely lost in loss record 461 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x408483: AK_create_test_tables (test.c:728)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 16,992 bytes in 1 blocks are definitely lost in loss record 462 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x456F28: AK_print_table (table.c:540)
==7174==    by 0x40942A: AK_create_test_tables (test.c:899)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 18,400 (3,680 direct, 14,720 indirect) bytes in 5 blocks are definitely lost in loss record 466 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A44A: set_catalog_constraints (main.c:379)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 18,400 (3,680 direct, 14,720 indirect) bytes in 5 blocks are definitely lost in loss record 467 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x420479: Ak_set_constraint_unique (unique.c:100)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 22,080 (4,416 direct, 17,664 indirect) bytes in 6 blocks are definitely lost in loss record 473 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A464: set_catalog_constraints (main.c:380)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 22,656 bytes in 2 blocks are definitely lost in loss record 474 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x42123A: AK_read_constraint_unique (unique.c:327)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 22,656 bytes in 2 blocks are definitely lost in loss record 475 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x420381: Ak_set_constraint_unique (unique.c:80)
==7174==    by 0x45A6F8: set_catalog_constraints (main.c:397)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 22,656 bytes in 2 blocks are definitely lost in loss record 476 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x42123A: AK_read_constraint_unique (unique.c:327)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A846: set_catalog_constraints (main.c:404)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 22,656 bytes in 2 blocks are definitely lost in loss record 477 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x455DB7: AK_get_header (table.c:188)
==7174==    by 0x455EF8: AK_get_attr_index (table.c:231)
==7174==    by 0x42123A: AK_read_constraint_unique (unique.c:327)
==7174==    by 0x42012A: Ak_set_constraint_unique (unique.c:54)
==7174==    by 0x45A860: set_catalog_constraints (main.c:406)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 25,760 (5,152 direct, 20,608 indirect) bytes in 7 blocks are definitely lost in loss record 480 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A47E: set_catalog_constraints (main.c:382)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 29,440 (5,888 direct, 23,552 indirect) bytes in 8 blocks are definitely lost in loss record 482 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A498: set_catalog_constraints (main.c:383)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 32,384 (16,192 direct, 16,192 indirect) bytes in 22 blocks are definitely lost in loss record 483 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x456E30: AK_table_exist (table.c:515)
==7174==    by 0x456EE5: AK_print_table (table.c:536)
==7174==    by 0x407821: AK_create_test_tables (test.c:605)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 33,120 (6,624 direct, 26,496 indirect) bytes in 9 blocks are definitely lost in loss record 484 of 531
==7174==    at 0x4C2FB55: calloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F1C: AK_calloc (mempro.c:452)
==7174==    by 0x4562C4: AK_get_row (table.c:297)
==7174==    by 0x41CF9F: AK_read_constraint_not_null (nnull.c:118)
==7174==    by 0x41CCDA: AK_set_constraint_not_null (nnull.c:40)
==7174==    by 0x45A4B2: set_catalog_constraints (main.c:384)
==7174==    by 0x459F02: main (main.c:242)
==7174== 
==7174== 33,856 (16,928 direct, 16,928 indirect) bytes in 23 blocks are definitely lost in loss record 485 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x456E30: AK_table_exist (table.c:515)
==7174==    by 0x456EE5: AK_print_table (table.c:536)
==7174==    by 0x408483: AK_create_test_tables (test.c:728)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 35,328 (17,664 direct, 17,664 indirect) bytes in 24 blocks are definitely lost in loss record 487 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x456E30: AK_table_exist (table.c:515)
==7174==    by 0x456EE5: AK_print_table (table.c:536)
==7174==    by 0x408D81: AK_create_test_tables (test.c:828)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 36,800 (18,400 direct, 18,400 indirect) bytes in 25 blocks are definitely lost in loss record 488 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x456E30: AK_table_exist (table.c:515)
==7174==    by 0x456EE5: AK_print_table (table.c:536)
==7174==    by 0x40942A: AK_create_test_tables (test.c:899)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 38,272 (19,136 direct, 19,136 indirect) bytes in 26 blocks are definitely lost in loss record 489 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x456E30: AK_table_exist (table.c:515)
==7174==    by 0x456EE5: AK_print_table (table.c:536)
==7174==    by 0x4099B9: AK_create_test_tables (test.c:981)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 504 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x4059CA: AK_create_test_tables (test.c:306)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 505 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x407A1C: AK_create_test_tables (test.c:629)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 506 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x4085EA: AK_create_test_tables (test.c:747)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 507 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x408F7C: AK_create_test_tables (test.c:851)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 508 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x4094FD: AK_create_test_tables (test.c:915)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 509 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x409AD6: AK_create_test_tables (test.c:999)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,340 bytes in 1 blocks are definitely lost in loss record 510 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x43BF90: AK_init_block (dbman.c:615)
==7174==    by 0x43E428: AK_new_extent (dbman.c:1462)
==7174==    by 0x43E79B: AK_new_segment (dbman.c:1537)
==7174==    by 0x4468ED: AK_initialize_new_segment (files.c:43)
==7174==    by 0x409FFE: AK_create_test_tables (test.c:1084)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 39,744 (19,872 direct, 19,872 indirect) bytes in 27 blocks are definitely lost in loss record 511 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x456E30: AK_table_exist (table.c:515)
==7174==    by 0x456EE5: AK_print_table (table.c:536)
==7174==    by 0x409E4D: AK_create_test_tables (test.c:1058)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 44,160 (22,080 direct, 22,080 indirect) bytes in 30 blocks are definitely lost in loss record 512 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x45704F: AK_print_table (table.c:558)
==7174==    by 0x409E4D: AK_create_test_tables (test.c:1058)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 47,104 (23,552 direct, 23,552 indirect) bytes in 32 blocks are definitely lost in loss record 513 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x45704F: AK_print_table (table.c:558)
==7174==    by 0x4099B9: AK_create_test_tables (test.c:981)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 70,656 (35,328 direct, 35,328 indirect) bytes in 48 blocks are definitely lost in loss record 515 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x45704F: AK_print_table (table.c:558)
==7174==    by 0x40942A: AK_create_test_tables (test.c:899)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 105,984 (52,992 direct, 52,992 indirect) bytes in 72 blocks are definitely lost in loss record 523 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x45704F: AK_print_table (table.c:558)
==7174==    by 0x408D81: AK_create_test_tables (test.c:828)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 158,976 (79,488 direct, 79,488 indirect) bytes in 108 blocks are definitely lost in loss record 524 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x45704F: AK_print_table (table.c:558)
==7174==    by 0x408483: AK_create_test_tables (test.c:728)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
==7174== 382,720 (191,360 direct, 191,360 indirect) bytes in 260 blocks are definitely lost in loss record 528 of 531
==7174==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==7174==    by 0x402F36: AK_malloc (mempro.c:465)
==7174==    by 0x456686: AK_get_tuple (table.c:356)
==7174==    by 0x45704F: AK_print_table (table.c:558)
==7174==    by 0x407821: AK_create_test_tables (test.c:605)
==7174==    by 0x459EF8: main (main.c:240)
==7174== 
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