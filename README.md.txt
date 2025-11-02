 Ghana Weather Data ETL (MongoDB + Python)

 Project Overview

This project demonstrates a complete ETL (Extract, Transform, Load) process using Python, Pandas, and MongoDB.

It begins with messy weather data for Ghana’s 16 regions, cleans and transforms it using Pandas, and then loads the cleaned dataset into MongoDB Compass for analysis and visualization.



 Tech Stack
	•	Python
	•	Pandas
	•	NumPy
	•	PyMongo
	•	MongoDB Compass
	•	MongoDB (NoSQL)



 Project Structure
	•	ghana_weather_messy.csv – original messy dataset
	•	etl_weather_mongodb.py – main ETL script
	•	requirements.txt – project dependencies
	•	README.md – project documentation



 ETL Steps

1. Extract

Load the messy CSV weather data into a Pandas DataFrame.

2. Transform

Clean and structure the data by:
	•	Removing non-numeric values from temperature and humidity
	•	Filling missing values with averages or defaults
	•	Normalizing text (e.g., converting “sunny” → “Sunny”)
	•	Removing duplicates

3. Load

Insert the cleaned data into MongoDB under a new collection named cleaned_weather_data within the ghana_weather_db database.
The data can then be explored using MongoDB Compass.



 Example Output

Original Data (Messy)
Accra – 30°C, 75%, sunny
Ashanti – 28, -, (empty)
Volta – 31C, 85, cloudy

Cleaned Data (Loaded to MongoDB)
Accra – 30.0°C, 75.0%, Sunny
Ashanti – 28.0°C, 80.5%, Unknown
Volta – 31.0°C, 85.0%, Cloudy



 How to Run the Project
	1.	Clone the repository and open it in your Python environment.
	2.	Install the required dependencies listed in the requirements.txt file.
	3.	Run the ETL script to clean and load the data.
	4.	Open MongoDB Compass and connect to your local MongoDB instance.
	5.	Navigate to ghana_weather_db → cleaned_weather_data to view the cleaned dataset.



 What You’ll Learn
	•	How to perform ETL with Python and MongoDB
	•	How to clean and transform messy data with Pandas
	•	How to connect Python to MongoDB using PyMongo
	•	The differences between SQL (MySQL) and NoSQL (MongoDB) workflows



 License

This project is open-source and available under the MIT License.