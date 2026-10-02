# Changes in this package

- Preserved the helper/, helper/data_mgmt/, experiments/, data/, and docs/ layout.
- Fixed README links and public CSV URLs.
- Made the primary notebooks locate the project root and use data/movies_data.csv.
- Removed notebook execution outputs and the exported CSV index; preserved all movie records.
- Modernized prj.vl.json to Vega-Lite v5 syntax, repaired timeline filters, and aligned mean lines and labels.
- Added index.html with local CSV loading and a reset control.
- Kept the original collaborator in one project-history note, linked from the README; removed student IDs from the main spec.
- Corrected interactive_line..vl.json to interactive_line.vl.json.

## Apply to your existing checkout

Extract this ZIP elsewhere, then copy the contents of InfoViz_final_project/ into your existing repository folder and allow updated files to replace their counterparts. Your existing Git history remains in place. Delete the old helper/interactive_line..vl.json after copying, because the renamed replacement is helper/interactive_line.vl.json. Review git diff and git status before committing.
