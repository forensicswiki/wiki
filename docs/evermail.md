---
tags:
  - Commercial Software
  - Email Analysis
  - Vendor
---
Evermail is a service from Ludoitte Oy, a company in Finland, for searching old email archives. It
has two free tools that read Microsoft Outlook PST and OST files and [MBOX](mbox.md) files on the
examiner's own computer, and a paid hosted archive. In digital forensics the free tools can be used
for a first look at a mail file when Microsoft Outlook is not available.

## Products

* [Browser viewer](#browser-viewer)
* [Command line viewer](#command-line-viewer)
* [Hosted archive](#hosted-archive)

### Browser viewer

A free web page that opens
[PST and OST](personal_folder_file_(pab,_pst,_ost).md) files, MBOX files and Google Takeout ZIP
files. The file is read in place inside the browser tab and is not uploaded. No account is needed.

#### Browser viewer: supported input

* Unicode and ANSI PST files and OST files, also of many gigabytes.
* MBOX files, and MBOX files inside a ZIP up to 1 GB of unpacked mail.
* It lists folders and emails, shows headers, text, HTML and the names of attachments, and finds
  emails by sender, recipient or subject.

#### Browser viewer: digital forensics tradeoffs

* It is not a validated forensic tool. It computes no hashes, keeps no audit log and produces no
  report.
* The text of the emails is not searched, and attachments cannot be saved.
* Calendar entries, contacts, tasks and notes are not shown. Deleted or orphaned items that are no
  longer in a folder are not recovered.
* Emails that cannot be read are marked as damaged in the list.
* It is a web page: the code is loaded from the vendor's server and can change between sessions, so
  record the date of use.

### Command line viewer

`pst-mbox-viewer` is an open source (MIT) Python program for Linux, Mac OS and Windows. It searches
senders, recipients, subjects, text and attachment names of MBOX files, Google Takeout archives and
PST or OST files offline.

#### Command line viewer: digital forensics tradeoffs

* PST and OST files are converted with `readpst` from [libpst](libpst.md) first, so the limits of
  `readpst` apply. The converted copy is kept in a folder beside the file: work on a copy of the
  evidence.
* It computes no hashes and does not recover deleted items that are no longer in a folder.

### Hosted archive

A paid service that indexes uploaded PST, OST, MBOX and EML files for searching in a browser.

#### Hosted archive: digital forensics tradeoffs

* The file is uploaded to the vendor and processed on servers in the European Union. Check first
  whether the evidence may leave your control.
* Attachment contents are not indexed.

## External Links

* [Official website](https://www.evermail.ai/)
* [PST viewer](https://www.evermail.ai/formats/pst)
* [MBOX viewer](https://www.evermail.ai/formats/mbox)
* [Command line viewer: source code](https://github.com/kallehiitola/pst-mbox-viewer)
