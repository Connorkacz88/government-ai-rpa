# AI-Powered Document Insight & Automation on AWS for Public Sector Reports
-----------------------------------------------

## High-Level Concept 
1. User uploads a public government PDF (e.g., GAO report, federal budget summary)
2. AWS automatically:
   - Extracts text from the PDF
   - Calls AWS Bedrock to:
     - Summarize the document
     - Extract key entities and topics
     - Classify it (e.g., “Cybersecurity”, “Healthcare”, etc.)
  - Stores structured output in DynamoDB.
3. A Python “RPA” script:
- Pulls from DynamoDB
- Generates a one-page executive summary report (PDF or Word)
- Generates a one-page executive summary report (PDF or Word)
  
