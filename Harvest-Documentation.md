This has a few functions which harvest the data from ROCKSTAR outputs into useable formats

### `get_particle_table(file_paths)`

gets an astropy table from the rockstar particle outputs

**arguments**
- `file_paths`: list of paths to the particle files you want in the table

**outputs**

an astropy table that contains all of the information in the below header for each particle, ordered by the parent halo ID.

Header: 
```ID PHALO X Y Z VX VY VZ```
where `PHALO` is ROCKSTAR's `external_haloid`

### `get_halo_table(rs_path)`

gets an astropy table of the rockstar outputs, ordered by `ID`

**arguments**
- `rs_path` (`str`): the path to the ROCKSTAR out.*.list file

**outputs**

table of halo information ordered by ID with the following header: 

`ID DescID Mvir Rvir X Y Z VX VY VZ `

### `get_short_particle_table(file_paths, halo_num)`

gets the particle table for just one halo at one timestep

**arguments**
- `file_paths` (`str` or `list` of `str`): path(s) to the particle files
- `halo_num` (`int`): halo id that the output particles should belong to

**outputs**

table of particles that belong to the given halo at a given timestep with the following header

Header: 
```ID PHALO X Y Z VX VY VZ```
where `PHALO` is ROCKSTAR's `external_haloid`

### `get_particle_mass(rs_path)`

gets the particle mass from the RS output

**arguments:**
- `rs_path` (`str`): path to the rockstar file. It can be any file as long as it has the `#Particle mass:` line in it

**output**

`float` mass extracted from the rockstar file

### `get_time(rs_path)`

gets the cosmological time (a) associated with the file.

#### arguments:
- `rs_path` (`str`): path to the rockstar file. It can be any file as long as it has the `#a = ` line in it

#### output
`float` time a extracted from the rockstar file

### `get_particle_bounds(rs_path)`

get the particle bounds as described in the rockstar file

#### arguments: 
- `rs_path` (`str`): path to the rockstar file. It can be any file as long as it has the `#Bounds: ` line in it

#### output

two tuples, `lower_bound` and `upper_bound`, which are the two bounds in the rockstar file

### `harvest_particles_by_timestep(pfiles, timestep, num_timesteps, pdir)`

takes particles from a ROCKSTAR particle file and creates particle files in requested directory *at a certain timestep*

#### arguments: 
- `pfiles` (`str` or `list` of `str`): particle files to use for particle population for a single timestep
- `timestep` (`int`): timestep at which you're inserting the particle information
- `num_timesteps` (`int`): total number of timesteps within which the particles exist
- `pdir` (`str`): the particle directory in which to save the particle files

#### output:

no return value, saves all particle files to the given pdir


### `harvest_particles(pfiles, times_list, pdir)`

takes particles from many ROCKSTAR files and adds the information to particle files that either do or do not exist

#### arguments:
`pfiles` (`str` or `list` of `str`): particle files to use for particle population
`times_list` (`list` of `int`): a list of the timesteps in the simulation
- `pdir` (`str`): the particle directory in which to save the particle files

#### output:

no return value, saves all particle files to the given pdir
