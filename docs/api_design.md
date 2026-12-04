# DocuMind AI – API Design Specification

## 1. Introduction

This document defines the REST API design for DocuMind AI.

The backend will use FastAPI to expose endpoints for document uploads, invoice processing, invoice retrieval, data correction and export operations.

The initial API version will use the prefix:

/api/v1/

## 2. API Architecture

The API will follow a RESTful design.

The frontend will communicate with the backend through HTTP requests using JSON responses, except for file uploads which will use multipart/form-data.

## 3. API Endpoints

### 3.1 Upload Document

Method: POST

Endpoint: /api/v1/documents/upload

Purpose:
Upload an invoice document.

Request:
Content-Type: multipart/form-data

Field:
- file: PDF, PNG or JPG document.

Response:
- document_id
- filename
- status
- message

Success status code: 201

Possible errors:
- 400: Invalid upload.
- 413: File too large.
- 415: Unsupported file type.
- 500: Internal server error.

### 3.2 List Documents

Method: GET

Endpoint: /api/v1/documents

Purpose:
Retrieve uploaded document records.

Optional query parameters:
- status
- page
- page_size

Response:
A list of document records containing:
- document_id
- filename
- file_type
- status
- uploaded_at

Success status code: 200

### 3.3 Retrieve Document

Method: GET

Endpoint: /api/v1/documents/{document_id}

Purpose:
Retrieve document metadata and processing information.

Success status code: 200

Possible errors:
- 404: Document not found.

### 3.4 Process Document

Method: POST

Endpoint: /api/v1/documents/{document_id}/process

Purpose:
Start invoice extraction.

Processing operations:
1. Retrieve document.
2. Validate document.
3. Extract PDF text or perform OCR.
4. Send extracted content to the AI engine.
5. Generate structured invoice information.
6. Validate extracted fields.
7. Save extraction results.
8. Update processing status.

Response:
- document_id
- processing_status
- review_status

Success status code:
- 200: Processing completed synchronously.
- 202: Processing accepted for background execution.

### 3.5 Retrieve Processing Status

Method: GET

Endpoint: /api/v1/documents/{document_id}/status

Purpose:
Retrieve current processing status.

Possible statuses:
- uploaded
- processing
- processed
- failed

Success status code: 200

### 3.6 Retrieve Invoice

Method: GET

Endpoint: /api/v1/invoices/{invoice_id}

Purpose:
Retrieve extracted invoice information.

Response fields:
- invoice_number
- invoice_date
- due_date
- supplier_name
- customer_name
- currency
- subtotal
- tax_amount
- total_amount
- line_items
- review_status

Success status code: 200

### 3.7 Update Invoice

Method: PATCH

Endpoint: /api/v1/invoices/{invoice_id}

Purpose:
Allow users to correct extracted invoice information.

Request:
A JSON object containing the fields to update.

The backend will validate the updated information before saving.

Success status code: 200

### 3.8 Export Invoices

Method: GET

Endpoint: /api/v1/invoices/export

Purpose:
Export invoice records.

Supported formats:
- CSV
- XLSX
- JSON

Query parameter:
- format

Success status code: 200

### 3.9 Delete Document

Method: DELETE

Endpoint: /api/v1/documents/{document_id}

Purpose:
Delete a document and its associated invoice information and processing history.

Deletion should be handled transactionally and should also remove the original stored file.

Success status code: 204

## 4. Response Structure

Successful JSON responses should follow a consistent structure.

Example:

{
  "success": true,
  "message": "Operation completed successfully",
  "data": {}
}

Error responses should follow:

{
  "success": false,
  "message": "A validation error occurred",
  "error_code": "VALIDATION_ERROR",
  "details": []
}

Sensitive document contents and API credentials must never be returned in error messages.

## 5. HTTP Status Codes

- 200: Successful request.
- 201: Resource created.
- 202: Request accepted for processing.
- 204: Successful deletion.
- 400: Invalid request.
- 404: Resource not found.
- 413: Uploaded file too large.
- 415: Unsupported media type.
- 422: Request validation failure.
- 500: Internal server error.
- 502: External service failure.

## 6. API Validation

The backend will use Pydantic schemas to validate incoming and outgoing data.

Validation includes:
- Required fields.
- UUID formats.
- Supported file types.
- Financial values.
- Invoice date formats.
- Currency formats.
- Line item structures.

## 7. Error Handling

The API must handle:
- Missing documents.
- Invalid file uploads.
- Failed OCR processing.
- AI provider failures.
- Invalid AI responses.
- Database errors.
- Export failures.

Errors should be logged safely without exposing confidential invoice information.

## 8. API Documentation

FastAPI will provide interactive API documentation.

The main documentation interfaces will be:

/docs

/redoc

These interfaces will help developers test endpoints and understand request and response structures.

## 9. Future API Improvements

Future versions may introduce:
- User authentication.
- API rate limiting.
- Background processing.
- Batch document uploads.
- Organisation-level access controls.
- External accounting integrations.
- API usage tracking.

## 10. Conclusion

The API design establishes a structured communication layer for DocuMind AI.

It separates frontend communication from backend processing and provides a foundation for future application expansion.
