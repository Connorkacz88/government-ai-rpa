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

-----------------------------------------------------
## 1. Tech-Stack & Set Up
Python 3.10+

AWS services:
S3 – store PDFs and outputs
Lambda – serverless compute
Bedrock – generative AI
Textract – robust PDF/scan OCR (you can simplify if docs are digital)
DynamoDB – store extracted + AI insights
API Gateway – (optional) REST endpoint
Step Functions – orchestrate the pipeline

###Installing Python Packages 
**boto3**
The official Python SDK for AWS

What it lets you do:
Write Python code that interacts with AWS services like:
S3 (file storage)
DynamoDB (NoSQL database)
Lambda (serverless functions)
EC2 (servers)
Textract (document extraction)
Bedrock (LLMs)

**python-docx**
A Python library for creating and editing Microsoft Word .docx files` programmatically.

What it lets you do:
Create Word documents
Add paragraphs, tables, images
Change styles, fonts, layouts

**reportlab**
A powerful Python library for creating PDF files.

What it lets you do:
Generate PDFs from scratch
Add text, images, shapes
Create multi-page reports
Build templates for invoices, dashboards, etc.


-------------------------------------------------------
## 2. Define the Use Case & Requirements 


-------------------------------------------------------

## 3. Architecture Diagram


<img width="1280" height="720" alt="gov-ai-arch-design" src="https://github.com/user-attachments/assets/c94ffaac-8978-4b1b-ad40-58a4f35fd87f" />
