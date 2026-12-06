# Telecom Churn Predictor

This Flask app uses a trained Random Forest pipeline to predict whether a telecom customer stays or churns.

## Run the app

Use Python 3.13. Extract the ZIP, then open a terminal in the folder containing `app.py`.

```powershell
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000 in your browser. Leave the terminal open while using the app. Press Ctrl+C in the terminal to stop it.

## Try a real test customer

Enter 13 months, a monthly charge of $72.80, Month-to-Month contract, Bank Withdrawal, DSL, No offer, No online security, and Yes for premium tech support.

Click **Predict churn**. The expected prediction is **Stayed**, which matches the customer's actual outcome.

## Try a what-if example

Change **Tenure in months** from **13** to **1** and leave all other fields the same. Click **Predict churn** again. The expected prediction is **Churned**.

The 13-month profile comes from a real test customer. The 1-month profile shows how the model responds when you change one input.
