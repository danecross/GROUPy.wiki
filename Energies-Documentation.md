This is a library for calculating the energies of a given particle. This is largely used in finding the most bound particle, but if you just want to calculate the energy of a particle, you can use these functions.

## `PEg(p, particle_field, timestep)`

finds the gravitational potential energy of a particle in a field of particles. If the particle is included in the particle field, it is effectively removed from the calculation to avoid diverging results.

**arguments**
- `p` (`Particle`): the particle that you want to calculate the potential energy for
- `particle_field` (`list` of `Particle`): the field of particles which create the gravitational potential
- `timestep` (`int`): the time step at which you want to evaluate the potential energy
>> **note: each particle must have their mass assigned to them before running this function**

**output**

`float` gravitational potential energy of the particle in units of Msun * (Mpc/s)^2

## `KE(p, timestep, halo_v=(0,0,0))`

Finds the kinetic energy of a particle in a halo. If the halo is moving, the components of the velocities are subtracted.

**arguments**
- `p` (`Particle`): the particle for which you want to calculate the kinetic energy
- `timestep` (`int`): the time step for which you want to calculate the kinetic energy
- `halo_v` (`3-tuple`): the 3-velocity of the halo the particle is embedded in

**output**

`float` kinetic energy of the particle in units of Msun * (Mpc/s)^2



