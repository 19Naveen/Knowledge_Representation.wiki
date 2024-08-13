# Knowledge Representation and Insight Generation from Structured Datasets

Welcome to the Knowledge Representation project, developed by Bit Bandits for the Intel Unnati Industrial Training Program 2024. This AI-powered tool is designed to process, analyze, and generate insights from structured datasets, empowering organizations to make data-driven decisions.

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [About the Project](#about-the-project)
3. [Key Features](#key-features)
4. [How It Works](#how-it-works)
5. [Technical Details](#technical-details)
6. [Datasets Utilized and Analyzed](#Datasets-Utilized-and-Analayzed)
7. [Installation](#installation)
8. [Usage Guide](#usage-guide)
9. [The Team](#the-team)
<!--
10. [Contributing](#contributing)
11. [License](#license)
-->

## Problem Statement

### Objective

The primary objective of this project is to develop an AI-based solution that can effectively represent knowledge and generate insights from any structured dataset. The solution should be capable of processing and analyzing structured data, identifying patterns, and generating meaningful insights that can aid in decision-making processes.

### Challenge

In the era of big data, organizations across various sectors are generating massive amounts of data every day. This data, if processed and analyzed correctly, can provide valuable insights that can significantly improve the decision-making process. However, the challenge lies in effectively representing this knowledge and extracting useful insights from it.

Our task is to develop an AI-based solution that can handle this challenge. Using structured datasets from sources such as the UCI Machine Learning Repository, our solution processes these datasets, represents the knowledge contained within them effectively, and generates meaningful insights.

## About the Project

Knowledge Representation is an advanced AI solution that transforms raw data into actionable knowledge. By leveraging machine learning and natural language processing, our tool provides a user-friendly interface for data analysis, visualization, and insight generation. It addresses the critical need for efficient data processing and insight extraction in the age of information overload.

## Key Features

1. **Data Pre-processing**: Automatically cleans and prepares your dataset for analysis.
2. **Knowledge Representation**: Visualizes data through intuitive graphs, charts, and other formats.
3. **Pattern Identification**: Uncovers trends, anomalies, and significant patterns within your data.
4. **Insight Generation**: Produces meaningful, actionable insights based on identified patterns.
5. **Scalability**: Handles datasets of various sizes and complexities.
6. **User-friendly Interface**: Ensures easy interaction and understanding of generated insights.
7. **Natural Language Querying**: Allows users to ask questions about their data in plain English.
8. **Interactive Visualizations**: Provides dynamic, customizable charts for data exploration.
9. **Machine Learning Integration**: Offers predictive modeling capabilities for classification and regression tasks.

## How It Works

![Process Flow](<img/Knowrep Process diagram - Bit Bandits.png>)

1. **Upload**: Users upload their CSV files through the Streamlit interface.
2. **Process**: The application pre-processes the data, handling encoding detection and basic cleaning.
3. **Analyze**: Leveraging machine learning algorithms, the tool identifies patterns and generates insights.
4. **Visualize**: Results are presented through clear, interactive visualizations using Matplotlib and Seaborn.
5. **Interact**: Users can ask questions about their data using natural language, which are answered by our AI agent.
6. **Predict**: For applicable datasets, users can run machine learning predictions using various algorithms.

## Technical Details

### Architecture

![Architecture Diagram](</img/Knowrep Architecture diagram - Bit Bandits - Large.jpg>)

Our application is built on a modular architecture, with key components including:

- **Main.py**: The entry point of the application, handling the Streamlit UI and orchestrating other modules.
- **KnowRep.py**: Core knowledge representation and insight generation logic.
- **Processing.py**: Data preprocessing and cleaning utilities.
- **Model.py**: Machine learning model selection and training.
- **Tools.py**: Utility functions for file handling, data loading, and preprocessing.
- **chat_with_csv.py**: Natural language interaction with the dataset.
- **agent_tools.py**: Custom tools for the AI agent to interact with the database and format responses.
- **ui_template.py**: CSS and HTML templates for a polished user interface.

### Key Technologies and Libraries

- **Python**: The core programming language used.
- **Streamlit**: For building the web-based user interface.
- **Pandas**: For data manipulation and analysis.
- **Scikit-learn**: For machine learning algorithms and data preprocessing.
- **XGBoost**: For gradient boosting machine learning.
- **Matplotlib & Seaborn**: For data visualization.
- **LangChain**: For building applications with large language models.
- **SQLAlchemy**: For database operations and SQL query generation.
- **Google Generative AI LLM**: For natural language processing and generation, we used LLM: `gemini-pro`

## Datasets Utilized and Analayzed

## Weather Pattern Analysis (Classification)

#### Dataset Overview
11,586 weather observations with 11 features including temperature, humidity, wind speed, and atmospheric conditions.

#### Key Findings
1. **Temperature-Humidity Correlation**: Strong positive correlation (0.71) indicating a significant relationship between temperature and humidity levels.
2. **Precipitation Dynamics**: Moderate positive correlation (0.42) between wind speed and precipitation probability, suggesting increased rainfall likelihood during windy conditions.
3. **Visibility Factors**: Moderate negative correlation (-0.40) between cloud cover and visibility, highlighting the impact of cloud density on visual range.

#### Actionable Insights
1. Implement real-time monitoring systems for temperature and humidity to mitigate health risks during extreme weather events.
2. Develop predictive models for precipitation based on wind speed data to improve weather forecasting accuracy.
3. Optimize outdoor activity planning and travel logistics based on visibility and cloud cover predictions.
---
## Real Estate Market Insights (Regression)

#### Dataset Overview
Comprehensive data on Melbourne's real estate market, including property characteristics, pricing, and geographical information.

#### Key Findings
1. **Price Distribution**: Right-skewed distribution with a median of $870,000, indicating a concentration of properties in the mid-range market.
2. **Geographical Trends**: Premium properties clustered in suburbs like Brighton and Toorak, with more affordable options in areas such as Werribee and Melton.
3. **Property Type Analysis**: Houses dominate the market (70% of listings) and command higher prices compared to units and townhouses.

#### Actionable Insights
1. Develop targeted marketing strategies for different suburbs based on property types and local price points.
2. Optimize pricing models to account for seasonal fluctuations and preferred sale methods in different areas.
3. Focus urban development initiatives on high-value areas to enhance property desirability and values.

## Installation

To set up the Knowledge Representation tool locally:

1. Clone the repository:
   ```
   git clone https://github.com/19Naveen/Knowledge_Representation.git
   ```
2. Navigate to the project directory:
   ```
   cd Knowledge_Representation
   ```
3. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage Guide

1. Run the application:
   ```
   streamlit run Main.py
   ```
2. Open your web browser and navigate to the provided local URL (typically `http://localhost:8501`).
3. Enter your API key in the sidebar (required for certain AI functionalities).
4. Upload your CSV file using the file uploader in the sidebar.
5. Click "Process File" to begin analysis.
6. Navigate through the different tabs to access various features:
   - **Home**: Overview and instructions
   - **Insights Generation**: Automated analysis and visualization of your data
   - **Chat with CSV**: Ask questions about your data in natural language
   - **ML Prediction**: Run machine learning predictions on your dataset

## The Team

Meet the Bit Bandits:

- [Naveenkumar D](https://github.com/19Naveen)
- [Siranjeevi K](https://github.com/SiranjeeviK)
- [Mithun Raaj S](https://github.com/Mithuncris)
- [Pathmesh G](https://github.com/Pathmesh)
- [Ponnarasu A](https://github.com/ponnarasua)

<!--
## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
-->
---

Developed with ❤️ by Bit Bandits for the Intel Unnati Industrial Training Program 2024. For any questions or support, please open an issue in our GitHub repository.