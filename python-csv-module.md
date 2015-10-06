# introduction

Refer to [csv](https://github.com/acfr/comma/wiki/csv) for the motivation behind the module and to [snark (and comma) for dummies, on Ubuntu/Debian](https://github.com/acfr/snark/wiki/Snark-%28and-comma%29-for-dummies%2C-on-ubuntu-debian) for enabling comma python modules.

The csv module provides some basic functionality for processing csv-style ascii and binary streams in python. Its implementation relies on numpy package for describing data structures as well as reading and writing csv streams. 

Two classes are provided:
* <b>struct</b>: creating data structures
* <b>stream</b>: reading and writing csv-style streams

# creating data structures

## basics

An object of type comma.csv.struct represents the meaning and type of data contained in a csv stream. As such, the user is required to provide field names and their numpy types when creating these objects. For instance, a struct for representing timestamped coordinates of a 3d point can be created like this:

```python
import comma
event_t = comma.csv.struct( 't,x,y,z', 'datetime64[us]', 'float64', 'float64', 'float64' )
```

where the first argument describes the fields of a csv stream ('t,x,y,z') and the following four arguments specify the numpy types of the fields (or strings corresponding to numpy types). Alternatively, one can make use of ```comma.csv.format.to_numpy``` function to convert comma format string to numpy types:

```python
import comma
event_t = comma.csv.struct( 't,x,y,z', *comma.csv.format.to_numpy( 't,3d' ) )
```

Note that ```event_t``` represents a type; it does not contain any data.

## hierarchical data structures

Types defined with ```comma.csv.struct``` can be used along with numpy types to describe the types of fields in other data structures. For instance, one can define a new type using event_t defined previously:

```python
import comma
event_t = comma.csv.struct( 't,x,y,z', *comma.csv.format.to_numpy( 't,3d' ) )
observer_t = comma.csv.struct( 'name,id', 'S10', 'uint32' )
record_t = comma.csv.struct( 'observer,event', observer_t, event_t )
```

A csv stream for the data described by type ```record_t``` will have fields ```observer/name,observer/id,event/t,event/x,event/y,event/z``` and format ```s[10],ui,t,3d```. Complex hierarchical types can be created this way.