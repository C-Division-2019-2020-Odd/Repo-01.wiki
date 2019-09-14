# PROBLEM DEFINITION
We have to design a mechanical clock which should work on electrical energy and based on recent technologies.It should aesthetic and built with good material and it must be as light as possible and it  should make beep sound for every hours,should be table mounted,visible in dark,dimensions should not be more than 1x0.75x0.75 .It must show hours,minutes and seconds,must have 12 hour format and must have 4-5 LED'S and total cost should not exceed Rs.4000.And it should work automatically.
--------------------------------------------------------------------------------------------------------------------------



|sl.no|INPUT|OUTPUT|
|----|----|----|
|1|Set time|Display time|
|2|sence no light|turn on LED|



--------------------------------------------------------------------------------------------------------------------------
## BLACK BOX

![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/PowerPoint%20Slide%20Show%20-%20%5BBLACK%20BOX%5D%20-%20PowerPoint%2014-09-2019%2012_51_08%20(2).png)




 



--------------------------------------------------------------------------------------------------------------------------


##  FUNCTIONS OF THE SYSTEM

## 1.Placing of clock
## 2.shape of clock
## 3.clock handling
## 4.clock box container
## 5.second representation
## 6.minute representation
## 7.hour representation
## 8.Displaying by LED
## 9.Making beep sound
## 10.Rotation of gears
## 11.rotation of dc motor
## 12.visibility in dark
## 13.clock convenience

--------------------------------------------------------------------------------------------------------------------------
**FUNCTION TREE** 
--------------------------------------------------------------------------------------------------------------------------
**GLASS BOX**
|INPUT|FUNCTIONS|OUTPUT|
|-----|---------|------|
|electrical energy|energy conversion---->rotating mechanisms|sound energy, heat energy|
|switch and command of arduino|starting of machine--->give commands to motors--->rotation of digitals|
|LED|make clock visible in light|display in dark|
|frames|provide proper infrastructure|proper shape|
--------------------------------------------------------------------------------------------------------------------------
**USER MACHINE INTERACTION**
| Sl.no.| User action| Machine behaviour|
|-------|------------|-----------l-------|
|1|switching on the mechanism|switched on,program runs,motor rotates,sensor sense,stepper motor rotates,the digital numbers start changing| 
|if dark, user switch on LED|shows time in dark| 

--------------------------------------------------------------------------------------------------------------------------
# Different concepts of making mechanical clock.
--------------------------------------------------------------------------------------------------------------------------
# Model 1.
![Picture 1.1](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/lego1.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/lego2.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/lego3.jpg)

--------------------------------------------------------------------------------------------------------------------------
# Model 2.
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw3_1.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw3_3.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw3_4.jpg)

--------------------------------------------------------------------------------------------------------------------------
# Model 3.
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw4_2.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw4_1.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw4_4.jpg)
![](https://github.com/C-Division-2019-2020-Odd/Repo-01/blob/master/tmtw4_3.jpg)


--------------------------------------------------------------------------------------------------------------------------
# MORPHOLOGICAL CHART

|Functions| Mean 1 | Mean 2 | Mean 3 |
|--|--|--|--|
|Energy | Electricity | Solar | Perpetual Motion |
|Placing| With stand  | with wheels| ------------|
|Shape  | Cuboidal    | Pyramid| Hexagonal |
| Sound |Beep |Speaker| Electric bell|
| No light sensor | Manual | Photo diode | Proximity sensor |
|Rotation | Gears | Stepper motor | DC motor |
|Representation of hour | Flaps | Hands | LED |
|Representation of minutes | Flaps | Hands | LED |
|Representation of seconds | Flaps | Hands |LED |
|Handling | Plastic | Rubber | Wood|
Visibility in night | LED |Radium | Optical fiber | 



















