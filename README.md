
<!-- README.md is generated from README.Rmd. Please edit that file -->

# reefcloudreporting

<!-- badges: start -->
<!-- badges: end -->

A collection of functions to call upon the ReefCloud API to access the
ReefCloud Public Dashboard data for accessing publicly available data
and generating figures for quick and easy usage in reporting.

# ReefCloud Public Summary Dashboard

<figure style="text-align: center">
<img src="vignettes/figures/ReefCloud_Public_Dashboard.png" width="90%">
<figcaption>
Figure 1. Public Dashboard Overview when entering reefcloud.ai/dashboard
</figcaption>
</figure>

The ReefCloud Public Summary Dashboard (Figure 1) provides a quick
overview of the publicly available, summarised data from all the
ReefCloud projects that have elected to have their summary data set to
public. These datasets have undergone an initial check by the ReefCloud
team to ensure that the data have their meta-data intact and that there
is an appropriate level of quality control.

Data have been summarised at different tiers, with Tier 2s generally
corresponding to country-level, Tier 4s at a administrative
boundary-level within a country and Tier 6s at a site-level. Tier names,
numbers and levels are important sets of information for accessing the
API data and for use with the functions.

Various other meta-data are also available on the Public Summary
Dashboard, including and not limited to Site names, Number of sites,
Number of photos, Years surveyed, Latitudes, Longitudes, Project
contributors, Local region names. Summarised modelled data are also
available, including Hard coral cover, Macroalgae cover, Thermal stress
pressure (at regional level), Tropical cyclone pressure (at regional
level) and Benthic composition (at site level) as both trends across
time and categorised into bins at each year.

## Navigating the package

The reefcloudreporting package has been designed to be used with
ReefCloud API data from the public dashboard and aims to make the
reporting pipeline through data collection and analysis more efficient.
These are structured into the following pages.

### Reference

The [Reference](reference/index.html) page provides a short description
of all available functions within the package, with links to the
documentation behind each of these functions.

### Getting started

The [Getting started](reefcloudreporting.html) page provides a quick
start guide to using the package, installation and a description of the
tutorials.

### Tutorials

The Tutorials list a series of vignettes to guide users in using the
functions. See the [Getting started](reefcloudreporting.html) page for a
brief description of each tutorial.
