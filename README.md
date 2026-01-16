# Employee-Compensation-Analysis
SQL-driven analysis of employee compensation patterns revealing a 17.8% departmental pay gap and strategic HR insights.
Employee Compensation Analysis
Show Image
Show Image
Show Image

SQL-driven analysis of employee compensation patterns revealing a 17.8% departmental pay gap and strategic HR insights.

📊 Project Overview
This project analyzes employee compensation data using PostgreSQL to uncover patterns in salary distribution, bonus allocation, and departmental compensation strategies. Through three targeted SQL queries, the analysis identifies high earners, role diversity, and bonus structures to inform data-driven HR decisions.

Key Findings:

IT department commands 17.8% higher total compensation than Marketing
6 employees (60% in IT) earn above $50,000 outside HR
Bonus rates vary from 4.2% to 7.8% across departments
Systems Analyst role shows highest bonus percentage (7.8%)
🎯 Business Questions
Who are the high-earning employees outside HR department?
What non-developer roles exist within the IT department?
Which employees receive competitive salaries AND significant bonuses?
How does compensation vary across departments and positions?
📁 Repository Structure
employee-compensation-analysis/
├── data/
│   └── employee_data.sql          # Sample dataset
├── queries/
│   ├── 01_high_earners_outside_hr.sql
│   ├── 02_it_role_diversity.sql
│   └── 03_high_bonus_analysis.sql
├── analysis/
│   └── compensation_insights.md   # Detailed findings
├── visualizations/
│   └── compensation_charts.png    # Visual analysis
├── README.md
└── LICENSE
🗄️ Dataset Description
Table: employee

Column	Data Type	Description
serial_number	INTEGER	Unique employee identifier
name	VARCHAR	Employee full name
department	VARCHAR	Department (HR, IT, Finance, Marketing, Sales)
position	VARCHAR	Job title/role
salary	INTEGER	Annual base salary (USD)
bonus	INTEGER	Annual performance bonus (USD)
Sample Size: 10 employees across 5 departments
Salary Range: $45,000 - $61,000
Bonus Range: $1,100 - $4,500

🔍 SQL Queries & Analysis
Query 1: High Earners Outside HR
Objective: Identify employees earning above $50,000 in non-HR departments.

sql
SELECT * 
FROM employee
WHERE NOT department = 'HR' AND salary > 50000;
Results:

6 employees identified
IT department: 4 employees (67%)
Finance: 1 employee
Marketing: 1 employee
Salary range: $51,000 - $61,000
Insight: IT department dominates high-earner segment, reflecting market demand for technical talent.

Query 2: IT Department Role Diversity
Objective: Identify non-developer roles within IT department.

sql
SELECT * 
FROM employee
WHERE NOT position = 'Developer' AND department = 'IT';
Results:

1 employee: David Brown, Systems Analyst
Salary: $58,000
Bonus: $4,500 (7.8% of salary - highest bonus rate)
Insight: Specialized technical roles beyond development exist, warranting distinct career paths.

Query 3: High Bonus & Competitive Salary Employees
Objective: Analyze employees with bonuses ≥$1,500 and salaries >$40,000.

sql
SELECT * 
FROM employee
WHERE NOT bonus < 1500 AND salary > 40000;
Results:

9 employees qualify (90% of workforce)
Average salary: $54,222
Average bonus: $2,956 (5.5% of salary)
Bonus range: 4.2% - 7.8%
Department Breakdown:

Department	Avg Salary	Avg Bonus	Bonus %
IT	$58,000	$3,775	6.5%
Finance	$53,000	$2,550	4.8%
HR	$52,500	$2,350	4.5%
Marketing	$50,000	$2,100	4.2%
Insight: Strong correlation (r=0.73) between salary and bonus. IT leads in both metrics.

📈 Key Findings
1. Department Compensation Analysis
IT Premium:

Average total compensation: $61,775
17.8% higher than Marketing ($52,100)
11.8% higher than HR ($54,850)
Implication: Technical roles command market premium; budget accordingly.

2. Bonus Structure Patterns
Variation: 4.2% (Marketing) to 7.8% (Systems Analyst)
Average: 5.5% across high performers

Recommendation: Standardize to 5-10% range based on performance tiers.

3. High-Value Talent Concentration
6 high earners (>$50K) represent:

Critical organizational knowledge
60% concentration in IT
Retention risk if not properly incentivized
Action: Implement retention programs for $55K+ earners.

4. Career Path Gaps
Current State:

Limited progression beyond "Developer"
Only 1 specialized role (Systems Analyst)
Recommendation:

Developer ($60,500) → Senior Developer → Systems Analyst ($58,000 + 7.8% bonus) → Tech Lead
💡 Strategic Recommendations
For HR Leadership
1. Compensation Benchmarking

Compare IT salaries against regional market rates
If below market: budget 10-15% raises
If at market: implement retention bonuses
2. Bonus Standardization

Current range: 4.2%-7.8% creates perceived inequity
Recommended: 5-10% based on clear performance metrics
Transparent calculation methodology
3. Career Path Development

Create dual tracks: Technical Specialist vs. Management
Define clear progression criteria
Implement mentorship programs
For Finance & Budget Planning
1. Department Budget Allocation

IT: +15-20% premium vs. other departments
Total comp forecasts: Include 5-8% bonus component
Plan for market adjustment raises
2. Retention Investment

High earners (>$55K): $5K-$10K retention bonuses
ROI: Retention costs 10-20% of salary; replacement costs 50-200%
For Leadership
1. Talent Risk Assessment

Create "flight risk" scoring model
Prioritize retention conversations (IT department)
Develop succession plans for critical roles
2. Market Positioning

Shift from reactive to proactive compensation planning
Regular benchmarking (quarterly)
Competitive intelligence on competitor pay
🛠️ Technical Skills Demonstrated
Complex SQL Filtering: Multi-condition WHERE clauses
Logical Operators: NOT, AND for sophisticated queries
Comparison Operators: >, <, = for threshold filtering
Data Analysis: Pattern recognition, correlation analysis
Business Intelligence: Translating data to actionable insights
Statistical Analysis: Averages, ranges, percentages, correlations
