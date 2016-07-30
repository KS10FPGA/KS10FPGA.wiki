+------------------------------------------+-------+------------------------------------------+-------+------+
|                      DEC KS10 and KS10 FPGA Instruction Timing Comparison                                  |
+------------------------------------------+-------+------------------------------------------+-------+------+
|          DEC KS10 Timing	           |  (uS) |            KS10 FPGA Timing              |  (uS) |Spedup|
+------------------------------------------+-------+------------------------------------------+-------+------+
| 1 - BASIC CLOCK CYCLE IS 151 NSEC.       | 0.151 | 1 - BASIC CLOCK CYCLE IS 32 NSEC.        | 0.032 | 4.72 |
| 2 - INDEXING TAKES 303 NSEC.             | 0.303 | 2 - INDEXING TAKES 80 NSEC.              | 0.080 | 3.79 |
| 3 - INDIRECT TAKES 910 NSEC.             | 0.910 | 3 - INDIRECT TAKES 240 NSEC.             | 0.240 | 3.79 | 
| 4 - INDEXING AND INDIRECT TAKES 910 NSEC.| 0.910 | 4 - INDEXING AND INDIRECT TAKES 240 NSEC.| 0.240 | 3.79 | 
| 5 - MOVEI TAKES 1.22 USEC.               | 1.220 | 5 - MOVEI TAKES 402 NSEC.                | 0.402 | 3.03 | 
| 6 - MOVSI TAKES 1.52 USEC.		   | 1.520 | 6 - MOVSI TAKES 482 NSEC.                | 0.482 | 3.15 | 
| 7 - MOVE FROM AC TAKES 1.52 USEC.        | 1.520 | 7 - MOVE FROM AC TAKES 482 NSEC.         | 0.482 | 3.15 | 
| 8 - MOVE FROM MEMORY TAKES 1.52 USEC.    | 1.520 | 8 - MOVE FROM MEMORY TAKES 482 NSEC.     | 0.562 | 2.70 | 
| 9 - MOVE TO MEMORY TAKES 2.28 USEC.      | 2.280 | 9 - MOVE TO MEMORY TAKES 562 NSEC.       | 0.562 | 4.06 | 
| 10 - HRR FROM MEMORY TAKES 1.82 USEC.    | 1.820 | 10 - HRR FROM MEMORY TAKES 562 NSEC.     | 0.562 | 3.24 | 
| 11 - HRRZ FROM MEMORY TAKES 1.82 USEC.   | 1.820 | 11 - HRRZ FROM MEMORY TAKES 562 NSEC.    | 0.562 | 3.24 | 
| 12 - HLRZ FROM MEMORY TAKES 2.13 USEC.   | 2.130 | 12 - HLRZ FROM MEMORY TAKES 642 NSEC.    | 0.642 | 3.32 | 
| 13 - SETZ TAKES 1.52 USEC.               | 1.520 | 13 - SETZ TAKES 482 NSEC.                | 0.482 | 3.15 | 
| 14 - SETZM TAKES 1.97 USEC.              | 1.970 | 14 - SETZM TAKES 482 NSEC.               | 0.482 | 4.09 | 
| 15 - SETZB TAKES 2.28 USEC.              | 2.280 | 15 - SETZB TAKES 562 NSEC.               | 0.562 | 4.06 | 
