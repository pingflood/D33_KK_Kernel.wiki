# Beginner's guide: How to build this kernel and share changes on github.

* You will need:  
A Linux machine. For newbies, recommended using latest Ubuntu LTS.

* Install needed packages:  
`sudo apt-get install git-core gnupg flex bison gperf libsdl-dev libesd0-dev libwxgtk2.8-dev build-essential zip curl libncurses5-dev zlib1g-dev gcc-multilib g++-multilib sharutils lzop gcc-arm-linux-gnueabihf`

* Fork this repo on github. [D33 original is here](https://github.com/Dee-UK/D33_KK_Kernel)

* Clone forked repo to local machine  
`git clone https://github.com/your_username/D33_KK_Kernel.git
cd D33_KK_Kernel`

* Create a new branch, to share your changes on github:  
`git checkout -b new_branch_name`

* Make sure everything is cleaned out:  
`make clean`

* Configure kernel:  
`make nconfig`

* Modify your files

* Build all the modules and objects using:  
`make -j2`

* Build the kernel:  
`make -j2 kernel.img`

* Flash the kernel and test.

* To share your changes on github:  
`make clean  
git commit -a -m "Describe changes here"  
git push origin new_branch_name`

* Sources:  
[D33's Beginner's guide of How to build a kernel](http://www.freaktab.com/showthread.php?9859-Beginners-guide-of-quot-How-to-build-a-kernel-quot)  
[GitHub Help](https://help.github.com/)