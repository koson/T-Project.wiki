##Read Current Data from server

```c
readcurrents.ashx?s1=001&s2=002
```
field | format | meaning
--- | --- | ---
s1=001 | [sID] = [site number] | อ่านค่าล่าสุดจาก site หมายเลข 001
s2=002 | [sID] = [site number] | อ่านค่าล่าสุดจาก site หมายเลข 002
 |   |  
sn=xxx | [sID] = [site number] | อ่านค่าล่าสุดจาก site หมายเลข xxx

output
```c
Time1=201609151208&Temp1=36&Hum1=47&Voc1=333&CO1=513
&P1=0&WSpd1=0&Wdir1=0&Time2=201609151208&Temp2=32
&Hum2=46&Voc2=201&CO2=513&P2=0&WSpd2=0&Wdir2=0
```
##Read from site with limit count of data

```c
rdata.ashx?i=001&n=20
```