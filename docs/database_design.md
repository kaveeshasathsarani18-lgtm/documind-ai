# DocuMind AI – Database Design

## 1. Overview

DocuMind AI uses PostgreSQL as its primary relational database.

The database is designed to store uploaded document metadata, extracted invoice information, invoice line items and document processing history.

The initial database consists of four main tables.

## 2. Database Tables

### 2.1 documents

Purpose: Store information about uploaded invoice documents.

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| original_filename | VARCHAR(255) | NOT NULL |
| stored_filename | VARCHAR(255) | NOT NULL |
| file_type | VARCHAR(50) | NOT NULL |
| file_size | BIGINT | NOT NULL |
| file_hash | VARCHAR(64) | NOT NULL |
| storage_path | TEXT | NOT NULL |
| status | VARCHAR(30) | NOT NULL |
| uploaded_at | TIMESTAMPTZ | NOT NULL |

Possible document statuses:
- uploaded
- processing
- processed
- failed

### 2.2 invoices

Purpose: Store structured invoice information extracted from documents.

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| document_id | UUID | Foreign Key, UNIQUE |
| invoice_number | VARCHAR(100) | NULLABLE |
| invoice_date | DATE | NULLABLE |
| due_date | DATE | NULLABLE |
| supplier_name | VARCHAR(255) | NULLABLE |
| supplier_email | VARCHAR(255) | NULLABLE |
| customer_name | VARCHAR(255) | NULLABLE |
| currency | VARCHAR(3) | NULLABLE |
| subtotal | NUMERIC(15,2) | NULLABLE |
| tax_amount | NUMERIC(15,2) | NULLABLE |
| total_amount | NUMERIC(15,2) | NULLABLE |
| extraction_data | JSONB | NULLABLE |
| review_status | VARCHAR(30) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Possible review statuses:
- pending
- needs_review
- approved
- rejected

The extraction_data column preserves the original structured extraction response and supporting metadata.

### 2.3 invoice_line_items

Purpose: Store individual products or services extracted from invoices.

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| invoice_id | UUID | Foreign Key |
| description | TEXT | NOT NULL |
| quantity | NUMERIC(15,3) | NULLABLE |
| unit_price | NUMERIC(15,2) | NULLABLE |
| tax_rate | NUMERIC(7,4) | NULLABLE |
| line_total | NUMERIC(15,2) | NULLABLE |

One invoice can contain multiple line items.

### 2.4 processing_runs

Purpose: Track document processing attempts.

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| document_id | UUID | Foreign Key |
| processing_status | VARCHAR(30) | NOT NULL |
| extraction_provider | VARCHAR(100) | NULLABLE |
| model_name | VARCHAR(100) | NULLABLE |
| started_at | TIMESTAMPTZ | NOT NULL |
| completed_at | TIMESTAMPTZ | NULLABLE |
| error_message | TEXT | NULLABLE |

Possible processing statuses:
- pending
- running
- completed
- failed

## 3. Relationships

1. documents to invoices: One-to-zero-or-one relationship.
2. invoices to invoice_line_items: One-to-many relationship.
3. documents to processing_runs: One-to-many relationship.

## 4. Database Design Considerations

### Primary Keys
UUID values are used to uniquely identify database records.

### Foreign Keys
Foreign keys maintain referential integrity between related tables.

### Financial Values
NUMERIC is used for financial amounts to avoid floating-point precision problems.

### JSONB
JSONB stores the original structured AI extraction response and supporting metadata.

### Timestamps
TIMESTAMPTZ stores timestamps with timezone awareness.

### File Hashing
SHA-256 hashes help identify duplicate uploads and verify file integrity.

### Indexing
Indexes should be added to frequently searched fields, including:
- documents.status
- documents.uploaded_at
- invoices.invoice_number
- invoices.supplier_name
- processing_runs.document_id

## 5. Data Integrity

The database should enforce:
- Valid document statuses.
- Valid review statuses.
- Valid processing statuses.
- Non-negative file sizes.
- Valid foreign key relationships.
- Unique document-to-invoice relationships.
- Consistent deletion of dependent records.

## 6. Future Improvements

Future database versions may introduce:
- Users table.
- Organisations table.
- User authentication.
- Multi-tenant data isolation.
- Audit history.
- Subscription and usage tracking.
- Document-level access permissions.

## 7. Conclusion

This database design provides a structured foundation for DocuMind AI.

Separating document metadata, invoice information, line items and processing history supports maintainability, traceability and future scalability.
