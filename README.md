## Property Address Classifier

This project is all about teaching a machine how to read property addresses and decide what type of property they belong to — for example, whether the address refers to a flat, a commercial unit, a plot, land, or something other.

Instead of manually tagging thousands of addresses, this model helps automate the process.

## What This Project Does

You give the model an address like:

"3 BHK Apartment near Metro Station, Sector 20"


and it will predict something like:

flat


The goal is to make this as accurate as possible.

## How the Model Learns

Since machines don’t understand text naturally, we follow a few steps:

#### Clean the text
→ Lowercase, remove special characters, remove extra spaces.

#### Convert text to numbers (TF-IDF)
→ Words become numerical values based on how important they are.

#### Train a machine learning model (Linear SVM)
→ The model learns patterns between text and property categories.

#### Evaluate the model
→ We check accuracy, precision, recall, and confusion matrix.

#### Save the trained model
→ So we can use it later without retraining.
## Why Linear SVM?

The dataset has around 9,000 rows, which is a comfortable size where:

1.Too small for deep learning (like BERT) to shine fully

2. Bigger than what rule-based or Naive Bayes handles best

3. Text is short and keyword-based (addresses), which Linear SVM handles extremely well

So Linear SVM gives a great balance of speed and accuracy.

## Example Usage (After Training)
Once the model is saved, you can load it and make predictions like this:

#### prediction = predict_category("Plot no 45 near highway sector 11")
#### print(prediction)


Output:

#### houseorplot
