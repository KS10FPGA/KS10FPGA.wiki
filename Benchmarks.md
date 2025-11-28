<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>DSKFAA0 Benchmark Summary</h1>

<p>The following table is the result of executing the
  "DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC"
  on the KS10 FPGA and on a DEC KS10.
</p>

<p>Thanks to Michael Thompson for providing benchmark timing
  for the DEC KS10.
</p>

<table border="1" align="center">
  <thead>
    <col width="50">
    <col width="400">
    <col width="50">
    <col width="400">
    <col width="50">
    <col width="50">
    <tr>
      <td colspan="6" align="center"><b>DSKFAA0 Benchmark Timing</b></td>
    <tr>
      <th>#</th>
      <th>DEC KS10 Timing</th>
      <th>(uS )</th>
      <th>KS10 FPGA Timing</th>
      <th>(uS)</th>
      <th>Speedup</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="left">BASIC CLOCK CYCLE IS 151 NSEC.</td>
      <td align="right">0.151</td>
      <td align="left">BASIC CLOCK CYCLE IS 32 NSEC.</td>
      <td align="right">0.032</td>
      <td align="right">4.72</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="left">INDEXING TAKES 303 NSEC.</td>
      <td align="right">0.303</td>
      <td align="left">INDEXING TAKES 80 NSEC.</td>
      <td align="right">0.080</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="left">INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="left">INDEXING AND INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDEXING AND INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="left">MOVEI TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">MOVEI TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">3.03</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="left">MOVSI TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVSI TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td align="left">MOVE FROM AC TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td align="left">MOVE FROM MEMORY TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">2.70</td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td align="left">MOVE TO MEMORY TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">MOVE TO MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td align="left">HRR FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRR FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td align="left">HRRZ FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRRZ FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">12</td>
      <td align="left">HLRZ FROM MEMORY TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">HLRZ FROM MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">3.32</td>
    </tr>
    <tr>
      <td align="center">13</td>
      <td align="left">SETZ TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETZ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">14</td>
      <td align="left">SETZM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETZM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">15</td>
      <td align="left">SETZB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETZB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">16</td>
      <td align="left">SETO TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETO TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">17</td>
      <td align="left">SETOM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETOM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">18</td>
      <td align="left">SETOB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETOB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">19</td>
      <td align="left">JRST TAKES 914 NSEC.</td>
      <td align="right">0.914</td>
      <td align="left">JRST TAKES 241 NSEC.</td>
      <td align="right">0.241</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">20</td>
      <td align="left">JRSTF @MEM TAKES 4.25 USEC.</td>
      <td align="right">4.250</td>
      <td align="left">JRSTF @MEM TAKES 1.13 USEC.</td>
      <td align="right">1.130</td>
      <td align="right">3.76</td>
    </tr>
    <tr>
      <td align="center">21</td>
      <td align="left">JUMPA TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">JUMPA TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">22</td>
      <td align="left">JUMP THAT DOESN'T TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOESN'T TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">23</td>
      <td align="left">JUMP THAT DOES TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOES TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">24</td>
      <td align="left">JSR TAKES 2.74 USEC.</td>
      <td align="right">2.740</td>
      <td align="left">JSR TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">25</td>
      <td align="left">JSP TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">JSP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">26</td>
      <td align="left">AOBJN TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">AOBJN TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">27</td>
      <td align="left">SOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">SOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">28</td>
      <td align="left">SOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">SOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">29</td>
      <td align="left">AOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">AOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">30</td>
      <td align="left">AOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">AOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">31</td>
      <td align="left">JFFO (1B0) TAKES 3.95 USEC.</td>
      <td align="right">3.950</td>
      <td align="left">JFFO (1B0) TAKES 1.04 USEC.</td>
      <td align="right">1.040</td>
      <td align="right">3.80</td>
    </tr>
    <tr>
      <td align="center">32</td>
      <td align="left">JFFO (1B35) TAKES 14.55 USEC.</td>
      <td align="right">14.550</td>
      <td align="left">JFFO (1B35) TAKES 3.85 USEC.</td>
      <td align="right">3.850</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">33</td>
      <td align="left">PUSH TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSH TAKES 643 NSEC.</td>
      <td align="right">0.643</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">34</td>
      <td align="left">POP TAKES 3.79 USEC.</td>
      <td align="right">3.790</td>
      <td align="left">POP TAKES 883 NSEC.</td>
      <td align="right">0.883</td>
      <td align="right">4.29</td>
    </tr>
    <tr>
      <td align="center">35</td>
      <td align="left">MUUO TAKES 15.34 USEC.</td>
      <td align="right">15.340</td>
      <td align="left">MUUO TAKES 3.05 USEC.</td>
      <td align="right">3.050</td>
      <td align="right">5.03</td>
    </tr>
    <tr>
      <td align="center">36</td>
      <td align="left">LUUO TAKES 4.07 USEC.</td>
      <td align="right">4.070</td>
      <td align="left">LUUO TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">5.64</td>
    </tr>
    <tr>
      <td align="center">37</td>
      <td align="left">PUSHJ TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSHJ TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">38</td>
      <td align="left">ADD IMMEDIATE TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">ADD IMMEDIATE TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.46</td>
    </tr>
    <tr>
      <td align="center">39</td>
      <td align="left">ADD FROM MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">ADD FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.51</td>
    </tr>
    <tr>
      <td align="center">40</td>
      <td align="left">ADD TO MEMORY TAKES 4.15 USEC.</td>
      <td align="right">4.150</td>
      <td align="left">ADD TO MEMORY TAKES 903 NSEC.</td>
      <td align="right">0.903</td>
      <td align="right">4.60</td>
    </tr>
    <tr>
      <td align="center">41</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 15.76 USEC.</td>
      <td align="right">15.760</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.84</td>
    </tr>
    <tr>
      <td align="center">42</td>
      <td align="left">IMULI TAKES 14.70 USEC.</td>
      <td align="right">14.700</td>
      <td align="left">IMULI TAKES 3.93 USEC.</td>
      <td align="right">3.930</td>
      <td align="right">3.74</td>
    </tr>
    <tr>
      <td align="center">43</td>
      <td align="left">DIV TAKES 22.81 USEC.</td>
      <td align="right">22.810</td>
      <td align="left">DIV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.67</td>
    </tr>
    <tr>
      <td align="center">44</td>
      <td align="left">IDIVI TAKES 19.40 USEC.</td>
      <td align="right">19.400</td>
      <td align="left">IDIVI TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">4.73</td>
    </tr>
    <tr>
      <td align="center">45</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 3.37 USEC.</td>
      <td align="right">3.370</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">46</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 17.74 USEC.</td>
      <td align="right">17.740</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 3.45 USEC.</td>
      <td align="right">3.450</td>
      <td align="right">5.14</td>
    </tr>
    <tr>
      <td align="center">47</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 6.83 USEC.</td>
      <td align="right">6.830</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 1.68 USEC.</td>
      <td align="right">1.680</td>
      <td align="right">4.07</td>
    </tr>
    <tr>
      <td align="center">48</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 11.07 USEC.</td>
      <td align="right">11.070</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 2.65 USEC.</td>
      <td align="right">2.650</td>
      <td align="right">4.18</td>
    </tr>
    <tr>
      <td align="center">49</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 18.34 USEC.</td>
      <td align="right">18.340</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">4.56</td>
    </tr>
    <tr>
      <td align="center">50</td>
      <td align="left">FDV TAKES 22.74 USEC.</td>
      <td align="right">22.740</td>
      <td align="left">FDV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.66</td>
    </tr>
    <tr>
      <td align="center">51</td>
      <td align="left">DMOVE FROM MEMORY TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">DMOVE FROM MEMORY TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">52</td>
      <td align="left">DMOVEM TO MEMORY TAKES 3.50 USEC.</td>
      <td align="right">3.500</td>
      <td align="left">DMOVEM TO MEMORY TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.36</td>
    </tr>
    <tr>
      <td align="center">53</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 12.73 USEC.</td>
      <td align="right">12.730</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 3.21 USEC.</td>
      <td align="right">3.210</td>
      <td align="right">3.97</td>
    </tr>
    <tr>
      <td align="center">54</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 3.76 USEC.</td>
      <td align="right">3.760</td>
      <td align="right">3.95</td>
    </tr>
    <tr>
      <td align="center">55</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 63.35 USEC.</td>
      <td align="right">65.350</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">17.29</td>
    </tr>
    <tr>
      <td align="center">56</td>
      <td align="left">DFDV TAKES 52.74 USEC.</td>
      <td align="right">52.740</td>
      <td align="left">DFDV TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">13.95</td>
    </tr>
    <tr>
      <td align="center">57</td>
      <td align="left">CONO PI TAKES 7.28 USEC.</td>
      <td align="right">7.280</td>
      <td align="left">CONO PI TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.52</td>
    </tr>
    <tr>
      <td align="center">58</td>
      <td align="left">CONI PI TAKES 2.88 USEC.</td>
      <td align="right">2.880</td>
      <td align="left">CONI PI TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">59</td>
      <td align="left">CONO PAG TAKES 109.13 USEC.</td>
      <td align="right">109.130</td>
      <td align="left">CONO PAG TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">60</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 109.94 USEC.</td>
      <td align="right">109.940</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">4.01</td>
    </tr>
    <tr>
      <td align="center">61</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 3.65 USEC.</td>
      <td align="right">3.650</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 963 NSEC.</td>
      <td align="right">0.963</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">62</td>
      <td align="left">WRIO TAKES 14.25 USEC.</td>
      <td align="right">14.250</td>
      <td align="left">WRIO TAKES 2.45 USEC.</td>
      <td align="right">2.450</td>
      <td align="right">5.82</td>
    </tr>
    <tr>
      <td align="center">63</td>
      <td align="left">RDIO TAKES 15.46 USEC.</td>
      <td align="right">15.460</td>
      <td align="left">RDIO TAKES 2.78 USEC.</td>
      <td align="right">2.780</td>
      <td align="right">5.56</td>
    </tr>
    <tr>
      <td align="center">64</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">65</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">66</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 25.46 USEC.</td>
      <td align="right">25.460</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.32</td>
    </tr>
    <tr>
      <td align="center">67</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 25.76 USEC.</td>
      <td align="right">25.760</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.45</td>
    </tr>
    <tr>
      <td align="center">68</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 3.04 USEC.</td>
      <td align="right">3.040</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 724 NSEC.</td>
      <td align="right">0.724</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">69</td>
      <td align="left">ILDB (7 BITS) TAKES 5.92 USEC.</td>
      <td align="right">5.920</td>
      <td align="left">ILDB (7 BITS) TAKES 1.45 USEC.</td>
      <td align="right">1.450</td>
      <td align="right">4.08</td>
    </tr>
    <tr>
      <td align="center">70</td>
      <td align="left">IDPB (7 BITS) TAKES 6.98 USEC.</td>
      <td align="right">6.980</td>
      <td align="left">IDPB (7 BITS) TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.34</td>
    </tr>
    <tr>
      <td align="center">71</td>
      <td align="left">ILDB (6 BITS) TAKES 9.86 USEC.</td>
      <td align="right">9.860</td>
      <td align="left">ILDB (6 BITS) TAKES 2.77 USEC.</td>
      <td align="right">2.770</td>
      <td align="right">3.56</td>
    </tr>
    <tr>
      <td align="center">72</td>
      <td align="left">IDPB (6 BITS) TAKES 15.01 USEC.</td>
      <td align="right">15.010</td>
      <td align="left">IDPB (6 BITS) TAKES 4.71 USEC.</td>
      <td align="right">4.710</td>
      <td align="right">3.19</td>
    </tr>
    <tr>
      <td align="center">73</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">74</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">75</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">76</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">77</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">78</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">79</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">80</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">81</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">82</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">83</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 9.70 USEC.</td>
      <td align="right">9.700</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 2.23 USEC.</td>
      <td align="right">2.230</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">84</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 8.79 USEC.</td>
      <td align="right">8.790</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 2.02 USEC.</td>
      <td align="right">2.020</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">85</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 7.88 USEC.</td>
      <td align="right">7.880</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 2.01 USEC.</td>
      <td align="right">2.010</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">86</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 9.40 USEC.</td>
      <td align="right">9.400</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 2.11 USEC.</td>
      <td align="right">2.110</td>
      <td align="right">4.45</td>
    </tr>
    <tr>
      <td align="center">87</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 8.49 USEC.</td>
      <td align="right">8.490</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="right">3.99</td>
    </tr>
    <tr>
      <td align="center">88</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 7.58 USEC.</td>
      <td align="right">7.580</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 1.96 USEC.</td>
      <td align="right">1.960</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">89</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 5.02 USEC.</td>
      <td align="right">5.020</td>
      <td align="right">2.96</td>
    </tr>
    <tr>
      <td align="center">90</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 13.95 USEC.</td>
      <td align="right">13.950</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 4.66 USEC.</td>
      <td align="right">4.660</td>
      <td align="right">2.99</td>
    </tr>
    <tr>
      <td align="center">91</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.18</td>
    </tr>
    <tr>
      <td align="center">92</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 12.13 USEC.</td>
      <td align="right">12.130</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 3.42 USEC.</td>
      <td align="right">3.420</td>
      <td align="right">3.55</td>
    </tr>
    <tr>
      <td align="center">93</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 11.22 USEC.</td>
      <td align="right">11.220</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 3.13 USEC.</td>
      <td align="right">3.130</td>
      <td align="right">3.58</td>
    </tr>
    <tr>
      <td align="center">94</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 10.31 USEC.</td>
      <td align="right">10.310</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 2.75 USEC.</td>
      <td align="right">2.750</td>
      <td align="right">3.75</td>
    </tr>
    <tr>
      <td align="center">95</td>
      <td align="left">JFCL TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">JFCL TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">4.15</td>
    </tr>
    <tr>
      <td align="center">96</td>
      <td align="left">CAI NO-OP TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">CAI NO-OP TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">97</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.42</td>
    </tr>
    <tr>
      <td align="center">98</td>
      <td align="left">CAI THAT SKIPS TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT SKIPS TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.41</td>
    </tr>
    <tr>
      <td align="center">99</td>
      <td align="left">CAM NO-OP TO AC TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">100</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">101</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">102</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">103</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">104</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">105</td>
      <td align="left">TLN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">106</td>
      <td align="left">TLN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">107</td>
      <td align="left">TRN NO SKIP TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">TRN NO SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">108</td>
      <td align="left">TRN SKIP TAKES 1.98 USEC.</td>
      <td align="right">1.980</td>
      <td align="left">TRN SKIP TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.10</td>
    </tr>
    <tr>
      <td align="center">109</td>
      <td align="left">TDN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">110</td>
      <td align="left">TDN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">111</td>
      <td align="left">TSN NO SKIP TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">TSN NO SKIP TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">112</td>
      <td align="left">TSN SKIP TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">TSN SKIP TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">113</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">114</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">115</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">116</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">117</td>
      <td align="left">EQV AC TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV AC TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">118</td>
      <td align="left">EQV MEMORY TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV MEMORY TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">119</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">120</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">121</td>
      <td align="left">EXECUTE TAKES 2.12 USEC.</td>
      <td align="right">2.120</td>
      <td align="left">EXECUTE TAKES 561 NSEC.</td>
      <td align="right">0.561</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">122</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">123</td>
      <td align="left">BLT AC TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT AC TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
  </tbody>
</table>
