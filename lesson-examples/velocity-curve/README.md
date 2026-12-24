# Velocity Curve analysis code

Code companion to the lesson
[*Determining a Velocity Curve of the Milky Way Galaxy*](https://rail.wvu.edu/dspira/milky-way-velocity-curve/).

| File | What it does |
|---|---|
| `galactic_plane_sine_fit.ipynb` | Fits a sine curve to HI Doppler velocity vs. galactic longitude (Part 1, Quadrants II and III) |
| `quadrants_ii_iii_velocity_vs_longitude.csv` | Sample dataset; replace with your class's measurements |

## Using it with your own data

Open `quadrants_ii_iii_velocity_vs_longitude.csv` and replace its rows with your measurements. Each pointing needs galactic longitude in degrees and velocity in km/s. A velocity is positive when the hydrogen moves away from us, as in the worksheets. Rerun the notebook from the top. No code changes needed.

The [course](https://rail.wvu.edu/dspira/course/#inspect-a-recording) has questions about the sample file. When you change the sample here, check the answers there.

## Running it

```bash
pip install numpy scipy matplotlib jupyterlab
jupyter lab galactic_plane_sine_fit.ipynb
```

Verified against numpy 2.x / scipy 1.17 / matplotlib 3.10.

## Credits

Pranav Sanghavi wrote the original notebook and supplied the measurements in 2022.
