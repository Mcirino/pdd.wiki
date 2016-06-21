Mindtagger Installation

STEP ONE: INSTALL 
First, install Mindbender. Darwin is the Mac version.


STEP TWO: SET-UP AND CONFIGURATION
mindbender.sh is a Unix script which should live in a directory that contains sub-folders for each dataset. In this case, we have body_size_0 and body_size_1.



In each of these folders, we should have the dataset, mindtagger.conf, and template.html.


template.html provides the interface, which can be customized by the user. You can specify the formatting and what to display.



The mindtagger.conf is only a few lines specifying the filename and the name of the column containing unique key ID’s. In this case, body_size_0.tsv has image names as unique to each entry.


STEP THREE: RUN MINDTAGGER
To start Mindtagger, open Terminal and run mindbender.sh as tagger, including the configuration file. To navigate to Mindtagger, copy the http:// address into a browser.
 

Now that you have Mindtagger running, you are ready to tag datasets! Shift + / brings up a help menu with shortcuts. You can mark entries as correct, incorrect, or unknown, as well as add tags and notes. When you are done, you can export the tagged data as a .json file, which can be converted to a .csv file for use in Excel.


