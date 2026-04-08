# Project Overview
This project analyzes international maritime logistics operations data for Global Maritime Solutions, covering terminal movements, vessel types, cargo volumes, shift patterns, and regional hub performance from 2021 through 2024.
The business context is specific and high-stakes: following the 2021 Suez Canal disruption, the company identified persistent operational inconsistencies across its terminal network. The executive team's Q1 2025 operational review requires data-driven answers on bottlenecks, underperformance, and a concrete path to a 15% reduction in cargo movement times.
The final deliverable is a three-page interactive Power BI dashboard — built around three analytical lenses: executive overview, infrastructure bottlenecks, and efficiency anomalies

---

# Why This Project Matters
In March 2021, the Ever Given blocked the Suez Canal for six days. Global shipping has not fully recovered its operational confidence since.
For a terminal network handling 15,000 cargo movements across four regional hubs, inconsistency is not a minor inconvenience, it is a structural cost. When 15 terminals are overloaded and 20 are underutilized simultaneously, the problem is not capacity. It is allocation.
This dashboard was built to answer three questions the executive team could not answer from existing reports:

- Where exactly did the Suez disruption hit and how long did recovery actually take?
- Which terminals are running beyond safe capacity while others sit idle?
- What is driving the 75-point gap between current average movement duration and the 15% reduction target?

Because in maritime logistics, every hour of avoidable delay has a cost. And every pattern in the data is an instruction waiting to be followed.

---

## Business Questions
1. When did the Suez Canal disruption appear in the data, and how severe was its impact on cargo movements?
2. Did cargo volumes spike before or after the incident, and which regional hubs were most affected?
3. How long did it take for operations to return to normal following the disruption?
4. Which terminals handle the most cargo movements, and are they operating beyond optimal capacity?
5. Is there a correlation between terminal utilization and movement duration?
6. Are certain vessel categories creating congestion at specific terminals?
7. Which terminals would benefit most from capacity expansion?
8. What is the baseline efficiency for each vessel category?
9. Which factors most strongly predict longer movement times, vessel age, terminal location, shift timing, or regional hub?
10. Do night shifts take longer than day shifts, and does this vary by vessel type?
11. Are there outlier terminals or vessels that suggest deeper operational problems?

---

## Dataset Summary
- Source: Onyx Data Challenge March - April 2026
- Organisation: Global Maritime Solutions
- Role Context: Senior Operations Analyst, reporting to VP of Terminal Operations
- Year covered: 2021 - 2024
  
---

## Tools and Technologies

| **Tool/Technique** | **Usage** |
|---------------|-------------|
| **PowerBI desktop** | Dashboard design|
| **DAX - Data analysis expression** | Avg movement duration, shift variance %, YoY delta calculations, terminal capacity classification, target gap measure |
| **Power Query** | Data cleaning, Data transformation |
| **Data Modelling** | Star schema linking movements, terminals, vessels, dates, and regional hubs |

---

## Key Insights
- The 15% reduction target requires cutting 75.24 hours per movement, from the current 501.24 average to the 426-hour target. It requires structural changes across terminal allocation, vessel scheduling, and shift management, not incremental tweaks.
- 40% of terminals are underutilized while 30% are overloaded. The network has enough collective capacity to meet demand. The problem is distribution, not total capacity. Jason Gonzalez terminal is handling 329 movements while significant portions of the network sit below optimal load.
- Night shifts are faster than day shifts by 8.91 hours - counter to common operational assumption. Day shift averages 505.72 hrs vs night at 496.81 hrs across 7K and 8K movements respectively. This pattern warrants investigation into why day shift conditions are creating the drag.
- Passenger vessels are the slowest category at 511.67 hours - nearly 16 hours slower than Container vessels (495.85 hrs). If Passenger vessel scheduling is concentrated at already-overloaded terminals, the compounding effect is significant.
- Aging vessels average 509.29 hours but Old Fleet averages only 495.89 hours - a 13.4-hour gap in the opposite direction of what infrastructure logic would predict. "Aging" vessels may represent a specific vessel class or maintenance pattern worth isolating, not just an age cohort.
- AMER is the slowest regional hub at 505.66 hours while APAC leads at 499.11 hours — a 6.55-hour regional gap. Within AMER, Container vessels average 507.33 hours — the worst vessel-region combination in the entire network. LATAM Cargo at 476.52 hours is the best-performing combination and a potential efficiency model.

