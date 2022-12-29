```shell
$ cargo bench -- 
   Compiling rand_bench v0.1.0 (/tmp/rand_bench)
    Finished bench [optimized] target(s) in 27.79s
     Running unittests src/main.rs (target/release/deps/rand_bench-b9102b60a88cd00d)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running benches/first.rs (target/release/deps/first-c314d60006f11604)
simple u32              time:   [3.3879 ns 3.3898 ns 3.3918 ns]
                        change: [-4.9353% -4.1004% -3.4911%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 7 outliers among 100 measurements (7.00%)
  1 (1.00%) low mild
  1 (1.00%) high mild
  5 (5.00%) high severe

cached u32              time:   [1.5281 ns 1.5298 ns 1.5317 ns]
                        change: [+3.8920% +4.2445% +4.5913%] (p = 0.00 < 0.05)
                        Performance has regressed.
Found 4 outliers among 100 measurements (4.00%)
  2 (2.00%) high mild
  2 (2.00%) high severe

simple [u8; 32]         time:   [64.104 ns 64.891 ns 65.956 ns]
                        change: [-4.4776% -3.8169% -3.0287%] (p = 0.00 < 0.05)
                        Performance has improved.
Found 9 outliers among 100 measurements (9.00%)
  3 (3.00%) high mild
  6 (6.00%) high severe

cached [u8; 32]         time:   [62.905 ns 62.991 ns 63.094 ns]
                        change: [-1.4165% -0.9281% -0.5026%] (p = 0.00 < 0.05)
                        Change within noise threshold.
Found 11 outliers among 100 measurements (11.00%)
  1 (1.00%) low mild
  5 (5.00%) high mild
  5 (5.00%) high severe

range_simple            time:   [13.728 ns 13.748 ns 13.780 ns]
Found 9 outliers among 100 measurements (9.00%)
  5 (5.00%) high mild
  4 (4.00%) high severe

range_cached            time:   [11.460 ns 11.472 ns 11.485 ns]
Found 6 outliers among 100 measurements (6.00%)
  3 (3.00%) high mild
  3 (3.00%) high severe
```