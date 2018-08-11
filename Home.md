# General Information

This is a package created to plot connections in networks.

In many applications it can be useful to visualize connections between nodes. 
Such nodes might represent work shops, airports, cities, ...

The package relies on the packages Cairo, DataFrames and Colors to produce these plots.

The following is an **example** of plots that can be generated.

<a href="https://drive.google.com/uc?export=view&id=1hFh6ReYaRsYRdIXYgZbd2ySKv6K-mcHT"><img src="https://drive.google.com/uc?export=view&id=1hFh6ReYaRsYRdIXYgZbd2ySKv6K-mcHT" style="display: block;
    margin-left: auto; margin-right: auto; width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

# Usage

Currently only one function is exposed to the user, which is called _wireplot()_.

`function wireplot(connections::Array{Int64,2}, res_x = 4096, res_y = 4096, plot_to_surface_ratio = 0.9, plot_name = "wireplot.svg")`
`...`
`end`

The array connections must be an array with 2 columns, consisting of node ids. The node ids in the first and second column of a row are interpreted to pose a respective start and end of an arc. The direction is currently not considered.

In order to not run into issues, the node's ids must be greater or equal to 1.

# Current Development

Currently the option to adjust the plot's layout is added.
The layout will be defined as follows.
Further configurations will be added.

<a href="https://drive.google.com/file/d/1iAL_FvzhBS_goYp0s49ZGROHPNSnFf1Y/view?usp=sharing"><img src="https://drive.google.com/file/d/1iAL_FvzhBS_goYp0s49ZGROHPNSnFf1Y/view?usp=sharing" style="display: block;
    margin-left: auto; margin-right: auto; width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

# Further Development

The following improvements are planned:

* Exposing more style parameters
* Control over node labels
* More color schemes
* Dynamic size adjustments
