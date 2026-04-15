# Support Ticket Classification & Prioritization

## Project Overview

This project is a Machine Learning system that automatically classifies customer support tickets and assigns priority levels. It helps reduce manual effort and improves response time in support operations.

## Features

Automatic classification of tickets into categories such as Technical Issue, Billing Inquiry, Product Inquiry. Prediction of ticket priority levels such as High, Medium, Low. Real-time prediction for new inputs.

## Technologies Used

Python, Natural Language Processing (NLP), NLTK, Scikit-learn, TF-IDF Vectorization.

## Methodology

Text data is cleaned using preprocessing techniques such as lowercasing, removing punctuation, and removing stopwords. The cleaned text is converted into numerical features using TF-IDF. Machine Learning models (Naive Bayes) are trained to classify tickets and predict priorities.

## Example Output

Input: payment failed and money deducted
Output: ('Product inquiry','Medium')

## Conclusion

This project demonstrates the use of Machine Learning and NLP in solving real-world business problems by automating support ticket classification and prioritization.
