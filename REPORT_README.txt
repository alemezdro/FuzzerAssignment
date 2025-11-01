Joaquin Ortiz Meza

For my test campaigns I used the git project json-c (https://github.com/json-c/json-c) and the fuzzer AFL++

First, I created a simple harness.c file to start using the json-c library and run the fuzzer. I decided to
give some seeds, so that the fuzzer could optimize the inputs, which are JSON files.

Command to run campaign:        json-c/make fuzz

Harness location:               json-c/harness.c
Seeds location:                 json-c/in_fuzz_easy/
Fuzz output result location:    json-c/out_fuzz_easy
Final fuzz bash output:         json-c/out_fuzz_easy/out_fuzz_easy.png

These are the stats of the first fuzzer campaign:

--------------------------------------------------------------------------------------
start_time        : 1761902668
last_update       : 1761908450
run_time          : 5781
fuzzer_pid        : 9076
cycles_done       : 40
cycles_wo_finds   : 0
time_wo_finds     : 348
execs_done        : 11170037
execs_per_sec     : 1932.10
execs_ps_last_min : 2299.44
corpus_count      : 762
corpus_favored    : 103
corpus_found      : 757
corpus_imported   : 0
corpus_variable   : 161
max_depth         : 17
cur_item          : 1
pending_favs      : 0
pending_total     : 17
stability         : 98.09%
bitmap_cvg        : 28.56%
saved_crashes     : 0
saved_hangs       : 0
last_find         : 1761908275
last_crash        : 0
last_hang         : 0
execs_since_crash : 11170037
exec_timeout      : 20
slowest_exec_ms   : 0
peak_rss_mb       : 3
cpu_affinity      : 0
edges_found       : 523
total_edges       : 1831
var_byte_count    : 10
havoc_expansion   : 2
auto_dict_entries : 0
testcache_size    : 531162
testcache_count   : 762
testcache_evict   : 0
afl_banner        : ./harness
afl_version       : ++4.09c
target_mode       : shmem_testcase default
command_line      : afl-fuzz -i in_fuzz -o out_fuzz -m none -- ./harness @@
-------------------------------------------------------------------------------

11170037 executions where done. There were no crashes and no hangs. The test ran 1 hour and 36 minutes.
AFL++ estimates there are around 1831 total edges and it has hit 523 of them -> around 28% coverage.
The fuzzer did not reach the big chunks of code. The test campaign can be improved. Either the format
needs more structure, the harness doesn't expose deeper logic or the seeds should be better.

I created a new harness file calles harness_improved.c. It offer more API coverage and some fragile paths.
I also decided to run 2 fuzzing campaigns (3 hours each). In one campaign the harness what given JSON
files and in the other one the input was passed via STDIN.


Harness location:                       json-c/harness_improved.c

Seed location (for both):               json-c/in_fuzz_complex/
Fuzz output result location file-based: json-c/out_fuzz_imp_file_based/
Final fuzz bash output file-based:      json-c/out_fuzz_imp_file_based/out_fuzz_imp_file_based.png
Command to run campaign:                json-c/make fuzz_improved

Seed location (for both):               json-c/in_fuzz_complex/
Fuzz output result location STDIN-based json-c/out_fuzz_imp_stdin_based/
Final fuzz bash output STDIN-based:     json-c/out_fuzz_imp_stdin_based/out_fuzz_imp_stdin_based.png
Command to run campaign:                json-c/make fuzz_improved_stdin

Fuzzer stats for the file-based campaign:
--------------------------------------------------------------------------------
start_time        : 1761911970
last_update       : 1761923040
run_time          : 11069
fuzzer_pid        : 4069545
cycles_done       : 53
cycles_wo_finds   : 3
time_wo_finds     : 663
execs_done        : 21527098
execs_per_sec     : 1944.69
execs_ps_last_min : 2501.01
corpus_count      : 1007
corpus_favored    : 88
corpus_found      : 995
corpus_imported   : 0
corpus_variable   : 178
max_depth         : 20
cur_item          : 59
pending_favs      : 0
pending_total     : 7
stability         : 98.44%
bitmap_cvg        : 34.10%
saved_crashes     : 16
saved_hangs       : 0
last_find         : 1761922431
last_crash        : 1761921886
last_hang         : 0
execs_since_crash : 2670656
exec_timeout      : 20
slowest_exec_ms   : 0
peak_rss_mb       : 3
cpu_affinity      : 0
edges_found       : 641
total_edges       : 1880
var_byte_count    : 10
havoc_expansion   : 5
auto_dict_entries : 0
testcache_size    : 960661
testcache_count   : 1007
testcache_evict   : 0
afl_banner        : ./harness_improved
afl_version       : ++4.09c
target_mode       : shmem_testcase default
command_line      : afl-fuzz -i in_fuzz_complex -o out_imp_archive -m none -- ./harness_improved @@

--------------------------------------------------------------------------------

The campaign ran for 3h. The coverage improved from around 28% to 34.1% (more edges covered).
There were more deep mutations. There were 16 crashes which origin form an intentional segmentation
fault caused in harness_improved.c at line 53 (null pointer dereference). I inspected it an all 
crashes result from JSON files containing the string "CRASH_ME". No crash origined from the API.

A coverage of 34% is improvable. There is more surface to unlock.

Analysis of json-c/out_fuzz_imp_file_based/out_fuzz_imp_file_based.png:

    Process timing:
        - run time:         total time since fuzzing started
        - last new find:    how long ago AFL disconvered new coverage
        - last saved crash: how long ago the last unique crashing input was saved
        - last saved hang:  shows whether the fuzzer found inputs that caused timeout

    Cycle progress:
        - cycles done:      how many times AFL has looped over its input queue
        - now processing:   the % progess in the current queue cycle (59% through all seeds)
        - runs timed out:   inputs that exceeded exec_timeout (here 20 ms)

    Stage progress:
        - now tring:        current mutation stage
        - stage execs:      number of executions done in the current stage vs total planned
        - total execs:      total inputs executed since start (21.5 million)
        - exec speed:       average executions per second (2,201 exec/s)
    
    Map coverage:
        - map density:      shows how full AFL's bitmap is
        - count coverage:   measures hit-count variety per edge

    Findings in depth:
        - favored items:    corpus entries AFL considers most useful (cover unique edges or rare paths)
        - new edges on:     inputs that discovered new coverage
        - total crashed:    number of crashing inputs seen overall (only 16 were unique enough to keep, others were duplicated or same coverage)
        - total tmouts:     number of inputs that exceeded timeout; none were saved because they were duplicated or uninteresting

    Overall results:
        - cycles done:      53 total queues cycles
        - corpus counts:    1007 unique testcases
        - saved crashes:    16 unique crashes saved
        - saved hangs:      0


Fuzzer stats for the STIDN campaign:
--------------------------------------------------------------------------------
start_time        : 1761923093
last_update       : 1761933905
run_time          : 10812
fuzzer_pid        : 502339
cycles_done       : 447
cycles_wo_finds   : 36
time_wo_finds     : 3612
execs_done        : 16817815
execs_per_sec     : 1555.45
execs_ps_last_min : 1399.87
corpus_count      : 52
corpus_favored    : 6
corpus_found      : 40
corpus_imported   : 0
corpus_variable   : 0
max_depth         : 7
cur_item          : 6
pending_favs      : 0
pending_total     : 0
stability         : 100.00%
bitmap_cvg        : 40.98%
saved_crashes     : 2
saved_hangs       : 0
last_find         : 1761932789
last_crash        : 1761923134
last_hang         : 0
execs_since_crash : 16741332
exec_timeout      : 20
slowest_exec_ms   : 0
peak_rss_mb       : 3
cpu_affinity      : 0
edges_found       : 25
total_edges       : 61
var_byte_count    : 0
havoc_expansion   : 5
auto_dict_entries : 0
testcache_size    : 73242
testcache_count   : 52
testcache_evict   : 0
afl_banner        : ./harness_improved
afl_version       : ++4.09c
target_mode       : shmem_testcase default
command_line      : afl-fuzz -i in_fuzz_complex -o out_imp_stdin -m none -- ./harness_improved @@
--------------------------------------------------------------------------------

Although in this campaign 40% of edges where covered, the total edges is 61. In the file-based fuzz
campaing the total amount of edges was 1880. The file-based run explored way more code.
