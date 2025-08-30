**Performance Test Report: Flight Search Application**


<table>
  <tr>
   <td colspan="2" ><strong>OBJECTIVE</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >The primary objectives of this performance test were:
<ol>

<li>To establish a performance baseline for the application's key user transactions with a single user.</li>

<li>To evaluate the application's stability, scalability, and user experience under a moderate, sustained load of 15 concurrent users.</li>

<li>To identify any performance bottlenecks or degradation under load.</li>
</ol>
   </td>
  </tr>
  <tr>
   <td><strong>TEST CONFIGURATION</strong>
   </td>
   <td>

<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Baseline Test</strong>
   </td>
   <td><strong>Load Test</strong>
   </td>
  </tr>
  <tr>
   <td>Scenario
   </td>
   <td>Single User Benchmark
   </td>
   <td>Moderate Load
   </td>
  </tr>
  <tr>
   <td>Virtual Users
   </td>
   <td>1
   </td>
   <td>15
   </td>
  </tr>
  <tr>
   <td>Ramp-Up Period
   </td>
   <td>1 sec
   </td>
   <td>15secs(1sec/user)
   </td>
  </tr>
  <tr>
   <td>Test Duration
   </td>
   <td>5 minutes
   </td>
   <td>5 minutes
   </td>
  </tr>
</table>


   </td>
  </tr>
  <tr>
   <td>**TEST DETAILS**

   </td>
   <td>**Baseline Test:** baseline_results_20250829_165150.jtl \
Time: 8/29/25, 4:51 PM MT - 8/29/25, 4:56 PM (Mountain Time) \
 \
**Load Test : **loadtest_results_20250829_165957.jtl \
Time : 8/29/25, 4:59 PM - 8/29/25, 5:05 PM (Mountain Time)

   </td>
  </tr>
  <tr>
   <td>**Performance Engineer (POC)**

   </td>
   <td>**Naomi Sagar**

   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>CONCLUSION: \
</strong>

<table>
  <tr>
   <td><strong>Green</strong> 
   </td>
   <td><strong>The application passed the performance test successfully. It demonstrated exceptional stability and performance under the specified load, with no degradation in response times and a 0% error rate. The system is considered low-risk for deployment under a similar load profile.</strong>
   </td>
  </tr>
</table>


   </td>
  </tr>
  <tr>
   <td>**SUMMARY OF OBSERVATIONS :** \
 \
The key finding is that the application exhibits **excellent performance and stability** under the tested load. Response times for the critical **<code><em>Search_Flight</em></code>** transaction remained consistently low and did not degrade when scaling from 1 to 15 concurrent users. The system demonstrated near-linear scalability in terms of throughput and processed all requests with a **0% error rate**, indicating a robust and efficient backend. All authentication and session management endpoints (**<code><em>Login, Logout</em></code>**) also proved to be highly efficient and stable. \
 \


**a**. **Error Analysis**



* Error %: 0% in both baseline and load test
* No failed requests observed.
* Indicates good stability of API endpoints under the tested load.


### **b. Component-Level Breakdown**



* **Login & Logout APIs:**
    * Avg: ~160–180 ms across both tests.
    * Stable, consistent performance.
* **Search API (critical flow):**
    * Baseline Avg: 157 ms
    * Load Test Avg: 155 ms
    * Handles bulk load efficiently with no degradation.


## **c. Key Findings**



* Application shows linear scalability from 1 to 15 users.
* No errors observed → backend stable.
* Response times remained below 200 ms even under load.
* Throughput scaled proportionally with concurrent users, indicating no immediate bottleneck.
* Minor improvements under load (likely due to server-side caching or connection reuse).


## **d. Identified Performance Issues**



* No critical performance degradation found at this stage.
* Test limited to 15 users → too small to expose system bottlenecks.
* Slightly higher Login/Logout times (~160–180 ms) compared to Search (~155 ms). Could be due to authentication overhead.
* Network throughput values are low → system not stressed enough to identify saturation points.
   </td>
  </tr>
  <tr>
   <td>


## **RESULT ANALYSIS:**


### **1.Comparative Summary Table :**The following table provides a high-level comparison of key metrics


