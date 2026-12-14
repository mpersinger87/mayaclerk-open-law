# Verify this edition

MayaClerk Open Law — U.S. State Codes (All 50 States and D.C.)  
Compiled and published by Michael Whitaker Persinger  
Founder & CEO, MayaClerk, Inc.  
Original publication — December 2026  
mayaclerk.com/open-law  
Collection · 2026-Q4 · 2026-12-13  
https://github.com/mpersinger87/mayaclerk-open-law/releases/tag/51-jurisdictions-2026-Q4 · https://doi.org/10.5281/zenodo.25165616

## Files and archives

Download SHA256SUMS beside the files you want to verify. For an extracted reader ZIP, use the SHA256SUMS inside that archive.

```text
Linux: sha256sum -c SHA256SUMS
macOS: shasum -a 256 -c SHA256SUMS
Windows PowerShell: Get-FileHash -Algorithm SHA256 filename
```

On Windows, compare each computed digest with its exact filename in SHA256SUMS. A mismatch means the bytes differ. Keep the original files until the difference is understood.

Each archive's internal SHA256SUMS covers every other member. The collection's outer SHA256SUMS covers the archives, data, section-hash inventories, documentation and MANIFEST.json. A checksum inventory does not hash itself. Its own digest is recorded in the release notes and publication receipt, and the inventory is itself an attested GitHub release asset.

## GitHub's cryptographic release attestation

After publication, use the official GitHub CLI:

```text
gh release verify 51-jurisdictions-2026-Q4 --repo mpersinger87/mayaclerk-open-law
gh release verify-asset 51-jurisdictions-2026-Q4 filename --repo mpersinger87/mayaclerk-open-law
```

The workflow enables GitHub immutable releases before publication, verifies the exact tag commit, and checks the generated attestation and every asset. The compiler credit is inside the hashed files, so changing or removing it changes their hashes. A hash alone is not a personal digital signature. The release attestation establishes the repository and immutable release association; the DOI identifies the academic dataset record.

## Mirrors and repackaged files

A whole-file SHA-256 match proves byte equality. If a mirror changes ZIP compression or packaging, compare the extracted members with the archive's internal inventory. For changed data packaging, use the per-section inventories and canonical statutory-field rules in DATA_DICTIONARY.md. A section's stable public identifier is independent of its text hash.

Shared statutory wording does not by itself identify the compiler or establish misconduct. Keep the provenance, rights and citation files with copies of this edition.

## Permanent academic citation

Michael Whitaker Persinger. MayaClerk Open Law — U.S. State Codes (All 50 States and D.C.) (2026-Q4). MayaClerk, Inc. 2026-12-13. https://doi.org/10.5281/zenodo.25165616

CITATION.cff supplies GitHub's built-in citation metadata. CITATION.bib and CITATION.txt provide additional citation formats. Each quarterly edition and correction receives a version DOI within the same Zenodo record family. Earlier citations and downloads remain valid.
