# CT Image Reconstruction Tutorial

A hands-on tutorial demonstrating how CT (Computed Tomography) images are reconstructed from sinogram data using the Radon and inverse Radon transforms.

## Overview


### What You'll Learn

- How X-ray projections form sinograms
- Mathematical foundations: Radon transform and inverse Radon transform
- Filtered Back-Projection (FBP) reconstruction algorithm
- Impact of projection angle count on image quality
- How 2D slices combine to form 3D CT volumes

## Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Setup

1. Clone or download this repository

2. Install required packages:
```bash
conda create -n ct_reconstruction python=3.10
conda activate ct_reconstruction
pip install -r requirements.txt
```

Alternatively, install packages individually:
```bash
pip install numpy matplotlib scikit-image jupyter
```

## Running the Tutorial

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `ct_reconstruction_tutorial.ipynb` in your browser

3. Run cells sequentially (Shift + Enter) or use "Run All" from the Cell menu

## Tutorial Structure

1. **Introduction** - Understanding CT image formation
2. **Mathematical Background** - Radon transform fundamentals
3. **Setup** - Import necessary libraries
4. **Phantom Creation** - Create test images (Shepp-Logan phantom)
5. **Forward Process** - Image → Sinogram (Radon transform)
6. **Reconstruction** - Sinogram → CT Image (inverse Radon transform)
7. **Quality Analysis** - Effect of projection angle count
8. **3D Volumes** - Stacking multiple slices
9. **Summary** - Key takeaways and further reading

## Key Concepts

### The CT Reconstruction Pipeline

```
X-ray Projections → Sinogram → Inverse Radon Transform → 2D CT Slice
                                                              ↓
                                        Stack Multiple Slices → 3D CT Volume
```

### Algorithms Used

- **Forward Transform**: Radon transform (simulates CT scanning)
- **Inverse Transform**: Filtered Back-Projection (FBP) for image reconstruction

## Example Results

The tutorial includes interactive visualizations showing:
- Original phantom images
- Generated sinograms
- Reconstructed images with quality metrics
- Effect of using different numbers of projection angles
- 3D volume visualization from multiple viewpoints

## References

1. **Kak, A. C., & Slaney, M. (1988).** *Principles of Computerized Tomographic Imaging*. IEEE Press.  
   Free online: http://www.slaney.org/pct/

2. **Herman, G. T. (2009).** *Fundamentals of Computerized Tomography: Image Reconstruction from Projections*. Springer.

3. **Radon, J. (1917).** "Über die Bestimmung von Funktionen durch ihre Integralwerte längs gewisser Mannigfaltigkeiten". *Berichte über die Verhandlungen der Königlich-Sächsischen Gesellschaft der Wissenschaften zu Leipzig*, 69, 262-277.

4. **scikit-image documentation**: https://scikit-image.org/docs/stable/auto_examples/transform/plot_radon_transform.html

## Applications

- Medical imaging (diagnostic CT scans)
- Industrial non-destructive testing
- Security screening systems
- Geological and seismic surveys


## License

This tutorial is provided for educational purposes.

## Contributing

Feel free to suggest improvements or report issues.

---

**Note**: This is a simplified educational demonstration. Clinical CT systems involve additional considerations such as noise handling, beam hardening corrections, scatter corrections, and iterative reconstruction methods (I think, I don't know much deeper than this).

