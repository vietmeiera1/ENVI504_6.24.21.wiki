**<u>WEEK 6</u>**

<u>R, 7/29/21</u> <br>
* Finish data project > due by friday morning 

<u>T, 7/27/21</u>
* Carissa Lecture on her thesis & r code to analyze weather station data for air quality in Allegheny county during COVID quarantine and prior to. 
* Linear models
* Fitting data to linear models
* R squared values


**<u>WEEK 5</u>**

<u>R, 7/22/21 </u>
* Worked on data projects 
* Random number generator on R
* Normal distributions

<u>T, 7/20/21 </u>
* Worked on data projects


**<u>WEEK 4</u>**

<u>R, 7/15/21</u>
* R is the coding language that is used in RStudio 
* When updates happen, delete R and re-install R
* Make sure RStudio is closed when you this. 
* Will show you the new version of R
* It also mentions hat is you are writing a paper, cite R 
* There are also citations fo the packages witin R as well. 
* Ceiling() …. Round up
* Head() …. First couple rows of a document
* Min() …lowest value
* Max() …highest value
* Hist() ….generates histogram of data 
* Celing(max(hfp$spd)) … max speed for the data in this column, the ceiling of the value
* : … colon operator increases by 1 
* Coord_polr …make it a polar plot
* Fct_rev() ….reverses the order the data is listed in 
* Descrete value = can only take specific values, e.g. counting numbers
* Continuous value = can take any number, e.g. real numbes, ratonal numbers 
* Array = table of values 
* Matrix = table of values that is connected, maybe a system of equations 
* Ggbiplot() …eigen value
* Every eigen value has an eigen vector 
* PCA (Principle coordninate analysis plot) https://www.datacamp.com/community/tutorials/pca-analysis-r 
* Each variable will give you a vector 
* VI text editor built in. 
* Anything that starts with a . is a hidden file 

<br>
<u>T, 7/13/21</u>
* Encapsulated post script (EPS) will not pixilate… journals want this format 
* Repeat for Heinz field, will adjust bins and wind speeds 

**<u>WEEK 3</u>**

<u>R, 7/8/21</u>
* Punch cards for early “computing”
* Fortran 77 and 92 used as programming language 
* Compiled = write program, send to compiler, translates program into assembly language for the computer, assembly language interpreted by the operating system
* Interpreted = write a command, the computer does the command. Basically interacting with the computer. 
* _ (underscore) = subscript
* ^ = superscript 
* {} = everything within brackets 
* Filter, arrange, sort by features 
* Do a bar graph of cost of disasters, chose US or all of Europe “Total damages” 
* read_csv(“file.csv”, skip = 6, col_names = TRUE, col_types = "ciifffffcfffffccfffccnnfcccciiiiiiiiiiinnnn") 
* skip …. Skips the first 6 lines 
* col_names = TRUE ….column contains the name of the column
* col_types = ….tells them how to interpret the columns 
* Data project
* Using the plate format for raw data, will want to create loops that run each chunk
* Alternatively, can use the column format and rename each column row name, e.g. A1, A2, etc. To break about the column row names, can use the strsplit 
* Rename each column
* Will end up with a growth curve, will want to focus on the exponential phase to determine the doubling time. We have 8 replicates for each condition. 
* Write this as an RScript

<u>T, 7/6/21</u>
* Word formatting file 
* Greeking. All meaningless text. 
* Front matter
* Lines numbers (under layout, use continuous line numbers). Used in prep on manuscripts for publication. Easier for committee to read and comment. Most publishers will accept Microsoft word documents. 
* Library provides a “template”
* Formatting annotations show you were spaces, carriage returns, and paragraphs are
* Putting in a section break will change the way something looks, e.g. page numbers as roman numerals vs. numeric 
* Function + Delete = delete thing to the right
* Page orientation can also be changed through a section break
* Hmk: Word doc with formatting for dissertation upload to box, download R markdown data. <br><br>


**<u>WEEK 2</u>**

<u>R, 7/1/21</u>
Hmk: Find data set for data project - Growth Curve data from platereader. Replicated of 8, different growth conditions for strain AV1, controls<br>

