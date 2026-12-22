# API Performance & Load Testing — Apache JMeter

Performance and load testing project built with **Apache JMeter** (`dummyweb.jmx`) to evaluate API response times, throughput, and error rates using CSV data-driven scenarios and HTML dashboard reporting.

## Key Capabilities
- **Data-Driven Load Testing:** Parameterized API requests backed by CSV datasets (`File excel/file excel/dummywebsite.csv`, `dummywebsite-multi data.csv`, `data.csv`).
- **Automated HTML Reporting:** Generates JMeter HTML dashboard reports (`Result/Result HTML/`, `Result/Result Multi Data/`).
- **Visual Documentation:** Execution snapshots stored under `Documentation/`.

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
