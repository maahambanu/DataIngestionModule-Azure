# DataIngestionModule-Azure
It is a end-to-end data pipeline using Azure Functions, Azure Blob Storage, and Azure SQL Database. A cron-job will repeatedly read what data fields are required from the SQL database, we will use a Durable Function and another Azure Function called the Fetch Activity to call the API. 
