# Airbnb Booking Analysis Using Exploratory Data Analysis (EDA)

An interactive Airbnb listing analysis dashboard built with Python and
Streamlit to explore room types, prices, neighbourhoods, host activity,
reviews, and listing availability through Exploratory Data Analysis
(EDA).

## Project Overview

This project analyses the `AB_India_2019.csv` dataset and presents
findings through visualisations and an interactive Streamlit dashboard.
It demonstrates how data cleaning, descriptive statistics, and visual
analysis can turn raw listing records into understandable insights.

**Important dataset note:** This project uses a Bengaluru-themed adapted
version of the original NYC Airbnb 2019 dataset for educational EDA.
Neighbourhood names and geographic information have been adapted to
represent Bengaluru, while several numerical variables are retained from
the source dataset. Therefore, the results must not be interpreted as
actual Bengaluru Airbnb market statistics.

## Features

-   Explore Airbnb listings by room type.
-   Compare listing counts across neighbourhood labels.
-   Examine listing price distributions and price outliers.
-   Compare average prices by room type.
-   Explore price versus number of reviews.
-   Analyse listing availability and host activity.
-   View correlations among selected numerical variables.
-   Use an interactive room-type filter and dashboard summaries.

## Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Streamlit

## Dataset

-   **File:** `AB_India_2019.csv`
-   **Records:** 48,895 rows
-   **Columns:** 16

Place the CSV file in the location expected by the application before
running it. If the dataset is not included in this repository, add it
locally; check applicable dataset terms before redistributing it
publicly.

## Run the Project Locally

1.  Clone the repository:

    ``` bash
    git clone https://github.com/vyshnavialluru/airbnb-booking-analysis.git
    cd airbnb-booking-analysis
    ```

2.  Create and activate a virtual environment (recommended):

    ``` bash
    python -m venv venv
    ```

    On Windows:

    ``` bash
    venv\Scripts\activate
    ```

    On macOS/Linux:

    ``` bash
    source venv/bin/activate
    ```

3.  Install the required packages:

    ``` bash
    pip install pandas numpy matplotlib seaborn streamlit
    ```

4.  Make sure `AB_India_2019.csv` is available at the path used in the
    application.

5.  Start the Streamlit app. Replace `app.py` with your actual main
    Python filename if it is different:

    ``` bash
    streamlit run app.py
    ```

## Project Links

-   **Live Streamlit Dashboard:**
    https://vyshnavialluru-airbnb-booking-analysis-app-v9si3p.streamlit.app
-   **GitHub Repository:**
    https://github.com/vyshnavialluru/airbnb-booking-analysis

## Key Analysis Notes

-   Price-focused visualisations use records where `price > 0` and
    `price <= 500` to improve chart readability.
-   The dataset's mean price is approximately 152.72 and its median
    price is approximately 106, in the dataset's retained price units.
-   The correlation between `number_of_reviews` and `reviews_per_month`
    is approximately +0.59.
-   The correlation between `price` and `number_of_reviews` is
    approximately -0.05.
-   Correlation indicates association, not causation. Review counts are
    not the same as bookings, and availability values are not direct
    measures of demand or occupancy.

## Project Scope

This is a descriptive Exploratory Data Analysis project. It does not
provide a booking engine, live inventory integration, booking
prediction, or price prediction.

## Author

**ALLURU VYSHNAVI**\
Roll Number: `2571A47001`\
Department of CSE -- Artificial Intelligence & Data Science (CAD)\
Narayana Engineering College (Autonomous), Nellore
