# Concept Selection and Product Architecture
## Assign Weightage for stated Objective                                                                         
 ### 
|Objective|Weightage|
|---------|---------|
|Cleans Efficiently|9|
|Automatic|7|
|Compact in Size|8| 
|Works in Dry area|6|
|Attractive|4|

***

## PUGH CHART:
|Objective|Weights|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|---------|-------|-------------|-------------|-------------|-------------|
|Cleans Efficiently|9|+|-|datum|+|
|Automatic|7|-|+|datum|--|
|Compact in size|8|--|-|datum|+|
|Works in dry area|6|+|++|datum|-|
|Attractive|4|+|-|datum|+|
|+score||+19|+19|0|+21|
|-score||-23|-21|0|-26|
|Total||-4|-3|0|-5|


***
## JUSTIFICATION OF PUGH CHART:
|DESIGN IDEA NO.|OBJECTIVES  |  SCORE GIVEN|           JUSTIFICATION                                 |
|---------------|------------|-------------|---------------------------------------------------------|
|  1.|  Cleans efficiently| +9| helps to pick all types of small sized wastes(bottles and cans)|
|    |  Automatic| -7| The conveyor belt used may sink down in the sand due to its heavy weight and hence cannot be automated.|
|     | Compact in size|-16 |occupies more space(large in size) hence not compact.| 
|     | Works in dry area| +6| As it consists of wheels the system wont come in contact with water|
|     | Attractive| +4| The size and shape of the bot and its body makes it attractive to look|
|2.   | Cleans efficiently| -9| It takes more time to pick and place the wastes.|
|     | Automatic| +7| As the body consists of robotic arm the system is automated.|
|     | Compact in size| -8| As the bot consists of chain mechanism and robotic arm it occupies more space.|
|     | Works in dry area| +12| Works in both dry and wet area.|
|     | Attractive| -4| The system consists of many motors hence makes it less attractive.|
| 3.  |Cleans efficiently| 0|         ****        |
|     | Automatic| 0|  ****           |
|     | Compact in size| 0| ****   |
|     |  Works in dry area | 0| ****|
|     | Attractive | 0| ****|
|  4. | Cleans efficiently| -9 |It contains blades where lot of friction is created hence cleans to a little extent.|
|     | Automatic| -14 |Consists of many rotational mechanism and hence due to some hurdles  it may get  stuck at any time during its operation|
|     | Compact in size| +8 | It occupies less space as both separation and collection unit are present at the same place.|
|     | Works in dry area| -12 | The motors which are connected to the  wheels may come in contact with the sand and due to its low lying design may affect the mobility.|
|   | Attractive |+4|The bot is  fully covered which makes it look good as all the parts are covered.|

***

## **SELECTED DESIGN CONCEPT:**


***

![](https://user-images.githubusercontent.com/46928965/52653561-27800c80-2f16-11e9-8de4-a2706f0579e9.jpg)








### CLUSTERING OF SUB-FUNCTION AND FUNCTIONS INTO SUB-SYSTEMS:

***

![](https://user-images.githubusercontent.com/46928965/52910092-88159d80-32b8-11e9-9b5b-a827986caa18.png)




***
## IDENTIFIED LIST OF SUB-SYSTEMS:

|SR.NO| SUB-SYSTEM NAME|
|----|-----------------|
|1.|  COLLECTION UNIT|
|2.| SEPARATION UNIT|
|3.| (PUSHING\STORING UNIT) -PUSHING TO STORAGE|
|4.| INDICATION UNIT|

***
## FUNCTIONAL TREE V/S COMPONENT HIERARCHY:
![](https://user-images.githubusercontent.com/46928965/52916458-a9e94180-3305-11e9-9284-f1928331d524.png)

***
## **SYSTEM INTERACTION TABLE:**
### **SUB-SYSTEM-1**
|TYPE OF INTERACTION| SUB SYSTEM 2 | SUB SYSTEM 3 | SUB SYSTEM 4|
|-------------------|--------------|--------------|-------------|
| Energy interaction|        0       |       0      |      0       |
| Data interaction|       0         |      0       |    0         |
|Material interaction|        1      |     0       |    0        |
|Spatial interaction|      1       |      0        |    0         |

**Explanation:**
There is material interaction between subsystem 1 and subsystem 2, as the waste collected at collection point has to be separated from sand and to pass sand from collection point to separation space is required hence there is spatial interaction.

***

### SUB -SYSTEM- 2:

|TYPE OF INTERACTION| SUB SYSTEM 1 | SUB SYSTEM 3 | SUB SYSTEM 4|
|-------------------|--------------|--------------|-------------|
| Energy interaction|         0      |     0        |     0        |
| Data interaction|        0         |    0         |        1     |
|Material interaction|     0         |    0         |    0          |
|spatial interaction|       0        |     1        |    0         |

 Explanation: 
As the waste is to be passed from subsystem 2 to subsystem 3, a spatial interaction is needed between separation and storage area. 

***

### SUB-SYSTEM 3:

|TYPE OF INTERACTION| SUB SYSTEM 1 | SUB SYSTEM 2 | SUB SYSTEM 4|
|-------------------|--------------|--------------|-------------|
| Energy interaction|         0      |       0      |        0     |
| Data interaction|           0      |       0      |      1       |
|Material interaction|       0       |      0       |       0      |
| spatial interaction|         0     |      0       |       0      |

**Explanation:**
When the storage area is filled the sensor will detect it and it indicates the user to collect waste. Hence there is a data interaction between subsystem 3 and subsystem 4.


***

### SUB-SYSTEM 4:

|TYPE OF INTERACTION| SUB SYSTEM 1 | SUB SYSTEM 2 | SUB SYSTEM 3|
|-------------------|--------------|--------------|-------------|
| Energy interaction|      0         |      0       |       0      |
| Data interaction|         0       |      0       |    0         |
|Material interaction|      0        |      0       |     0        |
|Spatial interaction|       0        |      0       |     0        |

**Explanation:**
No interactions present






