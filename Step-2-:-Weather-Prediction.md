NOTE:
* Please check the Setup page first before running this step.
* This step is **OPTIONAL** since the example of weather prediction is already produced in the project repo. You can rerun if you want to update the future weather prediction.**

1. Check `weather_pred.py` file for any configuration. The number of days to predict is defined as the `n_future_pred` variable.
2. Run `weather_pred.py` file.
_If everything is set up properly the weather prediction will run and predict the weather for 180 days (default) in the future from the most recent date._
_The process will take a long time. Might be several hours depends on your machine._
3. All necessary output files will be saved in the correct directory for the next step.
* 3.1 `weather_output/pred_actual.csv` The prediction vs actual for the most recent 30 days 
* 3.2 `weather_output/future_pred.csv` The future weather prediction for the defined number of days. 