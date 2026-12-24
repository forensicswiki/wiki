
---
tags:
  - Vendor
  - Commercial Software
  - Email Analysis
  - Windows
---

WholeClear is a software vendor that develops applications for email management, mailbox conversion, backup, recovery, migration, and digital information processing. Its products include utilities for working with email files, mailbox formats, cloud email services, and digital evidence.

One of its products, WholeClear Investigator 1.0, is a Windows-based email forensic examination and digital evidence review application designed for digital investigators, eDiscovery teams, and corporate compliance professionals.

## Products

### WholeClear Investigator 1.0

WholeClear Investigator 1.0 is a commercial Windows desktop application developed by WholeClear for email forensic examination and digital evidence review. It provides a case-based workspace for registering evidence, inspecting email files, indexing content, searching messages, analyzing communication relationships, and exporting examination results.

The application is designed to help investigators examine email evidence and organize supporting information within an investigation case.

#### Features

The documented capabilities of WholeClear Investigator 1.0 include:

* Case workspace for managing investigation cases, evidence files, reports, and examiner information.
* Evidence registration for adding email files, mailboxes, folders, documents, images, and supported archives.
* SHA-256 hash generation and verification for checking evidence file integrity.
* Evidence indexing and processing status tracking.
* Email examination, including message content and available technical information.
* Header examination, including sender, recipient, delivery path, and other available message properties.
* Attachment inspection and review of associated email content.
* Examination of HTML, RTF, MIME, URLs, IP addresses, hashes, and raw email data where supported.
* Advanced search using keywords, exact phrases, Boolean operators, wildcards, proximity searches, regular expressions, and fuzzy search.
* Field-based searching across sender, recipient, subject, attachments, and extracted text.
* OCR capabilities for extracting searchable text from supported images and documents when enabled.
* Communication analysis for identifying relationships between email addresses.
* Sender and recipient analysis based on message activity and communication counts.
* Timeline-based examination of email activity.
* Processing logs, audit records, warnings, and error tracking.
* Export of selected evidence, extracted information, and investigation reports.

#### Supported Email Formats

The documented email formats supported for examination include:

* PST
* OST
* EML
* EMLX
* MSG
* MBOX
* MBX

Processing support varies by format. PST supports indexing, search, and folder browsing. OST processing is best effort and parser dependent. EML, EMLX, MSG, and MBOX have supported examination workflows.

Additional supported document formats include:

* PDF
* DOCX
* XLSX
* PPTX
* DOC
* XLS
* PPT

Supported image formats include:

* JPG
* JPEG
* PNG
* GIF
* WEBP
* BMP
* TIF
* TIFF

The application also supports certain archive formats:

* TGZ
* TAR.GZ
* ZIP
* NUPKG

TGZ and TAR.GZ archives can be extracted into the case working folder for indexing. ZIP and NUPKG files may be inspected when encountered inside other archive files.

NSF (Lotus Notes) examination requires an installed HCL Notes or IBM Notes client with the required COM integration. Encrypted or ACL-protected NSF files may require a compatible Notes ID file and password. NSF support is best effort and parser dependent.

Adding a supported file does not necessarily mean that all of its contents have been successfully processed or indexed.

#### Examination Workflow

A typical examination workflow using WholeClear Investigator involves the following stages:

1. Creating an investigation case and recording examiner information.
2. Registering email evidence files, mailboxes, folders, documents, and other supported digital evidence.
3. Generating SHA-256 hashes for evidence files.
4. Recording file information, including type, size, support status, and indexing status.
5. Processing and indexing supported evidence.
6. Reviewing processing results, skipped files, warnings, and errors.
7. Searching indexed email messages, attachments, and extracted content.
8. Examining email headers, sender and recipient information, delivery paths, and message content.
9. Reviewing communication relationships and sender/recipient activity.
10. Examining available email timeline information.
11. Recording relevant findings and reviewing supporting evidence.
12. Exporting selected evidence, hash records, and investigation reports.
13. Independently validating important findings against the original evidence.

