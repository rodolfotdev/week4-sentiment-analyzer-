# Sentiment Analysis System
## Overview
This project implements sentiment analysis for product reviews using Natural Language
Processing (NLP) techniques from Chapter 23.
## Features
- **Two Analysis Methods:**
- Simple: Word counting based on positive/negative word lists
- Advanced: Machine learning using TextBlob
- **REST API** for easy integration
- **Visualization** of sentiment distributions
- **Text preprocessing** including tokenization and stop word removal
## How to Run
### 1. Install Requirements
```bash
pip install -r requirements.txt
```
### 2. Test the Analyzer
```bash
python test_sentiment.py
```
### 3. Start the API Server
```bash
python api_server.py
```
Then visit http://localhost:5000
## API Usage Example
```python
import requests
response = requests.post('http://localhost:5000/analyze',
json={'text': 'This product is amazing!'})
print(response.json())
```
## Understanding NLP Concepts
### Tokenization
Breaking text into words: "I love this" → ["I", "love", "this"]
### Stop Words
Common words we filter out: "the", "is", "at", "which"
### Sentiment Analysis
Determining if text is positive, negative, or neutral
## Challenges Encountered
I did not really know how to do this project. I had issued with it and nothing really worked, unfortunately. It broke multiple times.
## Real-World Applications
They use it to understand customer feelings, for marketing purposes, and to monitor brand perception.
## What I Learned
I think the most interesting thing I learned about what tokenization. It reminds me how google or oyutube uses "tags" to find the videos you are looking for. Also Sentiment analysis is another big one and how companies use this to get their product out there to more eyes. 
