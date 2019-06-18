# Sub-movements Detection From Motion
![minjerk](https://ars.els-cdn.com/content/image/1-s2.0-S2352914818302028-gr5.jpg)
_(https://doi.org/10.1016/j.imu.2019.01.005)_

## Data
### Input
We are given vectors of x, y and z axes sampled at ??? S/s.

Z-axis data can be approximated to a constant hence we will work in the (x,y) space.

### Pre-processing
1. Each csv is labeled by a block and repetition indices (i and j).
2. CSV(i,j) is loaded using a generator into a Trial(i,j) object which holds data in pandas DataFrames.
3. Preprocessor object contains filtering (Savitsky-Golay) and data cleaning (thresholding of squared tangential velocity magnitude) methods.
4. Trial(i,j) contains a preprocess method that uses the Preprocessor object.
