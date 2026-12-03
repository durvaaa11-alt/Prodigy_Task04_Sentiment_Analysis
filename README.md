# Social Media Sentiment Analysis Using Python

### An Exploratory Analysis of Public Opinions, Brand Perceptions and Social Media Sentiments

---

## 1. Project Overview

Social media platforms generate enormous amounts of user-generated content every day. People share their opinions, experiences, feedback and reactions towards different products, services, companies and trending topics.

Understanding these opinions can help organizations identify customer satisfaction levels, recognize potential issues and improve their business strategies.

This project focuses on analyzing social media posts using Python to identify sentiment patterns and understand public attitudes towards different brands and topics.

The project uses the Twitter Entity Sentiment Analysis dataset to explore positive, negative, neutral and irrelevant sentiments through data cleaning, text preprocessing, exploratory data analysis and visualizations.

This project was developed as part of the **Prodigy Infotech Data Science Internship – Task 04**.

---

## 2. Project Objectives

The main objectives of this project are:

- Analyze sentiment patterns in social media data.
- Understand public opinions towards different brands and entities.
- Identify positive, negative, neutral and irrelevant sentiments.
- Clean and preprocess raw social media text.
- Explore frequently used words and expressions.
- Compare sentiment patterns across different entities.
- Visualize findings using professional charts and word clouds.
- Generate meaningful insights from social media data.

---

## 3. Dataset Information

**Dataset Name:** Twitter Entity Sentiment Analysis

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis

The dataset contains social media posts associated with different entities and their corresponding sentiment labels.

### Dataset Files

- `twitter_training.csv`
- `twitter_validation.csv`

### Dataset Variables

| Column | Description |
|---|---|
| ID | Unique identifier associated with a record |
| Entity | Brand, company or topic associated with the post |
| Sentiment | Sentiment category assigned to the post |
| Tweet | Original social media text |

### Sentiment Categories

- **Positive:** Posts expressing favourable opinions.
- **Negative:** Posts expressing unfavourable opinions.
- **Neutral:** Posts expressing neither clearly positive nor negative opinions.
- **Irrelevant:** Posts not considered relevant to the associated entity.

---

## 4. Tools and Technologies Used

The project was developed using the following technologies:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Regular Expressions | Text cleaning and preprocessing |
| WordCloud | Visual representation of frequent words |
| Google Colab | Development environment |
| GitHub | Project documentation and version control |

---

## 5. Project Methodology

The project follows a structured data analysis workflow.

### Phase 1: Data Loading and Exploration

- Imported the required Python libraries.
- Loaded the training and validation datasets.
- Examined the dataset dimensions and column names.
- Inspected sample records.
- Identified sentiment categories and unique entities.

### Phase 2: Data Cleaning

- Checked for missing values.
- Identified duplicate records.
- Removed duplicate entries.
- Handled records with missing tweet text or sentiment labels.
- Prepared the dataset for further analysis.

### Phase 3: Text Preprocessing

Social media text often contains unnecessary characters and formatting.

The following preprocessing operations were performed:

- Converted text into lowercase.
- Removed URLs.
- Removed user mentions.
- Removed hashtag symbols.
- Removed unnecessary special characters.
- Standardized whitespace.
- Prepared cleaned tweet text for analysis.

### Phase 4: Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the distribution of sentiment categories and identify patterns across different entities.

The analysis included:

- Sentiment frequency distribution.
- Sentiment percentage distribution.
- Entity-wise sentiment comparison.
- Frequently occurring words.
- Positive and negative tweet analysis.

---

## 6. Data Visualizations

The project includes several visualizations to communicate findings effectively.

### 1. Sentiment Distribution

A bar chart representing the number of positive, negative, neutral and irrelevant social media posts.

**Purpose:** Understand the distribution of sentiment categories.

### 2. Entity-wise Sentiment Heatmap

A heatmap comparing sentiment counts across selected brands and entities.

**Purpose:** Identify differences in public sentiment across entities.

### 3. Positive Sentiment Word Cloud

A word cloud representing frequently occurring words in positive social media posts.

**Purpose:** Explore commonly used words in positive conversations.

### 4. Negative Sentiment Word Cloud

A word cloud highlighting frequently occurring words in negative social media posts.

**Purpose:** Explore commonly used words in negative conversations.

### 5. Overall Sentiment Percentage

A doughnut chart showing the percentage distribution of different sentiment categories.

**Purpose:** Compare the relative contribution of each sentiment category.

### 6. Most Frequently Used Words

A horizontal bar chart displaying the most frequently occurring words.

**Purpose:** Identify common expressions and recurring discussion themes.

### 7. Entity-wise Sentiment Comparison

A stacked percentage bar chart comparing sentiment proportions across selected entities.

**Purpose:** Understand how public opinions vary between brands and topics.

---

## 7. Key Analysis Areas

The project focuses on the following analytical areas:

**Public Opinion Analysis**

Examining how users express their opinions through social media posts.

**Brand Sentiment Analysis**

Comparing the sentiment associated with different brands and entities.

**Text Frequency Analysis**

Identifying frequently occurring words and expressions.

**Customer Perception**

Understanding how sentiment patterns can provide insights into public attitudes and brand perception.

---

## 8. Business Applications

Social media sentiment analysis can support organizations in several ways:

- **Brand Monitoring:** Understand how people discuss a brand online.
- **Customer Feedback:** Identify positive experiences and recurring complaints.
- **Marketing Strategy:** Understand public reactions to products and campaigns.
- **Reputation Management:** Identify negative discussions that may require attention.
- **Market Research:** Explore public attitudes towards different brands and topics.
- **Customer Experience:** Use feedback patterns to identify potential areas for improvement.

---

## 9. Key Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world social media datasets.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Text processing using Python.
- Sentiment distribution analysis.
- Word cloud generation.
- Statistical data visualization.
- Interpreting analytical findings.
- Presenting data-driven insights.

---

## 10. Project Structure

The GitHub repository is organized as follows:

```text
prodigy-task04-sentiment-analysis/
│
├── Prodigy_Task04_Sentiment_Analysis.ipynb
│
├── visuals/
│   ├── Task04_Sentiment_Distribution.png
│   ├── Task04_Entity_Sentiment_Heatmap.png
│   ├── Task04_Positive_WordCloud.png
│   ├── Task04_Negative_WordCloud.png
│   ├── Task04_Sentiment_Percentage.png
│   ├── Task04_Top_Words.png
│   └── Task04_Entity_Comparison.png
│
├── README.md
│
└── requirements.txt
```

---

## 11. Conclusion

This project demonstrates how Python-based text analysis and data visualization can be used to explore social media sentiment patterns.

By analyzing positive, negative, neutral and irrelevant posts, the project provides a structured approach to understanding public opinions towards different brands and topics.

The visualizations make it easier to identify sentiment distributions, recurring words and differences in public perception across entities.

The project also highlights the importance of data cleaning, text preprocessing and exploratory analysis when working with unstructured social media data.

---

## 12. Future Scope

The project can be extended through:

- Machine learning-based sentiment classification.
- Natural Language Processing techniques.
- More advanced text feature extraction.
- Real-time social media sentiment monitoring.
- Interactive sentiment dashboards using Power BI.
- Deep learning-based sentiment prediction.

---

## 13. Author

**Durva Matlapur**

B.Sc. Data Science and Business Analytics Student

**Internship:** Prodigy Infotech – Data Science Internship

**Project:** Task 04 – Social Media Sentiment Analysis

**GitHub:** https://github.com/durvaaa11-alt

---

*This project was developed for educational and portfolio purposes as part of the Prodigy Infotech Data Science Internship.*
