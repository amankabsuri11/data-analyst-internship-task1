Task 1: Data Cleaning & Preprocessing
Dataset: Medical Appointment No-Shows ## Changes Made:

1. Extracted Dates: Created `schedule_date` and `appointment_date` 
   columns from original timestamps using DATEVALUE(LEFT(...,10))

2. Calculated Lead Time: Created `days_before` column 
   (appointment_date - schedule_date)

3. Age Grouping: Created `age_group` column 
   (Child / Young Adult / Adult / Senior)

4. Status Labels: Replaced binary 0/1 in No-show with 
   readable "No-Show" / "Showed Up"

5. Outlier Removed: Deleted 1 row where Age = -1 
   (logically impossible value â€” data entry error)

6. Renamed Headers: All 14 columns renamed to 
   lowercase snake_case convention

7. Verified â€” No Issues Found:
   - Missing values: 0 across all columns
   - Duplicate rows: 0
   - Gender: uniform (F/M only)
   - Neighbourhood: all 81 values consistently uppercase