#### Forensic Export and Reporting

WholeClear Investigator provides evidence export functionality for organizing selected examination results into a case package.

Depending on the selected evidence and export settings, the package may contain:

* Copies of selected email files.
* Email attachments.
* Extracted OCR text.
* Evidence file details.
* SHA-256 hash records.
* Source information.
* Investigation reports.
* Supporting examination information.

The application documents export options including CSV, Excel, HTML, RTF, PDF, and JSON, depending on the relevant export function and application edition.

Exported evidence packages contain copies of selected files rather than replacing the original source evidence. Investigators should preserve the original evidence and retain appropriate acquisition and chain-of-custody records.

#### Forensic Considerations

Email forensic examination applications should be evaluated according to their handling of original evidence, message content, metadata, attachments, and mailbox structures.

Investigators should consider the following when using WholeClear Investigator 1.0:

* Preserve original evidence before beginning an examination.
* Verify that the application supports the specific email formats being examined.
* Record initial SHA-256 hash values and independently verify important evidence files where appropriate.
* Review processing logs to identify skipped, failed, and partially processed files.
* Examine available email headers and timestamps carefully.
* Validate OCR-extracted text against the original documents or images.
* Independently verify important findings against the original evidence.
* Document processing operations and any transformations performed.
* Retain investigation reports, audit records, and relevant hash information.

The application describes its evidence handling as read-only for original mailbox files. Search indexes and exported files are maintained in the local case workspace.

SHA-256 hashing can help identify changes between verification points, but a matching hash alone does not establish the authenticity or provenance of the original evidence. Investigators should maintain appropriate acquisition documentation and chain-of-custody records.

Communication graphs and sender/recipient rankings can help identify email activity and relationships between addresses. However, message counts and communication relationships do not independently establish the identity, intentions, or involvement of individuals in an investigation.

Processing results may exclude skipped, unsupported, failed, or partially indexed files. Investigators should review processing logs and independently validate important findings.

Email conversion and migration operations require particular care. Conversion between mailbox formats is not necessarily lossless. Depending on the source format, destination format, and conversion process, information such as message headers, timestamps, folder structures, attachments, and format-specific metadata may not be preserved.

Converted email data should not be treated as an exact replacement for the original evidence.

The software does not guarantee legal admissibility of examination results. Admissibility depends on evidence acquisition, preservation, examination procedures, documentation, and applicable legal requirements.

#### System Requirements

The documented application specifications include:

* Operating system: Windows 10 and Windows 11.
* Architecture: 64-bit Windows.
* Application version: 1.0.
* Separate Full and Demo installers.
* Self-contained application engine; a separate .NET Runtime installation is not required.

The vendor does not publish fixed minimum RAM or storage requirements for the current build. Actual requirements depend on evidence size, indexing scope, OCR processing, and the amount of exported data.

The exact features, supported formats, and export capabilities depend on the installed edition and license.

#### License and Evaluation

WholeClear Investigator is commercial software. The vendor offers a separate evaluation edition for Windows.

The evaluation edition is provided upon request rather than through the public converter download. The Demo edition may have limitations on case items, workspace availability, and export functionality.

The Full edition is activated through the application.

## Other Products

WholeClear also develops commercial applications for email management, mailbox conversion, backup, recovery, migration, and data processing.

Its product catalogue includes utilities for working with email formats and platforms such as:

* PST
* OST
* EML
* MSG
* MBOX
* NSF
* Microsoft 365
* IMAP

Other applications provide functionality for mailbox conversion, email migration, backup, duplicate removal, attachment extraction, and contact management.

These applications are primarily intended for email administration and data management. They should not automatically be considered forensic acquisition or examination tools. Their suitability for forensic workflows depends on their handling of original data, metadata preservation, and the ability to validate processing results.

## External Links

* [WholeClear Official Website](https://www.wholeclear.com/)
* [WholeClear Investigator](https://www.wholeclear.com/investigator/)
* [WholeClear Investigator User Guide](https://www.wholeclear.com/investigator/help/)
