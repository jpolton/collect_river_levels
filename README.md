# collect_river_data

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=dee-mersey-water-levels)

### [Click here for graph](https://jpolton.github.io/collect_river_levels/index.html)

The idea is to download River Dee data from the near realtime API (EA and NRW) to accumulate yearly files of data. Not all stations allow access to historical data, so the aim here is to accumate some.

At present the idea is to launch a weekly script to obtain a week of data up to yesterday. This is stored in a sqlite database and converted to a JSON file.

Next steps are to:
* manage these files so they don't get combersome
* to create yearly netCDF files
* Create a method to check on the data.

## python environment
conda activate weir_waterlevel_web_env
