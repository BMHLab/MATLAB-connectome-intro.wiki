# Introduction

## General use
The [FS wiki](https://surfer.nmr.mgh.harvard.edu/fswiki) has many tutorials for the different commands in FreeSurfer

## [Recon-all](https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all)
The most important command is recon-all which manages the full cortical surface reconstruction pipeline

* This can be broken down into autorecon1, autorecon2, and autorecon3 depending on which stage of the pipeline you want to run (or re-run), but recon-all -all will run everything too

## [FreeView](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/OutputData_freeview)

* Visualisation software for FreeSurfer surfaces and outputs
* On MASSIVE specifically, visualisation software will require the addition of ‘vglrun’ before any commands when using the [command line interface](https://open.win.ox.ac.uk/pages/fsl/fsleyes/fsleyes/userdoc/command_line.html)
*[Manual edits](https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/TroubleshootingData) to cortical surfaces can be conducted within FreeSurfer through the edit mode in FreeView