(OpenRefine is used because it won't mess with your encoding. http://openrefine.org/ )
1. If needed, convert files to jpegs.
2. Move the related images to our s3 bucket (ask J for its name). The command to sync your local folder to aws will be something like: aws s3 sync hascup/jpgs s3://OURBUCKET/YOUR_FOLDER
3. Open the spreadsheet in OpenRefine. Update the file name column to point at the bucket. Formula looks like: 	'https://s3.amazonaws.com/OURS3BUCKET/YOURPROJECTFOLDER/'+smartSplit(value,".")[0]+'.jpg' The extension transform is needed only if you converted tiffs to jpegs.
4. Create your exhibit.
5. In your exhibit dashboard go to metadata and add any exhibit specific fields you need so that all the fields in your spreadsheet are represented. You can also rename the default fields if you would like. Note that title is not represented in the metadata configuration dashboard but it is required and will appear on the template as full_title_tesim. The default date represented in the dashboard is the date of creation in spotlight, not an intellectual date for the item.
6. In your exhibit dashboard go to items, then click add items, then select upload multiple items.
7. Click download template.
8. The column titles in the downloaded spreadsheet indicate what the columns in your spreadsheet need to be. Go back to your spreadsheet in OpenRefine and update your column headers to match the template.
9. After your columns are name correctly you can upload your spreadsheet on the add multiple items tab and start ingesting!


