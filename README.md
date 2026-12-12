# Hotel Booking Data Cleaning
## Goal
The objective is to turn a messy export of hotel bookings into a table that shows which booking channel each reservation came from.
## The Data
The dataset is a tab separated file with 195 rows and four columns, Date,Company, Person Name and Room Numner, All bookings are dated 1st Janauary 2002
## Problems Found
42 rows were not bookings. They held only a channel name (such as Hotels or Expedia) in the Date column, listed after the bookings it applied to.
19 bookings had no company name.
## Cleaning steps
Loaded the file with pandas, using a tab delimiter.
Copied each channel name into a new column, Text Value.
Back-filled that column so every booking has its channel.
Removed rows with missing values, which dropped the channel-name rows and the bookings without a company.
## Results
The cleaned table has 134 bookings.
## Limitation
The 19 bookings without a company name are not counted above. Including them, there are 153 bookings.
## Tools I Used
Python, pandas, NumPy, Matplotlib, Jupyter Notebook in VS Code
