# Basic Usage
```python
from csirtg_indicator.indicator import Indicator
..

i = Indicator(indicator='example.com', tlp='amber', group='everyone')
print(i.indicator)
print(i.itype)
```