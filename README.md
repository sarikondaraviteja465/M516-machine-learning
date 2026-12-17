# AI for Sustainability: Machine Learning-Based Hourly Bicycle Demand Prediction for Sustainable Urban Mobility in Seoul

The [standalone notebook](M516_Seoul_Bike_Demand_Standalone.ipynb) contains the data audit, chronological split, model training, evaluation, plots and one-hour prediction. Copy the project folder to the other computer so the notebook stays beside the `data` folder. Python 3.13.5 on Windows was used to verify the notebook. Internet access is needed for the initial package installation.

## Run on Windows

Open PowerShell in the folder containing this README.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab==4.3.4 numpy==2.1.3 pandas==2.2.3 scikit-learn==1.6.1 matplotlib==3.10.0
.\.venv\Scripts\python.exe -m jupyterlab M516_Seoul_Bike_Demand_Standalone.ipynb
```

## Run on macOS or Linux

Open Terminal in the same folder and use the Python 3.13 interpreter.

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install jupyterlab==4.3.4 numpy==2.1.3 pandas==2.2.3 scikit-learn==1.6.1 matplotlib==3.10.0
.venv/bin/python -m jupyterlab M516_Seoul_Bike_Demand_Standalone.ipynb
```

In JupyterLab, choose **Run → Run All Cells**. Keep the ZIP at `data/raw/seoul_bike_sharing_demand.zip`. The notebook reads it directly and trains the model in memory. All model code and plotting code are in the notebook.

## Compare with the report

The notebook reproduces 8,760 rows, a 267.72 test MAE for gradient boosting versus 504.72 for the hourly median, and a one-hour example of 616 estimated bikes. Prediction timing varies by computer. The notebook runs the report's training and prediction workflow directly in Jupyter cells.

The original dataset is provided under CC BY 4.0. [UCI dataset record](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand)

The report and code were prepared as AI-assisted reference materials. Review and explain the work in your own words for the presentation.
