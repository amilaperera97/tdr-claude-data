# Custom Command: `/analyze`

**Description:** Performs a comprehensive Technical Design Review on an uploaded file.
**Usage:** `/analyze [filename.pdf]`

## Action
Please thoroughly review the provided document and generate a formal Technical Design Review Analysis Report. 

Before generating the report:
1. Read the uploaded document carefully.
2. Scan the `past-learnings/` directory to check if any historical context, past mistakes, or organizational best practices apply to this new architecture.
3. Reference external `.claude/skills/` (such as `threat-modeling.md` and `scalability-heuristics.md`) to apply rigorous methodologies to your analysis.
4. Mentally compare the document's thoroughness against the expectations described in `sample-tdrs/README.md`.

Produce your final response using the EXACT layout and style prescribed in `output-styles/tdr-report.md`. Do not deviate from this markdown template. Use emojis and tables as specified.

Finally, after presenting your report, explicitly ask the user if they would like you to extract and save the key insights from this review into the `past-learnings/` directory as a new markdown file.
