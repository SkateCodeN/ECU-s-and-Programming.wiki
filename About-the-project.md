Welcome to the ECU-s-and-Programming wiki!

Still learning the ropes of all the features that git hub has. 
Recently, Ive been taking log data from my car's ECU. Mainly boost pressure, fuel trims, MAF sensor, RMP and coolant temps.
The vision of this project is to represent large log data into something more beautiful. I think python would be best for this task. As I go I want to document my findings and keep this project ongoing. 

Here is what I know thus far.

I have files that can be written (flashed) to the ECU and by those means, the car is 'tuned'. Tuning cars is essentially changing the maps of a specific function. For example, a table might showcase rpm vs fueling and as a tuner one gets to
change fueling as certain rpm parameters are met. Without getting too much into detail as I will in another section. I have the software and cable necessary to communicate with the ECU and flash it.

ECU's
These contain the logic as to how cars run, they are built upon hexadecimal, really I just like to think of them as Arduino (micro-controllers). They have inputs from all the various sensors that car processes and thus with logic produce 
outputs to control said sensors. 

Here is how the layout of this project plays in my head.
I will go for a drive, click a button and the car will start recording data for however long I drive. Once I stop, the data will be uploaded to a website with a review of DTC's and overall visualized data of that particular drive. 

