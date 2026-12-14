# Data visualization portfolio

Five interactive case studies in Power BI and Python. Each project pairs a decision with the data, measures and filters needed to investigate it.

| Project | Question and finding | Tools |
|---|---|---|
| [Retail sales, margin and returns](01-retail/README.md) | Which channels turn sales into contribution? Marketplace retained about 23 cents per sales dollar after modeled costs. | Power BI · browser dashboard |
| [Support workload and SLA](02-support/README.md) | Which queue needs attention? Technical missed 26% of assessable first-response deadlines, while Billing held the oldest open ticket. | Power BI · browser dashboard |
| [Marketing funnel explorer](03-funnel/README.md) | Where do shoppers leave? Checkout completion reached 74.1% on desktop and 49.9% on mobile. | Python · Plotly · Jupyter |
| [After Hours · Listening recap](04-listening-recap/README.md) | What defined one listener’s year? Mira Vale accounted for nearly a quarter of 14,232 listening minutes. | Power BI · browser dashboard |
| [Geopolitical supply chain exposure](05-supply-chain/README.md) | What would a 25% tariff on one corridor cost? The Bab el-Mandeb scenario adds $132,875 to the sample buyer’s landed cost. | Power BI · DAX |

## Explore the projects

Download the repository ZIP and extract it before opening a dashboard.

- **Browser dashboards.** Open dashboard.html locally in any of the first four project folders. Each includes its data and scripts.
- **Power BI Desktop.** Open the .pbip file in Retail, Support, After Hours or Supply Chain. Keep the adjacent .Report and .SemanticModel folders together. On first open, select Home → Refresh to load the embedded data.
- **Python notebook.** From the repository root, run python -m pip install -r requirements.txt in your Python environment. Open [explore.ipynb](03-funnel/explore.ipynb) in VS Code or Jupyter, select that environment and run the cells in order.

## Data provenance

The first four projects use synthetic portfolio data. Supply Chain combines historical IMF PortWatch vessel traffic and World Bank political stability scores with illustrative purchases, early-warning signals and shock assumptions. Its [case study and methodology](05-supply-chain/README.md) explain the sources, units and scenario calculations.
