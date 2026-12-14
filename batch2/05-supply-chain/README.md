# Geopolitical supply chain exposure

Open Exposure.pbip in Power BI Desktop with its two sibling folders in place. Select Home → Refresh on first open to load the embedded snapshot. The map may require network access and permission to display map visuals in Power BI. The adjacent table provides the same route comparison offline.

## Two-minute client walkthrough

1. Open **Route exposure**. Compare the four routes by average weekly vessel transits. Select a week to see its activity. Bubble size represents vessel crossings. The tooltip adds illustrative event counts and a 2023 stability score for one named coastal country. A crossing counts once per chokepoint, so traffic across all routes can include the same vessel twice.
2. In **Mineral dependency**, select Rare earths. One exporter supplies 74% of this fictional buyer's spend. Its HHI is 5,720 on a scale ending at 10,000 for a sole supplier. Right-click a mineral bar and drill through to **Supplier detail** for the country, industry and route behind the total.
3. Open **Shock simulator**. Choose Bab el-Mandeb, a 25% tariff, and None for the sanctioned exporter. The scenario adds $132,875 to baseline landed cost of $2,326,300, a 5.71% portfolio increase. Added days averages 0.48 across the portfolio. Compare the industry rows to see where to review inventory cover. Choose an exporter to add a separate replacement-sourcing premium.
4. Open **Early warning** and select Bab el-Mandeb. The first modeled event cluster leads the first freight spike by two weeks. Compare the weekly freight index with its trailing four-week mean. The tone index tracks the scenario's assumed news sentiment. The example illustrates how a monitoring rule behaves.

## Historical case

During January and February 2024, Suez Canal trade volume fell 50% year over year, while Cape diversions added at least ten delivery days on average. Bab el-Mandeb is on the southern approach to the Red Sea. Use the historical transit snapshot to inspect route activity, then use the simulator to ask how much extra cost a buyer could absorb on exposed orders. The 25% tariff in the walkthrough is hypothetical. [IMF case study, March 2024](https://www.imf.org/en/Blogs/Articles/2024/03/07/Red-Sea-Attacks-Disrupt-Global-Trade)

## Model and assumptions

| Table | Grain and source |
|---|---|
| Trade | 48 modeled procurement allocations, one per mineral, exporter and industry combination. Customs value, freight, supplier shares and corridor assignments are illustrative. Country stability uses the World Bank's 2023 political stability score on its published 0–100 scale. |
| Signals | One row per corridor and Monday-starting week from January 1 through April 21, 2024. Volume sums seven daily PortWatch vessel counts. Events, tone and freight index are synthetic series used to demonstrate the alert logic. |
| RouteChoice, ExporterChoice, Tariff | Independent DAX scenario selectors. They target a subset of purchases while keeping all purchases in the portfolio denominator. |

The two fact tables have different grains and answer separate questions. No relationship multiplies weekly route traffic by the number of procurement records. CSVs contain the same input rows as the embedded snapshot. Refresh reloads that snapshot.

- **HHI** sums squared exporter spend shares and multiplies by 10,000. Higher values mean more dependence on fewer countries. Composite exposure equally weights HHI scaled to 100 and the inverse of spend-weighted political stability. It is a screening score.
- **Landed cost** adds customs value and baseline freight. The selected corridor tariff applies to customs value. Sanctioning an exporter models replacement supply at an 18% premium and ten extra days. Tariff processing adds two days to affected allocations. Effects add where exposures overlap. Portfolio delays are spend weighted. These are analyst assumptions.
- **Reaction lag** counts weeks between the first week with at least four events and the first subsequent or same week with a freight index of at least 120. It requires a single corridor. A missing threshold crossing returns blank.
- **Source snapshots** use the IMF PortWatch daily series field n_total and World Bank indicator GOV_WGI_PV.SC. Coastal scores represent one selected country per route. Vessel counts measure activity and cannot alone establish congestion or cargo tonnage. [IMF PortWatch data](https://services9.arcgis.com/weJ1QsnbMYJlCHdG/arcgis/rest/services/Daily_Chokepoints_Data/FeatureServer/0) · [World Bank governance API](https://api.worldbank.org/v2/country/all/indicator/GOV_WGI_PV.SC?source=3&date=2023&format=json)

