# Conceptual design 

### Below are the identified and prioritized objectives 

1. Polishing.
1. Safety.
1. User friendly.
1. Portable.

### Assign weightage for the stated objectives .
|Objectives|weightage|
|----------|---------|
|Polishing|9|
|Safety|7|
|User friendly|5|
|Portable|4|

## PUGH Chart
|Objectives|weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Polishing|9|Datum|+|++|0|
|Safety|7|Datum|+|+|+|
|User Friendly|5|Datum|0|++|+|
|Portable|4|Datum|0|+|0|
|+ Score|||16|39|12|
|-Score|||0|0|0|
|Total||0|16|39|12|

##  The Best Concept Selected is Design 3 

### Justification :

|Design Ideal No.|Objectives |Score given|      Justification     |
|----------------|-----------|-----------|------------------------|
|1|Polishing|Datum||
||Safety|Datum||
||User Friendly|Datum||
||Portable |Datum||
|2|Polishing|-|design 1 is more efficient in polishing than design 2.|
||Safety|+|Design 2 is more safe than design 1.|
||User Friendly|0|Design 1 and design 2 are equally user friendly.|
||Portable|0|Design 1 and design 2 are almost same in size and hence they are equally portable.|
|3|Polishing|++|Design 3|
||Safety|+|Design 3 is more efficient than Design 1|
||User Friendly|++|This is the most useful machine which can be handled on one command|
||Portable|+|Design 3 is more efficient than Design 1|
|4|Polishing|0|Design 4 and Design 1 are almost same and hence are equally portable|
||Safety|+|Design 4 is more safe than Design 1|
||User Friendly|+||
||Portable|0|Design 4 and Design 1 are almost same and hence easily portable|

### Identify the subsystem list:

|SI.No|Sub System Name|
|-----|---------------|
|1|Shoe polishing Unit|
|2|Dusting unit|
|3|Wax storing unit|
|4|Notification unit|

### Subsystem 1

| |Sub system 2|Sub system 3|Sub system 4|
|-|------------|------------|------------|
|Energy interaction |Yes|Yes|No|
|Data interaction |No|Yes|no|
|Material interaction|No|Yes|No|
|Spatial interaction|Yes|Yes|No|

### Explanation : 
There is energy interaction between Wax storing unit and dusting unit. Energy is transmitted to shoe polishing unit because after working of the wax storing unit the shoe polishing unit starts working. There is data interaction between wax storing unit and shoe polishing unit, as the data is sent to the shoe polishing unit to polish the shoe after the wax is applied. The wax is applied to shoe, the shoe is polished in subsystem 3 so there is material interaction between wax storing unit and and the shoe polishing unit. There is spatial interaction between the sub system 1 and subsystem 2 as well as sub system 1 and sub system 3.

### Subsystem 2

|  |Sub system 1|Sub system 3|Sub system 4|
|--|------------|------------|------------|
|Energy interaction|Yes|Yes|No|
|Data interaction|No|Yes|No|
|Material interaction|No|No|No|
|Spatial interaction|Yes|Yes|Yes|

### Explanation : 
The wax is applied to the shoe after dusting so there is energy interaction between the subsystem 2 and sub system 1. After dusting the shoe it is polished in the sub system 3 so the energy is transferred between the sub system 2 and sub system 3. The data interaction is present between the sub system 3 and sub system 1. There is spatial interaction between the sub system 1, sub system 2, sub system 3, sub system 4.

### Sub system 3

| |Sub system 1|Sub system 2|Sub system 4|
|-|------------|------------|------------|
|Energy interaction|Yes|Yes|Yes|
|Data interaction|No|Yes|Yes|
|Material interaction|Yes|No|No|
|Spatial interaction|Yes|Yes|Yes|

###  Explanation :
When the Shoe is dusted, it undergoes the next process of polishing. Therefore this shows there is energy interaction between Wax storing unit and shoe polishing unit. Based on the data of wax storing unit, the machine polishes the shoe. As the material stored is used in polishing the shoe, there is material interaction between Wax storing unit and shoe polishing unit.  There is spatial interaction between the sub system 1, sub system 2, sub system 3, sub system 4.

### Sub system 4

| |Sub system 1|Sub system 2| Sub system 3|
|-|------------|------------|-------------|
|Energy interaction|No|No|No|
|Data interaction|Yes|No|No|
|Material interaction|No|No|No|
|Spatial interaction|Yes|Yes|Yes|

### Explanation :
There is data interaction between wax storing unit and dusting unit as after dusting the wax application is done.  There is spatial interaction between the sub system 1, sub system 2, sub system 3, sub system 4.




 

 
