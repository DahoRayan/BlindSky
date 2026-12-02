# SDSS DR17 Preprocessed Dataset for Association Rule Mining

This dataset contains **496,974 astronomical objects** from the Sloan Digital Sky Survey (SDSS DR17). It was preprocessed so it can be used directly for association rule mining (Apriori / FP-Growth).

Every object is described by **5 categorical features**. Each feature tells you where the object falls compared to the rest of the dataset (for example, "among the reddest third").

---

## Files

| File                           | Content                                                                       | Use it for                                                        |
| ------------------------------ | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `sdss_mining_ready.csv`      | `objID` + the 5 categorical features                                        | Association rule mining (start here)                              |
| `sdss_preprocessed_full.csv` | Everything: raw magnitudes, colors, positions, and the 5 categorical features | Checking rules against the real values, or re-binning differently |
| `bin_edges.json`             | The numeric cut-off values used to create each category                       | Translating a category back to real numbers                       |

---

## Background in 30 seconds

SDSS photographs each object through 5 filters, called **bands**: `u` (ultraviolet), `g` (blue-green), `r` (red), `i` (near-infrared), `z` (infrared). The brightness in each band is a **magnitude**.

> **A smaller magnitude means a brighter object.** (An object with r = 18 is brighter than one with r = 22.)

A **color** is the difference between the magnitudes of two bands, for example `g - r`. Colors tell us the shape of an object's light:

- **Higher color value = redder object** (fainter in the shorter wavelength band)
- **Lower color value = bluer object**

---

## The 5 features

| Feature     | How it was made | What it describes                                                  | Categories                             |
| ----------- | --------------- | ------------------------------------------------------------------ | -------------------------------------- |
| `u_g_bin` | u - g           | Ultraviolet vs. blue-green. Good at picking out very blue objects. | `low`, `mid`, `high`             |
| `g_r_bin` | g - r           | Blue-green vs. red. The overall optical color.                     | `low`, `mid`, `high`             |
| `r_i_bin` | r - i           | Red vs. near-infrared.                                             | `low`, `mid`, `high`             |
| `i_z_bin` | i - z           | Near-infrared vs. infrared. The noisiest color (shallowest bands). | `low`, `mid`, `high`             |
| `r_bin`   | r magnitude     | How bright the object is in the red band.                          | `r_Q1`, `r_Q2`, `r_Q3`, `r_Q4` |

### The color features: `low` / `mid` / `high`

The three categories are **equal-frequency bins**: each holds about 33% of the objects.

| Feature     | `low` (bluer) | `mid`      | `high` (redder) |
| ----------- | --------------- | ------------ | ----------------- |
| `u_g_bin` | u - g < 0.26    | 0.26 to 1.24 | u - g > 1.24      |
| `g_r_bin` | g - r < 0.89    | 0.89 to 1.46 | g - r > 1.46      |
| `r_i_bin` | r - i < 0.44    | 0.44 to 0.89 | r - i > 0.89      |
| `i_z_bin` | i - z < 0.21    | 0.21 to 0.58 | i - z > 0.58      |

For every color feature: **`low` = bluer, `high` = redder**.

### The brightness feature: `r_Q1` to `r_Q4`

Four equal-frequency bins (about 25% each) of the r magnitude. Remember that a smaller magnitude means brighter.

| Category | r magnitude    | Meaning           |
| -------- | -------------- | ----------------- |
| `r_Q1` | r < 21.23      | Brightest quarter |
| `r_Q2` | 21.23 to 22.07 |                   |
| `r_Q3` | 22.07 to 22.79 |                   |
| `r_Q4` | r > 22.79      | Faintest quarter  |

---

## Examples

Each row of the mining file becomes one "transaction" made of 5 items.

**Example 1** (`objID` 1237645877936062584)

| u      | g      | r      | i      | z      |
| ------ | ------ | ------ | ------ | ------ |
| 21.287 | 19.886 | 18.873 | 18.346 | 18.056 |

- u - g = 1.40 → `u_g_bin = high`
- g - r = 1.01 → `g_r_bin = mid`
- r - i = 0.53 → `r_i_bin = mid`
- i - z = 0.29 → `i_z_bin = mid`
- r = 18.87 → `r_bin = r_Q1`

Transaction: `{u_g=high, g_r=mid, r_i=mid, i_z=mid, r=r_Q1}`

Reading: reddish in the UV-to-blue color and among the brightest objects in this dataset.

**Example 2** (`objID` 1237645877936062624)

| u      | g      | r      | i      | z      |
| ------ | ------ | ------ | ------ | ------ |
| 21.510 | 20.315 | 19.487 | 19.156 | 18.762 |

- u - g = 1.20 → `mid`
- g - r = 0.83 → `low`
- r - i = 0.33 → `low`
- i - z = 0.39 → `mid`
- r = 19.49 → `r_Q1`

Transaction: `{u_g=mid, g_r=low, r_i=low, i_z=mid, r=r_Q1}`

**Example 3** (`objID` 1237645877936062706)

| u      | g      | r      | i      | z      |
| ------ | ------ | ------ | ------ | ------ |
| 22.588 | 22.705 | 21.481 | 21.371 | 20.977 |

- u - g = -0.12 → `low`
- g - r = 1.22 → `mid`
- r - i = 0.11 → `low`
- i - z = 0.39 → `mid`
- r = 21.48 → `r_Q2`

Transaction: `{u_g=low, g_r=mid, r_i=low, i_z=mid, r=r_Q2}`

### How to read a rule

A rule such as

```
{g_r = high, r_i = high} → {i_z = high}
```

means: *among objects that are in the reddest third in both g - r and r - i, a larger share than usual are also in the reddest third in i - z.* It describes a pattern in this dataset, not a type of astronomical object.

---

## Preprocessing summary

1. Started from 500,000 objects (SDSS DR17).
2. Removed rows with missing values, duplicate `objID`, and impossible coordinates.
3. Removed rows where any of u, g, r, i, z was <= 12 or >= 30. This is below the SDSS saturation limit or in the range of failed measurements. It removed 0.61% of the rows (3,026), leaving **496,974**.
4. Computed the four colors: u - g, g - r, r - i, i - z. No clipping was applied to the saved values.
5. Binned each color into 3 equal-frequency categories and `r` into 4.
