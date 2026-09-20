# 🎓 NMT Performance by Gender Analysis
*(Power Bi | Power Query | DAX)*

## 📖 Project Overview
There is a common stereotype that women are better at humanities subjects, while men are better at STEM subjects. I have decided to test this using data from the Ukrainian National Multi-Subject Test (NMT) from 2022 to 2025. The main metrics in this project are the average score and the percentage of participants who failed the test (i.e., did not meet the threshold).

The data was obtained from the official website of [the Ukrainian Center for Educational Quality Assessment](https://zno.testportal.com.ua/opendata).

## 📂 Project Files
Here are the main files included in this repository.

| File | Description |
| :--- | :--- |
| 📊 **[nmt_report.pbix](nmt_report.pbix)** | **The Source File**. Download this to interact with the full dashboard in Power BI Desktop. |
| 📄 **[nmt_report.pdf](nmt_report.pdf)** | **Static Preview**. A high-quality PDF export of the primary report page. |
| 🔗 **[model_schema.png](model_schema.png)** | **The Architecture**. A diagram of the data model designed for performance. |

## ⚙️ Methodology 
After importing the datasets, I used Power Query for data transformations. Four tables were merged into one, and then the created main table was split into two: the first contains participant data (sex, year of birth/exam, etc.), and the second contains performance on each test. This improved the data model and optimized calculation performance.

The next step was DAX. I added two calculated columns: Ball_Intervals and Subject_Category to the 'ball' table. After that, I created measures and organized them into separate tables: 'measures' and 'measures filtered'.

## 👁️ Preview

![retail_sales](https://github.com/user-attachments/assets/e688dcd5-00b4-4a7c-a1f7-0591d6a6fab0)

## 🔍 Insights

### Humanities

The difference in scores between men and women is significant, with **women outperforming men** by an average of 4 points. The percentage of students who failed is below 1% for both groups; however, women still perform slightly better, although the advantage does not exceed **a quarter of a percent**. Women outperform men in every region, with the largest gap reaching 6 points in the Lviv Oblast.

Therefore, **women perform noticeably better** in humanities subjects.

### STEM

Both genders perform at **a similar level** in STEM subjects, with the difference not exceeding 1 point. There is **no meaningful difference** in the percentage of failed tests between men and women, as the gap remains below 1%. Regional advantages vary between genders and fluctuate from year to year. Despite this, there are regions where one gender consistently performs better: men in Zakarpattia Oblast (by 1.5 points) and women in Lviv Oblast (by 2 points).

Altogether, both men and women perform **at the same level** in STEM subjects.

### Overall

The higher average score among women is driven entirely by their **stronger performance in humanities** subjects, since STEM subjects are completed at a similar level by both genders. Higher humanities scores among women are associated with **a larger share of results** in the 161-200 range, while men more often score within the 121-140 range. Despite women having a higher average score overall, men show slightly **stronger positive correlations** between performance across subjects. In other words, if a man performs well in STEM subjects, the probability that his humanities scores will also be at a similar level is higher than for women.

## 💡 Conclusions

The stereotype that women are more inclined toward the humanities and men toward STEM subjects **cannot be fully confirmed**, since both genders perform equally well in STEM subjects, even though women perform better in humanities subjects.


