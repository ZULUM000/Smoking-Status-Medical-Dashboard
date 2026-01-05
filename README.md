# Smoking Health Risk Analysis Dashboard

## Project Overview

This Power BI dashboard provides an interactive and visually immersive analysis of the health risks associated with smoking. It focuses on the physiological impact on vital organs and correlates lifestyle habits—such as smoking duration and daily intake—with critical health metrics like BMI, cholesterol, and hypertension.

The project was replicated from the [End-to-End Healthcare Data Analytics Project](https://youtu.be/OgDq5GfUVrk?si=l5UXJzCcPdpmSt15) by **Isaac Emmanuel**.

---

## Key Features
<img width="1741" height="807" alt="image" src="https://github.com/user-attachments/assets/2556d0c3-c0d2-469d-9528-122ee62b9b86" />


### 1. Interactive Anatomical Visuals

* **Organ-Specific Analysis**: Users can toggle between different vital organs, including the **Heart, Kidneys, Liver, Lungs, and the entire Human Body**.
* **Dynamic Condition States**: A dedicated slicer allows users to switch between **"Healthy"** and **"Damaged"** states, providing a clear visual representation of how smoking affects organ health using medical images.

### 2. Comprehensive Health Metrics

* **Executive Summary Card**: Displays the total patient count, average age, and average Body Mass Index (BMI).
* **Correlation Tracking**: A line chart visualizes the relationship between **Smoking Duration (Years)** and **Cigarettes Per Day (CPD)** across different age cohorts.

### 3. Risk Factor Segmentation

* **Smoking Status**: A breakdown of the patient population into **Never, Current, and Former** smokers using a donut chart.
* **Gender-Based Insights**: A Ribbon Chart analyzing smoking status distribution between male and female demographics.
* **Hypertension & Cholesterol Analysis**: A stacked bar chart that evaluates the risk levels of blood pressure and average cholesterol across various age groups.

---

## Technical Stack & Implementation

### Tools Used

* **Power BI Desktop**: For data modeling, visualization, and report authoring.
* **Power Query**: Used for data cleaning, such as promoting headers and transforming image URL strings.
* **Chicklet Slicer**: A custom visual used to create the interactive icon-based organ selection menu.

### Data Architecture

The analysis is driven by four primary datasets covering:

* **Patient Demographics**: ID, Age, and Gender.
* **Lifestyle Habits**: Smoking status, years of smoking, and daily cigarette consumption.
* **Health Indicators**: BMI, cholesterol levels, and family history.
* **Anatomical Assets**: Web-hosted URLs for organ icons and 3D medical images.

---

## Dashboard Insights (Logical Highlights)

* **Calculated Age Grouping**: Patients were categorized into 10-year age buckets (e.g., 18-28, 29-38) to identify trends in health deterioration over time.
* **Dynamic Image Rendering**: Used the **Web URL** data category to dynamically swap organ visuals based on the user's selection in the Chicklet Slicer and Condition toggle.
* **Statistical Averaging**: Metrics like BMI and Cholesterol are calculated as averages rather than sums to ensure clinical accuracy across varying population sizes.

---

## How to Use the Dashboard


1. **Filter by Gender**: Use the top slicer to view data specifically for Males or Females.
2. **Select an Organ**: Click on an organ icon (e.g., Lungs) in the left sidebar to update the central visual.
3. **Toggle Condition**: Switch between "Damaged" and "Healthy" to see the visual and statistical impact of smoking-related damage.
4. **Analyze Trends**: Observe the bottom charts to see how smoking intensity (CPD) correlates with age-related health risks.

---

## Credits

This project is a replication and refinement of the tutorial provided by **Isaac Emmanuel (Analysis with Emanuel)**.

* **Original Tutorial**: [End-to-End Healthcare Data Analytics Project | Full Power BI Dashboard Tutorial](https://youtu.be/OgDq5GfUVrk?si=l5UXJzCcPdpmSt15)
* **Re-Creator**: Enoch Chukwuebuka, Data Analyst.
