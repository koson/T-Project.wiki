GPRS SEND Protocol
```c
"sdata.ashx?i=%s&d=%u%02u%02u%02u%02u&t=%d&h=%d&v=%d&c=%d&p=%d&s=%.1f&w=%d&r=%.1f"
```

tag | Data type   | format |Meaning | Description
--- | --- | --- |--- | ---
i | string | <pre>i=%s</pre> | ID | Enose ID 
d | string | <pre>d=%u%02u%02u%02u%02u</pre> |date time | yyyyMMddHHmm  
t | string | <pre>t=%d</pre> | temperature | 
h | string | <pre>h=%d</pre> | humidity | 
v | string | <pre>v=%d</pre> | VOC level | 
c | string | <pre>c=%d</pre> | Carbon Dioxide  level | 
p | string | <pre>p=%d</pre> | Carbonmonoxide  level | 
s | string | <pre>s=%.1f</pre> | Wind Speed | 
w | string | <pre>w=%d</pre> | Wind Direction | 
r | string | <pre>r=%.1f</pre> | rain fall rate | 

 

 