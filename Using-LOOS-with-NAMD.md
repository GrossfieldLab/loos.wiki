# Preparation

We will assume for the purposes of this tutorial that you are working with a protein in water. 

## Key names we will use in this tutorial
* system.psf : the PSF file for your system
* traj1.dcd, traj2.dcd, ... : the individual trajectory files
* merged.dcd : the merged trajectory file
* downsampled.dcd : the downsampled trajectory file
* PROT : the segment ID for the protein
* BULK : the segment ID for the water

## Merging trajectories and preparing for analysis

As a rule, we don't run simulations in a single piece.  Rather, we run the simulation in chunks, which can then be merged together into a single contiguous trajectory.  The canonical tool for doing this in NAMD is **catdcd**. It works fine, but if you have a large number of chunks (for instance if you've been running for months), doing a merge to add the prior night's run can be very slow.  