<table>
  <tr>
   <td rowspan="2" ><strong>Transaction</strong>
   </td>
   <td colspan="2" ><strong>Count</strong>
   </td>
   <td colspan="2" ><strong>Avg Response Time(ms)</strong>
   </td>
   <td rowspan="2" ><strong>Delta \
(%)</strong>
   </td>
   <td colspan="2" ><strong>P90 Response Time(ms)</strong>
   </td>
   <td rowspan="2" ><strong>Delta \
(%)</strong>
   </td>
   <td colspan="2" ><strong>P95 Response Time(ms)</strong>
   </td>
   <td rowspan="2" ><strong>Delta \
(%)</strong>
   </td>
   <td colspan="2" ><strong>P99 Response Time(ms)</strong>
   </td>
   <td rowspan="2" ><strong>Delta</strong>
   </td>
   <td colspan="2" ><strong>TPS/throughput</strong>
   </td>
   <td rowspan="2" ><strong>Delta \
(%)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Baseline</strong>
   </td>
   <td><strong>Loadtest</strong>
   </td>
   <td><strong>Baseline</strong>
   </td>
   <td><strong>Loadtest</strong>
   </td>
   <td><strong>Baseline</strong>
   </td>
   <td><strong>Loadtest</strong>
   </td>
   <td><strong>Baseline</strong>
   </td>
   <td><strong>Loadtest</strong>
   </td>
   <td><strong>Baseline</strong>
   </td>
   <td><strong>Loadtest</strong>
   </td>
   <td><strong>Baseline</strong>
   </td>
   <td><strong>Loadtest</strong>
   </td>
  </tr>
  <tr>
   <td><strong>1.Login</strong>
   </td>
   <td>1
   </td>
   <td>15
   </td>
   <td>181
   </td>
   <td>162
   </td>
   <td>-10.49%
   </td>
   <td>159
   </td>
   <td>171
   </td>
   <td>+7.55%
   </td>
   <td>181
   </td>
   <td>183
   </td>
   <td>+1.10%
   </td>
   <td>181
   </td>
   <td>183
   </td>
   <td>+1.10%
   </td>
   <td>5.52
   </td>
   <td>1.06
   </td>
   <td>-80.80%
   </td>
  </tr>
  <tr>
   <td><strong>2. Search_Flight</strong>
   </td>
   <td>56
   </td>
   <td>818
   </td>
   <td>157.07
   </td>
   <td>155.09
   </td>
   <td>-1.26%
   </td>
   <td>158.3
   </td>
   <td>157
   </td>
   <td>-0.82%
   </td>
   <td>159.15
   </td>
   <td>157
   </td>
   <td>-1.35%
   </td>
   <td>161
   </td>
   <td>159
   </td>
   <td>-1.24%
   </td>
   <td>0.19
   </td>
   <td>2.74
   </td>
   <td>+1342.11%
   </td>
  </tr>
  <tr>
   <td><strong>3.Logout</strong>
   </td>
   <td>1
   </td>
   <td>15
   </td>
   <td>156
   </td>
   <td>159.6
   </td>
   <td>+2.31%
   </td>
   <td>156
   </td>
   <td>165
   </td>
   <td>+5.77%
   </td>
   <td>156
   </td>
   <td>171
   </td>
   <td>+9.62%
   </td>
   <td>156
   </td>
   <td>171
   </td>
   <td>+9.62%
   </td>
   <td>6.41
   </td>
   <td>5.3
   </td>
   <td>-17.32%
   </td>
  </tr>
</table>


 \
*Note on Login/Logout TPS Delta: *This is expected and reflects the test design. It is not a performance issue. In the baseline, a single transaction's instantaneous speed is measured. In the load test, the TPS reflects a sustained rate of logins/logouts over a longer period (e.g., the 15s ramp-up), which is a more meaningful metric.* \
**2.** **Detailed Metrics \
**

**<code>1. Login</code> & <code>3.Logout</code> Transactions: \
**