<u>T, 6/29/21</u><br>
* <b>Class Notes: </b><br>
* Commonly used statistical analysis: mean, st. dev, normalize data. <br>
* Normalizing data moves data so it is centered around 0 and has a st. dev. of 1. <br>
* Multiple types of standard deviation: <br>
* Second moment equation, <br>
* 3rd moment equation (skewedness), + number means L skewed<br>
* 4th moment equation (kertosis = flatness of curve), value less than 1 makes graph pointy<br>
* In excel <br>
* STDEV.P is for population<br>
* STDEV.S is for sample, that has been biased corrected, increases st. dev. by additional 1 sample. (1/n)-1 <br>
* Data for analysis downloaded from Box folder <br>
* In RStudio, install packages "e1071" this package allows you to measure skewedness and kertosis <br>
* Install "tidyverse" <br>
* Find your working directory and set it as the same location as your data file <br>
* Library("readr") will let you use the code read_csv, where as RStudio is installed with read.csv which isnt as good as the next gen. <br>
* read_csv has an option called "skip" that will skip over the headers. <br>
* ls will list all the files <br>
* -a is an option for ls meaning all <br>
* cd will move you <br>
* adding an astriks will find all files starting with the same value, e.g. E* will find all files starting with E <br>
* setwd = set working directory <br>
* Where data ends up at is in the Environment and is the dataframe. <br>
* rm(data_test) will remove data <br>
* to enter a star hit shift on your keyboard followed by the number 8.<br>
* When pushing RScript to GitHub must be in the folder that is linked to GitHub <br>
* Standard deviation is not the same as standard error. This has to do with how well distributed the data is. <br> <br>
* <b>HMK: Make sure WIKI and repository is up to date </b>

**<u>WEEK 1</u>**

<u>R, 6/24/21</u>
<b>Class Notes: </b><br>
+ Online "social media" ORCID, Society based directories, LinkedIn, ResearchGate, Google Scholar (claim your profile once you publish) <br>
+ Command + A = highlight the whole webpage <br>
+ Excel <br>
++ can split a line into multiple cells. Command + shift + down to select the data. Data tab > text to columns > fixed width -OR- deliminated >Next. <br>
++ Scatter graph has #s on both x & y axis <br>
++ Line graph X value treated as text label <br>
++ dates & times can be combined, e.g. =B30+C30 <br>
++ Pivot tables, drag data to correct row or value position. <br>
++ Excel has function to convert between metrics, =convert(cell,from,to) e.g. =convert(B4,meter,feet) <br>
++ Solver is an Excel add in, can be used to optimize the root mean square error (RMSE) <br>
+ RStudio & GitHub linking<br>
++ Tools > Global options > Git/SVN (Version control software) > Creat RSA key<br>
++ Give the PUBLIC key to GitHub<br>
++ GitHub > Account > Settings > Put in the PUBLIC key <br>
++ RStuduio # = comment flag, <- assignment command, command + enter will run a line <br>
++ Code written in RStudio can be saved to GitHub by committing/pushing it. This is a good idea, as GitHub will save previous versions and can be very helpful when writing code if the current version stops working, can return to a previous one. GitHub also highlights changes in the code. <br>
<br>
<b>HMK: Send GitHub username to Pf., add him to repository, send where Wiki is. <br>
++ Settings > repositories > click on collaberators > add some by searching their name</b> <br>
<br>
<u>T, 6/22/21</u> 
<b>Class Notes: </b> <br>
+ Add dmkahler to depository <br>
+ Address comments on Wiki, promptly <br>
+ Data  project will analyze the data (mean, st. dev., etc.), also include visualization of the data, linear model (eg trendline)<br>
+ Metadata give you information of the data, eg units = feet, meter <br>
+ .csv = comma separated values, are easy to create, but NOT always machine readable <br>
+ Federal mandate that data must be machine readable, the computer can make sense of the data <br>
+ GitHub controls for across platform use (computer, phone, etc.) <br>
+ Consider accessibility in data, visually impaired, Alt Text will read out-loud, can do this via Word Doc and save as a PDF. Also consider visually for color blindness and grayscale printing. <br> 
+ Excel Shortcuts<br>
++ Command + arrow will move you to the bottom on the data <br>
++ Command + shift + arrow will highlight all of that data within that range <br>
++ =year () of something in date format, can also be done for =month() and =day() <br>
++ to fill in data using the same formula, can hover over the R-bottom of data and a black cross will appear, this can be dragged or double-clicked to fill in data. <br>
++ =if(B2="",0,B2) this is a logic function, if true that nothing "" is present value reported is 0, if false value reported is found in B2 <br>
++ $ will hold the value of a given row or column when placed in front, e.g. L$4
++ Can rename columns will specific names, e.g. L4 = mmin
++ Pivot tables = quick way to visualize data before more in-depth analysis <br>
<br>
<b>HMK: Google Yourself </b> <br>
https://www.google.com/search?client=firefox-b-1-d&q=Anna+Vietmeier <br>
https://www.google.com/search?client=firefox-b-1-d&q=%22anna+catherine+vietmeier%22 