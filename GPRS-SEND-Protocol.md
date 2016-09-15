GPRS SEND Protocol
```c
"sdata.ashx?i=%s&d=%u%02u%02u%02u%02u&t=%d&h=%d&v=%d&c=%d&p=%d&s=%.1f&w=%d&r=%.1f"
```

tag | Data type   | format |Meaning | Description
--- | --- | --- |--- | ---
i | string |  i=%s</pre> | ID | Enose ID 
d | string |  d=%u%02u%02u%02u%02u</pre> |date time | yyyyMMddHHmm  
t | string |  t=%d</pre> | temperature | 
h | string |  h=%d</pre> | humidity | 
v | string |  v=%d</pre> | VOC level | 
c | string |  c=%d</pre> | Carbon Dioxide  level | 
p | string |  p=%d</pre> | Carbonmonoxide  level | 
s | string |  s=%.1f</pre> | Wind Speed | 
w | string |  w=%d</pre> | Wind Direction | 
r | string |  r=%.1f</pre> | rain fall rate | 

 

 