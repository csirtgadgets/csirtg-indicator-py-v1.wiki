# Basic Usage
```python
from csirtg_indicator.indicator import Indicator
..

i = Indicator(indicator='example.com', tlp='amber', group='everyone', tags='phishing')
print(i.indicator)
print(i.itype)
for t in i.tags:
    print(t)

json_blob = str(i)
```