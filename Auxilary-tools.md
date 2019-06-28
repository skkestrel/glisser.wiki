## Auxilary tools

GLISSER ships with a variety of utility functions which may be useful to you. 

### make-state
Compile: `make make-state`

Generates an input state file from a planetary data file, two of which are present in `data/`, a four-giant-planet data file in units of days, and a reduced-three-body file in units of years.

Can specify ranges or exact values for orbital elements:

`bin/make-state data/three-body.in -n1000 -a15,20 -i0.1 -e0.1`

which generates 1000 particles with semimajor axis uniformly picked from [15,20], i=0.1 degree, e=0.1, and random O, o, f in the three-body-problem.


### export-track
Compile: `make export-track`

This program converts a binary GLISSER particle history file into an ASCII history file.
Usage:

`bin/export-track <track_directory> <output_file>`

Output format:
The format is identical to a sequence of state.in formats that GLISSER uses, where each is preceded by a timestamp, except instead of providing `x y z vx vy vz`, orbital elements `a e i O o M` are written instead. The sun is not included in the output.

One can specify `--true-anomaly` to print true anomaly `f` rather than mean anomaly `M`.
One can specify `--radian` to print all angles in radians.
One can specify `--precision <val>` to change the precision of the floating-point numbers outputted.

### cj-metrics
Compile: `make cj-metrics`
Note: only works with integrations that use a  `threebody-planets` planetary history lookup file 

This program reads a binary particle history, calculates $C_j$ for each particle, and provides:
- the maximum fractional error in $C_j$ that the particle achieves over its lifetime, compared to its initial value of $C_j$
- the final fractional error in $C_j$ compared to its initial value of $C_j$
- the total change in semimajor axis that the particle achieved from beginning to end

The output is formatted as a csv file with a line of labels at the beginning.

### import-swift
Compile: `make import-swift`

Usage: `bin/import-swift pl.in tp.in <state.out>`

This program combines SWIFT input style pl.in and tp.in into a GLISSER style state input file.

One can change the length of the istat and rstat arrays of `tp.in` by specifying `-s <len>`.

### prune-track
Compile: `make prune-track`

Usage: see program help output

This program reads a GLISSER binary track file and filters out particles, planets, or timesteps to reduce the size of the file to contain only what is needed.

### convert-state
Compile: `make convert-state`

This program converts a GLISSER state file between various formats. It reads a list of commands in order and executes those commands.

For example, to convert a state file from ASCII to binary GLISSER format,

`bin/convert-state binary read binarystate.in ascii write asciistate.out`

List of options:
| command | effect |
|--|--|
| `momentum` | switches all following commands to write momenta instead of velocity |
| `velocity` | switches all following commands to write velocity instead of momenta (this is the default) |
| `binary` | switches all following commands to read/write binary instead of ascii |
| `ascii` | swithces all following commands to read/write ascii instead of binary (this is the default) |
| `read-split <pl.in> <tp.in>` | reads a state in split planet/tp input format |
| `read <state.in>` | reads a state in standard GLISSE format |
| `to-years` | switches the time unit of the currently loaded state from days to years |
| `to-bary` | converts coordinates and velocities of the loaded state to barycentric |
| `to-helio` | ditto, but heliocentric |
| `to-elements` | converts cartesian coordinates to orbital elements, following `x -> a`, `y -> e`, `z -> i`, `vx -> O`, `vy -> o`, `vz -> f` (angles in radians) |
| `write <state.out>` | writes the loaded state to disk | 

### filter-state
Compile: `make filter-state`

Finds particles (and optionally writes all those particles into a new state file) based on user specified criteria

#### Example usage:
`bin/filter-state <state.in> "a>30" "a<40"`

Calculates orbital elements of all particles in <state.in> and prints all the results which have semimajor xis between 30 and 40.

#### Example usage:
`bin/filter-state -u <state.in> "a<20" "a>40"`

Prints all results which have semimajor axis less than 20 or greater than 40.

#### Example usage:
`bin/filter-state -c particle_info.csv <state.in> "tag>20"`

particle_info.csv is a csv which contains the following content:

    id,tag
    0,1
    1,593
    2,243
    ...
 
This prints all particles which have the value `tag` greater than 20 as provided in particle_info.

#### Flags:
- `-u` tests for any of the given flags to be true, rather than for all of them to be true
- `--csv list,of,csvs` specifies a list of CSV files that can also be used in the filter
- `-o <file>` prints out the matching particles into a new state file

### lookup-info
Compile: `make lookup-info`

Prints the length (time) of a planetary lookup file.

Example:

    bin/lookup-info example/threebody-planets-out/plhist.out
    Length of planet lookup file:
    0
    1000

### track-info
Compile: `make track-info`

Prints information about a  binary particle history  (track) file.

Example: 

     bin/track-info example/threebody-particles-out/tracks/
     There are 2 planets:
     1, 2,
     There are 200000 particles:
     0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, ...
     The time step is 0 <- probably wrong
     The length is 1000


### export-swift
Compile: `make export-swift`

Exports a GLISSER style state into SWIFT style pl.in and tp.in files.


### find-max-e
Compile: `find-max-e`

Finds the maximum eccentricity that a particle reaches, using a binary particle history (track) file. Outputs a csv with the format

    id,emax,emax_t
    0,0.4,2353
    ...
