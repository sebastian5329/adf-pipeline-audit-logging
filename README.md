Azure Data Factory – Parameterized Azure SQL Pipeline with Execution Logging

Overview

This project demonstrates a parameterized Azure Data Factory (ADF) pipeline that moves data between Azure SQL Database source and sink tables while capturing detailed execution logs for both success and failure scenarios. A sample Product table from the source database is used to demonstrate the data movement into the sink database. The solution follows production-ready ADF design practices.

Technology Stack

	•	Azure Data Factory
	•	Azure SQL Database (Source & Sink)
	•	T-SQL (Stored Procedures)

Pipeline Execution Flow

	1.	Copy Data Activity
	•	Copies data from a parameterized source table (Product table) to a parameterized sink table.
	2.	Success Logging
	•	On successful execution, a stored procedure records runtime details in a centralized log table.
	3.	Failure Logging
	•	On failure, a separate stored procedure records failure details, including error messages.

Dynamic Parameter Handling

	•	Pipeline parameters define source and sink schema and table names.
	•	These values are passed to dataset parameters at runtime, enabling dynamic table selection and pipeline reusability.

Execution Logging

A centralized pipeline_log table captures:

	•	ADF name and pipeline name
	•	Pipeline run ID
	•	Source schema and source table
	•	Rows read and rows written
	•	Copy duration
	•	Execution start and end timestamps
	•	Execution status (Success / Failure)
	•	Error message (if applicable)
	•	Load timestamp

All logging is handled via stored procedures invoked from ADF.

Key Benefits

	• Reusable, parameter-driven Azure SQL pipelines
	• Clear separation of success and failure handling
	• Centralized execution monitoring and historical run tracking
	• Execution logs enable failure analysis using error messages, row counts, and execution duration to quickly identify and resolve pipeline issues
