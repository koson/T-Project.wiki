#PC to Deodorant Protocol

```c
"http://servername/updatedata.php?dt=YYYYMMDDHHmm&id=%s&s1=%d&s2=%d&s3=%d&s4=%d&ws=.2f&wd=%d
```

tag | Data type   | format |Meaning | Description
--- | --- | --- |--- | ---
dt | string |  dt=%u%02u%02u%02u%02u</pre> |date time | yyyyMMddHHmm  
id | string |  id=%s</pre> | ID | Deodorant ID 
s1 | boolean |  s1=%d</pre> | Lamp status for Enose No.1  |  0 = Off, 1 = On
s2 | boolean |  s2=%d</pre> | Lamp status for Enose No.1   | 0 = Off, 1 = On
s3 | boolean |  s3=%d</pre> | Lamp status for Enose No.1   | 0 = Off, 1 = On
s4 | boolean |  s4=%d</pre> | Lamp status for Enose No.1   | 0 = Off, 1 = On
ws | string |  ws=%d</pre> | Wind Speed used for deodorant calculation | 
sd | string |  wd=%.1f</pre> | Wind Direction used for deodorant calculation  | 
 