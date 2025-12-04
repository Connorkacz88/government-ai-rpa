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


1. Document Ingestion (S3 Upload Trigger)

The workflow begins when a user uploads a PDF document into an Amazon S3 bucket (gov-ai-input-docs). S3 acts as the durable intake layer for raw documents. Each upload automatically triggers the processing pipeline through an S3 event notification, ensuring the system operates without manual intervention.

2. Text Extraction Layer (AWS Textract)

A Lambda function retrieves the uploaded file from S3 and sends it to Amazon Textract, which performs OCR and structured text extraction. Textract ensures compatibility with both digital and scanned government documents, enabling consistent downstream processing regardless of source quality. Extracted text is returned to Lambda for AI analysis.

3. AI Intelligence Layer (AWS Bedrock)

Once text is extracted, the Lambda function sends the cleaned text to a selected AWS Bedrock foundation model (e.g., Claude, Titan, or Llama). Bedrock generates a structured JSON response containing:

Executive summary

Key topics

Named entities

Document classification

Risk assessment

Recommendations

This AI layer represents the core analytical engine of the system, producing standardized insights that replace hours of manual analyst work.

4. Data Storage Layer (DynamoDB)

All AI-generated insights are stored in an Amazon DynamoDB table (GovDocInsights). This provides a scalable, low-latency data store capable of supporting large numbers of documents and fast retrieval. Each entry includes a unique document ID, metadata, timestamps, and all structured analysis results.

5. Orchestration Layer (AWS Step Functions)

For more complex or multi-step workflows, AWS Step Functions coordinates the pipeline:

Text extraction

AI analysis

Data storage

Error handling

Retry logic

Step Functions ensures reliability, traceability, and consistency in the processing workflow—important for government auditability.

6. Automation & Report Generation Layer (RPA Component)

A separate robotic process automation module—either implemented as a Python job, additional Lambda function, or EC2 scheduled task—pulls insights from DynamoDB and generates a polished, human-readable output. This includes:

A formatted Word or PDF report

A stakeholder-ready email summary

Optional automated notifications

This component simulates what a human analyst would produce after reading the document, delivering a fully automated end-product.

7. Optional API or User Interface Layer

To support external systems, an API Gateway endpoint can expose document insights through a secure REST API. Alternatively, a lightweight front-end dashboard may allow analysts to view results, download reports, or track processing history.






---------------------------------------------------------
## 4. Set Up AWS Infrastructure

**4.1. Create S3 Buckets**
- First Bucket Name: gov-ai-input-docs
   - Where uploaded PDF's go
- Second Bucket: gov-ai-output-reports
  - Where AI generated reports go 

**4.1.1 Create Bucket in S3 Console**
- Create bucket

**4.1.2 Configure the Input Bucket**

Bucket Name

Use globally unique names — here are safe options:

gov-ai-input-docs-ckacz

gov-ai-rpa-input-<random number>

Or simply: gov-ai-input-docs (if available)

This bucket stores all raw, uploaded government PDFs.

Region

Select the same region where you will run Lambda + Bedrock.
Strong recommendation:

us-east-1 (largest Bedrock support + easiest tutorials)

Bucket Settings — Exactly What to Choose
Block Public Access → KEEP EVERYTHING CHECKED

Never allow public access.

Bucket Versioning → OPTIONAL (off is fine)

Turn on only if you want version history.

Recommended: Leave OFF for now.

Server-side Encryption → ENABLE

Choose:

AWS-managed key (SSE-S3) — simplest
OR

SSE-KMS if you want more security (not required for this project)

Use SSE-S3 to avoid extra IAM complexity.

Object Ownership → ACLs disabled (recommended)

Default is correct.

Advanced Settings → Keep Default

Now click Create bucket.

**4.1.3 Configure Bucket Folder Structure**
Inside your original input bucket, create logical folders:

/uploads/ → where your PDFs go

/logs/ → (optional) where Lambda or pipeline logging might go


**4.1.4 Set Up the Second Bucket (Output Bucket)**
Repeat the same steps to create:

Bucket Name:

gov-ai-output-reports-ckacz

gov-ai-rpa-output

gov-ai-output-reports

This will store:

Generated Word/PDF summaries

JSON output files

Automated emails (optional)

Any artifacts your RPA layer creates

🛑 Do NOT enable public access.
🛑 Do NOT allow ACLs.
🟢 Enable server-side encryption.

**Step 4.1.5 — Why Your S3 Buckets Matter in the Architecture**
Your entire pipeline triggers off the input bucket:

User uploads PDF → Lands in S3 gov-ai-input-docs → Triggers Lambda → AI Processing


Your output bucket is used to make your project feel complete:

AI summary → RPA script → Generates Word/PDF → Uploads to S3 gov-ai-output-reports


This gives your solution a professional, production-like architecture.


**Step 4.1.6 — Permissions You Need (IAM)**
Your Lambda role must have:

For Input Bucket:

s3:GetObject

s3:ListBucket

For Output Bucket (optional):

s3:PutObject

You do NOT need delete permissions.

When we get to the Lambda role section, I’ll help you attach the exact JSON IAM policy.


**Step 4.1.7 — Testing Your Buckets (Important!)**
Before moving on:

Upload a random PDF into the input bucket

Ensure you can see it in the S3 console

Note the path:

s3://gov-ai-input-docs/uploads/test.pdf


We will use this exact path in the Lambda event trigger.





