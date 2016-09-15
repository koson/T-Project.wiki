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

###output
```c
Time1=201609151208&Temp1=36&Hum1=47&Voc1=333&CO1=513
&P1=0&WSpd1=0&Wdir1=0&Time2=201609151208&Temp2=32
&Hum2=46&Voc2=201&CO2=513&P2=0&WSpd2=0&Wdir2=0
```
##Read from site with limit count of data

```c
rdata.ashx?i=001&n=20
```
###Output
```c
Time :15/09/2016 12.10 น. Temperature :36 , Humidity :0047 , VOC :0310 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.09 น. Temperature :36 , Humidity :0047 , VOC :0315 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.08 น. Temperature :36 , Humidity :0047 , VOC :0333 , CO :0513 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.07 น. Temperature :36 , Humidity :0047 , VOC :0326 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.06 น. Temperature :36 , Humidity :0047 , VOC :0332 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.05 น. Temperature :36 , Humidity :0048 , VOC :0331 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.04 น. Temperature :36 , Humidity :0048 , VOC :0338 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.03 น. Temperature :36 , Humidity :0048 , VOC :0341 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.02 น. Temperature :36 , Humidity :0048 , VOC :0351 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 12.00 น. Temperature :36 , Humidity :0049 , VOC :0364 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.59 น. Temperature :36 , Humidity :0049 , VOC :0352 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.58 น. Temperature :36 , Humidity :0048 , VOC :0378 , CO :0513 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.57 น. Temperature :36 , Humidity :0048 , VOC :0378 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.56 น. Temperature :36 , Humidity :0048 , VOC :0396 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.55 น. Temperature :36 , Humidity :0049 , VOC :0391 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.54 น. Temperature :36 , Humidity :0048 , VOC :0397 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.53 น. Temperature :36 , Humidity :0048 , VOC :0406 , CO :0513 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.52 น. Temperature :36 , Humidity :0048 , VOC :0430 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.51 น. Temperature :36 , Humidity :0049 , VOC :0428 , CO :0512 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
Time :15/09/2016 11.50 น. Temperature :36 , Humidity :0048 , VOC :0454 , CO :0513 , P :0000 , e :0 , n :0 , s :0 , w :0 , r :0
```
