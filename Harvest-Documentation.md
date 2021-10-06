This has a few functions which harvest the data from ROCKSTAR outputs into useable formats

### `get_populated_halos(particle_paths, rs_path, timestep=0, num_timesteps=1)`

creates a list of halos for all entries in ROCKSTAR halo outputs and gets the member particles from one time step. Meant to be used for tagging the most bound particle at a certain time step

**arguments**
- `particle_paths` (`list` of `str`): a list of the particle outputs for the tagging time step
- `rs_path` (`str`): the `out_*.list` file for the tagging time step
- `timestep` (`int`, optional): the tagging time step (default: `0`)
- `num_timesteps` (`int`, optional): the total number of timesteps that the simulation runs for (default: `1`) 
**note: by definition, you must have `num_timesteps` > `timestep`**

