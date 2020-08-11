Data is what the package uses to get info about things.\
Every function/class that uses data allows you to specify data.\
To specify data add `tdata, rdata` after the parameters.\
Things that use data will get it themselves if it is not specified.

---
```python
get_data()
```
#### Returns
- **tdata, rdata**

This is useful as getting data can take up to 15 seconds, or more if your internet is bad.