* E-commerce Analytics Backend 
This is a backend application for an e-commerce platform that provides sales and analytics data. It's built with Node.js, Express.js, and SQLite3. The application allows you to manage customer and product information and generate various sales reports and analytics.

* Getting Started
Follow these steps to set up and run the project locally.

* Prerequisites
You'll need to have Node.js and npm (Node Package Manager) installed on your system.

* Installation
Clone the repository:
* Bash
git clone <repository-url>
cd <repository-name>
Install the dependencies:

* Bash
npm install

* Database Setup
The project uses a local SQLite database file named data.db. The table.js script handles the creation of tables and populating them with initial data.

Run the database setup script:

* Bash
node table.js
This command creates the Customers, Products, Sales, and AnalyticsReports tables and inserts some sample data.

* Running the Application
Start the server:

* Bash
node server.js
The server will start and run on http://localhost:3000. You'll see a message in the console confirming that the server is running.

* API Endpoints
All endpoints are prefixed with http://localhost:3000.

* Customers
GET /customers
Retrieves all customer records.

GET /customers/:id
Retrieves a single customer by their ID.


* Products
GET /products/
Retrieves all product records.

GET /products/:id
Retrieves a single product by its ID.

* Sales
GET /sales/
Retrieves all sales records.

* Analytics
These endpoints require startDate and endDate query parameters in the format YYYY-MM-DD. For example: ?startDate=2023-01-01&endDate=2024-12-31.

GET /analytics/revenue
Query: startDate, endDate
Calculates the total revenue within the specified date range.

GET /analytics/orders
Query: startDate, endDate
Calculates the total number of orders within the specified date range.

GET /analytics/average
Query: startDate, endDate
Calculates the average order value within the specified date range.

GET /analytics/top-products
Query: startDate, endDate, limit (optional, default 5)
Finds the top-selling products by quantity.

GET /analytics/top-customers
Query: startDate, endDate, limit (optional, default 5)
Identifies the top customers by total money spent.

GET /analytics/region-revenue
Query: startDate, endDate
Calculates total revenue per region.

POST /analytics/generate-report
Body: { "startDate": "YYYY-MM-DD", "endDate": "YYYY-MM-DD" }
Generates a comprehensive sales report and saves it to the AnalyticsReports table.
Returns the reportId of the newly created report.

GET /analytics/reports
Retrieves all previously generated analytics reports.