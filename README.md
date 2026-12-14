# sap-order-to-cash-analysis
# SAP Order-to-Cash Process Analysis

> 🚧 In progress — analysis and recommendations are being added.

## Business scenario
"All You Need" is a fictional beauty-tools brand (make-up brushes, sponges, spatulas, beauty devices) that sells through its own e-commerce site (B2C) and retail partners Sephora and Beymen (B2B).

The business reported three problems:
1. Slow and tedious return handling
2. Late deliveries to retail stores
3. Slow order processing in the warehouse

The goal of this project is to analyze the Order-to-Cash process end to end, measure these problems with KPIs and recommend process improvements in SAP.

## Data
Synthetic data modelled on SAP SD tables, generated in `01_data_generation.ipynb`:

| Table | Content |
|---|---|
| KNA1 | Customer master data |
| MARA | Material master data |
| VBAK / VBAP | Sales order header / items (incl. return orders) |
| LIKP | Delivery header |
| VBRK | Billing document header |

## Planned steps
- [x] Data generation
- [ ] KPI analysis with SQL (order-to-ship time, on-time delivery, return rate and handling time)
- [ ] Visualization
- [ ] Findings and SAP process recommendations
