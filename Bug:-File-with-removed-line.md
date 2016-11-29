I found a problem with the program that we need to figure out how to fix. I'm not 100% sure how the algorithm works now as I haven't gone through the code, but right now, if one line is missing, the compare operation basically thinks every subsequent line is a difference and it highlights it:
![demonstration](http://i.imgur.com/3auX8O1.png)

We need to come up with a way for it to see where the two documents become the same again, rather than just comparing the line numbers directly.