# API Performance & Load Testing — Apache JMeter

## Overview
This project benchmarks the performance, stability, and concurrency handling of a dummy web API (`Test Plan - Dummy Website`) using **Apache JMeter 5.6.3**. It simulates **50 concurrent virtual users** executing `homepage`, `login`, and `add users` requests powered by CSV datasets, and analyzes latency percentiles, APDEX scores, and throughput bottlenecks via JMeter's HTML Dashboard.

## Key Capabilities
- **Data-Driven Load Testing:** Parameterized API requests backed by CSV datasets (`File excel/file excel/dummywebsite.csv`, `dummywebsite-multi data.csv`, `data.csv`).
- **Automated HTML Reporting:** Generates JMeter HTML dashboard reports (`Result/Result HTML/`, `Result/Result Multi Data/`).
- **Visual Documentation:** Execution snapshots stored under `Documentation/`.

## Execution Results & Documentation

### 1. JMeter Summary Report (50 Concurrent Users, 150 Samples)
![JMeter Summary Report](Documentation/documentation-1.png)

- **Configuration:** `Test Plan - Dummy Website` (`Thread Group 2`, 50 virtual users) with `CSV Data Set Config` driving `homepage`, `login`, and `add users`.
- **Throughput & Reliability:** **150 total samples**, **0.00% error rate**, overall **17.7 req/sec** throughput, and **526 ms** average response time (`homepage` & `login` averaged **5 ms**, while `add users` averaged **1569 ms**).

### 2. JMeter HTML Dashboard Report (APDEX & Latency Percentiles)
![JMeter HTML Dashboard Report](Documentation/dokumentation-2.png)

- **Requests Summary:** **100% PASS** (`150` passed, `0` failed).
- **APDEX (T = 500 ms, F = 1500 ms):** Overall **0.763** (`homepage`: **1.000**, `login`: **1.000**, `add users`: **0.290** — identifying `add users` write operations as the primary latency bottleneck).
- **Percentile Latencies:** 90th pct **2146.10 ms**, 95th pct **2573.30 ms**, 99th pct **3476.43 ms**.

## Project Structure
```text
.
├── Documentation/                 # Execution documentation screenshots
├── File excel/file excel/         # CSV datasets for single & multi-data load runs
├── Result/                        # Saved JMeter HTML & multi-data test reports
├── app.py                         # Supporting local test script
└── dummyweb.jmx                   # JMeter test plan
```

## How to Run

### GUI Mode (Editing & Debugging)
1. Open **Apache JMeter**.
2. Load `dummyweb.jmx` (`File → Open`).
3. Verify the CSV Data Set Config paths and click **Start**.

### CLI Mode (Non-GUI Load Execution)
```bash
jmeter -n -t dummyweb.jmx -l results.jtl -e -o ./report-output
```
Open `./report-output/index.html` to inspect latency percentiles, throughput, and error rates.
