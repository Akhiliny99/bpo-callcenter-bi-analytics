 BPO Call Center — Business Intelligence Analytics

Project Overview
End-to-end BI pipeline simulating a real BPO call center environment.Covers data generation, SQL analytics, and Excel dashboard reporting.

 Tech Stack
Python · SQLite · Pandas · OpenPyXL · SQL · Excel

What's Inside

Database 
| Table | Rows | Description |

| agents | 50 | Agent profiles, teams, shifts |

| calls | 10,000 | Call records with CSAT & FCR |

| tickets | 5,000 | Support tickets with SLA tracking |

| agent_daily_performance | 10,000 | Daily KPI metrics per agent |

SQL Queries 
-  Agent Performance Scorecard — RANK(), window functions

-  SLA Compliance by Priority & Category
  
-  Monthly Trend Analysis — CTE + LAG()
  
-  Team Performance Comparison
  
-  Composite Efficiency Index scoring
  
-  Escalation Risk Detection with risk flags

 Excel Dashboard 
- Executive Summary — KPI cards + monthly trend table
  
- Agent Scorecard — conditional formatting + color scale
  
- Team Performance — bar chart comparison
  
- SLA Compliance — color-coded compliance rates
  
Key Business Insights

- Tracked SLA compliance across 4 priority levels
  
- Identified top/bottom performing agents using composite scoring
  
- Monitored monthly call volume and CSAT trends across 12 months
  
- Flagged escalation risk agents for management review
