# API-Based Global Development Analytics Dashboard (Python + Power BI)

## Project Overview
This project analyzes global economic, health, and development indicators using data sourced from a public API. A Python-based data pipeline is used to extract, clean, and structure the data, which is then analyzed and visualized using Power BI to answer real-world socio-economic questions.

The dashboard focuses on understanding economic performance, healthcare investment, digital access, employment trends, and their interrelationships across regions and over time.

---

## Data Source
- Public global development indicators API  
- Multi-country, multi-year socio-economic data  
- Indicators include GDP, health expenditure, internet access, unemployment, forest area, immunization, life expectancy, and poverty  

---

## Tech Stack
- **Python**: Data extraction and preprocessing  
- **Libraries**: pandas, requests, numpy  
- **Power BI Desktop**: Data modeling, DAX, and dashboard creation  
- **REST API**: Automated data retrieval  

---

## Data Pipeline
1. Extract data from a public API using Python  
2. Clean and normalize indicator values  
3. Store processed data locally  
4. Load structured datasets into Power BI  
5. Create DAX measures and interactive visuals  

---

## Key Analytical Questions Addressed

### 1. Overall Economic & Social Landscape
- Average GDP per capita  
- Average trade value  
- Average GDP growth rate  
- Average health spending (% of GDP)  
- Percentage of land area under forest  

These indicators provide a baseline for cross-country and regional comparison.

---

### 2. Regional Health Spending Comparison
- Compared average health expenditure (% of GDP) across global regions  
- Highlighted regional disparities in healthcare investment priorities  

---

### 3. Trends in Socio-Economic Indicators Over Time
- Analyzed trends for:
  - GDP growth
  - Internet usage
  - Mobile subscriptions
  - Renewable energy usage
  - Unemployment
  - Forest area  

This analysis helps evaluate long-term development patterns across regions.

---

### 4. Internet Access vs Immunization Outcomes
- Examined the relationship between internet penetration and child immunization rates  
- Evaluated whether increased digital connectivity correlates with improved health awareness  

---

### 5. Internet Access vs Unemployment
- Analyzed whether higher internet penetration is associated with lower unemployment levels  
- Explored the potential economic impact of digital access  

---

### 6. Poverty Reduction Performance Analysis
- Developed a poverty reduction measure based on the percentage change in poverty headcount ratios over time  
- Designed logic to support identification of both high-performing and underperforming countries  
- Due to data availability and consistency constraints, ranking results are documented as an analytical enhancement rather than a finalized output  

---

### 7. Health Indicator Interrelationships
- Conducted correlation analysis across:
  - Health expenditure
  - Life expectancy
  - Immunization rates
  - Child mortality  
- Identified strong and weak relationships to support integrated health insights  

---

### 8. Health Spending vs Life Expectancy
- Evaluated whether increased government health spending is associated with improvements in life expectancy  
- Used trend lines to assess the direction and strength of the relationship  

---

## Power BI DAX Measures Used

### Average GDP per Capita
```DAX
GDPperCapita =
CALCULATE(
    AVERAGE('scatter_plot'[value]),
    FILTER(
        'scatter_plot',
        'scatter_plot'[indicator_name] = "GDP per capita (current US$)"
    )
)
```

---

### Immunization for Kids (Combined Measure)
```DAX
Imunization_for_Kids_Measure =
CALCULATE(
    AVERAGE('scatter_plot'[value]),
    FILTER(
        'scatter_plot',
        'scatter_plot'[indicator_name] = "Immunization, DPT (% of children ages 12-23 months)"
            || 'scatter_plot'[indicator_name] = "Immunization, measles (% of children ages 12-23 months)"
    )
)
```

---

### Internet Penetration Rate
```DAX
InternetPenetration =
CALCULATE(
    AVERAGE('scatter_plot'[value]),
    FILTER(
        'scatter_plot',
        'scatter_plot'[indicator_name] = "Individuals using the Internet (% of population)"
    )
)
```

---

### Youth Unemployment Rate
```DAX
Youth_Unemployment_Rate =
CALCULATE(
    AVERAGE('scatter_plot'[value]),
    FILTER(
        'scatter_plot',
        'scatter_plot'[indicator_name] = "Unemployment, total (% of total labor force) (modeled ILO estimate)"
    )
)
```

---

### Poverty Reduction Percentage (Time-Based Change)
```DAX
Poverty Reduction % =
VAR MinYear =
    CALCULATE(
        MIN(poverty[year]),
        FILTER(
            'poverty',
            'poverty'[indicator_name] = "Poverty headcount ratio at national poverty lines (% of population"
                && NOT ISBLANK(poverty[value])
        )
    )

VAR MaxYear =
    CALCULATE(
        MAX(poverty[year]),
        FILTER(
            'poverty',
            'poverty'[indicator_name] = "Poverty headcount ratio at national poverty lines (% of population"
                && NOT ISBLANK(poverty[value])
        )
    )

VAR StartValue =
    CALCULATE(
        AVERAGE(poverty[value]),
        FILTER(
            'poverty',
            'poverty'[year] = MinYear
                && 'poverty'[indicator_name] = "Poverty headcount ratio at national poverty lines (% of population"
                && NOT ISBLANK(poverty[value])
        )
    )

VAR EndValue =
    CALCULATE(
        AVERAGE(poverty[value]),
        FILTER(
            'poverty',
            'poverty'[year] = MaxYear
                && 'poverty'[indicator_name] = "Poverty headcount ratio at national poverty lines (% of population"
                && NOT ISBLANK(poverty[value])
        )
    )

RETURN
    DIVIDE(EndValue - StartValue, StartValue) * 100
```

---

## Dashboard Preview
Screenshots of the Power BI dashboard are available in the `dashboard_screenshots` folder:
- Overview KPIs and regional analysis  
- Health, internet access, and unemployment insights  
- Time-series trends and correlation analysis  

---

## Limitations
- Power BI Service deployment not available due to organizational email restrictions  
- Data refresh is manual via Python script  
- Poverty ranking results are documented as analytical logic rather than finalized outputs  

---
## How to Run the Project
1. Install dependencies:
```bash
pip install -r requirements.txt
```
2. Run the Python script to fetch and preprocess data  
3. Open the `.pbix` file in Power BI Desktop  
4. Refresh the data model if needed  

---

### Final Note
This project demonstrates end-to-end analytical skills, including API data extraction, data modeling, DAX measure creation, and insight-driven dashboard design using Power BI.

