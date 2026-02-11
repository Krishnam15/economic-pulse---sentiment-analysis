# 📊 Economic Pulse – Text-Based Economic Sentiment Analysis

## Overview
Economic indicators such as GDP and inflation are released with significant delays, making it difficult to assess real-time economic conditions.  
This project addresses that gap by building an automated pipeline that scrapes economic news articles and applies Natural Language Processing (NLP) techniques to analyze sentiment and thematic trends in the Indian economy.

The system combines **web scraping**, **sentiment analysis**, and **topic modeling** to provide a near real-time, text-driven view of economic sentiment.

## Problem Statement
How can unstructured economic news data be automatically collected and analyzed to extract timely insights about economic sentiment and dominant themes, without relying solely on lagging official indicators?

## Solution Overview
The project implements an end-to-end pipeline that:
1. Scrapes nation-focused economic news articles from reputable financial sources
2. Cleans and preprocesses raw text data
3. Performs sentiment analysis to classify articles as positive, negative, or neutral
4. Applies topic modeling to uncover dominant economic themes
5. Visualizes results through charts and an interactive web interface

This approach enables scalable, automated analysis of evolving economic narratives.

## Key Features
- Automated scraping of dynamically loaded news content using Selenium
- Robust text cleaning and preprocessing pipeline
- Sentiment classification using VADER (NLTK)
- Topic modeling using Latent Dirichlet Allocation (LDA)
- Visual analysis of sentiment distribution and dominant themes
- Optional interactive dashboard using Streamlit

## System Architecture
The system is designed as a modular pipeline:
- **Data Acquisition:** Selenium + BeautifulSoup for dynamic scraping
- **Preprocessing:** Pandas + NLTK for cleaning and normalization
- **NLP Analysis:**  
  - Sentiment analysis using VADER  
  - Topic modeling using Gensim (LDA)
- **Visualization:** Matplotlib / Seaborn
- **Application Layer:** Streamlit-based interface for interactive exploration

Each module is loosely coupled, enabling easy extension or replacement.

## NLP Techniques Used
- Lowercasing and punctuation removal
- Tokenization and stopword removal
- Lemmatization using NLTK
- Lexicon-based sentiment scoring (VADER)
- Topic extraction using LDA

## Results & Insights
- Identified overall economic sentiment trends across scraped articles
- Observed dominant themes such as:
  - Inflation and price dynamics
  - Economic growth and GDP-related discussions
  - Global trade and macroeconomic influences
- Visualized sentiment distributions and topic-level word patterns to support interpretability

The results demonstrate that textual news data can act as a complementary signal to traditional economic indicators.

## Tech Stack
- **Programming Language:** Python
- **Web Scraping:** Selenium, BeautifulSoup
- **Data Processing:** Pandas
- **NLP:** NLTK (VADER), Gensim (LDA)
- **Visualization:** Matplotlib, Seaborn
- **Interface:** Streamlit
- **Storage:** CSV / Excel

## Ethical Considerations
- Scraping limited to publicly accessible content
- Respect for robots.txt and rate-limiting via delays
- No personal or sensitive data collected
- Usage restricted to academic and analytical purposes
