# Flight fare estimation

A historical price-modeling experiment with a training notebook and a Flask form. The output is an estimate in rupees based on the trained data. The app has no connection to live fares or booking inventory.

## Inspect and run

Start with `flight_fare.ipynb` to understand the model and feature order. The app loads `flight_reg_rf.pkl` at startup. Use a trusted artifact and a compatible isolated environment. The original dependency file pins scikit-learn 0.24.2.

Run `python app.py` from the repository root and enter a sample itinerary. The form sends the route, times, airline and stops to `/predict`. Compare a same-day trip with one crossing midnight. The current code computes hours and minutes separately, which can misrepresent elapsed time.
