# introduction

Refer to [csv](https://github.com/acfr/comma/wiki/csv) for the motivation behind the module and to [snark (and comma) for dummies, on Ubuntu/Debian](https://github.com/acfr/snark/wiki/Snark-%28and-comma%29-for-dummies%2C-on-ubuntu-debian) for enabling comma python modules.

The csv module provides some basic functionality for processing csv-style ascii and binary streams in python. Its implementation relies on numpy package for describing data structures as well as reading and writing csv streams. 

Two classes are provided:
* <b>struct</b>: creating data structures
* <b>stream</b>: reading and writing csv-style streams

## creating data structures

An object of type comma.csv.struct represents the meaning and type of data contained in a csv stream. As such, the user is required to provide field names and their numpy types when creating these objects. For instance, a struct for representing timestamped coordinates of a 3d point can be created like this:
  comma.csv.struct( 't,x,y,z', 'datetime64[us]', 'float64', 'float64', 'float64' )
