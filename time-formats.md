## formats

**ascii**: ISO-8601 format: YYYYMMDD_T_hhmmss[.ffffff]  
**binary**: 64-bit integer; number of microseconds since epoch (19700101T000000.000000)

### special values
* infinite time
 * ascii: "+infinity"
 * binary: int64::max()  
* negative infinite time
 * ascii: "-infinity"
 * binary: int64::min() + 1  
* invalid time
 * ascii: "not-a-date-time"
 * binary: int64::min()  

## ranges

**ascii**: 14000101T000000.000000 .. 99991231T235959.999999, -infinity, +infinity, not-a-date-time  
**binary**: 19011213T204553.00000 .. 20380119T031408.999999, -infinity, +infinity, not-a-date-time

## limitations

Python applications such as **csv-eval** do not support arithmetic operations (e.g. time-shifting) on infinite times.  
Use **csv-time-delay** for these operations.