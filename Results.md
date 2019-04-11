# Compiler

icc (ICC) 19.0.0.117 20180804 - Copyright (C) 1985-2018 Intel Corporation.  All rights reserved.

icc -O3 -march=skylake-avx512 -DXTENSOR_USE_XSIMD -I /home/users/cerati/miniconda2/include/ xtensor-test.cc -o xtensor-test.exe -qopt-report=5 -qopt-zmm-usage=high  -qopt-report-phase=vec

# Machine

Intel(R) Xeon(R) Gold 6130 CPU @ 2.10GHz

# Results

Results can be found at [this spreadsheet] (https://docs.google.com/spreadsheets/d/1AqApo9y2J0s7kemO8M8Yd4JMuHl1_q32hrLFY576n-w/edit?usp=sharing),
where the list of tests performed comes from [these lines in xtensor-test.cc](https://github.com/cerati/xtensor-test/blob/master/xtensor-test.cc#L422-L447).
