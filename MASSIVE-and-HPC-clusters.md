# MASSIVE/HPC clusters

<table>
  <tr>
   <td>
   </td>
   <td><strong>MASSIVE/HPC clusters</strong>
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
  </tr>
  <tr>
   <td><strong>Introduction</strong>
   </td>
   <td>You should read the <a href="https://docs.massive.org.au/M3/requesting-an-account.html">guidelines</a> and talk to Chao about creating a MASSIVE account. 
<p>
The <a href="https://beta.cloud.cvl.org.au/login">Strudel web client</a> (currently in beta) is the simplest method of opening a desktop and what we recommend for beginners. 
<p>
See the section below on getting started on MASSIVE. 
   </td>
  </tr>
  <tr>
   <td><strong>Advanced techniques</strong>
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

<li>Software on MASSIVE is downloaded and installed as modules. See here for a <a href="https://docs.massive.org.au/M3/software/m3availablemodules.html">list of installed MASSIVE modules</a>
</li>
</ul>
   </td>
  </tr>
</table>

# Getting Started with MASSIVE

1. Go to https://beta.cloud.cvl.org.au/login 

![](https://github.com/BMHLab/MATLAB-connectome-intro/wiki/images/Picture1.png)

2. Select CVL and click Login
3. Sign in via AAF and use your regular Monash credentials
4. Click Desktop on the left

![](https://github.com/BMHLab/MATLAB-connectome-intro/wiki/images/Picture2.png)

5. Under the ‘Launch Desktop’ heading, choose a desktop to use - for beginners we suggest P4 (or alternatively Single T4). Click Launch.

![](https://github.com/BMHLab/MATLAB-connectome-intro/wiki/images/Picture3.png)

6. Under ‘Pending/Running Desktops’ click connect, and your MASSIVE session should open in a new tab.

7. When you sign in, you will see the MASSIVE desktop

![](https://github.com/BMHLab/MATLAB-connectome-intro/wiki/images/Picture4.png)

You can see a handy little ‘time left’ box. You can also see the shortcut bar with ‘Applications’, ‘Places’, ‘System’, and three icons for the file explorer, the terminal, and the Firefox internet browser. You should click on each of these icons to see what they do. 

You will end up getting very familiar with the terminal. You can also right-click on the desktop (or in the file explorer) and use the ‘Open a Terminal’ option to open a terminal. 

