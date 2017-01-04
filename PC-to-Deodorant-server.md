PC to Deodorant Protocol
```c
"sdata.ashx?i=%s&d=%u%02u%02u%02u%02u&t=%d&h=%d&v=%d&c=%d&p=%d&s=%.1f&w=%d&r=%.1f"
```
```c
"http://servername/updatedata.php?dt=YYYYMMDDHHmm&id=%s&s1=%d&s2=%d&s3=%d&s4=%d&ws=.2f&wd=%d
```

tag | Data type   | format |Meaning | Description
--- | --- | --- |--- | ---
dt | string |  dt=%u%02u%02u%02u%02u</pre> |date time | yyyyMMddHHmm  
id | string |  id=%s</pre> | ID | Deodorant ID 
s1 | string |  s1=%d</pre> | VOC of Enose station No.1  | 
s2 | string |  s2=%d</pre> | VOC of Enose station No.2 | 
s3 | string |  s3=%d</pre> | VOC of Enose station No.3 | 
s4 | string |  s4=%d</pre> | VOC of Enose station No.4 | 
ws | string |  ws=%d</pre> | Wind Speed used for deodorant calculation | 
sd | string |  wd=%.1f</pre> | Wind Direction used for deodorant calculation  | 
 