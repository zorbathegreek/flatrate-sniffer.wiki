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

Please feel free to contribute!

