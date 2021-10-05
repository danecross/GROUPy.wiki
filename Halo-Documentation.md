This is a class that saves the mass, radius, coordinate, and velocity evolution of the halo output from ROCKSTAR. 

- Source Code: `/path_tracking/Halo.py` 
- Examples: `/path_tracking/test.y`

## Constructors
### `Halo()`

initializes an empty Halo object. 

### `Halo(first_id, files, file_start=0, verbose=False)`

Initializes a Halo object and populates the instance with information from ROCKSTAR outputs

#### arguments: 
- `first_id`: the id of the halo in the first rockstar file to be analyzed (`int`)
- `files`:  time-ordered list of the `out_*.list` outputs from ROCKSTAR (`list`, `numpy.ndarray`)
- `file_start` (optional): the index of the file in which the `first_id` halo is located. (`int`, `default=0`)
- `verbose` (optional): set the verbosity of the output (`bool`, `default=False`)

#### output: 
fully initialized and populated `Halo` object

## Public Functions

### save(name="halo.py", full_save=True)

saves the halo in a file for later use

#### arguments: 
- `name` (optional): the name of the output file (`str`, `default='halo.py'`)
- `full_save` (optional): if `True`, will save all of the harvested data. If `False`, will only save the `id_list` (`bool`, `default=True`)

#### output:
no return value, but will save the halo object in a numpy array as specified by the arguments

### get_distances_from(x0, y0, z0)

gets the COM distances from a specific point throughout the evolution of the halo

#### arguments:
- `x0`: x position of the point to measure from
- `y0`: y position of the point to measure from
- `z0`: z position of the point to measure from

#### output:
returns a `list` of distances from the position, with index 0 being the first snapshot the halo exists of and index -1 being the last snapshot the halo exists (no leading or trailing -1)

### `get_distances_from(other)`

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