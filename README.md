# Telecom-Network-Performance-Analysis
This project presents a Telecommunication Network Performance Dashboard built using Power BI to monitor infrastructure performance, detect reliability issues, and track Service Level Agreement (SLA) compliance across telecom tower sites.


The dashboard analyzes key operational metrics such as:

- Network uptime
- Tower outages
- Latency performance
- Bandwidth usage
- SLA compliance
- Regional performance trends

The goal of this project is to simulate real-world telecom monitoring systems used by network operations teams to improve reliability and optimize infrastructure performance.

***

## Business Problem

Telecommunication networks depend on high uptime and fast response times to maintain service reliability.
However, performance issues such as:
- Frequent outages
- High latency
- SLA breaches
- Regional performance imbalance
can negatively impact service delivery and customer experience.

This project addresses these challenges by creating an interactive performance monitoring dashboard that highlights problem areas and supports proactive decision-making.

### Business Objectives
- Monitor network uptime performance
- Track tower outages
- Analyze bandwidth consumption
- Measure SLA compliance
- Identify performance bottlenecks

***
## Dataset Information

- Dataset Type: Synthetic Telecom Infrastructure Dataset
- Records: ~1,000+ tower performance records
- Source: Simulated dataset generated for portfolio and analytics practice.
- Key Columns Used:
  - Date
  - Tower_ID
  - Region
  - Uptime_Percentage
  - Number_of_Outages
  - Latency_ms
  - Bandwidth_Usage_GB
  - SLA_Target_Percentage
  - SLA_Met

***
## Tools & Technologies
1. Power BI Desktop - Dashboard development
2. Power Query - Data transformation
3. DAX (Data Analysis Expressions) - KPI calculations
4. Excel - Data preparation

***
## 🧹 Data Preparation
 - Basic validation checks were conducted to ensure data accuracy, consistency and readiness for analysis
 - Fields were reviewed for completeness
 - Time-based variables such as year, month and day were examined
 - Standardized date format
 - Created a dedicated Date dimension table to enable complete and reliable time-series analysis across the dataset.
 - This dataset has no missing values.

***
## Dashboard Features
### Page 1 — Network Performance Overview

- Key KPIs:
  - Average Uptime: 96.13%
  - Average Latency: 67.81 ms
  - Total Outages: 127
  - Total Bandwidth Usage: 20.15K GB

- Visualizations:
  - Network uptime trend over time
  - Top 10 worst performing towers
  - Outages by region
  - Bandwidth usage distribution

These visuals help identify underperforming towers and reliability issues across regions.

<p align="center">
  <img src="https://github.com/user-attachments/assets/02ec3d8b-dbad-4ed2-8fa6-b1e03142d776" width="1000" height=400>
</p>


### Page 2 — SLA Monitoring Dashboard And Bandwidth & Latency Analysis

- Key Metrics:
  - SLA Target: 99%
  - SLA Compliance Rate: ~12%
  - SLA Met Towers: 122
  - SLA Not Met Towers: 878

- Visualizations:
  - Bandwidth usage trend over months
  - Latency trend over time
  - Regional performance comparison
  - SLA Met vs Not Met comparison
  - SLA compliance gauge
  - Regional SLA performance
  - Tower-level performance  breakdown
    
 This visual help track service reliability and compliance risks.

 <p align="center">
  <img src="https://github.com/user-attachments/assets/e0816a8b-b646-4c06-88bc-c4b5af993b6b" width="1000" height=400>
</p>

***

## Key Insights

1. SLA compliance is critically below target - SLA Compliance Rate is 12.50%, significantly below the expected 99% industry target. This indicates frequent service interruptions and potential contractual risk exposure. Low SLA performance is likely driven by high outage frequency (127 outages) and inconsistent uptime.
2. Northern and southern regions drive most outages - North (33 outages) and South (32 outages) recorded the highest outage counts. These two regions alone contribute to over 50% of total outages. Regional imbalance suggests infrastructure reliability issues or capacity strain.
3. Specific towers are major failure points - Towers TWR-043, TWR-113, TWR-112 show the worst performance scores (~92–95).
Towers such as TWR-115 recorded the highest outage frequency (9 outages). Repeated failures from the same towers indicate localized hardware or maintenance issues.
4. Bandwidth usage is fairly balanced but capacity risks exist - East region leads with 23.81% usage, closely followed by West and North. Balanced distribution suggests healthy traffic spread, but high-usage zones may soon require capacity expansion.
5. Latency levels suggest potential user experience issues - Average latency of 67.81 ms may impact real-time services such as voice and streaming. Latency combined with outages can degrade customer satisfaction.

## Recommendations
1. Improve SLA compliance through preventive maintenance in order to reduce outage, improve uptime, and increase SLA compliance.
2. Prioritize high-failure towers (TWR-043, TWR-113, TWR-112, and TWR-115) for immediate intervention by directing engineering resources to replace aging hardware, inspect power and transmission equipment, and conduct root-cause failure analysis to accelerate outage reduction and stabilize network operations.
3. Strengthen infrastructure in the North and South regions, as these areas recorded the highest outage concentration. This can be achieved by increasing redundancy systems, upgrading backup power infrastructure, and expanding regional network capacity. Implementing these improvements will enhance network reliability, balance regional performance, and significantly reduce outage clusters.
4. Introduce real-time performance monitoring dashboards to enhance operational visibility by tracking hourly uptime, monitoring latency thresholds, and surfacing SLA alerts—enabling faster incident response and improved operational efficiency.
5. Optimize bandwidth allocation in high-usage zones such as the East and West Regions by implementing load balancing and expanding capacity ahead of peak demand to reduce congestion and improve user experience.

***
## Conclusion

The Telecommunication Network Performance Analysis revealed critical gaps in network reliability and service delivery that directly impact overall operational performance. The analysis showed that SLA compliance remains significantly below expected standards, largely driven by frequent outages and inconsistent uptime across regions.

The North and South regions emerged as primary contributors to network instability, with several towers repeatedly recording high outage frequencies. Additionally, fluctuations in uptime and elevated latency levels indicate the need for more proactive monitoring and infrastructure optimization.

By implementing targeted infrastructure upgrades, improving redundancy systems, and strengthening monitoring capabilities, the organization can significantly reduce outages, stabilize uptime, and enhance SLA compliance. These improvements will not only improve service reliability but also support better customer experience and long-term network efficiency.

Overall, this analysis demonstrates how data-driven monitoring and performance analytics can be leveraged to identify operational risks, optimize network performance, and support strategic decision-making in telecommunication environments.
 









