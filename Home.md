Notes for the Data Science Course: 
packages used:
* dplyr- the data used for this example was midwest
* ggplot2-ggsave- the data used for this example was diamonds
* readr
* lubridate- the data used for this example was economics
* rvest- a package used to extract information from webpages
* manipulate
* mapproof
* babynames- take a look at the social administration office
* broom - Convert Statistical Analysis Objects into Tidy Data Frames
* 


> manipulate(ggplot(data = diamonds, aes(x= carat))+geom_histogram(binwidth = binselect), binselect = slider(min = 0.5, max = 3))
* 


