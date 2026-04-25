# Design and modeling of a 2D DNA origami hexagram using ENSnano 

**M2 GENIOMHE - Univ Evry Paris-Saclay (2024-2025)**

- Minh Ngoc VU
- Silvia TROTTET

Our detailed report: [REPORT.pdf](REPORT_MinhNgocVU_SilviaTROTTET.pdf)


## Introduction
DNA origami is a method for creating nanostructures by folding a long, single-stranded DNA molecule (the “scaffold”) into a desired shape. This folding is guided and stabilized by hundreds of short, synthetic oligonucleotide strands called “staples”. The ability to precisely arrange matter at the
nanoscale using DNA origami has significant implications for various fields. The objective of this project is to design a two-dimensional DNA origami shape using ENSNano (v0.5.1.1), a specialized tool for DNA nanostructure design [1].

We decided on a snowflake pattern with a "filled" design. 

<img src="simulation.gif"/>

## Structural implementation 

### Helix placement strategy 

We decided to use 36 helices, with adjacent helices arranged in pairs of equal length, except for the two helices located at the top and bottom tips of the hexagram (Fig. 1). This arrangement enables efficient scaffold crossovers at the two extremities of each same-length helix pair, while allowing intermediate crossovers between helices of different lengths. As shown in Fig. 1, these intermediate crossovers are positioned near the center of the structure along an imaginary vertical line connecting the top and bottom tips, thereby forming a central backbone. The longest helix was 262bp in length, while the shortest measured 16bp at the top and bottom tips. Helix lengths were determined empirically to ensure that the hexagram remains approximately symmetrical when viewed from different angles.


###  Scaffold routing strategy 

We employed a “raster fill”/“serpent” progression for the scaffold strand (Fig. 2). The scaffold runs along a helix from the center to the edge, makes a U-turn at the outer extremity, runs back to the center, and then makes another U-turn in the middle to continue along the adjacent parallel helix. This alternating pattern of edge-turns and center-turns is repeated to build the structure. 

<img src="raster.png"/>

### Staple placement strategy 
We adopted a systematic approach to place the staples along the scaffold: 

1. Seams and edges: We first placed staples spanning the central axis and secured all peripheral U-turns to prevent fraying. 

2. Filling the body: We distributed staples along the longer segments every odd number of half-turns. 

3. “Brick wall” staggering: To avoid creating vertical lines of weakness, we attempted to stagger the crossover points so they did not align perfectly vertically from one layer to the next, similar to the pattern of bricks in a wall [2].

## Simulations and optimizations 

Simulations were performed using the Rigid Helices mode in ENSnano to test the immediate stability of the hexagram, and we based on the simulation results to optimize the staple placement to maximize the stability. As recommended by [1], we initialized simulations with a high friction value (f=log(friction)) then gradually decreased it as the simulations progressed. We applied a varying fric- tion schedule of f=0.4, f=0.2, f=0.1 (each for 20 seconds), and f=0.0 for the remainder of the simulation. In the first version of our hexagram, we placed 150 staples and limited their span between 2 and 3 helices. Simulations showed that the structure remained stable during the first 40 seconds with f=0.4 and f=0.2 (Fig. 3, version 1). However, at f=0.1, increased motion of the longest helices was observed, and after reducing friction to f=0.0, the structure began to break down at t=90s. Therefore, in the second version, we optimized by placing more staples spanning across more than 3 helices. Our improved structure exhibited substantially greater stability, remaining static for over 5 minutes under the same friction schedule (Fig. 3, version 2).

<img src="simulation_compare.png"/>

## References 

[1] N. Levy & N. Schabanel, “ENSnano: a 3D modeling software for DNA nanostructures,” DNA 2021, Proceedings of the 27th International Conference on DNA Computing and Molecular Programming. 

[2] P. W. K. Rothemund, “Folding DNA to create nanoscale shapes and patterns,” Nature, vol. 440, no. 7082, pp. 297–302, Mar. 2006
