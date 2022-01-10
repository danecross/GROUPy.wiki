This has a few functions which harvest the data from ROCKSTAR outputs into useable formats

### `get_populated_halos(particle_paths, rs_path, timestep=0, num_timesteps=1)`

creates a list of halos for all entries in ROCKSTAR halo outputs and gets the member particles from one time step. Meant to be used for tagging the most bound particle at a certain time step

**arguments**
- `particle_paths` (`list` of `str`): a list of the particle outputs for the tagging time step
- `rs_path` (`str`): the `out_*.list` file for the tagging time step
- `timestep` (`int`, optional): the tagging time step (default: `0`)
- `num_timesteps` (`int`, optional): the total number of time steps that the simulation runs for (default: `1`) 
>> **note: by definition, you must have `num_timesteps` > `timestep`**

**output**

`list` of `Halo` objects with the `Particle` list populated. Each `Particle` has the position and velocity populated for the specified time step.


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

