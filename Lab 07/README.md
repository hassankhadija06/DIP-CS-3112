
# Lab 07 - Frequency Domain Filtering

This notebook explores frequency-domain filters using the 2-D Fourier transform. It applies filters to sample images and evaluates their effects in the spatial and frequency domains.

## Topics

- Centered frequency-distance grids and FFT-based filtering
- Trapezoidal, exponential, and raised-cosine low-pass filters
- Exponential low-pass order comparisons
- Complementary high-pass filters and conservation checks
- The convolution theorem and box filtering
- High-boost filtering for image sharpening
- Butterworth notch-reject filtering for periodic-noise removal
- Notch-pass filtering to recover the removed noise pattern
- Filter response visualizations and PSNR comparisons

## Files

| File | Purpose |
|---|---|
| `2024-SE-09-LAB07.ipynb` | Main lab notebook |

The notebook uses sample images provided by `scikit-image`; no separate image files are required.

## Requirements

- Python 3
- NumPy
- Matplotlib
- scikit-image
- SciPy
- Jupyter Notebook

## Run

From the repository root, install the dependencies and open the notebook:

```bash
python -m pip install numpy matplotlib scikit-image scipy jupyter
jupyter notebook "Lab 07/2024-SE-09-LAB07.ipynb"
```

Run all cells from top to bottom to reproduce the filter outputs, comparison figures, and verification checks.
