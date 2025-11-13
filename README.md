🩺 Medical Appointment No-Shows — Data Cleaning & Preprocessing



📖 About the Dataset

This dataset contains details about patients’ medical appointments and whether they showed up or not.
Data cleaning and preprocessing were performed in Python (Pandas & NumPy) using Jupyter Notebook to make it ready for analysis.

🧭 Steps Performed
1️⃣ Data Understanding

Explored dataset using:

apt.info(), apt.describe(), apt.head(), apt.tail(), apt.shape, apt.columns


→ Helped identify missing values, data types, and inconsistencies.

2️⃣ Handling Missing Values

Categorical Columns: Filled with "Unknown"

Numerical Columns: Filled using mean/median

Verified with apt.isnull().sum()

3️⃣ Fixing Data Types

Converted date columns:

apt['ScheduledDay'] = pd.to_datetime(apt['ScheduledDay'])
apt['AppointmentDay'] = pd.to_datetime(apt['AppointmentDay'])

4️⃣ Removing Duplicates

Removed duplicate records based on IDs:

apt.drop_duplicates(subset=['AppointmentID', 'PatientID'], inplace=True)

5️⃣ Cleaning Categorical Columns

Gender: Standardized to Male / Female

SMS_received & No_show: Converted to binary (1/0) using NumPy

Hypertension & Scholarship: Unified all truthy/falsey values → Yes / No

6️⃣ Outlier Check

Checked numerical columns using apt.describe() → No significant outliers found ✅

7️⃣ Saving the Cleaned Dataset
apt.to_csv('cleaned_medical_appointments.csv', index=False)

✅ Summary

✔️ Removed duplicates & handled missing values
✔️ Standardized categorical and boolean data
✔️ Fixed date types & ensured consistency
✔️ Dataset ready for EDA & ML modeling

💾 Output File: cleaned_medical_appointments.csv
📊 Tools Used: Python | Pandas | NumPy | Jupyter Notebook
