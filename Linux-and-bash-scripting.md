<table>
  <tr>
   <td>Command
   </td>
   <td>Function
   </td>
   <td>Examples
   </td>
   <td>Common Flags
   </td>
  </tr>
</table>


$pwd



* Will print the current working directory (e.g., the folder you currently have open in your terminal)

$cd



* Will change the current directory to a new directory 
    * cd ~ will take you to your home directory
    * cd ../ will take you to the previous directory (e.g., moving from ~/kg98/Shared to ~/kg98

$ls



* Will return a list of all files and directories inside your current directory
    * ls –al [more files than $ls, due to showing invisible files]
    * ls –alrt [sorting by modify time]
* Can also show certain files with specific names
    * ls *.nii
        * Will show all files ending in .nii (NIFTI file extension)
    * ls sub*.nii.gz
        * Will show all files ending in .nii.gz AND beginning with sub
    * Try experimenting with the wildcard characters * and ? to generate lists of filenames
* $ls *.nii > list.txt
    * Adding ‘> list.txt’ will save your ls outputs to a text file named list.txt (or whatever you want to save it as
    * Very useful to generate a list of subject IDs from directory names or NIFTI files, etc

$mkdir [dirname]



* Create new directory titled ‘dirname’

$rmdir [dirname]



* Remove an EMPTY directory

$cp [source] [target]



* Copies files
* e.g., to copy a file called sub1_T1_a.nii and create a copied file called duplicate.nii:
    * cp sub1_T1_a.nii duplicate.nii
* Can also copy and paste files into a different directory than the current working directory
    * cp /path/to/first/dir/sub1_T1_a.nii /path/to/second/dir/duplicate.nii
* For directories, use “-r or –R” [copy directories recursively]

$mv [source] [target]



* Move OR rename files and directories
* mv sub1_T1.nii test.nii
    * Will rename sub1_T1.nii to test.nii
* mv /path/to/first/dir/sub1_T1.nii /path/to/second/dir/sub1_T1.nii
    * Will move sub1_T1.nii from /first/dir to /second/dir

$rm [filename]



* Remove file or directory
* Be VERY careful

Useful management command that will return the file storage quotas on kg98 or the disk usage amounts of your current directory



* $user_info
* $du –csh

Some other useful keys and shortcuts you’ll use often (in a terminal):



* Highlighting text will copy it automatically
* Middle button of mouse will paste
    * Otherwise use Edit – COPY/PASTE if you don’t have a middle button
* Ctrl + C will cancel any code you’re currently running
* Ctrl + A will move to the start of the line
* Tab key = Auto-complete (e.g., if I want to open a directory titled ‘FreeSurfer’, typing cd Free then pressing tab will fill in cd FreeSurfer - VERY useful)
    * If there are multiple possible options, press the Tab key twice to see all the options
* Arrow up/down key to check previous commands (also very useful)