# Fast Food Nutritional Analysis (CDACL-004)

A Power BI diagnostic analysis of 515 menu items across 8 major fast food chains, examining restaurant-wide nutritional averages, item-level outliers, nutrient composition, and a Healthy vs. Unhealthy classification — plus a dedicated single-restaurant deep dive into McDonald's.

## Dataset

- **Restaurants:** Arby's, Burger King, Chick-fil-A, Dairy Queen, McDonald's, Sonic, Subway, Taco Bell
- **Size:** 515 menu items
- **Fields:** item name, restaurant, calories, total fat, saturated fat, trans fat, cholesterol, sodium, total carbohydrates, fiber, sugar, protein, vitamin A, vitamin C, calcium

## Repository Contents

| File | Description |
|---|---|
| `food_202608051232.csv` | Raw menu/nutrition dataset |
| `fastfood_analysis.pbix` | Power BI report (6 pages: Restaurant Overview, Nutritional Diagnostics, Nutrient Composition, Executive Summary, Healthy vs. Unhealthy, McDonald's Deep Dive) |
| `Fastfood_Full_Analysis_Report.docx` | Full written diagnostic report with chart-by-chart explanations |
| `Fastfood_Full_Analysis_Presentation.pptx` | Summary slide deck, including a dedicated McDonald's section |
| `README.md` | This file |

## Methodology

1. **Data cleaning (Power Query):** removed unused columns (`salad`, `age`, `satish`); fixed `fiber`, `protein`, `vit_a`, `vit_c`, and `calcium`, which were stored as text with missing values encoded as the literal string "NA" rather than true blanks — replaced with true nulls before converting to numeric types, preserving all 515 rows.
2. **DAX measures:** average calories, sodium, sugar, protein, total fat, and cholesterol per restaurant; a composite Health Risk Score (RANKX-based, averaging each restaurant's rank across calories, sodium, fat, and sugar); a rule-based Healthy/Unhealthy flag (2+ of: calories > 600, sodium > 1000mg, sugar > 10g, saturated fat > 5g).
3. **Dashboard pages:** restaurant-wide KPI comparisons, item-level Top-10 outlier tables across six nutrients, fat composition and micronutrient transparency breakdowns, an executive risk ranking, a Healthy vs. Unhealthy classification, and a McDonald's-only deep dive using a page-level filter.

## Key Findings

- No restaurant is uniformly worst or best on every metric, but **McDonald's** leads the most individual metrics (calories, protein, cholesterol, sugar) and tops the composite Health Risk Score.
- A single item — McDonald's 20-piece Buttermilk Crispy Chicken Tenders — is the most extreme item in the dataset across 5 of 6 measured nutrients (calories, sodium, protein, fat, cholesterol).
- By proportion, **Sonic** (64.15% Unhealthy) and **McDonald's** (63.16% Unhealthy) are the least healthy restaurants; **Chick-fil-A** (25.93% Unhealthy) is by far the healthiest.
- Micronutrient disclosure is unrelated to actual healthiness — Burger King discloses none of its vitamin/calcium data, while Subway and McDonald's disclose all of it, regardless of nutritional rank.
- **McDonald's deep dive:** its average item exceeds the dataset average by ~21% in calories and ~15% in sodium; 63.16% of its items are flagged Unhealthy vs. 52.14% dataset-wide. Risk is concentrated in a minority of chicken tender bundle items (~14% of its menu exceeds 900 calories) rather than spread evenly across the full menu.

## Recommendations

- Use the Health Risk Score and % Unhealthy (not raw item counts or any single nutrient) to compare restaurants — raw counts are skewed by menu size.
- Flag McDonald's large chicken tender/nugget bundles specifically rather than treating its full menu as uniformly high-risk.
- Treat sodium and cholesterol as independent risk factors from calories.
- Don't use micronutrient disclosure as a proxy for healthiness.
- Review fat composition, not just total fat, where saturated fat is a specific concern (Dairy Queen and Subway carry a higher saturated-fat share than their total-fat ranking alone suggests).

## Data Limitations

- Vitamin A, vitamin C, and calcium are missing for 41% of items; related averages reflect only disclosed values.
- No price field was available in the dataset, so average price per restaurant could not be analyzed.
- The 186g protein value for McDonald's 20-piece Buttermilk Crispy Chicken Tenders is unusually high for its portion size and may reflect a data entry inconsistency in the source dataset.
- The dataset represents a menu snapshot and may not reflect current items or reformulated recipes.

## Tools Used

- **Power BI Desktop** — data modeling, DAX, visualization
- **Power Query** — data cleaning and transformation
- **Microsoft Word** — diagnostic report
- **Microsoft PowerPoint** — summary presentation