<table>
  <tr>
   <td><strong>Metric</strong>
   </td>
   <td><strong>Baseline (1 User)</strong>
   </td>
   <td><strong>Load Test (15 Users)</strong>
   </td>
   <td><strong>Change</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Login Avg. Response (ms)</strong>
   </td>
   <td>181.00
   </td>
   <td>162.00
   </td>
   <td>-10.5% (Improvement)
   </td>
  </tr>
  <tr>
   <td><strong>Logout Avg. Response (ms)</strong>
   </td>
   <td>156.00
   </td>
   <td>159.60
   </td>
   <td>+2.3% (Negligible)
   </td>
  </tr>
</table>


**<code> \
2. Search_Flight</code> Transaction:**


<table>
  <tr>
   <td><strong>Metric</strong>
   </td>
   <td><strong>Baseline (1 User)</strong>
   </td>
   <td><strong>Load Test (15 Users)</strong>
   </td>
   <td><strong>Change</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Number of Samples</strong>
   </td>
   <td>56
   </td>
   <td>818
   </td>
   <td>+1360%
   </td>
  </tr>
  <tr>
   <td><strong>Average Response Time (ms)</strong>
   </td>
   <td>157.07
   </td>
   <td>155.09
   </td>
   <td><strong>-1.26%</strong> (Improvement)
   </td>
  </tr>
  <tr>
   <td><strong>95th Percentile (ms)</strong>
   </td>
   <td>159.15
   </td>
   <td>157.00
   </td>
   <td><strong>-1.35%</strong> (Improvement)
   </td>
  </tr>
  <tr>
   <td><strong>Throughput (Transactions/s)</strong>
   </td>
   <td>0.19
   </td>
   <td>2.74
   </td>
   <td><strong>+1342%</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Error Rate</strong>
   </td>
   <td>0.00%
   </td>
   <td>0.00%
   </td>
   <td>No Change
   </td>
  </tr>
</table>


** \
3. Throughput & Transactions**


<table>
  <tr>
   <td><strong>Metric</strong>
   </td>
   <td><strong>Baseline (1 User)</strong>
   </td>
   <td><strong>Load Test (15 Users)</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Throughput (Transactions/sec)</strong>
   </td>
   <td>~0.20
   </td>
   <td>~3.0
   </td>
  </tr>
  <tr>
   <td><strong>Network I/O (KB/sec received)</strong>
   </td>
   <td>~0.12
   </td>
   <td>~1.74
   </td>
  </tr>
  <tr>
   <td><strong>Network I/O (KB/sec sent)</strong>
   </td>
   <td>~0.06
   </td>
   <td>~0.87
   </td>
  </tr>
</table>


**4. Performance Graphs :**


### **Response Time Comparison (Average ms)**

The following chart illustrates the stability of the core **<code><em>Search_Flight</em></code>** transaction. The average response time remained virtually unchanged, demonstrating excellent performance under load.

**             |-------------------------------------------|**

**Search_Flight |**

**              |**

**     Baseline | █████████████████████████████████████ 157.07 ms**

**              |**

**    Load Test | ████████████████████████████████████ 155.09 ms**

**              |-------------------------------------------|**

**              0                                         200ms**


### **Throughput Comparison (Transactions/Second)**

This chart shows the application's ability to scale. Throughput for the **<code><em>Search_Flight</em></code>** transaction increased dramatically with the user load, as expected for a healthy system.

**             |-------------------------------------------|**

**Search_Flight |**

**              |**

**     Baseline | ██ 0.19 TPS**

**              |**

**    Load Test | █████████████████████████████████████ 2.74 TPS**

**              |-------------------------------------------|**

**              0                                         3.0 TPS**

**Response Time Trend : \
 \
**

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![Avg_ResponseTime](images/AvgResponseTime.jpeg "image_tooltip")


** \
P95 Response Time : \
 \
**

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![P95_ResponseTime](images/P95ResponseTime.jpeg "image_tooltip")


** \
Transaction Per Second : \
 \
**


<table>
  <tr>
   <td><strong>Baseline Test</strong>
   </td>
   <td><strong>Load Test</strong>
   </td>
  </tr>
  <tr>
   <td>

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/BaselineTPS.jpeg" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>

<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<img src="images/LoadtestTPS.jpeg" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
</table>


   </td>
  </tr>
</table>