**R Studio**<br>
* Scatter plot <br>
> ggplot(gc_7M, aes(x = Time, y = m7)) + geom_point(alpha=0.7, color = "blue") +  
  labs(x = "Time (Hours)", y = "OD600 (Log 10)") +  
  theme(axis.title = element_text(size = 15)) +  
  scale_x_continuous(breaks = seq(0, 28, by = 2)) +  
  scale_y_log10() +  
  ggtitle("AV1 in M63+A 30C 1:10 subculture") +  
  theme(plot.title = element_text(size = 16)) +  
  theme(plot.title = element_text(hjust = .5)) +  
  theme(panel.background = element_rect(fill = "white", colour = "black")) +  
  theme(aspect.ratio = 1) +  
  theme(  
    panel.grid.major.x = element_line(color = "grey80", linetype = "dashed"),  
    panel.grid.minor.x = element_line(colour = "grey85", linetype = "dashed"),  
  ) +  
  theme(axis.text = element_text(face = "plain", size = 12)) +   
  geom_errorbar(aes(ymin=m7-sd, ymax=m7+sd), width=.1,  
                position=position_dodge(.9))  
<br>
* ggplot ...creates plot <br>
* gc_7M is the dataset being used for the plot <br>
* x =, y =, assigns data to the x & y variables <br>
* geo_point ...tells it to make a scatter plot <br>
* labs(x =, y =) ...names the x and y labels <br>
*  theme(axis.title = element_text(size = 15)) ....gives the size of the axis labels as 15 <br>
* scale_x_continuous(breaks = seq(0, 28, by = 2)) ...sets the scale as 0 to 28 with a tick mark at every 2 <br>
* scale_y_log10() ...sets the y axis scale as a log scale <br>
* ggtitle("AV1 in M63+A 30C 1:10 subculture") ...put a title name to your graph <br>
* theme(plot.title = element_text(size = 16)) ...sets the title of the plot as size 16 <br>
* theme(plot.title = element_text(hjust = .5)) ...sets the title of the plot in the center of the plot<br>
* theme(panel.background = element_rect(fill = "white", colour = "black")) ...removes the grey from the background and sets the boarders as black <br>
* theme(aspect.ratio = 1) ...creates a plot that is square in shape. <br>
* theme( panel.grid.major.x = element_line(color = "grey80", linetype = "dashed"), panel.grid.minor.x = element_line(colour = "grey85", linetype = "dashed"),) ...adds major & minor grid lines that are a shade of grey and are dashed <br>
* theme(axis.text = element_text(face = "plain", size = 12)) ...makes the axis text size 12 and a plain style of text
* geom_errorbar(aes(ymin=m7-sd, ymax=m7+sd), width=.1, position=position_dodge(.9)) ... adds error bars to the graph, that are based on the mean and standard deviation that were <- (not shown). The width and position are aesthetics to the error bar. 


<br>
<br>
<br>


* hashtag symbol (#) ...comment flag.<br>
* rm(data_test) ...remove the data. <br>
* setwd ...set working directory. <br>
* e* ... will find all files that start with an 'e'. <br>
* cd ...move between directories. <br>
* ls ...list all the files. <br>
* library("readr") ...loads the readr library function. <br>
* intall("tidyverse") ...install the package tidyverse. <br>
* <- ...assign a value, string. etc. <br>
* hist(file$column) ...make a histogram of that data from this file and this column. <br>
* c() ... concatinate, meaning put on top of each other. <br>
* ggplot() ...create a plot, bar graph, etc. can edit the aesthetics. <br>
* astricks (*) ...multiple. <br>
* file.chose() ...when running command allows you to search thru files and select. <br>
* read_csv() ...read file into RStudio. <br>
* head(file) ...preview 1st several lines of the data. <br>
* tail(file) ...preview the last several lines of the data. <br>
* mean() ...mean of dataset. <br>
* sd() ...standard deviation of the dataset. <br>
* %>% ...pipe operator, means more code to follow. <br> 

 


