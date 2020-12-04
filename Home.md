# Results
Example results with:
* taxon = Coleoptera (319996 sequences downloaded)
* grid size = 5x5 degrees
* subsample size = 10
* replicates = 5, displaying mean

[[images/Rplot03.png]]

R code:

```
library(dplyr)
library(maps)
library(ggplot2)
library(scales)
library(gtools)
world_map <- map_data("world")
phyl <- read.csv("bold_phylodiv_results.csv")
Coleoptera <- phyl %>%
  filter(taxon == "Coleoptera") %>%
  group_by(location_key) %>%
  summarise(
    tree_length = factor(
      floor(4*mean(subsample_tree_length))/4.0,
      levels = c(1.25, 1, 0.75, 0.5, 0.25)
      ), 
    sd = sd(subsample_tree_length), 
    lat = lat_avg, lon = lon_avg)
levels(Coleoptera$tree_length) <- c("1.25-1.5", "1.0-1.25", "0.75-1.0", "0.5-0.75", "0.25-0.5")
summary(Coleoptera$tree_length)
base_world <-
  ggplot() + coord_fixed() + xlab("") + ylab("") +
  geom_polygon(
    data = world_map, aes(x = long, y = lat, group = group),
    colour = "grey", fill = "grey"
  ) +
  theme(panel.grid.major = element_blank(), panel.grid.minor = element_blank(), 
        panel.background = element_rect(fill = 'white', colour = 'white'), 
        axis.line = element_line(colour = "white"), 
        axis.ticks=element_blank(), axis.text.x=element_blank(),
        axis.text.y=element_blank(),
        legend.key = element_rect(fill = "white"))
map_data <- 
  base_world +
  geom_point(data = Coleoptera,
             mapping = aes(x = lon, y = lat, colour = tree_length),  
             size = 2.8, pch = 15) +
  scale_colour_manual(values = c(
    "#990000","#FF6633","#EECC77","#40DDAA","#AAFFFF"))
map_data
```


***


Example results with:
* taxon = Braconidae (a large family of parasitoid wasps, with 27171 sequences downloaded)
* grid size = 5x5 degrees
* subsample size = 10
* replicates = 5, displaying mean

[[images/Rplot02.png]]

R code:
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