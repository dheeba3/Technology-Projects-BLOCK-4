
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

Data-centre operator: Google
Digital platform: YouTube

## 1) Executive summary

**Question:** Give findings for both companies and recommend one improvement for each, explaining why it would help.

**Answer:**

This report examines the environmental impacts of Google's data centres and YouTube's digital platform, focusing on electricity consumption, carbon emissions and water usage. Google's data centres require electricity and cooling to operate servers. Although Google invests in renewable energy, increasing demand for cloud computing and artificial intelligence creates environmental challenges. YouTube contributes to environmental impacts through video processing, storage and streaming. The main recommendation for Google is to improve water efficiency and publish regional water consumption figures to reduce pressure on local water supplies. For YouTube, the main recommendation is to expand carbon-aware scheduling for non-urgent computing tasks, allowing tasks to run when electricity generation produces fewer carbon emissions. Both improvements could reduce environmental impacts while maintaining the quality and reliability of digital services.

## 2) Case A — Data-centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)

**Question:** Bullet the most recent quantitative facts the operator discloses. Include Scope 1/2/3, renewable energy and water.

**Answer:**

The following figures are carried over from the previous draft, attributed to Google's 2026 Environmental Report (2025 data). Verify them against the original report before submitting.

- Energy: Total electricity consumption increased by 37% compared with the previous year. [1]
- Scope 1: Direct emissions were 86,100 tonnes of CO2e. [1]
- Scope 2 (location-based): Approximately 15.15 million tonnes of CO2e. [1]
- Scope 2 (market-based): Approximately 2.82 million tonnes of CO2e. [1]
- Scope 3: Emissions under Google's climate ambition reporting boundary were approximately 11.6 million tonnes of CO2e. [1]
- Clean energy: Google signed agreements for over 12 GW of additional clean energy capacity. [1]
- Water: Google replenished approximately 7.7 billion gallons of water, equivalent to 78% of its freshwater consumption. [1]

### 2.2 LB vs MB in practice

**Question:** Explain the difference between location-based and market-based emissions and why LB is useful for engineering choices. Reference the operator's cloud carbon tooling.

**Answer:**

Location-based emissions measure electricity-related emissions using the electricity generation mix of the local grid. Market-based emissions consider renewable energy certificates and electricity purchasing agreements. Location-based emissions help engineers identify where and when computing tasks can operate using lower-carbon electricity. Google's Cloud Carbon Footprint tool helps customers monitor emissions associated with their cloud usage. [2]

### 2.3 Risks & trade-offs (grid & water)

**Question:** Discuss siting, latency, carbon trade-offs and water considerations, including evaporative cooling, air cooling and peak-day water spikes. Cite at least two sources.

**Answer:**

Data centres located in regions with cleaner electricity can produce fewer carbon emissions. However, locating data centres further away from users may increase latency and reduce service performance. Evaporative cooling uses water to remove heat and can reduce electricity consumption, whereas air cooling reduces direct water consumption but may require more electricity. Refrigerant-based cooling can also contribute to greenhouse gas emissions if refrigerants leak. During hot weather, cooling requirements may increase, causing spikes in water demand. Google should therefore consider electricity carbon intensity, local water availability and network performance when choosing data-centre locations and cooling systems. [1][3]

## 3) Case B — Digital platform: YouTube

### 3.1 What's public (policies, metrics)

**Question:** Summarise what the platform or its parent company reports about energy, carbon and relevant targets. Use concrete numbers where possible and cite.

**Answer:**

YouTube is owned by Google and relies on its computing infrastructure. In 2025, Google's combined Scope 1 and market-based Scope 2 emissions were approximately 2.9 million tonnes of CO2e, according to the figures in the previous draft. Its total ambition-based emissions were approximately 14.5 million tonnes of CO2e. [1] Google aims to replenish more freshwater than it consumes across its offices and data centres by 2030. [4] Separate energy consumption and carbon emissions figures for YouTube were not established in this draft. Google's overall figures cannot be considered YouTube's individual environmental footprint.

### 3.2 Operational realities & carbon-aware opportunities

**Question:** Identify the dominant workloads and describe one realistic way to reduce LB emissions without harming user experience. Cite at least one supporting source.

**Answer:**

YouTube's main workloads include video streaming, video encoding, data storage, content recommendations and background analytics. Streaming videos requires electricity across data centres, internet networks and users' devices. [5] YouTube could reduce its location-based emissions by expanding carbon-aware scheduling for non-urgent computing tasks. Background analytics and flexible video processing could be scheduled during periods when the electricity grid has lower carbon intensity. Google's hourly carbon measurement methodology could support this approach. [2] Essential services such as live streaming and video playback would continue operating normally.

### 3.3 Water awareness

**Question:** Discuss potential WUE and peak-day water implications. If no data is available, explain what should be reported.

**Answer:**

YouTube relies on Google's data centres, which may consume water to cool computing equipment. During hot weather, increased cooling requirements could place additional pressure on local water supplies. [3] Water Usage Effectiveness (WUE) measures water consumption relative to the energy used by IT equipment. Separate WUE and peak-day water consumption figures for YouTube were not established in this draft. YouTube should publish estimated regional water consumption associated with its workloads.

## 4) Two concrete recommendations

### For the operator — Google

**Question:** Write 2–4 sentences recommending a specific, feasible improvement.

**Answer:**

Google should improve its environmental reporting by publishing monthly regional Water Usage Effectiveness figures, peak-day water consumption and the proportion of recycled water used for cooling. This would help local communities understand the environmental impact of nearby data centres and identify potential pressure on local water resources. Google should also prioritise recycled water and alternative cooling technologies in water-stressed regions, while monitoring electricity consumption to ensure that reducing water usage does not significantly increase carbon emissions.

### For the platform — YouTube

**Question:** Write 2–4 sentences recommending a specific improvement for the platform.

**Answer:**

YouTube should expand carbon-aware scheduling for non-urgent computing tasks, such as background analytics and flexible video encoding. By using electricity-grid carbon intensity forecasts, these tasks could be completed during periods when electricity generation produces fewer emissions. Essential services such as video playback and live streaming should remain unaffected to maintain user satisfaction. YouTube should measure the effectiveness of this strategy by comparing location-based emissions before and after implementation and publishing the results in a platform-specific environmental report.

## References

**Question:** List every source cited, using numbered links.

**Answer:**

1. Google — Environmental reports: https://sustainability.google/reports/
2. Google Cloud — Carbon Footprint Reporting Methodology: https://docs.cloud.google.com/carbon-footprint/docs/methodology
3. Google Data Centres — Operating Sustainably: https://datacenters.google/operating-sustainably/
4. Google Data Centres — Water: https://datacenters.google/water/
5. International Energy Agency (2020) — The Carbon Footprint of Streaming Video: Fact-Checking the Headlines: https://www.iea.org/commentaries/the-carbon-footprint-of-streaming-video-fact-checking-the-headlines

## Optional appendix — Glossary

- LB: Location-based emissions calculated using the local electricity grid's carbon intensity.
- MB: Market-based emissions calculated using electricity purchasing agreements and certificates.
- WUE: Water Usage Effectiveness, commonly measured in litres per kWh of IT energy.
- Scope 1: Direct emissions from company operations.
- Scope 2: Indirect emissions from purchased energy.
- Scope 3: Indirect emissions from the company's value chain.
- Latency: Delay in transferring or processing data.
- QoE: Quality of Experience for users.
- CO2e: Carbon dioxide equivalent.

Before submitting: Verify the numerical figures and links against the original reports. Remove the question prompts and this note if submitting the final report in the teacher's template.
