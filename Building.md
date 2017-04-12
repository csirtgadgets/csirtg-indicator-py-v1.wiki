# Basic Usage
```python
>>> from csirtg_indicator.indicator import Indicator
>>> i = Indicator(indicator='example.com', tlp='amber', group='everyone', tags='phishing')

>>> print(i.tags)
['phishing']

>>> print(i.indicator)
example.com

>>> print(i.itype)
fqdn

>>> print(i)
{"group": "everyone","tags": ["phishing"],"itype": "fqdn","tlp": "amber","uuid": "4492f80f-3521-488d-82bf-9a90de802ff4","count": 1,"indicator": "example.com"}
>>> 

```