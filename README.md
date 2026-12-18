I'll start by reading both uploaded files to understand the project.

## Project Description

This project is an exploratory data analysis (EDA) of a travel agency's booking records, built in Python (pandas, NumPy, Matplotlib, Seaborn). The dataset holds 2,000 bookings across eight fields: Booking ID, travel month, destination type (Heritage, Religious, Beach, Hill Station, Adventure), booking channel (Walk-in, Agent, Website, Mobile App), package tier (Budget or Standard), customer feedback score, advance booking days and trip duration. The raw data has quality problems, including 100 duplicate rows and roughly 10% missing values in several columns. The notebook removes the duplicates and fills the gaps, using the median for numeric columns and the mode for categorical ones.

The cleaned data is then explored through four visualisations, each saved as an image: a boxplot of advance booking days by destination type, a scatter plot of trip length against feedback score, a histogram of trip-day distribution, and a line chart of average feedback by travel month. Together they show how far in advance customers book for different destinations, how trip duration relates to satisfaction (the raw correlation is about -0.41, so longer trips tend to score lower), how trip lengths are distributed, and how satisfaction changes with the season. The aim is to support decisions on package design, seasonal planning and customer experience.

## Key Points

- **Data:** 2,000 bookings and 8 columns, with Heritage (695) and Religious (657) as the dominant destination types, and Walk-in as the most common booking channel (1,069)
- **Cleaning:** 100 duplicates dropped; missing values imputed with the median (numeric) or mode (categorical)
- **Analysis 1:** Advance booking behaviour compared across destination types (boxplot)
- **Analysis 2:** Relationship between trip length and feedback score (scatter plot and correlation)
- **Analysis 3:** Spread of trip durations, which average about 13 days (histogram)
- **Analysis 4:** Seasonal satisfaction trend across the 12 months (line chart)
- **Business value:** Helps identify which destinations need early planning, whether shorter or longer trips please customers more, and which months deliver the best or worst experience
- **Tools:** Python, pandas, NumPy, Matplotlib and Seaborn, with an Excel source file

The notebook was uploaded without saved outputs, so the figures above come from profiling the Excel file directly. The correlation is from the raw data before cleaning and may shift slightly after imputation.
