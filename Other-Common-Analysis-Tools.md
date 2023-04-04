<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.291 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Mon Apr 03 2023 17:54:23 GMT-0700 (PDT)
* Source doc: NSB Programming Courses
* This is a partial selection. Check to make sure intra-doc links work.
* Tables are currently converted to HTML tables.
----->


_You’ll probably have to learn all of these, but they can be learnt more gradually/on an as-needed basis _


<table>
  <tr>
   <td>
   </td>
   <td><strong>FreeSurfer</strong>
   </td>
   <td><strong>FSL</strong>
   </td>
   <td><strong>SLURM and Job Submission</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Principles and Philosophy</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>The <a href="https://slurm.schedmd.com/documentation.html">SLURM Workload Manager</a> coordinates the activity and scheduling of jobs among the cluster to ensure that resources are allocated efficiently across each node. These jobs can range from simple, short commands to more complex, lengthy commands.
<p>
Sometimes, you might have a particular command or shell script that you want to run without needing a desktop open (e.g., you want it to run overnight, you want to run multiple jobs at once, or you just need more power). To do this, we can send shell scripts as batch jobs directly to the cluster via SLURM. 
   </td>
  </tr>
  <tr>
   <td><strong>Introduction</strong>
   </td>
   <td>
<ul>

<li><a href="https://surfer.nmr.mgh.harvard.edu/fswiki">FS wiki </a>has many tutorials for the different commands in FreeSurfer

<li>The most important command is <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all">recon-all</a> which manages the full cortical surface reconstruction pipeline 
<ul>
 
<li>This can be broken down into autorecon1, autorecon2, and autorecon3 depending on which stage of the pipeline you want to run (or re-run), but recon-all -all will run everything too
</li> 
</ul>

<li><a href="https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/OutputData_freeview">FreeView</a> 
<ul>
 
<li>Visualisation software for FreeSurfer surfaces and outputs
 
<li>Requires ‘vglrun’ before any commands when using the <a href="https://open.win.ox.ac.uk/pages/fsl/fsleyes/fsleyes/userdoc/command_line.html">command line interface</a>
 
<li><a href="https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/TroubleshootingData">Manual edits </a>to cortical surfaces can be conducted within FreeSurfer through the edit mode in FreeView
</li> 
</ul>
</li> 
</ul>
   </td>
   <td>
<ul>

<li>The <a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/">FSL wiki</a> has many tutorials for all the different tools within the library

<li><a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FslOverview">Key tools include:</a> 
<ul>
 
<li>fMRI - FEAT, MELODIC, FABBER, BASIL
 
<li>sMRI - BET, FAST, FIRST, FLIRT, FNIRT
 
<li>dMRI - FDT, TBSS, EDDY, TOPUP
</li> 
</ul>

<li>Other important software includes <a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FIX">FIX </a>and <a href="https://github.com/maartenmennes/ICA-AROMA">AROMA</a> 
<ul>
 
<li>These aren’t currently included in FSL because they have other dependencies, but they are installed as modules on MASSIVE
</li> 
</ul>

<li><a href="https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MSM">MSM</a> is an important tool used in cortical registration 
<ul>
 
<li>Vanilla MSM is included in FSL, but <a href="https://github.com/ecr05/MSM_HOCR">MSM_HOCR</a> (a revised version of MSM) is not currently included in FSL and needs to be loaded as a separate module
</li> 
</ul>

<li><a href="https://open.win.ox.ac.uk/pages/fsl/fsleyes/fsleyes/userdoc/">FSLeyes</a> 
<ul>
 
<li>Visualisation software for FSL and general neuroimaging outputs
 
<li>Required when inspecting FEAT/MELODIC ICA components for FSL-FIX
</li> 
</ul>

<li><a href="https://github.com/Washington-University/HCPpipelines">HCP pipelines</a> 
<ul>
 
<li>A commonly used series of neuroimaging pipelines built around many functions within wb_command and FSL
</li> 
</ul>
</li> 
</ul>
   </td>
   <td>The command ‘<em>sbatch &lt;your_job.sh></em>’ will submit the script titled &lt;your_job.sh> as a batch job to SLURM. The command ‘<em>squeue --user $USER</em>’ will display the current job queue with the status of your running and pending jobs. 
<p>
<a href="https://slurm.schedmd.com/quickstart.html">A basic introduction and list of SLURM commands can be found here.</a>
<p>
Providing certain arguments within your job script can also help SLURM allocate the job. These should be placed at the start of the shell script as ‘#SBATCH --[argument]’. <a href="https://slurm.schedmd.com/sbatch.html">A full list of SBATCH options can be found here</a>, but below are a few common ones:
<p>
#SBATCH --account=
<ul>

<li>This manages which project the job is submitted to. We use kg98

<p>
#SBATCH --job-name=
<ul>

<li>Naming your jobs can be helpful if you’re submitting multiple jobs at once that do different things

<p>
#SBATCH --time=
<ul>

<li>The maximum time your job will run. The job will end normally if your script finishes in less time than specified, but the job will be killed if it goes beyond this time

<p>
#SBATCH --ntasks=
<p>
#SBATCH --cpus-per-task=
<p>
#SBATCH --mem-per-cpu=
<ul>

<li>These options control how much memory and how many resources are allocated to your job. Higher values can make your job spend more time in the queue, but not requesting enough can make your job fail due to a segmentation fault and not enough available memory.

<p>
#SBATCH --mail-user=
<p>
#SBATCH --mail-type=
<ul>

<li>These options will notify you by email when your job successfully finishes or if your job fails
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Advanced techniques</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Sometimes you might want to run a particular job across each subject within a dataset. While you can do this with a <a href="https://andysbrainbook.readthedocs.io/en/latest/unix/Unix_05_ForLoops.html">for loop in bash</a>, these subjects will be running serially (one at a time in a sequence), which can be slow in big samples. Instead, you can parallelise these jobs to run together through job arrays.
<ul>

<li>This can be done in SBATCH with ‘#SBATCH --array=’ where you specify the number of jobs within your array 
<ul>
 
<li>e.g., #SBATCH --array=1-11 if you have 11 subjects to include in your array
</li> 
</ul>

<li>Next, include a text file containing all of your subject IDs 
<ul>
 
<li>subject_list="/path/to/sublist.txt"
</li> 
</ul>

<li>Finally, allocate each string in sublist.txt to a job within your array 
<ul>
 
<li>#SLURM_ARRAY_TASK_ID=1
 
<li>subject=$(sed -n "${SLURM_ARRAY_TASK_ID}p" ${subject_list})

<p>
This will function the same as a performing a for loop on your sublist file (e.g., for subject in `cat /path/to/sublist.txt`), however, submitting each subject as a separate batch job will run much faster in most instances
</li> 
</ul>
</li> 
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Other notes</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Only 1000 jobs per user can be submitted at any one time (including currently pending or running jobs and desktops)
   </td>
  </tr>
</table>

