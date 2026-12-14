MayaClerk Open Law — U.S. State Codes (All 50 States and D.C.)
Compiled and published by Michael Whitaker Persinger
Founder & CEO, MayaClerk, Inc.
Original publication — December 2026
mayaclerk.com/open-law
Collection · 2026-Q4 · 2026-12-13
https://github.com/mpersinger87/mayaclerk-open-law/releases/tag/51-jurisdictions-2026-Q4 · https://doi.org/10.5281/zenodo.25165616

# Data dictionary — schema 1.0

UTF-8 JSON Lines, compressed with gzip. Each line is a section object. The 51 jurisdiction datasets have identical schemas. Text is the exact text of the selected active website record; no search normalization changes it.

| Field | Type | Meaning |
|---|---|---|
| jurisdiction | string | Two-letter state or District of Columbia abbreviation |
| citation | string | Displayed statutory citation |
| section_number | string | Displayed designation, preserving punctuation, zeros and suffixes |
| public_id | string | State + public code abbreviation + section designation, separated by colons; e.g. TN:TCA:10-7-503. Never based on internal row IDs or text hashes. When an upstream edition has multiple entries under one code and section designation, a `:v:` qualifier derived from its distinct source identifier keeps every reader link unique. The first four jurisdictions retain their existing identifiers. |
| hierarchy | ordered array | Objects with string `level` and `num`, and string-or-null `name`, in the same hierarchy order as the source record. |
| heading | string or null | The heading carried by the accepted website record. |
| text | string | Exact plain statutory text, including its source line breaks, tabs and Unicode. HTML-like text is inert text. Tables retain the source plain-text representation; this release does not reconstruct discarded source layout. |
| status | string | `active`, following the website's current selection rule. |
| effective_date | ISO date or null | An effective date only when present on the section record. |
| source_version_date | ISO date or null | Per-section source version date, when established independently. A release date is not substituted. |
| source_url | HTTP(S) URL or null | Public source URL from the accepted record, validated against the captured source-host inventory. No private URLs or credentials; public source query parameters are preserved. |
| edition | object | Constant per-state metadata: collection, state, state_name, version, compiler, publisher, version DOI, publication date, compilation date, canonical edition URL, source currency and preview status. |

The current `law_releases` batch and `status = active` rule match the website. Other status categories are counted in the private snapshot receipt and are not silently converted to active text. Rows retain the website's section traversal order; internal database IDs are not distributed.

Statutory hashing: take exactly the eleven statutory fields listed above, excluding `edition`; serialize as JSON with lexicographically sorted object keys, UTF-8, no ASCII escaping, no whitespace between tokens, and no Unicode or text normalization. Per-section SHA-256 hashes cover that serialization with **no trailing newline**. The state digest covers the concatenation of the same serialized records, in published order, each followed by one LF byte. Independent section inventories are included inside each jurisdiction ZIP as `sections.jsonl.gz`.

Text search has a separate precomputed word index. Search normalization uses NFKC and lowercase; indexing does not alter the distributed statutory text. Phrases are checked against the full decoded section. One section is never split across data shards.

The outer MANIFEST lists payload sizes and SHA-256 digests and excludes itself and SHA256SUMS. SHA256SUMS covers the finished manifest and all other assets except itself. Its own SHA-256 is stored in the private approval receipt, published verification catalog and GitHub's attested release asset digest. Each ZIP has its own SHA256SUMS covering every other ZIP member. There are no circular hashes.

Hierarchy objects are projected to the same public `level`, `num` and `name` fields. A missing hierarchy number is represented by an empty string; statutory section numbers and statutory text are preserved.