---

## Key Takeaways
- This is a reallocation problem, not a capacity problem. The network has the terminals. They are simply loaded in the wrong proportions. Redistributing volume from overloaded to underutilized terminals is the fastest path to meaningful duration reduction.
- Passenger vessels are a disproportionate drag on network efficiency. At 511.67 hours they are the slowest category, and if they are concentrated at overloaded terminals, the compounding effect is the single most impactful factor to address.
- Night shift performance advantage is an underutilized operational lever. An 8.91-hour speed advantage is not noise, but a systemic pattern that should inform scheduling strategy immediately.
- The Suez disruption left a measurable operational scar. The data captures when it happened, how volumes were affected, and the recovery timeline, making the case for proactive disruption planning rather than reactive response.
- AMER Container operations are the weakest link in the regional matrix. At 507.33 hours they represent the worst-performing vessel-region combination. Targeted intervention here alone could move the network average meaningfully.
- Aging vessel classification deserves deeper investigation. The counterintuitive performance gap between Aging (509.29 hrs) and Old Fleet (495.89 hrs) suggests the age bucket definitions may be masking something more specific; maintenance cycles, vessel class, or route assignment patterns.

---

## ✅ Strategic Recommendations
- Rebalance terminal load distribution immediately. Implement a load-balancing algorithm that redistributes movements from the 15 overloaded terminals to the 20 underutilized ones.
- Reassign Passenger vessel scheduling away from overloaded terminals. At 511.67 hours they are the slowest category. routing them through underutilized terminals with available capacity would reduce both their own duration and the congestion load on overloaded facilities.
- Expand night shift volume where operationally feasible. Night shift's 8.91-hour speed advantage is consistent and significant. Gradually shifting more movements to night operations, starting at terminals with the most severe overload, could reduce network-wide avg duration without adding any infrastructure.
- Audit AMER Container operations for root cause. At 507.33 hours this vessel-region combination is the worst in the network. The audit should examine terminal assignment patterns, carrier scheduling, dwell time, and equipment availability before the next operational review.
- Use LATAM Cargo as the efficiency benchmark — at 476.52 hours it is the best-performing combination in the entire network. Identifying what LATAM Cargo operations do differently — scheduling, terminal assignment, crew patterns, vessel condition — and replicating those practices in AMER and EMEA is the most evidence-based path to the 15% target.
- Build a formal disruption early-warning framework. The Suez analysis proves the data can detect when a disruption occurred and measure its recovery arc. Formalizing this into a real-time monitoring layer would give operations leadership a 48–72 hour heads-up on emerging disruption patterns rather than a retrospective six-day surprise.

---

## Documentation  

[**View pbix, pdf snapshot excel and docs file**](https://drive.google.com/drive/folders/1CWMbq_VHrZrbCbi84xGwfd3wk5qfgVOB?usp=drive_link)

---

## Dashboard Visualization

[**View the dashboard screenshot here**](https://drive.google.com/file/d/1P77EDyaY63hKBllzSW2Fwl0b9eXtB_3y/view?usp=drive_link)

---
## 🤝 Connect & Feedback
If you found this project useful or have suggestions, feel free to:

- ⭐ Star this repository
- 🐛 Open an issue for feedback or questions
- 🔗 Connect on LinkedIn — [Opeyemi Ayodeji](https://www.linkedin.com/in/opeyemi-ayodeji-86a696b0/)
