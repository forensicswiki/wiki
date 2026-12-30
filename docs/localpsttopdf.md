---
tags:
  - Commercial Software
  - Email Analysis
  - Vendor
---
LocalPSTtoPDF is a software vendor with one product of the same name: a web application that
opens Microsoft Outlook PST, OST and MSG files and EML or MBOX mail and converts the messages to
PDF. The application is a web page: there is nothing to install, and the files are read in the
browser and not uploaded. In digital forensics it can be used for a first look at a mailbox when
no Microsoft Outlook installation is available, and to produce Bates-numbered PDF review copies of
selected messages.

## Products

### LocalPSTtoPDF

LocalPSTtoPDF is a commercial web application. The files are read inside the browser tab and are
not uploaded; after the page has loaded, an export can also be run with the network switched off.
Opening, browsing, reading and searching are free, with no limit and no account. Without a paid
licence an export holds at most 3 messages, and 2 exports are allowed per week in the same
browser. A one-time pass lifts both limits: USD 19 for 7 days, USD 49 for 90 days or USD 99 for a
year. The pass is a licence, not a service: the files stay in the browser with or without it.

#### Supported input

* Microsoft Outlook PST and OST files. The largest PST tested is 1.79 GB with 20,571 messages.
  OST files are tested up to about 17 MB; larger ones are untested and the page warns before it
  loads one. Older ANSI PST files (Microsoft Outlook 97 to 2002) and password-protected PST files
  are untested. OST files saved with high encryption cannot be read.
* MSG and EML files. MSG files are tested up to 15,000 files at once.
* MBOX files, for example from Google Takeout, Google Vault or Mozilla Thunderbird. The largest
  MBOX tested is 4.00 GB with 34,448 messages. ZIP files are not read and have to be extracted
  first.

#### Output

* A ZIP file with one PDF for all selected messages, or one PDF per message. Every page can carry
  a Bates number with a chosen prefix, start number and position.
* Attachments in PDF, PNG, JPEG, DOCX, XLSX, XLS, CSV and TXT format, and emails attached to
  emails, are added after the message they belong to. Other attachments are kept as the original
  files in a `natives` folder, with a page that carries their Bates number.
* `INDEX.csv` with one row per message: date (UTC), sender, recipients, subject, Message-ID, Bates
  range and a SHA-256 hash. It also lists the SHA-256 of each source file.
* `FAMILIES.csv` with one row per message, attachment and attached email, showing which Bates
  pages belong together.
* `SHA256_MANIFEST.txt` with the SHA-256 hashes of the PDF files and of every file in `natives`.

#### Digital forensics tradeoffs

* It is not a validated forensic tool. It keeps no audit log, and the PDF is a review copy, not a
  substitute for the original file. There is no recovery of deleted items, no redaction and no
  removal of duplicate messages.
* For PST and OST files the per-message hash covers the extracted fields and body text, not the
  original bytes of the message. The hash of the whole source file is in `INDEX.csv`.
* Work on a copy. After loading, the page shows how many messages it read and how many the file's
  own index contains; a folder that comes up short is named on the page and in
  `IMPORT_ISSUES.csv` in the export. To check a result, hash the source file, compare these
  counts and compare a sample of messages with a second tool such as [libpff](libpff.md). See also
  [cross-tool validation](reproducibility.md#cross-tool-validation).
* Only SHA-256 is computed. The checksum file of a Google Vault export lists MD5 values, so the
  two cannot be compared directly.
* HTML emails keep their layout, but pictures that are only on the internet are not loaded. DOCX
  and spreadsheet attachments show their text, not their layout. Legacy DOC and PPT files get a
  placeholder page.
* Meeting requests and calendar items are printed with start, end, time zone and location. For
  a repeating meeting the PDF shows the first date and says that the pattern is missing. Changed
  occurrences of a repeating meeting are not printed in full: each gets a page with the date it
  replaces and its text, and is marked `not_printed` in `FAMILIES.csv`.
* S/MIME signatures are not checked. Encrypted S/MIME messages cannot be read; the header fields
  and the encrypted original are kept.
* All times are in UTC. The PDF does not convert them to a local time zone.
* Tested in Google Chrome on Mac OS and Windows, Microsoft Edge on Windows and Firefox on Mac OS.
  Safari and Linux are not tested.
* It is a web page: the code is loaded from the vendor's server and can change between sessions,
  so record the date of use. When the computer is online, the page sends visit statistics to
  Cloudflare; these contain nothing from the files.

## External Links

* [Official website](https://localpsttopdf.com/)
* [PST to PDF, test results and limits](https://localpsttopdf.com/pst-to-pdf/#test-results)
* [OST to PDF](https://localpsttopdf.com/ost-to-pdf/)
* [MBOX to PDF](https://localpsttopdf.com/mbox-to-pdf/)
