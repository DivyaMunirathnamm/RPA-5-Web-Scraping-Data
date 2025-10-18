# RPA-5-Web-Scraping-Data
## NAME:DIVYA M
## REGISTER NUMBER:212223040043
## AIM:
To create a UiPath workflow that scrapes structured data from a website and saves it into a CSV file.

## ALGORITHM:
### Step 1:
Create a New Process Open UiPath Studio and create a new process named WebScrapingExample.

### Step 2:
Open the Target Website Open your web browser and go to: [https://www.amazon.com]

### Step 3: 
Use Data Scraping Wizard In UiPath Studio, click on "Data Scraping" from the Design tab.

When the wizard opens:
Click on the first product title.
Then click on the second product title to teach the pattern.
When prompted, extract URL as well (optional).
Click Next, then Finish.
The extracted data will be stored in a DataTable variable (e.g., ExtractDataTable).

### Step 4: 
Write Data to CSV After the Data Scraping activity, drag a Write CSV activity.
Properties: Input: ExtractDataTable FilePath: "BooksData.csv" (you can choose your own name) Include Headers: checked
### Step 5:
Run the Workflow
Save the workflow. Click Run.

## PROGRAM:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2097a861-64ec-4e5e-8184-26901bb2a295" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/14ce107e-f9cd-4d8c-9776-807e3830c305" />

## OUTPUT:

<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/879cd819-d5d7-4f99-b186-c8e01e66d44c" />

<img width="1917" height="786" alt="image" src="https://github.com/user-attachments/assets/f18de786-e81e-4f29-b7ad-e42bac685d12" />

## RESULT:
The workflow successfully scrapes data from the website and saves it into a CSV file using UiPath's Data Scraping and File I/O activities.
