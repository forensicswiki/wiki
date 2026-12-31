---
tags:
  - Vendor
  - Commercial Software
  - Email Analysis
  - Windows
---

Note that WholeClear's other products are primarily intended for email
administration and data management, including mailbox conversion, email
migration, backup, recovery, duplicate removal, attachment extraction, and
contact management.

They should not automatically be considered forensic examination or
acquisition tools. Their suitability for forensic workflows depends on
their handling of original evidence, metadata preservation, and the ability
to validate processing results.

WholeClear develops commercial software for email management, mailbox
conversion, backup, recovery, migration, and digital information processing.

Its product range includes utilities for working with email formats,
mailbox data, cloud email services, and digital evidence.

## Products

### WholeClear Investigator 1.0

WholeClear Investigator is a Windows-based application designed for email
forensic examination, eDiscovery, and digital evidence review. It provides
a case-based workspace for examining email files, searching indexed content,
reviewing message headers and attachments, analyzing communication
relationships, and exporting examination results.

#### Features

The vendor documents the following capabilities:

* Case management and evidence registration.
* SHA-256 hash generation and verification.
* Email examination, including message content, headers, and attachments.
* Search across indexed email messages, attachments, and extracted text.
* Advanced search using Boolean operators, exact phrases, wildcards,
  proximity searches, regular expressions, and fuzzy matching.
* Examination of HTML, MIME, RTF, URLs, IP addresses, and raw email data
  where supported.
* OCR-based text extraction from supported images and documents.
* Communication analysis and sender/recipient activity review.
* Email timeline examination.
* Processing logs, audit records, and error tracking.
* Evidence export and investigation report generation.

#### Supported Formats

The documented email formats include:

* PST
* OST
* EML
* EMLX
* MSG
* MBOX

Additional supported evidence formats include:

* PDF
* DOCX
* XLSX
* PPTX
* DOC
* XLS
* PPT
* JPG
* JPEG
* PNG
* GIF
* WEBP
* BMP
* TIF
* TIFF

The application also supports certain archive formats, including TGZ,
TAR.GZ, ZIP, and NUPKG.

NSF examination requires an installed HCL Notes or IBM Notes client with
the required integration. Its support is best effort and parser dependent.

Processing capabilities vary by format. In particular, OST and NSF
processing may depend on file characteristics and installed integrations.
Adding a file does not guarantee that all its contents will be successfully
indexed.

#### Forensic Applicability

WholeClear Investigator may be useful in email-focused digital forensic
investigations and eDiscovery workflows.

Its forensic relevance includes:

* **Evidence integrity:** SHA-256 hashing provides a means of checking
  whether evidence files have changed between verification points.
* **Email examination:** Reviewing message content, headers, sender and
  recipient information, and attachments can assist in identifying
  relevant evidence.
* **Evidence searching:** Advanced search and indexing can help locate
  relevant messages and extracted content across supported email files.
* **Communication analysis:** Relationship graphs and sender/recipient
  activity can help identify communication patterns for further
  investigation.
* **Timeline examination:** Reviewing available email activity in
  chronological order can assist in investigating events.
* **Evidence documentation:** Processing logs, notes, hash records, and
  reports can help document examination activities.
* **Evidence export:** Exporting selected files and associated information
  can support further examination and reporting.

These capabilities make the application potentially useful as an email
examination and evidence review tool, rather than a complete digital
forensic investigation platform.

#### Limitations and Forensic Considerations

WholeClear Investigator should be evaluated against the requirements of
each investigation. Its documented capabilities do not establish that
every forensic examination requirement is satisfied.

Important considerations include:

* SHA-256 hash verification helps identify changes but does not
  independently establish evidence authenticity or provenance.
* Communication graphs and message counts do not prove the identity,
  intentions, or involvement of individuals.
* Search results depend on successful indexing. Unsupported, skipped,
  or partially processed files may not appear.
* OCR-extracted text should be checked against the original documents
  or images.
* Email headers and timestamps should be interpreted in the context of
  their source and possible modifications.
* Mailbox format conversion and migration may alter or omit metadata,
  folder structures, or other information.
* The application should not be considered a substitute for forensic
  acquisition, write-blocking, or independent evidence validation.
* Its reports and exported evidence do not automatically establish
  legal admissibility.

The vendor describes the application as reading original mailbox files
without modifying them and maintaining indexes and exported files in a
local case workspace. This behavior should be independently verified
before relying on the application in a formal forensic examination.

Investigators should preserve original evidence, maintain acquisition
documentation and chain-of-custody records, independently verify
important hash values, and validate significant findings against the
original evidence.

#### System Requirements and Licensing

The documented application specifications include:

* Operating system: Windows 10 and Windows 11.
* Architecture: 64-bit Windows.
* Application version: 1.0.
* Separate Full and Demo installers.
* Evaluation edition available upon request.

Features, supported formats, and export capabilities depend on the
installed edition and license.

### Other Products

WholeClear also develops commercial applications for:

* Email conversion and mailbox migration.
* PST and OST management and recovery.
* EML, MSG, MBOX, and NSF processing.
* Microsoft 365 and IMAP mailbox migration.
* Email backup and data extraction.
* Contact management and duplicate removal.

When using conversion, recovery, or migration applications in forensic
workflows, investigators should assess whether the operations preserve
original message content, headers, timestamps, attachments, and mailbox
structures.

## External Links

* [WholeClear Official Website](https://www.wholeclear.com/)
* [WholeClear Investigator](https://www.wholeclear.com/investigator/)
* [WholeClear Investigator User Guide](https://www.wholeclear.com/investigator/help/)
