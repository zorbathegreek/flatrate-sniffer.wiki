Welcome to the flatrate-sniffer wiki!

With the small code in the README.md we can compare the information from ifconfig about the extent of already downloaded bits to the package we bought from our favourite ISP, and set off some kind of visual or audio feedback / alarm (a fancy .mp3 file?) when we are approaching the end of our capacity, be it datawise or timewise. 

We do not want to run out of data prematurely, so we need to get a warning if we are running down the remaining data credit;  
--> here we need to set the criteria <--  
--> then compare two numbers and trigger something <--  

We also do not want to Not use data that we paid for, so we need to get a warning if the time is running out "soon" 
--> set the criteria <--   
--> then compare two numbers and trigger something <--  

We could do that by running the script as a cronjob and add the output to a value, like, the content a file, named, e.g. data_isp.txt, and then write the new number to that file. 

This would also solve the problem that ifconfig resets at boot time. If we always add the output of our sniffer script to the value in that file, our numbers survive a reboot and the script adds the output to what we had previously. 

We also have to make our script reset the value in data_isp.txt to zero if we reload a daily/weekly/monthly flatrate. How will our system know that we bought a new package from the ISP? Unless we reset the script manually... but then we have to remember to do this every time we buy a new data package. 

We could tell our script to check if the value in data_isp.txt is larger than, say, 1.3 GB and ask us if we reloaded a new package. It should then give us options to answer: a) we used a WLAN and estimate that we got X MB there; then the script should reduce the value in data_isp.txt accordingly. b) yes, we did, and we should be given the option to estimate where the counting should begin (not at zero) and c) we should be asked when we bought the package and how long it lasts, or alternatively, when it expires.  

So the script can issue appropriate warnings at the right moment.

Another issue is this. When we are on LAN, the ifconfig script doesn't find what we are looking for and the output is garbage. We need to ignore this garbage; we do not want to write it to the data_isp.txt file. So the script notices that we connect to a WLAN  - which turns the garbage output into a number output - and could ask us if we have just reloaded our data plan. On the other hand, when the network is slow, a poweroff/poweron of the router often makes the connection work again. Every time we'd do such a Power off/Power on, we'd have a pop-up to which we'd have to answer. We could suppress this feedback for the first time, that is, if the poweroff time is less than a minute  - garbage output occurs only once if we run the script every minute - which is the case when we turn the router power off and back on. 

Bugs
I use a wireless dongle. When I remove it, the RX value in ifconfig resets to Zero. 
When the script finds Gb or KB instead of MiB, the output doesn't have the right format and is useless for  the data_isp file. The script needs to be rewritten so that it finds and removes KB OR MiB OR GB instead of just MB. 


Please feel free to contribute!

