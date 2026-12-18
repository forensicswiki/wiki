---
tags:
  - Vendor
  - Commercial Software
  - Email
  - Windows
---
Softaken is a software vendor that develops commercial applications for email management, mailbox conversion, backup, recovery, migration, and digital information processing. Its product catalogue includes utilities for working with email files, mailbox formats, contact information, and cloud email services.

One of its products, Softaken Examiner 1.0, is a Windows-based email forensic examination application designed for reviewing supported email evidence and organizing examination activities.

## Products

### Softaken Examiner 1.0

Softaken Examiner 1.0 is a commercial Windows-based email forensic examination application developed by Softaken. It provides a case-based environment for examining email evidence, reviewing message information, searching email content, and documenting examination results.

The application is intended for investigators and organizations conducting authorized email examinations, corporate investigations, and email-related incident response activities.

#### Features

The documented capabilities of Softaken Examiner 1.0 include:

* Case management for organizing examination activities and evidence records
* Importing supported email evidence files
* Indexing and searching email messages
* Reviewing message content and available header information
* Examining sender and recipient information
* Reviewing email attachments
* Searching by sender, recipient, subject, date, and keywords
* Organizing examination findings using available notes and bookmarks
* Generating reports and exporting examination information

The application is also described as providing SHA-256 hash capture and verification capabilities for evidence files. Hash verification can help identify changes between verification points but does not independently establish the authenticity of the original evidence.

#### Supported Email Formats

The email formats documented for examination include:

* PST
* OST
* EML
* EMLX
* MSG
* MBOX
* MBX

Format support and processing capabilities should be verified against the specific application version.

#### Examination Workflow

A typical examination workflow involves:

1. Creating an examination case.
2. Acquiring and preserving the original email evidence.
3. Recording evidence source information.
4. Importing supported email files.
5. Processing and indexing the imported data.
6. Searching and reviewing relevant messages.
7. Examining available headers, message content, and attachments.
8. Documenting relevant findings.
9. Generating reports or exporting selected information.
10. Independently validating examination results.

Original evidence should be preserved throughout the examination process, and acquisition information and chain-of-custody records should be maintained.

#### Forensic Considerations

Email forensic examination applications should be evaluated according to their handling of message content, metadata, attachments, and mailbox structures.

Investigators should consider the following when using Softaken Examiner 1.0:

* Verify that the application supports the specific email formats being examined.
* Preserve original evidence before importing or processing files.
* Validate hash values independently where appropriate.
* Examine available email headers and timestamps carefully.
* Document processing errors and unsupported files.
* Independently validate important findings against the original evidence.
* Retain examination records and document any transformations performed during processing.

Email conversion and migration operations require particular care. Conversion between mailbox formats is not necessarily lossless. Depending on the source format, destination format, and conversion process, information such as message headers, timestamps, folder structures, attachments, and format-specific metadata may not be preserved.

Converted email data should therefore not be treated as an exact replacement for the original evidence. Investigators should document conversion operations and validate relevant information against the original source files.

## External Links

* [Softaken Official Website](https://www.softaken.com/)
* [Softaken Examiner 1.0](https://www.softaken.com/examiner/)
