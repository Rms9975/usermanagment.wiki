Entity-Relationship (ER) Diagram Description
This section describes the entities, their attributes, and the relationships between them, forming the basis for the Site and Inventory Management System's database design.

1. Entities and Attributes
Each entity represents a significant object or concept in the system, with specific attributes defining its properties. Primary Keys (PK) are underlined.

Employee

Employee ID (PK)

Name

Role

Contact Info

Salary/Wage Rate

Supplier (Purchase Party)

Supplier ID (PK)

Name

Address

Contact Info

Payment Terms

Material

Material ID (PK)

Name

Unit of Measure

Current Stock Level

Last Purchase Price

Purchase Invoice

Invoice ID (PK)

Date

Supplier ID (FK to Supplier)

Total Amount

Invoice Line Item (Bridge/Junction Entity for Purchase Invoice and Material)

Invoice ID (PK, FK to Purchase Invoice)

Material ID (PK, FK to Material)

Quantity

Unit Price

Site

Site ID (PK)

Name

Location

Start Date

Estimated End Date

Site Manager ID (FK to Employee, assuming a Site Manager is an Employee)

Quotation

Quotation ID (PK)

Site ID (FK to Site)

Date

Estimated Material Cost

Estimated Labor Cost

Other Overheads

Total Estimated Cost

Site Attendance

Attendance ID (PK)

Employee ID (FK to Employee)

Site ID (FK to Site)

Date

Hours Worked

Site Payment

Payment ID (PK)

Employee ID (FK to Employee)

Site ID (FK to Site)

Date

Amount Paid

Site Material Usage

Usage ID (PK)

Site ID (FK to Site)

Material ID (FK to Material)

Date

Quantity Used

Cost of Material Used

Site Balance Sheet (This would likely be a derived/calculated view or report rather than a standalone persistent entity in a transactional database, but is included here for conceptual completeness as per the BRD)

Site ID (FK to Site)

Start Date (of period)

End Date (of period)

Estimated Cost (from Quotation)

Actual Total Cost (sum of Material Usage costs + Employee Payments + other expenses)

Variance

2. Relationships
This section describes how the entities relate to each other, indicating the cardinality (one-to-one, one-to-many, many-to-many).

Supplier to Purchase Invoice:

One Supplier can have many Purchase Invoices.

Each Purchase Invoice is associated with one Supplier.

Relationship: One-to-Many (1:N)

Purchase Invoice to Invoice Line Item:

One Purchase Invoice can have many Invoice Line Items.

Each Invoice Line Item belongs to one Purchase Invoice.

Relationship: One-to-Many (1:N)

Material to Invoice Line Item:

One Material can appear in many Invoice Line Items.

Each Invoice Line Item refers to one Material.

Relationship: One-to-Many (1:N)

Employee to Site:

One Employee (acting as Site Manager) can manage one or many Sites.

Each Site is managed by one Employee.

Relationship: One-to-Many (1:N) (via Site Manager ID)

Site to Quotation:

One Site can have one Quotation. (Assuming one primary quotation per site for initial estimation).

Each Quotation belongs to one Site.

Relationship: One-to-One (1:1)

Site to Site Attendance:

One Site can have many Site Attendance records.

Each Site Attendance record belongs to one Site.

Relationship: One-to-Many (1:N)

Employee to Site Attendance:

One Employee can have many Site Attendance records.

Each Site Attendance record belongs to one Employee.

Relationship: One-to-Many (1:N)

Site to Site Payment:

One Site can have many Site Payment records.

Each Site Payment record belongs to one Site.

Relationship: One-to-Many (1:N)

Employee to Site Payment:

One Employee can receive many Site Payments.

Each Site Payment record is for one Employee.

Relationship: One-to-Many (1:N)

Site to Site Material Usage:

One Site can have many Site Material Usage records.

Each Site Material Usage record belongs to one Site.

Relationship: One-to-Many (1:N)

Material to Site Material Usage:

One Material can be used in many Site Material Usage records.

Each Site Material Usage record refers to one Material.

Relationship: One-to-Many (1:N)

Site to Site Balance Sheet:

One Site has one conceptual Site Balance Sheet (calculated from multiple underlying entities).

Relationship: One-to-One (1:1 - conceptual, derived)