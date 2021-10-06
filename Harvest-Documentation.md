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









