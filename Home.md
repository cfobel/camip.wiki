# Usage #
  
```
usage: place.py [-h] [-o OUTPUT_PATH | -d OUTPUT_DIR] [-e CRITICALITY_EXP]
                [-i INNER_NUM] [-C] [-c] [-t] [-w WIRE_LENGTH_FACTOR]
                [-I IO_CAPACITY] [-s SEED]
                net_file_namebase

Run CAMIP place based on net-filenamebase.

positional arguments:
  net_file_namebase

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT_PATH, --output_path OUTPUT_PATH
  -d OUTPUT_DIR, --output_dir OUTPUT_DIR
  -e CRITICALITY_EXP, --criticality-exp CRITICALITY_EXP
  -i INNER_NUM, --inner-num INNER_NUM
  -C, --include-clock   Include clock in wire-length optimization.
  -c, --critical-path   Enable critical path calculation.
  -t, --timing          Optimize using path-based delays.
  -w WIRE_LENGTH_FACTOR, --wire-length-factor WIRE_LENGTH_FACTOR
                        When timing is enabled, fraction of emphasis to place
                        on wire-length _(vs. timing)_.
  -I IO_CAPACITY, --io-capacity IO_CAPACITY
  -s SEED, --seed SEED
```

## HDF Net-list File ##

The net-list file layout required for our CAMIP placer is shown below:

    /netlists
     - <netlist name 1>
      - block_labels
      - block_types
      - net_labels
      - connections
       - net_key
       - block_key
       - pin_key
      
     - <netlist name 2>
      - block_labels
      - block_types
      - net_labels
      - connections
      
     ...
     
     - <netlist name n>
      - block_labels
      - block_types
      - net_labels
      - connections

### Reasons for using HDF ###

 - Standardized data format *(e.g., used by NASA to collect satellite data)*.
 - Read/write support for many languages, including `C`, `C++`, Java, and Python.
  * Easy to access sub-sets of data without reading entire file *(e.g., first $n$ rows from a table)*.
 - Storage structures support introspection:
  * Data types.
  * Column names within tables.
  * Text descriptions can be added to most container types.
 - Generic file viewer available *([HDFViewer][hdf-view])*.
 - Transparently supports optional compression, which can *dramatically* reduce file size.
 - Provides hierarchical storage layout, allowing multiple net-lists
   to be stored in a single file.
  * Easy to split/merge files.
  * Single net-list can be extracted, if necessary.
 - Data is stored with explicit typing *(e.g., `int32`, `float32`, etc.)*.
 
[hdf-view]: http://www.hdfgroup.org/products/java/hdfview/