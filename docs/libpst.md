---
tags:
  - Email Analysis
  - Tools
---
libpst is an open source library and a set of command line programs that read the
[Microsoft Outlook PST file format](personal_folder_file_(pab,_pst,_ost).md). Its program `readpst`
converts a PST or OST file into [MBOX](mbox.md) files or into one EML file per email. Packages exist
for Debian and Ubuntu (`pst-utils`), Fedora (`libpst`) and Homebrew on Mac OS (`libpst`).

There appear to be two versions of libpst available.

* <https://www.five-ten-sg.com/libpst/> which is actively being developed

## Use

Convert every folder to MBOX, including deleted items:

```bash
mkdir out
readpst -r -D -o out archive.pst
```

Write every email as its own EML file, without parallel jobs:

```bash
mkdir out
readpst -e -D -j 0 -o out archive.pst
```

## Caution

The defaults can leave emails out without a message. Observed with readpst 0.6.76:

* The Deleted Items folder is not converted unless `-D` is given. With a synthetic PST of 200,000
  emails, 6,000 of them in Deleted Items, the 6,000 were missing without `-D` and all 200,000 were
  present with it ([test, December 29, 2026][deleted-items]).
* `-e` uses parallel jobs. In 100 runs on the same PST of 158 emails on Ubuntu 24.04, 15 runs left
  an email out. No run did with `-j 0`, which turns the parallel jobs off.

Compare the number of emails per folder with the output of a second tool, such as
[libpff](libpff.md). See also [cross-tool validation](reproducibility.md#cross-tool-validation).

## See Also

* [libpff](libpff.md)
* [Personal folder file (PAB, PST, OST)](personal_folder_file_(pab,_pst,_ost).md)

## External Links

* [Project site](https://www.five-ten-sg.com/libpst/)
* [readpst manual page](https://www.five-ten-sg.com/libpst/rn01re01.html)

[deleted-items]: https://kallehiitola.github.io/pst-mbox-viewer/readpst-deleted-items-missing.html
