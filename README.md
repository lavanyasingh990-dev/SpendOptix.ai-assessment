# SpendOptix take-home working files

## Files
- `SpendOptix_Assessment_Response.docx`: concise assessment response.
- `cleaned_inventory.csv`: conservative cleaned view of all 16 source rows.
- `audience_split_review.csv`: audience split checks for the TV9 Hindi example.
- `SpendOptix_Clean_Inventory.ipynb`: reproducible script that writes the cleaned inventory CSV.

## Important assumptions
- Publisher group names are provisional identity hypotheses, not confirmed ownership.
- Original reach, CPM and language values are preserved.
- No reach is aggregated across related rows because overlap is unknown.
- Uncertain languages, environment labels and inventory classifications are flagged rather than silently corrected.
- Public evidence of direct advertising is not treated as proof of a specific programmatic seller chain or active DV360 deal.
- The sample does not contain per-property Uttar Pradesh reach or female 25–34 splits; therefore it cannot support a definitive campaign shortlist.

## Run
`SpendOptix_Clean_Inventory.ipynb`
