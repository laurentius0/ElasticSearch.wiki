# Description
The UvA has a website to look trough all theses produced by students from the UvA, bachelor and master. <br>
[http://www.scriptiesonline.uba.uva.nl/](http://www.scriptiesonline.uba.uva.nl/)<br>
Using the option to view all theses, we can get such a URL by clicking on one of them:

`http://www.scriptiesonline.uba.uva.nl/cgi/b/bib/bib-idx?c=uvascript;sid=d7f486b902240b19237bafd1f73bf787;lang=en;type=simple;rgn1=entire%20record;q1=%2A;sort=publicationyear;cc=uvascript;view=reslist;fmt=long;page=reslist;start=1;size=1`<br>

Notice the "start" variable near the end of the URL. When you change this number, the URL points to the next thesis, all the way up to 45831, which is the total number of theses in the database. This makes is fairly simple to download all theses.

## Parsing
The meta-data of every document (available on the site listed above) was extracted using beautiful soup. The corresponding pdf was also downloaded and parsed immediately to be saved as a '.txt' file with the same name as the meta-data, which was saved as a '.pkl' (pickle) file. The conversion from pdf to plaintext was rather troublesome, as a lot of programs don't fully recognize the whole range of fonts and whitespace-widths that occur in the all the different styles in the pdfs. Eventually "Apache PDFBox" seemed to work the best, which we ended up using to convert all pdfs to text files.

### Code
Code for acquiring the data can be found in the `download_data.ipynb` file, and code for putting this data into ElasticSearch can be found in `bulk_index_files.py`
