<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 0; ALERTS: 4.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>
<a href="#gdcalert4">alert4</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>


 The purpose of this document is to give a **basic **rundown of how to use _RStudio_. I will write about:


    -        Intro to RStudio, and how to load a .csv file


    -        How to download and load packages in RStudio


    -        How to run a basic for loop in RStudio

This document **is not intended **to showcase all of _RStudios’_ capabilities, or to help you with writing out code for your _specific _analysis type per se; _RStudio_ has MANY freely available packages for different analysis types.


## Intro to RStudio, and how to load a csv file

        	To use _Rstudio _locally, you need to download **both _R_** and _RStudio. _You can download _RStudio _through the Anaconda Navigator if you are frequently using applications available through that software, but I personally have had issues with using _RStudio _there (as have others) – so if I were you, I would download RStudio directly from CRAN instead of through Anaconda. _RStudio _has already been downloaded on MASSIVE. You can load _RStudio _on MASSIVE by calling (in terminal):

                    	module load rstudio

                    	vglrun rstudio

        	Or you can load it from the applications tab.

        	Once _RStudio _has opened, go to File > New File > R Script. This will open a new file from which you can run code. You can load a csv file by typing the following in the R Script window:

                    	my_data &lt;- read.csv("/home/tconstab1/kg98_scratch/Toby/demo_data.csv")

        	Then highlight the code and run it by clicking on ‘Run Code’ in the tab above. The ‘&lt;-‘ here is like an equal sign (like in Python). The csv file will thus be saved in _RStudio _as a dataframe named ‘my_data.’ if you are running this code outside of a demo context (i.e. a thesis), **name this dataframe something useful. **You want your paper trail to be easily understood by other people who you collaborate with/other people who will be checking your code later on down the track.                 	


## How to download and load packages in RStudio

        	Let’s say you want to download and use _ROBEX_ (a toolbox for ‘robust brain extraction’;[ https://github.com/muschellij2/robex](https://github.com/muschellij2/robex)). If you are downloading _ROBEX _on MASSIVE, first set up a utilities folder in the directory where you wish it to be downloaded. To download _ROBEX_, we first need to download a package from CRAN that allows us to install packages from Github:

        		install.packages('devtools',lib='/home/tconstab1/kg98_scratch/Toby/utils/R_Packages')

        	Notice that I have set the ‘lib’ path to **my** utils folder. We can then load the package by typing and running;

        		library('devtools',lib='/home/tconstab1/kg98_scratch/Toby/utils/R_Packages')

        	To download _ROBEX_, then write and run:

devtools::install_github("muschellij2/robex",lib='/home/tconstab1/kg98_scratch/Toby/utils/R_Packages')

           	We can then load the package by typing and running;

        	library(‘robex’,lib='/home/tconstab1/kg98_scratch/Toby/utils/R_Packages')


## How to run a basic for loop

        	For loops are great for running the same analysis over a range of different values or subjects. For loops follow this general syntax pattern:



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


For example, lets say you have a list of numbers; we will call this list ‘i’. And for each of those numbers in that list, we want to add 2. This is how we would structure this for loop:



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")


Maybe you want to run _ROBEX _for 8 participants in your sample.

It is important that you annotate your code as you go. This is incredibly important – you may revisit the code in 6 months’ time and not remember what you were doing – annotating will save you. To annotate, begin a line with the # symbol; all characters after the # will be ignored by _RStudio_, and what you write will not pollute your coding space.

subjects &lt;- array(as.character(c(101,102,103,104,105,106,107,108)))

#I have 8 of my participants who I want to do a brain extraction of above; e.g. subject101 – subject108. I have converted each of the elements in this array to characters so R can go looking for their files as in below:

for (subject in subjects){


    #First, I will load each of the participant’s raw nifti images into _RStudio_. I am using the readnii function from the oronifti package to load the nifty files. I am using paste0 to concatenate the file paths with each subject (e.g. sub101, then sub102) in the list ‘subjects’ (101,102,103, etc)


     


    raw_nifti = readnii(paste0("/home/tconstab1/kg98_scratch/Toby/MBBP /raw/",subject,"_raw /mri/adni.nii"))

 

#We will then run `robex ` to perform the skull stripping for each of the nifti files

 extracted_raw_nifti = robex(raw_nifti)

           	

           	#I then specify the file path of where I want the output to be save


    output_directory=paste0 (paste0("/home/tconstab1/kg98_scratch/Toby/MBBP /robex/",subject,"_robex /”subject”robex.nii"))


     


    #I then save the robex’d image to the output directory

writeNIfTI(extracted_raw_nifti, output_directory, gzipped=TRUE, onefile=TRUE)

}

#DO NOT FORGET TO END WITH } !!

 

It is also important to be aware of how to implement conditionals in RStudio. Conditionals follow this general format:



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")


For example, lets say you have a list of numbers; we will call this list ‘i’. And for each of those numbers in that list, we want to add 2 IF that number is greater than 3. This is how we would structure code for this problem:



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")


We can see 2 was only added to 4 and 5. The rest of the numbers in the sequence were ignored. There are two pairs of {}, because we have an if statement embedded in the for loop - and both require a { to open the command and a } to finish it.

Let’s say you have a bunch of files you have _already _done a brain extraction for (using ROBEX). You will want to skip subjects you have already done an extraction for (save computational time):

subjects &lt;- array(as.character(c(101,102,103,104,105,106,107,108)))

#I have 8 of my participants who I want to do a brain extraction of above; e.g. subject101 – subject108. I have converted each of the elements in this array to characters so R can go looking for their files as in below:

for (subject in subjects){


    #First, I will load each of the participant’s raw nifti images into _RStudio_. I am using the readnii function from the oronifti package to load the nifty files. I am using paste0 to concatenate the file paths with each subject (e.g. sub101, then sub102) in the list ‘subjects’ (101,102,103, etc)


     


    #Here, I am specifying the output_directory for each of the robex’d images


    output_directory=paste0 (paste0("/home/tconstab1/kg98_scratch/Toby/MBBP /robex/",subject,"_robex /”subject”robex.nii"))


     


    #If the output file DOES NOT EXIST, i.e., we have not robex’d this participant yet, lets perform a robex

           	if ((file.exists(output_directory)=FALSE){

 


        raw_nifti = readnii(paste0("/home/tconstab1/kg98_scratch/Toby/MBBP /raw/",subject,"_raw /mri/adni.nii"))

 


        #We will then run `robex ` to perform the skull stripping for each of the nifti files


     extracted_raw_nifti = robex(raw_nifti)

           	

           	           	#I then specify the file path of where I want the output to be save


     


    #I then save the robex’d image to the output directory


    writeNIfTI(extracted_raw_nifti, output_directory, gzipped=TRUE, onefile=TRUE)

           	}

}

 

More on for loops and conditionals in R

 [How to Use If-Else Statements and Loops in R – Dataquest](https://www.dataquest.io/blog/control-structures-in-r-using-loops-and-if-else-statements/)

 

There are a few online courses for using RStudio for psych and neuroimaging stats (incl for producing graphs / other visuals). Here are a few:

 

[Learning statistics with R: A tutorial for psychology students and other beginners. (Version 0.6.1)](https://learningstatisticswithr.com/book/)

 

[Neuroimaging Analysis within R](https://johnmuschelli.com/imaging_in_r/)

 
