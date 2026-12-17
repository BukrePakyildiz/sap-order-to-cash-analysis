# SAP Order-to-Cash Analysis: All You Need Cosmetics

An end-to-end **SAP SD Order-to-Cash (O2C) case study** for a fictional cosmetics company. The project simulates SAP sales, delivery, returns and billing data, investigates three operational complaints raised by management, and turns the findings into a dashboard and a set of recommendations, the way an SAP transformation advisor would.

**Live dashboard:** [All You Need: O2C Dashboard (Data Studio)](https://datastudio.google.com/reporting/15bdb53e-49c8-48fe-aefa-0f75dcd078db)

---

## 1. Business scenario

**All You Need** is a fictional, foreign-owned beauty tools brand selling in Türkiye. Its product range is small (10 SKUs: make-up brushes, sponges, a spatula) and is led by a patented, high-end applicator device, **AuraBlend Pro** (~29,000 TL), which is imported.

The company sells through three channels:

| Channel | Type | Customers | Orders / year |
|---|---|---|---|
| Own website | B2C | ~20,000 individual customers | ~30,000 |
| Sephora | B2B (retail chain) | 25 stores, weekly replenishment | ~1,300 |
| Beymen | B2B (retail chain) | 10 stores, weekly replenishment | ~520 |

Total 2026 revenue in the dataset: **~638M TL** (B2B 81%, B2C 19%).

### Management's complaints

In the kick-off meeting, management raised three issues:

1. **"Returns are slow and painful for our customers."**
2. **"Our deliveries to retail chains are always late."**
3. **"Our warehouse takes too long to process orders."**

Each complaint was translated into three analytical questions: **How much?** (size of the problem), **Where?** (which channel, product or period) and **Why?** (root cause).

---

## 2. Data model

The dataset mirrors the core SAP SD tables, using their real table and field names:

```mermaid
erDiagram
    KNA1 ||--o{ VBAK : "KUNNR"
    VBAK ||--|{ VBAP : "VBELN"
    MARA ||--o{ VBAP : "MATNR"
    VBAK ||--|| LIKP : "VBELN = VGBEL"
    LIKP ||--|| VBRK : "VBELN = VGBEL (invoice)"
    VBAK ||--o| VBRK : "VBELN = VGBEL (credit memo)"
```

| Table | Content | Key fields used |
|---|---|---|
| `MARA` | Material master (10 products) | `MATNR`, `MAKTX`, `MATKL`, `NETPR` |
| `KNA1` | Customer master (20,035 customers) | `KUNNR`, `NAME1`, `VTWEG` |
| `VBAK` | Sales document header (orders and returns) | `VBELN`, `AUART` (`OR` / `RE`), `ERDAT`, `VDATU`, `AUGRU`, `VGBEL` |
| `VBAP` | Sales document items | `VBELN`, `POSNR` (10, 20, 30...), `MATNR`, `KWMENG` |
| `LIKP` | Delivery header (outbound and returns) | `VBELN`, `VGBEL`, `LFART` (`LF` / `LR`), `WADAT_IST`, `PODAT` |
| `VBRK` | Billing header (invoices and credit memos) | `VBELN`, `FKART` (`F2` / `G2`), `FKDAT`, `NETWR` |

**SAP concepts reflected in the data**

- **Document flow:** order → delivery → goods issue → invoice; returns run the same flow in reverse (return order → return delivery → credit memo).
- **Header / item structure** with item numbers in steps of 10.
- **Separate number ranges per document type** (orders 1xxxxxx, returns 6xxxxxx, deliveries 8xxxxxx, billing 9xxxxxx).
- **Sold-to vs ship-to:** Sephora and Beymen are modelled with one customer record per store (in a real system, one sold-to party with multiple ship-to parties).
- **Custom field (Z-field):** the return method (`ZZ_IADE_YONTEMI`: cargo vs. partner store) has no standard SAP field, so it is modelled as a customer-specific extension.

---

## 3. Tools and approach

| Step | Tool | Notebook |
|---|---|---|
| Synthetic data generation (seeded, reproducible) | Python, pandas, NumPy (Google Colab) | `01_data_generation.ipynb` |
| Analysis | SQL with DuckDB | `02_analysis.ipynb` |
| Reporting layer and dashboard | DuckDB → CSV → Google Data Studio | `02_analysis.ipynb` |

The data generation deliberately includes realistic business patterns: seasonality (Valentine's Day, Mother's Day, Black Friday, New Year), a weekend warehouse closure, import-related stock-outs of the hero device, different logistics performance per retail chain, and product-specific return behaviour. The analysis then approaches the data **as a consultant would, starting only from the complaints**, and every finding was verified with sanity checks.

---

## 4. Key findings

### Complaint 3: Warehouse processing time

| Finding | Evidence |
|---|---|
| Orders containing the device wait **68% longer** in the warehouse | 3.7 days vs. 2.2 days |
| The delay is concentrated in **two stock-out periods** of the imported device | Device orders wait 9.3 days in March and 9.0 days in November (normal: ~2 days) |
| In November, **warehouse capacity is also exceeded** | Even orders without the device wait 3.9 days (normal: ~2 days) |
| B2B orders appear slower only because they **contain the device more often** | The device appears in most B2B orders but in very few B2C orders |

### Complaint 2: Late deliveries to retail chains

| Chain | Warehouse time | Transit time | On-time delivery |
|---|---|---|---|
| Sephora | 2.9 days | 1.5 days | **83%** |
| Beymen | 3.1 days | **4.5 days** | **21%** |

Both chains are prepared in the warehouse equally fast. **The problem is in Beymen's transport leg**, which takes three times longer than Sephora's.

### Complaint 1: Slow returns

| Return method | Share | Request → warehouse | Warehouse → refund | Total |
|---|---|---|---|---|
| Partner store | 60% | **10.5 days** | **10.5 days** | 21.0 days |
| Cargo | 40% | 3.0 days | **10.5 days** | 13.5 days |

- There are **two bottlenecks**: the transfer of store returns to the warehouse, and the internal refund process (10.5 days for every return, regardless of method).
- Return time is **the same for every product**, so the delay comes from the process, not the products.
- **AuraBlend Pro has a 21% return rate**, five times the 2–4% of other products. The leading reason is *"Not as expected"* (268 returns), not *"Defective"*: customers do not fully understand the product before buying it.

### Additional finding (not raised by management)

Website orders look fine on average (+0.3 days late), but **only 61% arrive on time**. Orders placed on **Thursday (43% on time) and Friday (30%)** fall into the weekend warehouse closure and wait until Monday.

---

## 5. Recommendations

| Area | Recommendation | Effort |
|---|---|---|
| Device stock-outs | Hold safety stock for AuraBlend Pro ahead of Q4; place import orders earlier and work with a customs broker | Medium |
| November peak | Temporary warehouse staff from late October to early December | Medium |
| Beymen deliveries | Root-cause review with the logistics provider (route, hub, delivery days); update the promised lead time in the meantime; move to demand-forecast-based pre-picking and, longer term, a vendor-managed inventory (VMI) / scheduling agreement model | Low → High |
| Return logistics | Collect returns from partner stores at least twice a week instead of in batches | Low |
| Refund process | Speed up inspection and approval; issue instant refunds for low-value items when the return parcel is scanned | Medium |
| Device returns | Usage videos on the product page, a quick-start guide in the box, pre-sales expert advice | Low |
| Website delivery promise | Show a day-based delivery promise (e.g. "orders after Thursday 14:00 arrive Tuesday"); evaluate a Saturday half-shift | Low |

---

## 6. Value scorecard

| KPI | Current | Target | Expected impact |
|---|---|---|---|
| Beymen on-time delivery | 21% | 80% | Fewer penalties and a stronger chain relationship |
| Website on-time delivery | 61% | 85% | Higher customer satisfaction and repeat purchases |
| Warehouse time, device orders | 3.7 days | 2.2 days | No stock-out-driven backlog |
| Total return time (store / cargo) | 21.0 / 13.5 days | 10 / 7 days | Better return experience |
| Refund processing time | 10.5 days | 3 days | Fewer customer complaints |
| AuraBlend Pro return rate | 21% | 10% | **~6.5M TL** of refunds avoided per year (449 returns × ~29,000 TL, halved) |

---

## 7. Dashboard

The [Data Studio dashboard](https://datastudio.google.com/reporting/15bdb53e-49c8-48fe-aefa-0f75dcd078db) has two pages:

- **Management summary:** revenue, order count, on-time delivery rate, average warehouse time, on-time delivery by channel, and monthly warehouse time for orders with and without the device.
- **Returns analysis:** return count, refund amount, average return time, return rate by product, and the return process broken down by stage and method.

---

## 8. Repository structure

```
sap-order-to-cash-analysis/
├── 01_data_generation.ipynb   # Synthetic SAP SD data generation
├── 02_analysis.ipynb          # SQL analysis (DuckDB) and reporting tables
├── MARA.csv, KNA1.csv         # Master data
├── VBAK.csv, VBAP.csv         # Sales orders and returns
├── LIKP.csv                   # Deliveries
├── VBRK.csv                   # Invoices and credit memos
└── README.md
```
**To reproduce:** open `01_data_generation.ipynb` in Google Colab and run all cells. A fixed random seed (42) guarantees the same data every time.

---

## 9. Assumptions and simplifications

- The company, customers and all figures are **fictional**. The analysis covers the 2026 calendar year.
- Each order has exactly one delivery, so the order reference (`VGBEL`) is stored on the delivery header; in SAP it is held on the delivery items (`LIPS`).
- Billing is modelled at header level (`VBRK`) only; item-level billing (`VBRP`) is omitted. Credit memos are stored as negative amounts for simplicity.
- Returns are modelled for B2C orders only, one returned item per return order.
- B2B prices include a wholesale discount on the retail price.

---

## 10. What I learned

In this project I went through the full cycle myself: writing a business scenario, generating data for it, shaping the data so that it reflected the problems I had designed, analysing it, cross-checking the results in Python and SQL, and finally presenting the findings in short, management-friendly statements. I did not work in an actual SAP system, but the project gave me a solid understanding of what happens behind the screens.

- **How SAP really works.** Before this project, I saw SAP consulting mainly as translating complex, technical topics into simple language for the customer. Now I also understand how the O2C process is reflected in the system: how an order, a delivery and an invoice are linked, and why one step cannot simply be undone once the next one has started. I have not memorised every table and field, but names like `VBAK`, `VBELN` and `VGBEL` now mean something to me, and I can see how the integrated system fits together.
- **Asking the right questions.** Solving a problem is like completing a puzzle: you ask the right questions (not too many, not too few), find which data relationship holds the answer, and add the pieces one by one until the root cause becomes clear.
- **The data can surprise even its author.** Although I designed the problems myself, the data revealed effects I had not planned, such as B2B orders being slower only because they contained the device more often, and Thursday and Friday orders missing their delivery promise because of the weekend warehouse closure. Finding issues I had never explicitly built in was the most enjoyable part.
- **Counts vs. rates.** At first I thought brushes were the most returned products, because they had the highest number of returns. Only when I looked at return *rates* did I see that the device was the real problem, with a rate five times higher.
- **Technical skills.** I learned new Python and SQL techniques (seeded random data, `merge`, CTEs, `LEFT JOIN`, conditional averages) and refreshed what I had learned at Marmara University.

Above all, the project showed me what consulting is about: analysing a problem by asking the right questions, and presenting the result so simply that the customer does not have to struggle to understand it.

---

**Author:** Bükre Pakyıldız · [LinkedIn](https://linkedin.com/in/bukrepakyildiz) · [GitHub](https://github.com/BukrePakyildiz)
