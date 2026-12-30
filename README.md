# Late Deliveries at DataCo: Is the Promise the Problem?

A Power BI report on 180,519 order lines (65,752 orders, January 2015 to January 2018). It asks where promised delivery times are missed, why, and what a realistic promise would change.

**Main finding:** 57.3% of deliverable lines arrive late, and shipping mode is the only dimension that really explains it. Promising 2 days for First Class and 4 days for Second Class would cut the late rate to 34.1%, with no change in delivery speed.

![Overview page](images/01-overview.png)

<img width="987" height="545" alt="Overview" src="https://github.com/user-attachments/assets/7b24aee1-962d-4f7f-ab8f-8a17e8033a01" />

## Key results

| Shipping mode | Promised days | Average actual days | Late rate |
|---|---|---|---|
| Same Day | 0 | 0.48 | 47.9% |
| First Class | 1 | 2.00 | 100.0% |
| Second Class | 2 | 3.99 | 79.8% |
| Standard Class | 4 | 3.99 | 39.8% |

- **First Class is always late.** It promises 1 day and takes exactly 2, every time.
- **Second Class is no faster than Standard Class.** Both take 2 to 6 days, spread almost evenly.
- **Nothing else stands out.** The late rate differs by 60.2 points between shipping modes, but by only 0.8 points between markets and 0.5 points between customer segments.
- **$20.1M of $35.2M in sales** (before discount) was delivered late.

**Recommendation:** change the promise before changing the carrier. The trade-off is that the average promise goes from 2.93 to 3.48 days.

## Report pages

### 1. Overview
Shown above. Main indicators, delivery status by mode, monthly trend and late sales.

### 2. Promise vs Reality
Compares promised and actual days for each shipping mode.

![Promise vs Reality page](images/02-promise-vs-reality.png)

<img width="989" height="551" alt="Promise vs Reality" src="https://github.com/user-attachments/assets/a879f858-3512-4d89-a95e-6bcea14ef176" />

### 3. Causes
Tests whether region, category, department, payment type, market or segment explains late deliveries.

![Causes page](images/03-causes.png)

<img width="989" height="550" alt="Causes" src="https://github.com/user-attachments/assets/f5b06925-0df9-4808-8cac-79dfc0f6f2b6" />

### 4. Promise Simulator
Choose a promise for each mode and see the late rate it would have given on observed delivery times.

![Promise Simulator page](images/04-promise-simulator.png)

<img width="995" height="550" alt="Promise Simulator" src="https://github.com/user-attachments/assets/56112551-87f3-4fcf-9f51-5bb1a45e1cd8" />

### 5. Methodology Notes
Definitions, exclusions and limitations.

![Methodology Notes page](images/05-methodology-notes.png)

<img width="995" height="551" alt="Methodology Notes" src="https://github.com/user-attachments/assets/f3c4d0b1-9459-4baa-9adc-e1a29a478a95" />

## How it is built

- **Power Query** cleans the data: date conversion, duplicate removal, exclusion flags. Personal columns are dropped before loading.
- **Data model:** one `Deliveries` table linked to a `Dates` table, plus small disconnected tables for the simulator and comparisons.
- **DAX:** 32 measures, including the simulation and the late rate spread by dimension.
- **Format:** Power BI Project (PBIP), so the model and report are readable as text files.

The simulator measure is in [`_Measures.tmdl`](DataCoSupplyChain.SemanticModel/definition/tables/_Measures.tmdl), under `Simulated Late Rate`.

## Method and limitations

- A line is **late** when actual days exceed promised days.
- **Excluded:** suspected fraud and canceled orders (7,754 lines, 4.3%). Counting them gives a late rate of 54.8% instead of 57.3%, so the conclusion holds.
- **The data is probably synthetic.** Late rates are almost identical across markets and segments, which is unusual in real operations. The conclusions apply to this exercise, not to a real company.
- **Line volumes change in October 2017,** when orders go from about 3 lines each to 1.
- The simulator assumes that customers and operations behave the same under a different promise.

## Open the report

The data is not included because the source file contains personal fields.

1. Download the *DataCo Smart Supply Chain* dataset from Kaggle and keep the file name `DataCoSupplyChainDataset.csv`.
2. Open `DataCoSupplyChain-EN.pbip` in a recent version of Power BI Desktop.
3. Go to **Transform data > Edit parameters** and set `CsvPath` to the full path of your CSV file.
4. Select **Refresh**.
