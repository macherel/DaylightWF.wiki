# Description

Minimalistic watchface that is bright at midday and dark at midnight

|    | 12:00              | 02:00              | 04:00              | 06:00              | 08:00              | 10:00              |
| -- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| AM | ![00:](img/00.png) | ![02:](img/02.png) | ![04:](img/04.png) | ![06:](img/06.png) | ![08:](img/08.png) | ![10:](img/10.png) |
| PM | ![12:](img/12.png) | ![14:](img/14.png) | ![16:](img/16.png) | ![18:](img/18.png) | ![20:](img/20.png) | ![22:](img/22.png) |

# Settings


## `Precision (60/30 min)`

If disabled, the minutes arc is displayed as expected by everyone.

If enabled, a turn indicates that 30 minutes has passed. The first 30 minutes, the minutes arcs is white on black background, and from 30 to 59, the minutes arcs is black on white background (like hours that are white on black the morning and black on white the afternoon).

| precision | 12:00am             | 12:05am             | 12:15am             | 12:20am             | 12:30am             | 12:40am             | 00:45am             | 00:55am             |
| --------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| disabled  | ![:00](img/00d.png) | ![:05](img/05d.png) | ![:15](img/15d.png) | ![:20](img/20d.png) | ![:30](img/30d.png) | ![:40](img/40d.png) | ![:45](img/45d.png) | ![:55](img/55d.png) |
| enabled   | ![:00](img/00e.png) | ![:05](img/05e.png) | ![:15](img/15e.png) | ![:20](img/20e.png) | ![:30](img/30e.png) | ![:40](img/40e.png) | ![:45](img/45e.png) | ![:55](img/55e.png) |

## `Display dial`

Display or hide the dial on the watchface

| disabled                                   | enabled                                  |
| ------------------------------------------ | ---------------------------------------- |
| ![display dial disabled](img/dial-off.png) | ![display dial enabled](img/dial-on.png) |

## `Minutes Size`

Display or hide the dial on the watchface

| 0                           | 3                            | 10                            | 25                             |
| --------------------------- | ---------------------------- | ----------------------------- | ------------------------------ |
| ![size 0](img/minute-0.png) | ![size 3](img/minute-3.png)  | ![size 10](img/minute-10.png) | ![size 25](img/minute-25.png)  |

## `Battery details`

Display the state of charge(SoC) of your watch and additionnal helping cicle

| Battery details \ SoC | 100%                      | 80%                     | 50%                     | 10%                     |
| --------------------- | ------------------------- | ----------------------- | ----------------------- | ----------------------- |
| 0                     | ![100%](img/soc0.png)     | ![80%](img/soc0.png)    | ![50%](img/soc0.png)    | ![10%](img/soc0.png)    |
| 1                     | ![100%](img/soc1-100.png) | ![80%](img/soc1-80.png) | ![50%](img/soc1-50.png) | ![10%](img/soc1-10.png) |
| 2                     | ![100%](img/soc2-100.png) | ![80%](img/soc2-80.png) | ![50%](img/soc2-50.png) | ![10%](img/soc2-10.png) |
| 3                     | ![100%](img/soc3-100.png) | ![80%](img/soc3-80.png) | ![50%](img/soc3-50.png) | ![10%](img/soc3-10.png) |
| 4                     | ![100%](img/soc4-100.png) | ![80%](img/soc4-80.png) | ![50%](img/soc4-50.png) | ![10%](img/soc4-10.png) |

## `Display date`

Display the current date

| disabled                 | MM/DD                      | MMM DD                      | DD/MM                      | DD MMM                  |
| ------------------------ | -------------------------- | --------------------------- | -------------------------- | ----------------------- |
| ![no date](img/date.png) | ![MM/DD](img/date1022.png) | ![MM DDD](img/date1031.png) | ![DD/MM](img/date2022.png) | ![DD MMM](img/date2031.png) |

## Colors

You can change forground and background color using predefied colors.

| Dark \ Bright | White            | Yellow           | Blue             | Green            | Red              |
| ------------- | ---------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| Black         | ![](img/c11.png) | ![](img/c21.png) | ![](img/c31.png) | ![](img/c41.png) | ![](img/c51.png) |
| Brown         | ![](img/c12.png) | ![](img/c22.png) | ![](img/c32.png) | ![](img/c42.png) | ![](img/c52.png) |
| Blue          | ![](img/c13.png) | ![](img/c23.png) | ![](img/c33.png) | ![](img/c43.png) | ![](img/c53.png) |
| Green         | ![](img/c14.png) | ![](img/c24.png) | ![](img/c34.png) | ![](img/c44.png) | ![](img/c54.png) |
| Red           | ![](img/c15.png) | ![](img/c25.png) | ![](img/c35.png) | ![](img/c45.png) | ![](img/c55.png) |

You can also choose `custom` color and then enter color code below.
You can found color code using `Code HEX` from here : [http://www.proftnj.com/RGB3.htm](http://www.proftnj.com/RGB3.htm)
