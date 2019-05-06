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
|1|Dusting Unit|
|2|Bluetooth Module|
|3|Shoe polishing unit|

### Subsystem 1

| |Sub system 2|Sub system 3|
|-|------------|------------|
|Energy interaction |No|No|
|Data interaction |No|No|
|Material interaction|No|No|
|Spatial interaction|No|No|

### Explanation : 
In our shoe polishing machine, dusting unit is kept separate. Therefore, no subsystems are linked with dusting unit.

### Subsystem 2

|  |Sub system 1|Sub system 3|
|--|------------|------------|
|Energy interaction|No|Yes|
|Data interaction|No|Yes|
|Material interaction|No|No|
|Spatial interaction|No|Yes|

### Explanation : 
As dusting unit is nowhere linked with bluetooth module, there is no energy, data, material or spatial interaction between subsystem 2 and subsystem 1.

### Sub system 3

| |Sub system 1|Sub system 2|
|-|------------|------------|
|Energy interaction|No|Yes|
|Data interaction|No|Yes|
|Material interaction|No|No|
|Spatial interaction|Yes|Yes|

###  Explanation :
Subsystem 3 i.e shoe polishing unit has spatial interaction with both subsystem 1 and subsystem 2 as it is placed on the same foam board. As the polishing unit begins only when signals are obtained from subsystem 2, we can say there is data interaction among them. 





 

 
