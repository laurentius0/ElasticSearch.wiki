# Timeline
### What you did and why you choose to do it in your special way.

Due to the fact that our column containing the dates of publication was filled with strings, the built-in function of elasticsearch to create a timeline did not work. Therefore a histogram representing the timeline is now made in python.

### Examples of what works, and what does not work (very well).

The timeline is scaled based on the amount of years the theses published are apart, and this looks good. What works less good is that only the first 10 results are used to base the timeline on, this does give a timeline based on very relevant documents, but also does not contain much datapoints, which is very visible.
    
### An evaluation of the quality of your work in 3-4 sentences.
    
The timeline does always work and does not look bad on the website. The implementation works very stable and is really fast. It displays the image on the webpage without saving it locally and could be used in a searchengine which is used by many people.

### Clickable links to a live working demo are highly appreciated.
    
Screenshot of the histogram given on the website when looking for "bitcoin mining" This shows really well that this subject became popular only after bitcoin itself became popular.

![timeline picture](http://pindakaas.ga/timeline.png)