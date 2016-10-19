# formats

**ascii**: ISO-8601 format: YYYYMMDD_T_hhmmss[.ffffff]  
**binary**: number of microseconds since epoch (19700101T000000.000000)

** special values ***
* infinite time: "+infinity", int64::max()  
* negative infinite time: "-infinity", int64::min() + 1  
* invalid time: "not-a-date-time", int64::min()  

# ranges

**ascii**: 14000101T000000.000000 .. 99991231T235959.999999, -infinity, +infinity, not-a-date-time  
**binary**: 19011213T204553.00000 .. 20380119T031408.999999, -infinity, +infinity, not-a-date-time

# limitations

