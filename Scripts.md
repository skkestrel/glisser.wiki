## Plotting scripts

GLISSER comes with python3 scripts for plotting data.

## analyze.py

This script generates a ton of plots of particle distributions. I actually do not recommend using this script because it is somewhat complex, so it will probably be better to write your own script to plot distributions.

Here are helpful functions:

    import util2
    initial, initial_int = util2.read_state(sys.argv[1])

This function reads a GLISSER state and provides the particle data in numpy array form.

`initial` contains floating point data in a `N x 7` array, where N is the number of particles. The column data is:
`a, e, i, O, o, f, deathtime`. If one needs cartesian coordinates instead, pass `to_elements=False` to `read_state`.
`initial_int` contains integer data in a `N x 2` array.
The column data is:
`id, flags`.

## plot_history.py

This is a very useful script that contains code to read a binary GLISSER particle history file and plot time series data. It is also easy to add your own plotting functions.

Usage:
`python3 script/plot_history.py example/threebody-planets-out/tracks/ -w0,1,2 --plot-aet`

This plots `a` and `e` for particle ids 0, 1, and 2 over the length of the integration. Note that if `-w` is not specified, no graphs will appear (because no particles are selected to be plotted).


To add your own plotting functions, you should simply follow the existing format of the script, and add your new plotting option to the help string at the beginning (the script will not recognize the flag if you do not add it to the help string at the beginning).

For example, here is a simple example:

The `do_for` function calls the passed callback on every specified particle from command line parameters. The `data` array is a `N x 6` array for a single particle, where N is the number of timestamps that the history file contains. The 6 elements are the typical orbital elements in radians, using true anomaly. stimes is an array of the time stamps that are associated with the `data` array.
    
    if args["--plot-aet"]:
        fig, axes = plt.subplots(2, 1, sharex=True)
        
        def plot_aei(data, c, ind, is_planet):
             axes[0].plot(stimes, data[0], c=c)
             axes[1].plot(stimes, data[1], c=c)
             if is_planet:
                 axes[0].plot([], [], c=c, label=get_planet_name(ind))
                 print(data[0].mean())
             else:
             axes[0].plot([], [], c=c, label="Particle {0}".format(ind))

    do_for(plot_aei)
    axes[0].set_ylabel("a")
    axes[1].set_ylabel("e")
    axes[1].set_xlabel(timelabel)
    axes[0].legend()

