🇺🇸 English | [🇧🇷 Português](README.pt-BR.md)

# Video Game Market Analysis (1980-2010) | Power BI

## About the Project

Project developed in four stages during a mentorship with [Gabriel Lima Gomes](https://www.linkedin.com/in/gabriellimagomes). Using sales data compiled by VGChartz and obtained from Kaggle, I carried out **data cleaning** and an **exploratory analysis** of the global games market, going beyond the numbers: testing popular beliefs, identifying patterns and interpreting the findings with historical context.

**Result in one line:** The market is concentrated in a few big hits and shows very distinct regional preferences, but the dataset only represents the industry reliably until the early 2010s, because it covers physical sales only.

📄 [Read the full article on LinkedIn](https://www.linkedin.com/pulse/how-did-video-game-market-evolve-from-1980-2010-what-might-delgado-mrxde/)

## Dashboards

### 1. Dataset Validation

![Time series of sales and distinct games](images/en-us/02_Time_Series.png)

Before interpreting any result, it tests whether the dataset covers the market across the whole period. The drop in records after 2010 reveals a limit of the source, not a decline of the industry.

### 2. Regional Differences

![Sales by console generation and region](images/en-us/03_Generations.png)

![Regional sales distribution by company](images/en-us/06_Company_Distribution.png)

![Regional sales distribution by genre](images/en-us/07_Genre_Distribution.png)

Compares platforms, companies and genres across regions. Japan stands apart from Western markets in its preference for handhelds, local companies and different game genres.

### 3. Market Concentration

![Sales outliers by platform](images/en-us/04_Outliers.png)

![Game count by platform](images/en-us/05_Games_per_Platform.png)

A few hits drive sales, which makes it harder for new competitors to enter. Nintendo's handhelds follow the opposite pattern: many releases that sell little individually but add up to a large volume.

### 4. Console Makers and Publishers

![Sales by console maker](images/en-us/01_Console_Makers.png)

![Global sales by company](images/en-us/08_Company_Sales.png)

Compares the performance of the three console makers and of the publishers. The absence of digital sales in the dataset limits any conclusion about who dominates the market.

## Tools and Techniques

- **LibreOffice Calc and Excel:** Splitting merged columns, converting to .xlsx and standardizing the numbers in the sales columns.
- **Power Query:** Fixing data types and handling missing records ("N/A" and "Unknown") in the platform, year and publisher columns.
- **DAX:** Calculated table with the chronological order of platforms and measures for the relative regional distribution of sales.
- **Visualization:** Line charts, column charts, tables and boxplots (Box and Whisker visual by MAQ Software).

## Data

Game sales data compiled by [VGChartz](https://www.vgchartz.com/) and obtained via [Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales) (dataset published by gregorut), with regional and global sales, in millions. After cleaning, the dataset went from 16,599 to 16,191 rows. It covers physical sales only.

The original dataset is not included in this repository, as its license on Kaggle is listed as "Unknown". To reproduce the analysis, download it directly from Kaggle.

## Project Author

**Henrique Delgado do Amaral e Silva** | [LinkedIn](https://www.linkedin.com/in/henriquedelgadoamaral/) | [Email](mailto:henrique.delgado.amaral@tutanota.com)
