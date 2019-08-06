# 2. Essential Linux 

## 2.1. Linux

Unix is an operative system (OS) just as Windows or Android. In essence, OS are a set of tools to instruct your computer to perform all the tasks you need. There is an another important characteristic about OS. Machines, at the most deeper level can only understand binary (0/1) commands. Instead, OS are composed by text commands that a human can read and hence they serve as interfaces between users and the machine.

We will use the most common shell language for Unix systems, like Linux and Mac, which is call Bash. If you are planning to become an expert in bioinformatics it is recommended to use Unix based OS, like for example Ubuntu or Mac, for several reasons: i) Bash commands have implemented very powerful routines for text processing which is very handy to process for example sequencing data, ii) Unix is also a free distributed OS and therefore it is fully documented.

## 2.2. How to get linux running

Linux comes in many flavours. Ubuntu is one of the most popular Linux distributions, probably because it is an user friendly interface good enough for a computer desktop. For more advanced applications such as server installation for platforms it is recommended more stable distribution such as Debian or Gentoo. We will use Ubuntu in this course.

Linux installation may vary a lot from one distribution to another and also between different types of hardware. The main steps are sketched:

* Download Ubuntu latest version (in the form of an .iso file) from its official web page [here](https://ubuntu.com/download/desktop).

* Create a Ubuntu bootable USB stick. You can use the [Rufus](https://rufus.ie/) under Windows or [Start Disk Creator](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-ubuntu#0) on Linux. 

* Reboot your system and, when the logo of your computer appears on the screen press the key to access the BIOS. BIOS is a minimal program that manages few tasks in your computer as for example installing a new OS. For example, in an ACER machine you must press F2 key to access BIOS menu.

* Set proper BIOS configuration to enable non built-in operation system installation. These can vary between hardwares. In the ACER example, installation of a new OS requires to set up Boot option Legacy and to give priority USB device for boot. The best you can do is to search in the web how to set up BIOS configuration in your particular computer brand. Save you settings and reboot.

* Plug your USB, restart the system. You will see Ubuntu Graphical User Interface (GUI) guiding the installation process. Then, the process is straightforward. 

## 2.3. Linux basic programming

Linux commands, as in any other programming languages, are sets of instructions for the computer and have the following characteristics:

* They are executed in a line by line ordered manner.
* They are case sensitive.

It is important to mention for the beginners that Linux commands are executed in a "Bash Terminal". In most free Linux distributions a Terminal can be open by typing "Ctrl+Alt+t" (where t is for terminal). In Mac you can use "Cmd+T". This shortcut will open a cold prompt waiting for you to type some commands and press enter.  If you enter a non recognized command an error message will arise. 

Type:

`$ echo "Hola, mundo"`  

And see what happen. 

The first word *echo* correspond to a Unix Command that outputs a string to some device, by default the screen in this case.  The text after the space "Hola, mundo" (or spaces) represents a parameter given to the *echo* command. Quotes delimits text characters in order to instruct the computer that "Hola, Mundo" is a single sequence or *string* or characters.

Here, we will review a list of essential list of commands that you probably need to master. There are many published "Ranking top" of essential linux commands, the following corresponds to my personal top list. That means, that you do not necessary need to learn them from memory, you can google it anytime. However, it is advisable you to remember your "own list" of top commands because repeated web search can slow you down and is waste of time.  

* [Essential Linux commands](https://github.com/caramirezal/dataScience/blob/master/courses/top_20_bash_commands.sh). A personal list of top 20 most used commands.

The following resources provides additional documentation and more advanced lectures to master Unix programming.

## 2.4. Recommended sources

* [The Unix workbench at Coursera](https://es.coursera.org/learn/unix). This course is developed by Data Science experts which are formers or current members of the NIH like Roger D. Peng, Brian Caffo and Sean Kross.

* [The Unix workbench web book](https://seankross.com/the-unix-workbench/index.html). Written by Sean Kross, this book is the main documentation of the Unix workbench course above.  

