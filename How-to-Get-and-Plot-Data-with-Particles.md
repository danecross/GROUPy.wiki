This page goes through the example found in `path/to/GROUPy/examples/basic/plotting_with_particles.py`. This will give a basic tutorial on how to extract the halo data along with the particle data.

Note that I use the data from `path/to/GROUPy/tests/test_data/`, but it is rather uninteresting because the data generated in that file does not have changing radii or mass. For coolest results, use on actual simulation data. 

If you do choose to use the generated data, you must first actually generate the data. To do this: 

```
cd path/to/GROUPy/tests/test_data/
python generate_data.py
```

Now you're all set to run the example on the test data:
```
cd path/to/GROUPy/examples/basic/
python plotting_with_particles.py
```

### Getting the data ready for extraction

First, get the particle data files ready to input. Notice how I put the data path minus the *.particle suffix

```
pd_base = "../../tests/test_data/halos_snapshot_%i.hdf5"
particle_data = [pd_base%i for i in range(10)]
```

Next, get the halo data files ready to be input. For the actual ROCKSTAR data, you should only use the `out_*.list` file, as this file has the data on what the ID of the halo is in the next timestep. To reiterate: _do not use the `.ascii` file_.
```
rs_base = "../../tests/test_data/out_%i.list"
halo_data = [rs_base%i for i in range(10)]
```

Next, get the time information ready to input into the halo. These times need to match up with the `a` values in each snapshot. 
```
time_file = "../../tests/test_data/output_snapshot_times.txt"
tf = open(time_file, 'r')
times = [float(l) for l in tf]
```

## Creating the `Halo` object  

To initialize a halo object, call its constructor:
```
h = Halo(0, halo_data, times, particle_data)
```
note that there is a fourth argument that includes the particle data file lists.


## Plot some data!
again, these plots will be rather boring with the data from the test directory, as the mass and radii don't change as a function of time. For more fun, add data from actual simulations.

### particle energy as a function of time

First, obtain a particle. In the example, I chose the most bound particle at snapshot 3, as follows: 

```
p = h.get_mb_particle(3)
```
You can also get any particle from the halo's particle list: 
```
p = h.particle_list[12]
```

Then, you need to calculate the energy of the particle at each timestep, as follows:
```
[p.get_energy(i, h.particle_list) for i in range(len(times))]
```
Note that this is shorthand for a for loop that looks like:
```
for i in range(len(times)):
    p.get_energy(i, h.particle_list)
```
Also note that if you skip this step, and you plot the energies, nothing will show up because **the energies are by default negative infinity.**

Now, we can plot the energy as a function of time!
```
plt.plot(times, p.energy)
plt.show()
```

### particle boundedness as a function of time

In order to calculate the boundedness rankings for all timesteps, you must do the following:
```
[h.rank_particle_boundedness(i) for i in range(len(times))]
```
which is shorthand for the following for loop:
```
for i in range(len(times)):
    h.rank_particle_boundedness(i)
```

Once you have run the boundedness, you can graph the boundedness as a function of time:

```
plt.plot(times, p.bound_rank)
plt.show()
```











