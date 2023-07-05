# MATLAB
_Reproduced from [https://www.geeksforgeeks.org/python-language-advantages-applications/](https://www.geeksforgeeks.org/python-language-advantages-applications/)_

Python is a high-level, interpreted, and general-purpose dynamic programming language that focuses on code readability. It generally has small programs when compared to Java and C. It was founded in 1991 by developer Guido Van Rossum. Python ranks among the most popular and fastest-growing languages in the world. Python is a powerful, flexible, and easy-to-use language. In addition, the python community is very active. It is used in many organizations as it supports multiple programming paradigms. It also performs automatic memory management.

Python is an open-source, general-purpose programming language run by a US not-for-profit called the ‘Python Software Foundation’. Python is also extremely commonly used. If you see yourself as a hobbyist and like to run personal projects, it is great to learn Python. If you want any kind of ‘tech’ career, Python is an absolute must (and JavaScript, C#, Ruby etc; though Python makes it easier to learn these). 

In neuroimaging, a lot of newer libraries and processing pipelines are being written in Python; particularly those using the BIDS framework. Familiarity with the syntax and structure of Python will help you understand these different tools, even if you aren't writing your own code in Python.

# Getting Set Up (5 minutes)
## MATLAB on MASSIVE 
Step 1: Select your IDE of choice (Integrated Development Environment). 

This is the software interface for Python that you’ll use to interact with your code. MASSIVE already has PyCharm and Spyder installed, so it’s easy to get started with these IDEs specifically when setting up your virtual environment (venv) on MASSIVE.

To use PyCharm:
- Login to MASSIVE desktop
- Go To Applications > Full List of Apps > PyCharm
- Once PyCharm is up and running, select File, New Project
- You will be presented with the Create Project window. Click on the arrow next to ‘Project Interpreter’
![PYCHARM MASSIVE GUI](https://docs.massive.org.au/_images/PyCharm-newProject.png)

- Select ‘Existing interpreter’ and click the ‘browse’ icon.
![PYCHARM MASSIVE GUI](https://docs.massive.org.au/_images/PyCharm-newProjectInterpreter.png)

- Browse to the location where you created your virtual environment, enter the ‘bin’ folder, then select the ‘python’ executable. Click OK.
![PYCHARM MASSIVE GUI](https://docs.massive.org.au/_images/PyCharm-interpreter.png)

- Click OK
![PYCHARM MASSIVE GUI](https://docs.massive.org.au/_images/PyCharm-interpreterSelected.png)

- Back on the Create Project window, enter the new project name. Click OK. You now have a PyCharm project setup using your new virtual environment.

To use Spyder/conda:
I WILL ADD THIS AFTER DINNER

## MATLAB on your own computer
- Download the base Python language [here](https://www.python.org/downloads/)
Any version should be fine, but we recommend at least 3.7+ for most neuroimaging packages
- Choose and download your IDE:
PyCharm - freely available [here](https://www.jetbrains.com/pycharm/download/#section=windows)
Spyder - you can access through Anaconda, freely available [here](https://www.anaconda.com/products/distribution)


# Introduction
[Start with a simple self-paced course](https://learning.edx.org/course/course-v1:edX+BCT-python+2T2022/home) (intro to variables and if statements) ~1 hour.
This will give you a very brief introduction to python and programming

Alternatively, try this intro to [Python for data science course](https://www.datacamp.com/courses/intro-to-python-for-data-science) ~4 hours 
This covers a bit more, including functions, and an intro to stats in python

[Introduction to plotting and data visualisation in Python via Matplotlib](https://matplotlib.org/stable/tutorials/)
Most other plotting tools (including ones listed below) are built upon Matplotlib, so these are important fundamentals

Or this more comprehensive course on [python for neuroscience](https://pyforneuro.com/)
This course does not include videos
It covers basics from variables and loops, to data manipulation and statistics.
It might be good to check it out to fill in the gaps in your knowledge

# Applications in Neuroimaging

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-59c8fc5c-7fff-618d-9034-bf8f2f231ad0"><div dir="ltr" style="margin-left:0pt;" align="left">

Start here: Introduction to MRI in Python ~1 hourSpecifically, you should complete:Section 3: Anatomy of a NIfTISection 5: Exploring open MRI datasetsThe other sections can provide a general overview of basic neuroimaging principles, but these two sections provide the best hands-on introduction to basic neuroimaging in PythonNext, complete these more detailed lessons as needed depending on what modality you’re working with:sMRI analysis in PythonfMRI analysis in PythondMRI analysis in PythonFinally, familiarise yourself with some general purpose plotting tools in python via nilearn.plotting, including plotting of:Volumetric dataSurface dataFC matricesfMRI carpet plotsOPTIONAL (Complete if relevant to your project)MRI preprocessing pipelines in Python (warning: more complex than previous resources)Gradient analyses in Python (also includes examples for loading and plotting fMRI data and FC)
--


</div></b><!--EndFragment-->
</body>
</html>Start here: [Introduction to MRI in Python](https://carpentries-incubator.github.io/SDC-BIDS-IntroMRI/) ~1 hour
Specifically, you should complete:
Section 3: Anatomy of a NIfTI
Section 5: Exploring open MRI datasets
The other sections can provide a general overview of basic neuroimaging principles, but these two sections provide the best hands-on introduction to basic neuroimaging in Python
Next, complete these more detailed lessons as needed depending on what modality you’re working with:
[sMRI analysis in Python](https://carpentries-incubator.github.io/SDC-BIDS-sMRI/)
[fMRI analysis in Python](https://carpentries-incubator.github.io/SDC-BIDS-fMRI/)
[dMRI analysis in Python](https://carpentries-incubator.github.io/SDC-BIDS-dMRI/index.html)
Finally, familiarise yourself with some general purpose plotting tools in python [via nilearn.plotting](https://nilearn.github.io/dev/auto_examples/01_plotting/index.html), including plotting of:
[Volumetric data](https://nilearn.github.io/dev/auto_examples/01_plotting/plot_visualization.html#sphx-glr-auto-examples-01-plotting-plot-visualization-py)
[Surface data](https://nilearn.github.io/dev/auto_examples/01_plotting/plot_3d_map_to_surface_projection.html#sphx-glr-auto-examples-01-plotting-plot-3d-map-to-surface-projection-py)
[FC matrices](https://nilearn.github.io/dev/auto_examples/01_plotting/plot_visualize_megatrawls_netmats.html#sphx-glr-auto-examples-01-plotting-plot-visualize-megatrawls-netmats-py)
[fMRI carpet plots](https://nilearn.github.io/dev/auto_examples/01_plotting/plot_carpet.html#sphx-glr-auto-examples-01-plotting-plot-carpet-py)

OPTIONAL (Complete if relevant to your project)
[MRI preprocessing pipelines in Python](https://miykael.github.io/nipype_tutorial/) (warning: more complex than previous resources)
[Gradient analyses in Python](https://brainspace.readthedocs.io/en/latest/python_doc/auto_examples/index.html) (also includes examples for loading and plotting fMRI data and FC)

# Advanced Techniques
[Machine Learning in Python](https://www.fun-mooc.fr/en/courses/machine-learning-python-scikit-learn/)
Semi-introductory course to Python with an emphasis on ML

# Other Notes
[Python Cheat Sheet](https://miykael.github.io/nipype_tutorial/notebooks/resources_python_cheat_sheet.html)
Basic guide that covers types of variables, lists, dicts, functions, numpy, matplotlib, etc