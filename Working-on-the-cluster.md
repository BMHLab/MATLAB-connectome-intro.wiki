## Specifics


### Working on the cluster

_Start with the fundamentals of using the MASSIVE operating system_


<table>
  <tr>
   <td>
   </td>
   <td><strong>MASSIVE/HPC clusters</strong>
   </td>
   <td><strong>Linux/bash scripting</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Principles and Philosophy</strong>
   </td>
   <td>As computational neuroscientists, the work we do can get computationally demanding. To facilitate this, we (and many other labs) will use what is called a High-Performance Computing (HPC) cluster. 
<p>
Our cluster is called <a href="https://docs.massive.org.au/">MASSIVE</a>, and it consists of many interconnected nodes which function similar to your laptop or desktop PC, but at a much larger scale. 
<p>
MASSIVE is a cloud computing solution. This means that we connect to MASSIVE and its desktops remotely, so you won’t need a powerful computer to access MASSIVE and it can be accessed anywhere in the world. You may however need a reliable internet connection in order to access the remote desktop without much latency. Similarly, nothing you save on MASSIVE will be saved on your personal computer, so you may need to transfer relevant files if necessary.
   </td>
   <td>Your MASSIVE desktop uses an operating system called Linux, which is a Unix-like operating system. It basically works just like the Windows or Macintosh operating systems that you might be more familiar with, but with a greater emphasis on command line usage than menus for navigation. 
<p>
This means you’ll want to open what is known as a <a href="https://askubuntu.com/questions/38162/what-is-a-terminal-and-how-do-i-open-and-use-it">terminal</a>, where you can run text based commands to open and move files or even run different software programs. Bash is a language used in Linux to write these text based commands.
<p>
When running software on MASSIVE specifically, you’ll often need to load specific modules before you get started in the terminal you’re currently running.
   </td>
  </tr>
  <tr>
   <td><strong>Introduction</strong>
   </td>
   <td>You should read the <a href="https://docs.massive.org.au/M3/requesting-an-account.html">guidelines</a> and talk to Chao about creating a MASSIVE account. 
<p>
The <a href="https://beta.cloud.cvl.org.au/login">Strudel web client</a> (currently in beta) is the simplest method of opening a desktop and what we recommend for beginners. 
<p>
See the section below on 

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "getting started on MASSIVE"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.j5vullza8a9v">getting started on MASSIVE</a>. 
   </td>
   <td>Before you run any software, you’ll need to be familiar with the basic syntax of bash. 
<p>
<a href="https://andysbrainbook.readthedocs.io/en/latest/unix/Unix_Intro.html">Andy’s Brain Book</a> provides an intro to bash for Linux/Unix with an emphasis on how this can be used to run relevant neuroimaging software you might use. When using the brain book, you’ll need to launch a MASSIVE desktop and then open the terminal (see 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "here"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.j5vullza8a9v">here</a>). There are a few small modifications you’ll have to make when using the brain book tutorials on MASSIVE - see 

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "here"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.e547hqz1lmm4">here</a>. 
<ul>

<li>Lessons 1-4 will cover general commands for navigating file systems and directory trees. 

<li>Lessons 5-6 will cover for loops and if else statements (even if you’re familiar with these operations in another language, the syntax can vary in bash). 

<li>Lessons 7-9 will cover writing and running scripts that will allow you to interact with your data, run your analyses, or anything else you wish to do with your code

<p>
Basic commands to be familiar with (explained in detail in the Linux/bash scripting section):  <code>pwd, cd, ls, mkdir, rmdir, cp, mv, rm</code>
<p>
You can see a cheat sheet <a href="https://ryanstutorials.net/linuxtutorial/cheatsheet.php">here</a> - this is a reminder of some of the important content covered in the brain book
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
  </tr>
  <tr>
   <td><strong>Other notes</strong>
   </td>
   <td>
<ul>

<li>To launch a desktop within Strudel, you must first select which GPU node you wish to use. These nodes vary in how much memory is available, ranging from the P4 and Single T4 light compute nodes, to the more powerful Dual T4 and A40 heavy compute nodes. 

<li>Each node has a login queue based on the availability of resources, with the heavy compute nodes sometimes taking longer to connect to. If you find you’re waiting in the queue for ages, try connecting to a different node and let someone in the team know if you’re still struggling to access a desktop
</li>
</ul>
   </td>
   <td>VirtualGL
<ul>

<li>This is a graphics library for Unix/Linux that is needed when running some software on a MASSIVE desktop

<li>Many visualisation tools will fail if you haven’t loaded the virtualgl module and added ‘vglrun’ before your command 
<ul>
 
<li>e.g., <code>vglrun freeview</code> […]
</li> 
</ul>

<li>This detail isn’t included in some of the attached tutorials on external websites or their example code, so make sure to include this where necessary when running code on MASSIVE

<p>
<a href="https://docs.massive.org.au/M3/software/m3availablemodules.html">List of installed MASSIVE modules</a>
</li>
</ul>
   </td>
  </tr>
</table>



