# Performance Test Plan: Flight Search Application

Author: Naomi Sagar

Date: August 28, 2025

Version: 1.0


##  \
1. Introduction

This document outlines the strategy, objectives, and scope for the performance testing of the Flight Search web application. The primary goal is to evaluate the application's backend API performance, stability, and scalability under simulated user load. The findings from these tests will be used to identify performance bottlenecks and provide actionable recommendations for optimization. \



## 2. Test Objectives

The key objectives of this performance testing initiative are:



* **Establish Baseline Performance:** Measure the application's response time and throughput for a single user under ideal conditions to create a performance benchmark.
* **Assess Performance Under Load:** Evaluate the application's behavior and stability when subjected to a moderate load of 15 concurrent users.
* **Identify Bottlenecks:** Pinpoint specific API endpoints or system components that degrade in performance as user load increases.
* **Measure Key Metrics:** Quantify critical Key Performance Indicators (KPIs), including response times (average, 95th percentile), throughput, and error rates.
* **Ensure Scalability:** Provide initial insights into the application's ability to handle future growth in user traffic.


##  \
3. Scope


### 3.1. In Scope



* **API Endpoints:** Performance testing will focus exclusively on the following backend API endpoints:
    * POST /login
    * GET /api/search
    * GET /logout
* **Test Types:** Baseline testing and Load testing.
* **Environment:** Testing will be conducted on the provided local server environment.


### 3.2. Out of Scope



* **Analysis:** JMeter's built-in listeners and HTML Dashboard Generator will be used for results analysis.


## 4. Test Strategy & Approach


### 4.1. Tooling



* **Load Generation:** Apache JMeter (Version 5.x) will be used to design and execute the test scenarios.
* **Analysis:** JMeter's built-in listeners (Aggregate Report, .jtl/HTML Report) will be used for results analysis. \



### 4.2. User Scenario

A realistic user workflow has been modeled to simulate a typical user journey through the application. Each virtual user will execute the following steps in a loop for the duration of the test:



1. **Login:** The user authenticates with the application.
2. **Search for Flight:** The user performs a flight search using parameterized and dynamic data.
3. **Think Time:** The user pauses for a random duration (2-5 seconds) to simulate reviewing search results.
4. **Logout:** The user logs out of the application. \



### 4.3. Test Plan Structure & Design Rationale

To ensure the test is maintainable, reusable, and automation-friendly, a single master test plan is used. This design avoids logic duplication and allows for different load scenarios to be executed from the same file by overriding parameters from the command line.

The logical structure of the test plan is as follows:



1. **User Defined Variables:** At the top level, all key configuration parameters (server details, think time etc) are centralized. This allows for easy modification and environment switching.
2. **HTTP Request Defaults:** This element is configured at the top level to read the protocol, serverName, and port from the User Defined Variables. This ensures these settings are automatically applied to all subsequent HTTP samplers, eliminating the need to define them in every request and following the "Don't Repeat Yourself" (DRY) principle.
3. **Main Thread Group:** A single thread group is configured to read its user and ramp-up properties (${__P(users,1)}, ${__P(ramp_up,1)}).
4. **Once Only Controller:** The **Login** transaction is placed within this controller to ensure each virtual user logs in only once at the beginning of their session, accurately simulating a real user journey.
5. **While Controller:** The core **Search Flight** transaction is placed inside a While loop. This controller, governed by a time-based condition, executes the search repeatedly for the entire 5-minute test duration, ensuring a sustained load on the search API.
6. **Logout Transaction:** The **Logout** request is placed in a Transaction Controller after the While Controller, ensuring it is executed only after the 5-minute test duration is complete for each user.

This single-thread-group design was chosen over a multi-group approach because it represents the most professional and robust pattern. It provides a **single source of truth** for the test logic, is inherently **automation-friendly**, and **prevents common errors** associated with managing duplicate logic or accidentally running multiple test scenarios simultaneously. \



## 5. Test Environment


