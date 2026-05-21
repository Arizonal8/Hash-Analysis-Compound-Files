# Week 4: Hash Analysis and Compound Files

## Overview
This lab uses EnCase to perform hash analysis on a suspect's disk image to
identify known files of interest using pre-loaded hash sets. The investigation
also explores compound file expansion — EnCase's ability to look inside archive
and container files to recover embedded content. The suspect (Wendy Martin)
attempted to conceal image files by renaming them with misleading extensions
(.dll, .lic, .sys).

## Why This Is Necessary
Hash analysis is a cornerstone of digital forensics for two reasons:

1. **Known file identification:** Law enforcement agencies maintain databases of
   hash values for known illegal content. Comparing evidence against these
   databases rapidly identifies matching files without manual inspection.
2. **Integrity verification:** Hashing an evidence drive before and after
   examination confirms the data has not been altered — a legal requirement in
   forensic investigations.

Compound file analysis is equally critical. Suspects routinely conceal
incriminating data inside archive files or disguise files by renaming their
extensions. EnCase's compound file expansion and signature analysis defeats
both strategies.

## Tools Used
- **EnCase Forensic** — hash analysis and compound file processing
- **MD5 / SHA-1 hashing algorithms** — for file integrity and identification
- **EnCase Hash Library** — pre-loaded with known file hash sets

## Key Concepts Covered
- How hash values uniquely identify file contents
- Why folders cannot be hashed (no fixed content stream)
- Importing hash sets vs creating hashes from source files
- File signature analysis detecting renamed/disguised files
- Expanding compound files (ZIP, LZH, RAR) to reveal embedded content
- Which file operations change a hash (edits, steganography) and which do not
  (renaming, ownership changes, compression into a separate archive)

## Investigation Findings

### Hash Search Results
Running the 'Find Police hash' filter against the evidence returned **5 matching
files**, all disguised with system-like extensions:
- `$RK5S358.lic`
- `$RN8G8BU.dll`
- `win00.lic`
- `w049.dll`
- `wtkz.sys`

All five files were flagged as **Alias** in the Signature column — their true
file type differs from their stated extension.

### Gallery View
EnCase's Gallery View confirmed that the five files are image files, displayed
as visible thumbnails despite their disguised extensions. The yellow 'Evidence'
labels confirm they matched the imported hash set.

### Compound File Analysis
With 'Expand Compound Files' enabled, EnCase automatically expanded any
archive-type files found in the image. This revealed image files embedded
inside files that presented as system binaries.

### Wendy Martin's Intent
Wendy Martin renamed image files with `.dll`, `.lic`, and `.sys` extensions to
disguise them as operating system components. This approach fails against EnCase
because signature analysis checks actual file headers, not extensions. File
hashes confirmed the files matched known items in the police database.

### Hash Change Reference Table

| Action                              | Changes Hash? | Reason                                 |
|-------------------------------------|:-------------:|----------------------------------------|
| Load into image editor and save     | Yes           | File contents may be re-encoded        |
| Save with a different filename      | No            | Filename is not part of the hash input |
| Save with a different resolution    | Yes           | Image pixel data changes               |
| Rename the file                     | No            | Only the filename metadata changes     |
| Change file ownership               | No            | Ownership is not part of file content  |
| Compress into a zip archive         | No            | Original file is unchanged; zip is new |
| Add hidden message via steganography| Yes           | File bytes are modified                |

## Screenshots

### Processing Configuration
![Processing Options](screenshots/encase-processing-options-hash-enabled.png)
*EnCase Processor Options showing Hash Analysis and Expand Compound Files
enabled during evidence processing.*

### Hash Search Results
![Hash Match Results](screenshots/hash-search-results-matched-files.png)
*The 'Find Police hash' filter identifying five files matching the imported
hash set — all disguised with misleading system file extensions.*

### Gallery View
![Gallery View](screenshots/gallery-view-hidden-images-discovered.png)
*Gallery View confirming the matched files are images, rendered as thumbnails
despite their .dll, .lic, and .sys extensions.*

### Signature Analysis
![Signature Analysis](screenshots/compound-file-signature-analysis.png)
*Signature Analysis column showing 'Alias' status for all disguised files —
their true file type does not match their stated extension.*

### Compound File Expansion
![Compound Files 1](screenshots/expand-compound-files-results-1.png)
*First set of compound file expansion results showing embedded image files
recovered from within disguised archive containers.*

![Compound Files 2](screenshots/expand-compound-files-results-2.png)
*Second set of compound file expansion results confirming all embedded images
were successfully recovered and are available for examination.*

## Learning Outcomes
- Perform hash-based evidence identification against known hash sets
- Understand what operations do and do not affect a file's hash value
- Use EnCase's compound file expansion to recover hidden embedded content
- Interpret file signature analysis results (Match, Alias, Unknown)
- Recognise and document attempts to disguise files using false extensions
