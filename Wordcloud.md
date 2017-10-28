# Wordclouds
### What you did and why you choose to do it in your special way.
We decided to represent every document returned by the document in it's own wordcloud.

To create wordclouds we used the python library "wordcloud". This takes as input a string, and outputs an image of a prespecified size filled with the most common words. We do this with the abstract only, since creating wordclouds is computationally expensive. To prevent common words such as "and" ending up in the wordcloud, we have a special list of words that should be filtered out. We know that a tf-idf approach would have worked better, but this approach consumes to much ram to be able to run the searchengine on our devices. 



### Examples of what works, and what does not work (very well).

Some abstracts are very short, up to merely 1 sentence, resulting in a rather empty wordcloud. For normal abstracts the wordcloud looks good and the main subjects of the thesis are very visible. 
    
### An evaluation of the quality of your work in 3-4 sentences.
    
The wordclouds are pleasing to eye and are created at a reasonable speed (at least for this project). The list of excluded words is an ugly solution to the problem, but it has been thoroughly tested and seems to give good results. 

### Clickable links to a live working demo are highly appreciated.
    
When searching the wordclouds are very visable. In case the demo is not online, there is an example below.
![wordcloud picture](http://pindakaas.ga/wordcloud.png)