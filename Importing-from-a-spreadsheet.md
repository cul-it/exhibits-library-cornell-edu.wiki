(J's process)
1. If needed, convert files to jpegs.
2. Move the related images to our s3 bucket (ask J for its name)
3. Open the spreadsheet in OpenRefine. Update the file name column to point at the bucket. Formula looks like: 	'https://s3.amazonaws.com/OURS3BUCKET/YOURPROJECTFOLDER/'+smartSplit(value,".")[0]+'.jpg' The extension transform is needed only if you converted tiffs to jpegs.
4. Create your exhibit.
5. In your exhibit dashboard go to metadata and add any exhibit specific fields you need so that all the fields in your spreadsheet are represented. You can also rename the default fields if you would like.
6. In your exhibit dashboard go to items, then click add items, then select upload multiple items.
7. Click download template.
8. The column titles indicate what the columns in your spreadsheet need to be. Go back to your spreadsheet in OpenRefine and update your column headers to match the template.


