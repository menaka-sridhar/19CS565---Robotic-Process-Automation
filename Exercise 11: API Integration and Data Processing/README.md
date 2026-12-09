# EXPERIMENT 11: API INTEGRATION AND DATA PROCESSING

## NAME: MENAKA M S

## REG NO: 212225040232

## AIM:

To call a REST API using UiPath, process the JSON response, extract weather information such as temperature and humidity, and store the processed data in a database.

## SOFTWARE REQUIRED:

* UiPath Studio
* Internet Connection
* OpenWeatherMap API Account
* UiPath.WebAPI.Activities Package
* UiPath.Database.Activities Package
* SQL Server Management Studio (SSMS)

## ALGORITHM:

### Step 1:

Launch UiPath Studio and create a new Process named `APIIntegration`.

### Step 2:

Open Manage Packages and install the following packages:

* UiPath.WebAPI.Activities
* UiPath.Database.Activities

### Step 3:

Open Main.xaml and add the HTTP Request activity.

### Step 4:

Configure the HTTP Request activity with the following details:

* Method: GET
* URL: OpenWeatherMap API URL
* API Key: Your valid API key

### Step 5:

Store the HTTP response in a String variable named `response`.

### Step 6:

Add the Deserialize JSON activity and convert the API response into a JSON object named `jsonObj`.

### Step 7:

Use Assign activities to extract the weather information:

**Temperature:**

```vb
CDbl(jsonObj("main")("temp").ToString) - 273.15
```

**Humidity:**

```vb
CInt(jsonObj("main")("humidity").ToString)
```

### Step 8:

Create a database named `WeatherDB` in SQL Server and create a table named `WeatherData`.

### Step 9:

Use the Connect to Database activity to establish a connection with SQL Server.

### Step 10:

Use the Execute Non Query activity to insert the extracted temperature and humidity values into the database.

### Step 11:

Save and run the workflow to retrieve weather information and store it in the database.

## PROCEDURE:

1. Open UiPath Studio and create a new Process named `APIIntegration`.
2. Open Manage Packages.
3. Search for and install UiPath.WebAPI.Activities.
4. Install UiPath.Database.Activities.
5. Open Main.xaml.
6. Add the HTTP Request activity to the workflow.
7. Set the request method to GET and enter the Weather API URL.
8. Store the API response in a String variable.
9. Add the Deserialize JSON activity to process the response.
10. Use Assign activities to extract temperature and humidity.
11. Create the WeatherDB database and WeatherData table in SQL Server.
12. Add the Connect to Database activity and configure the connection string.
13. Add the Execute Non Query activity to insert the extracted weather data.
14. Save and run the workflow.
15. Verify the inserted weather information using SQL Server.

## WORKFLOW:

```text
Start
  |
Create API Integration Project
  |
Configure HTTP Request
  |
Call Weather API
  |
Receive JSON Response
  |
Deserialize JSON
  |
Extract Temperature and Humidity
  |
Connect to SQL Server
  |
Insert Data into Database
  |
Verify Database Records
  |
End
```

# OUTPUT SCREENSHOTS:

## 1. API Integration Workflow

<img width="498" height="558" alt="image" src="https://github.com/user-attachments/assets/6a3e43ea-efea-453a-8047-634698cb1845" />
<img width="433" height="337" alt="image" src="https://github.com/user-attachments/assets/f126f827-3559-4248-9773-8f30fc8c4f46" />


## 2. Weather API Response

<img width="525" height="572" alt="image" src="https://github.com/user-attachments/assets/171e4f4f-3254-4e1b-96bb-da67027e5366" />


## 3. Database Output

<img width="482" height="246" alt="image" src="https://github.com/user-attachments/assets/5aed8e68-e6c9-442d-8408-c8384e588a30" />


## SAMPLE OUTPUT:

<img width="347" height="173" alt="image" src="https://github.com/user-attachments/assets/bcf0cf8f-8ff5-4c1e-93ad-2d4db1d7d2bb" />


## RESULT:

Thus, the REST API was successfully integrated using UiPath. The JSON response was processed, temperature and humidity were extracted, and the weather information was stored in the SQL Server database.

