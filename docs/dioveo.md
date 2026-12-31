---
tags:
  - Commercial Software
  - Email Analysis
  - Vendor
---
Dioveo is a service from Opsaflow SAS, a company in France, for finding and downloading the
attachments of Gmail and Outlook mailboxes. It also has a free web page that extracts the
attachments from Microsoft Outlook PST files on the user's own computer.

## Products

* [PST Attachment Extractor](#pst-attachment-extractor)

### PST Attachment Extractor

A free web page that extracts the attachments from a Microsoft Outlook
[PST](personal_folder_file_(pab,_pst,_ost).md) file into a ZIP file. The file is processed in the
browser and is not uploaded. No account is needed. It can be used to get the attachments when
Microsoft Outlook is not available. It does not show the emails.

#### Supported input

* Unicode and ANSI PST files up to 20 GiB, with at most 10,000 folders. One scan covers at most
  1,000,000 items and 100,000 attachments.
* OST files, password-protected PST files and damaged PST files are not supported.

#### Output

* A ZIP file with the selected attachments, by default in the folders of the PST file.
* `attachment-index.csv` with the folder, sender, date, subject, size and SHA-256 hash of each
  attachment.
* `README.txt` with the number of files, and a notice when items were skipped.

#### Digital forensics tradeoffs

* It is not a validated forensic tool. It keeps no audit log and does not compute a hash of the
  source file. Work on a copy and hash the source file with another tool.
* Attachments in the Deleted Items folder are included. Deleted items that are no longer in a
  folder are not recovered.
* The emails themselves are not saved. For an email attached to another email, only its
  attachments are extracted, up to 8 levels deep.
* Attachments stored as a link, for example to OneDrive, and embedded objects are not extracted.
  Emails of 128 MiB or more are skipped. The page shows a notice in these cases.
* ANSI PST files do not name their code page. The text is decoded as Western text, so names in
  other scripts can be wrong. The content of the attachments is not changed.
* File names are changed where needed to make them safe to save, and duplicate names get a number.
* Google Chrome and Microsoft Edge on a desktop computer can write large ZIP files directly to
  disk. Other browsers are limited to 250 MiB per ZIP file.
* It is a web page: the code is loaded from the vendor's server and can change between sessions, so
  record the date of use. If the user accepts analytics cookies, the page sends usage statistics to
  Google Analytics; these contain nothing from the files.

## External Links

* [Official website](https://dioveo.com/)
* [PST Attachment Extractor](https://dioveo.com/tools/pst-attachment-extractor)