<table>
  <tr>
   <td><strong>Component</strong>
   </td>
   <td><strong>Specification</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Application Server</strong>
   </td>
   <td>Node.js application running on http://localhost:5001
   </td>
  </tr>
  <tr>
   <td><strong>Load Generator</strong>
   </td>
   <td>Apache JMeter running on the same local machine.
   </td>
  </tr>
  <tr>
   <td><strong>Note</strong>
   </td>
   <td>In a standard production test, the load generator(s) would be on separate hardware to prevent resource contention. For the purposes of this assignment, a single-machine setup is used.
   </td>
  </tr>
</table>


 \



## 6. Test Data

To ensure realistic and effective testing, the following data strategy will be employed:



* **User Credentials:** A single static user (perftest / perftest) will be used for all authentications which is stored in users.csv file
* **Flight Search Data:**
    * **Departure/Arrival:** A flights.csv file provides a pool of unique from and to airport codes. This data is parameterized to ensure different routes are tested on each iteration.
    * **Date:** The date parameter will be **dynamically generated** for each search request. The test script will generate a random, valid future date within a 90-day window. This approach simulates real-world usage, prevents skewed results from server-side caching, and ensures the test remains valid over time.


## 7. Workload Modeling & Scenarios

Two distinct test scenarios will be executed to meet the stated objectives. \



### 7.1. Scenario 1: Baseline Test



* **Objective:** Establish a performance benchmark with no concurrent load.
* **Number of Users (Threads):** 1
* **Ramp-up Period:** 1 second
* **Test Duration:** 5 minutes (300 seconds)
* **Pacing / Think Time:** A random delay between 2-5 seconds is applied between transactions. \



### 7.2. Scenario 2: Load Test



* **Objective:** Analyze system performance and stability under moderate, sustained load.
* **Number of Users (Threads):** 15
* **Ramp-up Period:** 15 seconds (adding one user per second).
* **Test Duration:** 5 minutes (300 seconds)
* **Pacing / Think Time:** A random delay between 2-5 seconds is applied between transactions. \



### 7.3. Execution Commands

The test scenarios are executed from the command line in non-GUI mode to ensure accurate results. The following commands are used to run the tests and generate both the raw .jtl results and the HTML dashboard report. \




* **Baseline Test (1 User):** \
jmeter -n -t perftestplan.jmx -l jmeter/results/baseline_results_$(date +%Y%m%d_%H%M%S).jtl -e -o jmeter/reports/baseline_report_$(date +%Y%m%d_%H%M%S) -Jusers=1 -Jramp_up=1 \

* **Load Test (15 Users):** \
jmeter -n -t perftestplan.jmx -l jmeter/results/loadtest_results_$(date +%Y%m%d_%H%M%S).jtl -e -o jmeter/reports/loadtest_report_$(date +%Y%m%d_%H%M%S) -Jusers=15 -Jramp_up=15 \



## 8. Key Performance Indicators (KPIs) & Success Criteria

The following metrics will be captured to determine the performance of the application.


<table>
  <tr>
   <td><strong>KPI</strong>
   </td>
   <td><strong>Success Criterion</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Average Response Time</strong>
   </td>
   <td>Should not show significant degradation between baseline and load tests.
   </td>
  </tr>
  <tr>
   <td><strong>95th Percentile Response Time</strong>
   </td>
   <td>Must remain under <strong>2000ms</strong> for all transactions during the load test.
   </td>
  </tr>
  <tr>
   <td><strong>Throughput (requests/sec)</strong>
   </td>
   <td>Should increase as user load increases and remain stable throughout the test.
   </td>
  </tr>
  <tr>
   <td><strong>Error Rate (%)</strong>
   </td>
   <td>Must be <strong>0%</strong>. Any non-zero error rate is considered a critical failure.
   </td>
  </tr>
</table>



##  \
9. Deliverables

Upon completion of the testing, the following artifacts will be provided:



1. **JMeter Test Plan:** The perftestplan.jmx script file.
2. **Test Data:** users.csv and flights.csv files.
3. **Raw Results:** baseline_results.jtl and loadtest_results.jtl files.
4. **Metrics Analysis Report:** A detailed document comparing the results of the two scenarios.
5. **Recommendations Report:** A document outlining identified issues and suggestions for improvement.
6. **Test Plan:** This document.