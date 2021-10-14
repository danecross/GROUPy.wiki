This page goes through the example found in `path/to/GROUPy/examples/basic/plotting_no_particles.py`. This will give a basic tutorial on how to extract the Halo data and create some basic graphs.

Note that I use the data from `path/to/GROUPy/tests/test_data/`, but it is rather uninteresting because the data generated in that file does not have changing radii or mass. For coolest results, use on actual simulation data. 

If you do choose to use the generated data, you must first actually generate the data. To do this: 

```
cd path/to/GROUPy/tests/test_data/
python generate_data.py
```

Now you're all set to run the example on the test data:
```
cd path/to/GROUPy/examples/basic/
python plotting_no_particles.py
```

### Getting the data ready for extraction

First, get the halo data files ready to be input. For the actual ROCKSTAR data, you should only use the `out_*.list` file, as this file has the data on what the ID of the halo is in the next timestep. To reiterate: _do not use the `.ascii` file_.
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
h = Halo(0, halo_data, times)
```

## Plot some data!
again, these plots will be rather boring with the data from the test directory, as the mass and radii don't change as a function of time. For more fun, add data from actual simulations.

Let's first plot the halo's mass as a function of time:
```
plt.plot(h.times_list, h.mass)
plt.show()
```
and that's it!

Plotting the radius as a function of time is very similar:

```
plt.plot(h.times_list, h.radius)
plt.show()
```

If you want to save your halo to the disc so you can reload it later, take a look at the `exmamples/io` scripts!





