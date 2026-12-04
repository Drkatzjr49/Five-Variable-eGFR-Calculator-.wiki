import os
import pandas as pd
import numpy as np
import openpyxl

print("Available files:", sorted(os.listdir(".")))

filepath = "Carson_Theoretical_Three_Marker_eGFR_Calculator_v2.2.xlsx"
xls = pd.ExcelFile(filepath)
print("Sheet names:", xls.sheet_names)

for sheet in xls.sheet_names:
    df = pd.read_excel(xls, sheet_name=sheet)
    print(f"\n--- Sheet: {sheet} (shape={df.shape}) ---")
    print(df.dropna(how="all").head(35).to_string())