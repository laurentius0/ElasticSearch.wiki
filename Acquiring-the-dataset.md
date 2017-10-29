# Description
The UVA has a website to look trough all theses produced by students from the UvA. <br>
[http://www.scriptiesonline.uba.uva.nl/](http://www.scriptiesonline.uba.uva.nl/)<br>
Using the option to view all theses, we can get such an url by clicking on one of them:

`http://www.scriptiesonline.uba.uva.nl/cgi/b/bib/bib-idx?c=uvascript;sid=d7f486b902240b19237bafd1f73bf787;lang=en;type=simple;rgn1=entire%20record;q1=%2A;sort=publicationyear;cc=uvascript;view=reslist;fmt=long;page=reslist;start=1;size=1`<br>

Notice the start variable near the end of the URL. When changing this number, the next theses is given, and this number goes up to 45831. This made it easy to find all theses.

## Parsing
Using beautiful soup the metadata on the page was extracted. The pdf was downloaded aswell, and was rather troublesome to convert. Eventually apache pdfbox seemed to work the best, and this was used to convert all pdf's to textfiles, which can be easily put into elasticsearch.

### Code
Code for acquiring the data can be found in the download_data.ipynb file, and code for putting this data into elasticsearch can be found in bulk_index_files.py
