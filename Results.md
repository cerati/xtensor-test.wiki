# Machine

Intel(R) Xeon(R) Gold 6130 CPU @ 2.10GHz

# Compilers

## ICC19
icc (ICC) 19.0.0.117 20180804 - Copyright (C) 1985-2018 Intel Corporation.  All rights reserved.

icc -O3 -march=skylake-avx512 -DXTENSOR_USE_XSIMD -I /home/users/cerati/miniconda2/include/ xtensor-test.cc -o xtensor-test.exe -qopt-report=5 -qopt-zmm-usage=high  -qopt-report-phase=vec

## GCC8.2
c++ (GCC) 8.2.1 20180919

c++ -O3 -march=skylake-avx512 -DXTENSOR_USE_XSIMD -I /home/users/cerati/miniconda2/include/ xtensor-test.cc -o xtensor-test.exe -mprefer-vector-width=512

## GCC9.0

g++ (Ubuntu 9-20190428-1ubuntu1~18.04.york0) 9.0.1 20190428 (prerelease)

g++ -O3 -march=skylake-avx512 -DXTENSOR_USE_XSIMD -I /home/users/cerati/miniconda2/include/ xtensor-test.cc -o xtensor-test.exe -mprefer-vector-width=512

# Results 

The list of tests performed comes from [these lines in xtensor-test.cc](https://github.com/cerati/xtensor-test/blob/master/xtensor-test.cc#L422-L447).

## ICC19

Results can be found at [this spreadsheet](https://docs.google.com/spreadsheets/d/1AqApo9y2J0s7kemO8M8Yd4JMuHl1_q32hrLFY576n-w/edit?usp=sharing).

## GCC8.2

Results can be found at [this spreadsheet](https://docs.google.com/spreadsheets/d/1JxVdHfXZTY7itS1gG6YUGW3p96SHx3RM3ddqJ652nwM/edit?usp=sharing)

## GCC9.0

Results can be found at [this spreadsheet]
(https://docs.google.com/spreadsheets/d/16Msx-a8tZCUbnOkc40Znu3UmArdcgCDGM3YtTZ4n_tU/edit?usp=sharing)
Note that these are from a slightly different machine (Intel(R) Xeon(R) Gold 6148 CPU @ 2.40GHz).