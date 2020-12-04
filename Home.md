# Results
Example results with:
* taxon = Braconidae (a large family of parasitoid wasps, with 27171 sequences downloaded)
* grid size = 5x5 degrees
* subsample size = 10
* replicates = 5, displaying mean

[[images/Rplot02.png]]

R code to produce the above plot:
```
library(dplyr)  
library(maps)  
library(ggplot2)  
library(scales)  
world_map <- map_data("world")  
phyl <- read.csv("bold_phylodiv_results.csv")  
attach(phyl)  
braconidae <- phyl %>%  
filter(taxon == "Braconidae") %>%  
group_by(location_key) %>%  
summarise(tree_length = mean(subsample_tree_length), sd = sd(subsample_tree_length), lat = lat_avg, lon = lon_avg)  
base_world <-  
ggplot() + coord_fixed() + xlab("") + ylab("") +  
geom_polygon(  
    data = world_map, aes(x = long, y = lat, group = group),  
    colour = "light green", fill = "light green"  
) +  
theme(panel.grid.major = element_blank(), panel.grid.minor = element_blank(),   
        panel.background = element_rect(fill = 'white', colour = 'white'),   
        axis.line = element_line(colour = "white"),   
        axis.ticks=element_blank(), axis.text.x=element_blank(),  
        axis.text.y=element_blank())  
map_data <-   
base_world +  
geom_point(data = braconidae,  
            aes(x = lon, y = lat, colour = tree_length),  
            alpha=I(0.4), size = 4, pch = 15) +  
scale_color_gradient2(low = "yellow", mid = "orange", high="red", midpoint = 0.5)  
map_data
```