
# QTT Performance Engineering Assignment


## 1. Introduction

This repository contains the complete submission for the Performance Engineering assignment. It includes a comprehensive JMeter test plan, test data, performance test results, and detailed analysis documentation.

The goal of this test suite is to:



* Establish a performance baseline for the Flight Search application with a single user.
* Analyze the application's performance and behavior under a sustained load of 15 concurrent users.
* Identify potential bottlenecks and provide actionable recommendations for improvement. \



## 2. Prerequisites

Before you begin, please ensure you have the following software installed:



* **Node.js & npm:** (v16 or higher recommended) - To run the target web application.
* **Java:** (v8 or higher) - Required to run JMeter.
* **Apache JMeter:** (v5.x recommended) - The performance testing tool used. Ensure that the jmeter command is available in your system's PATH. \



## 3. Application Setup

To get the Flight Search application up and running on your local machine, follow these steps:



1. **Unzip the Application Archive:** Unzip the provided qtt-perf-assignment-app.zip archive into a directory of your choice.
2. **Install Dependencies:** Open a terminal or command prompt, navigate into the application directory, and run: \
npm install
3. **Start the Server:** Once the dependencies are installed, start the application server by running: \
npm start
4. **Verify:** The application should now be running at http://localhost:5001. You can log in with the credentials perftest / perftest.


## 4. Performance Test Execution

This project uses a single, flexible JMeter test plan (perftestplan.jmx) that can be configured to run different scenarios using command-line arguments.


### 4.1. Baseline Test (1 User)

This test establishes the baseline performance metrics for the application.

Execute the following command from the root of this repository:

jmeter -n -t jmeter/perftestplan.jmx -l jmeter/results/baseline_results_$(date +%Y%m%d_%H%M%S).jtl -e -o jmeter/reports/baseline_report_$(date +%Y%m%d_%H%M%S) -Jusers=1 -Jramp_up=1 \



### 4.2. Load Test (15 Users)

This test simulates a sustained load of 15 concurrent users to observe performance under stress.

Execute the following command from the root of this repository:

jmeter -n -t jmeter/perftestplan.jmx -l jmeter/results/baseline_results_$(date +%Y%m%d_%H%M%S).jtl -e -o jmeter/reports/baseline_report_$(date +%Y%m%d_%H%M%S) -Jusers=15 -Jramp_up=15 \



### Command Breakdown:



* -n: Runs JMeter in non-GUI mode.
* -t: Specifies the test plan file.
* -l: Specifies the raw results .jtl log file.
* -e: Generates the HTML dashboard report at the end of the test.
* -o: Specifies the output directory for the HTML report.
* -Jusers=...: Sets the number of concurrent users.
* -Jramp_up=...: Sets the ramp-up period in seconds.
* timestamp=$(date +%Y%m%d_%H%M%S) → generates a timestamp like 20250828_173045. \



## 5. Interpreting the Results

The output of the test runs can be found in the jmeter/results and jmeter/reports directories.



* **Raw Data (.jtl files):** The files in jmeter/results/ contain the raw XML output for every single sample. These can be loaded into any JMeter listener for further analysis.
* **HTML Dashboard Reports:** The directories in jmeter/reports/ contain interactive HTML reports. Open the index.html file in a web browser to view the dashboard. \



### Key Metrics to Analyze:

When viewing the HTML reports, compare the **Baseline Report** against the **Load Test Report**, paying close attention to the "Statistics" table for the following metrics:



1. **Average Response Time:** The average time taken for a request to complete. A significant increase under load indicates a performance bottleneck.
2. **95th / 99th Percentile:** These are often more important than the average. They show the worst-case experience for 95% or 99% of requests. A large gap between the average and the 99th percentile suggests that some users are experiencing significant delays.
3. **Error %:** Any value greater than 0% under load is a critical issue that points to application instability or server resource exhaustion.
4. **Throughput (Transactions/s):** This measures how many transactions the application can handle per second. If this number hits a plateau and does not increase as users are added, you have likely found the maximum capacity of the system. \



## 6. Documentation

For a detailed analysis of the test results and specific findings, please refer to the documentation in the docs/ directory:



* **[Test Plan](./docs/test-plan.md):** Outlines the objectives, strategy, and design of the performance test.
* **[Metrics Analysis](./docs/metrics-analysis.md):** Provides a comprehensive analysis of the collected performance data and key findings.
* **[Recommendations](./docs/recommendations.md):** Details actionable recommendations for improving application performance, scalability, and stability.