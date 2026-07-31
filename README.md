# Algeria-Telecom-Sentiment-Analysis

This project provides a comprehensive data visualization and sentiment analysis solution for the three major Algerian mobile operators: **Ooredoo, Djezzy, and Mobilis**. 

The goal is to evaluate customer perception and brand image through Facebook interactions using NLP (Natural Language Processing) and Power BI.

## Project Overview
* **Data Source:** Facebook Posts and Comments datasets.
* **Sentiment Analysis:** Automated classification using a fine-tuned **BERT** model via the **Hugging Face** ecosystem.
* **Visualization:** Interactive Power BI dashboard focusing on competitive benchmarking and sentiment trends.

## Repository Structure
* `data/`: Contains the datasets used for the analysis (Excel/CSV).
* `scripts/`: Python script for AI-powered sentiment labeling.
* `report/`: Detailed PDF documentation of the methodology and results.
* `Project_Data_Vis.pbix`: The full Power BI project file.

## Sentiment Analysis (AI & NLP)
The core of the analysis uses a Transformer-based architecture to process complex dialectal text.

### The Model: CAMeLBERT
I utilized the **CAMeL-Lab/bert-base-arabic-camelbert-da-sentiment** model. 
* **BERT Architecture:** It uses a Bidirectional Encoder Representations from Transformers (BERT) base.
* **Hugging Face Integration:** The script implements the Hugging Face `transformers` library to manage the model pipeline and tokenization.
* **Dialectal Support:** Unlike standard Arabic models, this is specifically fine-tuned for **Dialectal Arabic (DA)**, making it highly effective for **Algerian Darija** and social media comments.

### AI Processing Logic:
1. **Tokenization:** Text is cleaned and truncated to a maximum of 512 tokens.
2. **Inference:** The BERT model analyzes the context of the comment.
3. **Classification:** The model outputs a probability score for three labels: `positive`, `negative`, and `neutral`.

## Power BI Dashboard Features

The dashboard consists of five interconnected pages accessible via a side navigation bar, featuring dynamic date filtering and operator benchmarking.

### 1. Main KPI Overview
<img width="1155" height="649" alt="page1" src="https://github.com/user-attachments/assets/976b9483-49cd-4d24-99b8-7cb117cdab80" />

Displays high-level performance metrics comparing Ooredoo, Djezzy, and Mobilis:
* **Total Number of Comments by Company:** Donut chart illustrating comment volume distribution.
* **Total Reactions by Company:** Donut chart breaking down total user reactions.
* **Total Posts Score by Company:** Bar chart comparing cumulative post scores.
* **Average Posts Score by Company:** Bar chart highlighting the average post impact per operator.

### 2. Publication Summary
<img width="1155" height="649" alt="page2" src="https://github.com/user-attachments/assets/45019073-417e-4299-81ee-604c89ca064f" />

Tracks posting volume and score performance over time:
* **Average Post Score by Company, Year and Month:** Line chart tracking monthly performance trends.
* **Total Number of Posts:** Donut chart showing the proportion of published posts per operator.
* **Total Post Score by Company, Year and Month:** Line chart displaying aggregate score evolution over time.

### 3. Publication Table
<img width="1155" height="649" alt="page3" src="https://github.com/user-attachments/assets/63b49cf7-3b7e-40ee-9784-299157c2115d" />

Provides a granular view of every published post and its individual reaction metrics:
* **Detailed Breakdown:** Table listing post ID, company, publication date, specific reaction counts (`Nb Angry`, `Nb Care`, `Nb Haha`, `Nb Like`, `Nb Love`, `Nb Sad`, `Nb Wow`), calculated post score, and full caption text.
* **Post Score Formula:** Evaluates overall engagement by weighting positive and negative reactions:
  $$\text{Post Score} = (2 \times \text{Love}) + (1.7 \times \text{Wow}) + (1.5 \times \text{Care}) + (1.2 \times \text{Like}) - (0.5 \times \text{Sad}) - (0.8 \times \text{Angry})$$

### 4. Comments Summary
<img width="1155" height="649" alt="page4" src="https://github.com/user-attachments/assets/1892d4cb-2ff1-4aff-9b7b-cfdf215513bd" />

Aggregates NLP sentiment outcomes and score trends across operators:
* **Total & Average Comment Score by Company:** Bar charts evaluating aggregate and average sentiment scores.
* **Percentage of Sentiments in Comments by Company:** 100% stacked bar chart displaying sentiment distribution (`Positif`, `Neutre`, `Négatif`).
* **Temporal Sentiment Trends:** Line charts mapping total and average comment sentiment scores month by month.
* **Comment Score Formula:** Calculates net sentiment impact:
  $$\text{Comment Score} = (1.2 \times \text{Positive}) + (0.3 \times \text{Neutral}) - (1 \times \text{Negative})$$

### 5. Comments Table
<img width="1155" height="649" alt="page5" src="https://github.com/user-attachments/assets/9207ad8b-d941-46db-bd79-d03cdfc43de5" />

Displays individual comment-level classification:
* **Record-Level Data:** Table listing post ID, company name, date, full user comment text (in Darija, French, or Arabic), and the CAMeLBERT-predicted sentiment label (`Positif`, `Neutre`, `Négatif`).


## Installation & Usage

### 1. Sentiment Analysis
To run the sentiment analysis script locally:
```bash
pip install -r requirements.txt
python scripts/analyse-sentiment.py
```

### 2. Dashboard
Open the `Project_Data_Vis.pbix` file using Power BI Desktop. Ensure the data source paths are updated to point to the files in the `data/` folder.
