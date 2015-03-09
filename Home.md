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
  - Format of input files and output files