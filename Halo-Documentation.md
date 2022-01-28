This is a class that saves the mass, radius, coordinate, and velocity evolution of the halo output from ROCKSTAR. 

- Source Code: `/lib/Halo.py` 

## Instance Variables
(aka variables that each object has stored in it)

- `halo_files` (`list` of `str`): list of the paths to the halo outputs of rockstar (the `out_*.list` files)
- `particle_files` (`list` of `str`): list of the paths to the particle outputs of rockstar (the `*.particles` files)
- `mbps` (`list` of `Particle`): list of the most bound particle (MBP) at each time step (starts empty, once you calculate the MBP at a time step, the list populates)
- `particle_list` (`list` of `Particle`): list of the member particles of the halo. Populated when `populate_particle_list` is called on a time step
- `ID` (`int`): the ID of the halo, assigned by the ID from the ROCKSTAR file at its tagging time
- `ids` (`list` of `int`): list of all IDs assigned to the halo in each time step
- `mass` (`list` of `float`): halo mass as a function of time, in units of Msun/h
- `radius` (`list` of `float`): halo radius as a function of time, in units of kpc/h
- `x`, `y`, `z` (`list` of `float`): halo position as a function of time
- `vx`, `vy`, `vz` (`list` of `float`): halo velocity as a function of time
- `times_list` (`list` of `float`): list of the a = 1/(1+z) time for each time step
- `tag_idx` (`int`): index which corresponds to the tagging time in the `times_list`


## Constructors
### `Halo()`

initializes an empty Halo object. 

### `Halo(first_id, files, times_list, file_start=0, verbose=False)`

Initializes a Halo object and populates the instance with information from ROCKSTAR outputs

#### arguments: 
- `first_id`: the id of the halo in the first rockstar file to be analyzed (`int`)
- `files`:  time-ordered list of the `out_*.list` outputs from ROCKSTAR (`list`, `numpy.ndarray`)
- `times_list`: list that maps indices to times in a = 1/(1+z)
- `file_start` (optional): the index of the file in which the `first_id` halo is located. (`int`, `default=0`)
- `verbose` (optional): set the verbosity of the output (`bool`, `default=False`)

#### output: 
fully initialized and populated `Halo` object with no particle functionality

### `Halo(first_id, halo_files, times_list, particle_files, file_start=0, verbose=False)`

Initializes a Halo object and populates the instance with information from both the ROCKSTAR halo outputs _and_ the ROCKSTAR particle outputs. 

#### arguments: 
- `first_id`: the id of the halo in the first rockstar file to be analyzed (`int`)
- `halo_files`:  time-ordered list of the `out_*.list` outputs from ROCKSTAR (`list`, `numpy.ndarray`)
- `times_list`: list that maps indices to times in a = 1/(1+z)
- `particle_files`:  time-ordered list of the `*.particle` file bases* from ROCKSTAR (`list`, `numpy.ndarray`)
- `file_start` (optional): the index of the file in which the `first_id` halo is located. (`int`, `default=0`)
- `verbose` (optional): set the verbosity of the output (`bool`, `default=False`)

> ***NOTE ON THE .PARTICLE FILE BASES:**  in order to harvest the particle information properly, only input the base of the particle file names, not all of the files. e.g. if the particle files look like `path/to/halos_snapshot_0.hdf5.0.particles`, just input `path/to/halos_snapshot_0.hdf5`, and the code will add the `[num].particles` automatically.

#### output: 
fully initialized and populated `Halo` object with particle functionality


## Public Functions

### `save(name="halo.npy", particle_dir=None)`

saves the halo and member particles in a directory for later use

