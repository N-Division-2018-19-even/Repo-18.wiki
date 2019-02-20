# Phase 2: Conceptual Design 
## Assign Weightage for the stated Objectives 

|Objectives| Weightage |
|----------|--------|
|Safety|4|
|User-friendly|3|
|Cost|2|
|Portability|1|


## PUGH Chart
|OBJECTIVES|WEIGHTAGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4|
|---------|-----------|-------------|-----------|----------------|-------------|
|Safety|4|-|Datum |++|+|
|User-friendly |3|+ |Datum|+|++|
|Cost|2|++|Datum|--|-|
|Portability|1|-|Datum|-|+|
|+Score|_|7|__|11|11|
|-Score|_|-5|__|-5|-2|
|Total|_|2|__|6|9|

### The best concept selected=Concept design 4
### Justification of Pugh chart

## Justification
|Design Idea No.|Objectives|Score given|Justification|
|--|------|--|--------------|
|1|Safety|-4|Bein a complex one and having large number of components and a bit tricky mechanism ,it is the least safe design|
||User-friendly|3|The interaction of the gestures with the components would be easier due to proper connections|
||Cost|4|The sub-components used are a bit costly one but feasible|
||Portability|-1|The device is the least portable one from movement point of view|
|2|Safety||
||User-friendly|||
||Cost|||
||Portability||
|3|Safety|||
||User-friendly|||
||Cost|||
||Portability|||
|4|Safety|||
||User-friendly|||
||Cost|||
||Portability|||

## Clustering of Sub-function and function in to sub system in Glass box/function tree
![image](https://user-images.githubusercontent.com/46953249/53071496-6d396800-3508-11e9-807b-75a460549dd2.png)


## List of sub-systems
1. Gesture sensor controller
2. Movement in multiple directions
3. Dismantling the bomb
4. Holding the dismantled bomb

## System Interaction Details Table
Material Interaction:

Energy interaction:

Data Interaction:

Spatial Interaction:

### Sub System 1
||Sub System 2|Sub System 3|Sub System 4|
|---|--------|-----------|-----------|
|Material Interaction|0|0|0|
|Energy interaction|1|1|1|
|Data Interaction|0|1|1|
|Spatial Interaction|1|1|0|

### Sub System 2
||Sub System 1|Sub System 3|Sub System 4|
|---|--------|-----------|-----------|
|Material Interaction|0|1|1|
|Energy interaction|1|1|1|
|Data Interaction|0|1|1|
|Spatial Interaction|1|1|1|

### Sub System 3
||Sub System 1|Sub System 2|Sub System 4|
|---|--------|-----------|-----------|
|Material Interaction|0|0|1|
|Energy interaction|1|0|0|
|Data Interaction|0|1|0|
|Spatial Interaction|0|1|1|

### Sub System 4
||Sub System 1|Sub System 2|Sub System 3|
|---|--------|-----------|-----------|
|Material Interaction||0|1|
|Energy interaction|1|0|1|
|Data Interaction|0|1|0|
|Spatial Interaction|0|0|1|