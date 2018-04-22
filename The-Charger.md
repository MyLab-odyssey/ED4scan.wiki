The build in On-Board Charger (OBC, 7.2kW) is manufactured by [Delta Electronics, Taiwan](http://deltaww.com). This kind is used by multiple automotive manufactureres and was intensively examined by the U.S. Department of Energy (in the bi-directional version):
[Project Summary 2015](https://www.energy.gov/sites/prod/files/2015/06/f24/edt067_zhu_2015_o.pdf),
[Project Summary 2016](https://www.energy.gov/sites/prod/files/2016/06/f32/edt067_zhu_2016_o_web.pdf).

It consists of two internal 3.6kW chargers capable of delivering up to 7.2kW DC power for the HV battery.

|Power,in / kW|Rail 1 / kW|Rail 2 / kW|Remark|
|:-:|:-:|:-:|:-|
|≤ 3.6|≤ 3.6|0|The carger will pick one rail|
|≤ 3.6|0|≤ 3.6|and will choose the other one for **wear leveling** during the next charge.|
|||||
|> 3.6|> 1.8|> 1.8|**Load balancing** the two rails.|

Using Gallium Nitride (GaN) power switches the chargers are very efficient and probably uses a combined LLC for the converter stage (Efficiency data measured at about 350V):

|Mains: Current,in|Mains: Power,in|Charger: Power,out|Battery: Power,chg|OBC Eff. %|Charging Eff. %|
|:-:|:-:|:-:|:-:|:-:|:-:|
|6  |1329.02|	1199.78|	901.81|	90.28|	67.86|
|8	|1735.10|	1597.58|	1355.41|	92.07|	78.12|
|10	|2116.42|	1968.52|	1776.88|	93.01|	83.96|
|12	|2642.12|	2510.75|	2287.39|	95.03|	86.57|
|16 |3597.92|	3450.50|	3181.81|	95.90|	88.43|
|20	|4506.15|	4285.27|	4100.51|	95.10|	91.00|
|25	|5623.10|	5398.61|	5198.44|	96.01|	92.45|
|32	|7074.79|	6816.74|	6533.23|	96.35|	92.35|

<p align="left">
<img  src="pictures/ED4_OBL_Efficiency.png" />
<p/>

Fraunhofer IISB, Erlangen also developed a similar subsystem (for 7.4kW):

<p align="left">
<img  src="pictures/Charger_Schematic.png" />
<p/>

[Conference Paper: Modular Design for 22kW Charger](https://www.researchgate.net/publication/282136545_A_22_kW_On-board_Charger_for_Automotive_Applications_Based_on_a_Modular_Design?enrichId=rgreq-6f0bd0715edee18f08809b23170b7607-XXX&enrichSource=Y292ZXJQYWdlOzI4MjEzNjU0NTtBUzoyOTY4MjkzNjQyNjA4NjZAMTQ0Nzc4MTA0Mzc5Nw%3D%3D&el=1_x_2&_esc=publicationCoverPdf) and [3.7kW Module Specifications](https://www.iisb.fraunhofer.de/content/dam/iisb2014/en/Documents/Research-Areas/vehicle_electronics/FraunhoferIISB_ProductSheet_FE_3k7W-Onboard-Battery-Charger_www.pdf)

## Charger behavior during 4.6 kW charge:

<p align="left">
<img  src="pictures/ED4_FullCharge_4.6kW.png" />
<p/>

<p align="left">
<img  src="pictures/ED4_Charge_4.6kW_25C.png" />
<p/>

## Charger behavior during 7 kW charge:

<p align="left">
<img  src="pictures/ED4_FullCharge_7kW.png" />
<p/>