#### arguments: 
- `name` (optional): the name of the output file (`str`, `default='halo.py'`)
- `particle_dir` (optional): the name of the directory all of the halo and particle information is stored in (`str`, `default=`halo/`)

#### output:
no return value, but will save the halo object in the given directory. If the halo has no particle information stored, the halo will just be stored under the `name` parameter. If there is particle informatin in the halo, the halo itself will be stored under the name `particle_dir+name`, while each member particle will be stored under the name `particle_dir+"p_[particle_num].npy", where `[particle_num]` is the number of the particle. e.g. the first particle will have the name `'p_00001.npy'`.

### `load_halo(name, particle_directory=None)`

loads a previously saved halo

#### input:
- `name` (`str`): the path of the halo to load. If the `particle_directory` argument is not `None`, the halo file should be under `particle_directory + name`, otherwise it should be under `name`
- `particle_directory` (`str`, optional): the path of the particle directory. If this is left as `None`, particles will *not* be loaded into the halo.

#### output: 
returns an initialized `Halo` object. If the `particle_directory` is `None`, the halo will not have particles attached. If it is not `None`, the particles in the given directory will be loaded.

### `get_distances_from(x0=None, y0=None, z0=None)`

gets the COM distances from a specific point throughout the evolution of the halo

#### arguments:
- `x0`: x position of the point to measure from
- `y0`: y position of the point to measure from
- `z0`: z position of the point to measure from

#### output:
returns a `list` of distances from the position, with index 0 being the first snapshot the halo exists of and index -1 being the last snapshot the halo exists (no leading or trailing -1)

### `get_distances_from(other=None)`

gets the COM distances between two halos

#### arguments:
- `other` (`Halo`): the other halo to measure separations from

#### output:
returns a `list` of distances from the position, with index 0 being the first snapshot where both halos exist of and index -1 being the last snapshot where both halos exist (no leading or trailing -1)

### `get_mb_particle(timestep)`
finds the most bound particle for a halo at a certain timestep

#### arguments:
- `timestep` (`int`): integer index of the times list that you want analyzed. 

#### output: 
returns a `Particle` object which is the most bound particle in the Halo at that timestep. 

# Particle Population Functions
there are two ways to populate particles. The first method is best if you're not saving halos to the disk or are only analyzing one halo. The second is better for large-scale analyses, e.g. if you're doing statistics on a bunch of halos that may share particles.  

(1) Populate Halos directly from a ROCKSTAR *.particle file
(2) Populate Halos from an external list of saved Particle (.npy) files

[I wrote a page on use cases for both](coming soon), but the functions associated with (1) are `populate_particle_list` and `populate_full_particles`, while the functions associated with (2) are `load_particle` used in tandem with `harvest_particles` from the `Harvest` library. 

### `populate_particle_list(particle_file, timestep=None)`

populates `particle_list` from a particle file. 

#### arguments:
- `particle_file` (`str`): the path to the particle file
- `timestep` (`int`, optional): integer index of the `times_list` that you want loaded into the particle list. If left as None, function will find the timestep based on rockstar output (takes extra time).

#### output:
no return value, populates the `particle_list` in the appropriate time step

### `populate_full_particles(particles_list, find_all_files=True)`

populates `particle_list` for all time steps.

#### arguments:
- `particles_list` (`list` of `str`): time-ordered list of the `*.particle` file bases* from ROCKSTAR
- `find_all_files` (`bool`, optional): if True, will find the particle files using the rockstar output defaults. `particles_list` must follow the note below

> ***NOTE ON THE .PARTICLE FILE BASES:**  in order to harvest the particle information properly, only input the base of the particle file names, not all of the files. e.g. if the particle files look like `path/to/halos_snapshot_0.hdf5.0.particles`, just input `path/to/halos_snapshot_0.hdf5`, and the code will add the `[num].particles` automatically.

#### output:
no return value, populates the `particle_list` in all of the time steps

### `load_particle(pid, pdir)`

loads a particle from an externally saved Particle file with the given pID. 

#### arguments:
- `pid` (`int`): id of the particle to load into the halo. Must exist in the pdir
-`pdir` (`str`): path to the directory where the particles are stored

#### output:
no return value, alters the halo object's self.particle_list to include the `Particle` object. 


## Operations on Particles Once they've been loaded

### `rank_particle_boundedness(timestep)`

ranks particles based on their energy (KE+PE)

#### arguments:
- `timestep` (`int`): the index of the time step you want to calculate the ranking for

#### output
there is no return value for this function. The rankings are stored in each particle. For example:

```
# rank particles for the zeroth time step
h.rank_particle_boundedness(0)

rank = h.particle_list[4].bound_rank[0] # gets the 4th particle's bound rank at  time step 0
print(rank)
```
this should print the boundedness ranking of the 4th particle in the particle list


### `__str__()`
converts the object into a string (e.g. used if you `print(h)` for a halo `h`)

#### arguments:
none

#### outputs: 
returns a string what contains the haloID and the number of timesteps

### `__eq__()`
tests the equality of two halos

#### arguments: 
none

#### outputs:
true or false depending on if the haloIDs are the same and initialized