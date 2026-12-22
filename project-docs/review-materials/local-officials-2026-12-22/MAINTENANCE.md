# Maintaining the unpublished register

Edit officials-draft.json to update a roster observation, membership status, term, source, or unresolved question. Preserve contradictory observations until a dated source resolves the difference. The record identifies the evidence and its limits. It is not an approved public directory.

The cross-county-totals.json file preserves the inspected county contributions and their sums. Keep source page numbers with any correction. Recheck every affected district when a county contribution changes.

Run `python3 export-review.py` to regenerate the CSVs and review report from the structured draft. Review the dated narrative when adding evidence or changing scope. Snapshot counts in the report and integrity assertions need updating if the reviewed population changes. Do not promote the source-generating research experiments or raw OCR into accepted records without inspection.

Source evidence belongs in evidence/. The recorded hashes describe the saved files. Browser-rendered HTML and indexed-source transcriptions are explicitly distinguished from original PDFs. A successful HTTP response does not verify the content or currency of a roster.

Keep this directory outside site templates, public/, and publication build inputs. Publication remains on hold until the owner asks to proceed. No active source data, website build input, or live site was changed to create this packet.
