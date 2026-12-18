# Handover Email

**To:** Leila  
**Subject:** Document Metadata Processing Pipeline Handover

Hi Leila,

The document metadata processing pipeline is complete. Here is a summary of how it works:

1. **Data Parsing:** Reads `raw_documents-txt.txt`, skips the header and empty lines, and splits each record using the `|` delimiter. Missing fields are handled using `None`.

2. **Database Storage:** Connects to `bayan_metadata.db` and stores the parsed records in the `documents` table, using each document ID as a primary key.

3. **Data Export:** Retrieves all records with an `Active` status and exports them to `clean_export.csv`, including the column headers.

4. **Exception Handling:** The `try` block handles database operations, while the `except` block catches `sqlite3.Error` exceptions and prints a descriptive error message instead of allowing the script to terminate unexpectedly.

5. **Resource Cleanup:** The `finally` block always executes, whether an error occurs or not. It closes the database cursor and connection, releasing resources and helping prevent database-locking issues. This does not guarantee that the database can never be locked by another connection.

The final CSV file contains **11 active document records** and is ready to be imported into your analytics tools.

Best regards,  
Bassant