# TMSmesh 2.0 (Pre-Built Binary Distribution)

**TMSmesh 2.0** is an efficient and robust triangular surface mesh generator for **Gaussian molecular surfaces**, implementing the adaptive partition and piecewise trilinear polynomial approximation algorithm of Liu, Chen, and Lu (*SIAM J. Sci. Comput.*, 2018). This repository distributes the pre-compiled executable along with an example molecule and usage documentation so users can generate closed, manifold `.off` surface meshes directly from `.pqr` files for **boundary element method (BEM)** and **finite element method (FEM)** simulations.

## Overview

Given a molecule with $N$ atoms located at centers $\vec{x}_i \in \mathbb{R}^3$ with radii $r_i$ (typically van der Waals radii), the Gaussian molecular surface is defined as the level set:

$$
\{\vec{x} \in \mathbb{R}^3 : \varphi(\vec{x}) = c\}, \qquad \varphi(\vec{x}) = \sum_{i=1}^{N} \exp\!\left(-D\left(\Vert{}\vec{x} - \vec{x}_i\Vert{}^2 - r_i^2\right)\right)
$$

where $D$ is the Gaussian kernel decay rate and $c$ is the isovalue controlling the enclosed molecular volume.

TMSmesh 2.0 constructs the surface mesh in three stages:

1. **Adaptive Partition & Trilinear Approximation**: Adaptively subdivides a 3D bounding grid into cubes so that the Gaussian surface inside each leaf cube is approximated by a piecewise trilinear polynomial surface within a user-specified precision.
2. **Manifold Decomposition via Fold Curves**: Analytically traces fold curves on each trilinear patch to partition it into single-valued pieces, guaranteeing manifold topology without non-manifold edges or self-intersections.
3. **Polygon Triangulation**: Triangulates each single-valued piece into a conforming triangular surface mesh and writes a single `.off` output file (with no intermediate or temporary files created).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `bin/TMSmesh2` | Pre-compiled Linux (x86_64) executable built with Intel Fortran (`ifort`) |
| `examples/adp.pqr` | Sample input molecule (adenosine diphosphate, 39 atoms) |
| `docs/REFERENCE.md` | Paper citation, BibTeX entry, and official project links |
| `README.md` | Documentation and usage guide |

## Quick Start

### 1. Grant Execute Permission

After cloning the repository or downloading a release archive, ensure the binary is executable:

```bash
chmod +x bin/TMSmesh2
```

### 2. Run on the Sample Molecule (`examples/adp.pqr`)

Run from the `examples/` directory so the input path stays short and the output `.off` file is written alongside the input:

```bash
cd examples
../bin/TMSmesh2 -i adp.pqr -d 0.5 -c 1.0 -e 0.9
```

Upon completion, the program prints the parameter summary, atom count, vertex count, triangle count, output filename, and total CPU time, and writes **only** the surface mesh file:

```text
adp.pqr-d0.5-c1.0-e0.9.off
```

## Command-Line Options

```bash
./bin/TMSmesh2 -i <pqrfile> [-d <d_value>] [-c <c_value>] [-e <e_value>]
```

| Option | Required | Default | Typical Range | Description |
| :--- | :---: | :---: | :---: | :--- |
| `-i <pqrfile>` | Yes | — | — | Path to the input molecular structure file in `.pqr` format |
| `-d <d_value>` | No | `0.5` | `[0.1, 1.0]` | Decay rate $D$ in the Gaussian kernel; smaller values yield a smoother, more inflated surface |
| `-c <c_value>` | No | `1.0` | `[0.8, 1.5]` | Isovalue $c$ of the Gaussian surface; controls the enclosed molecular volume |
| `-e <e_value>` | No | `0.9` | `[0.9, 1.0)` | Approximation precision between the piecewise trilinear surface and the Gaussian surface; values closer to `1.0` produce finer, higher-fidelity meshes |
| `-h` | No | — | — | Print usage information and exit |

## Input & Output Format Notes

### Input Format (`.pqr`)

- TMSmesh 2.0 reads lines starting with `ATOM` or `HETATM`.
- Coordinates $(x, y, z)$, charge $q$, and atomic radius $r$ are parsed using the fixed-column Fortran format `FORMAT(30X, 3F8.3, F8.4, F7.4)`. When generating `.pqr` files with tools such as **PDB2PQR**, keep standard fixed-width column alignment (see `examples/adp.pqr`).
- Keep input paths short (under ~25 characters) because the internal filename buffer is 50 characters and appends `-d<d>-c<c>-e<e>.off`. Running from the directory containing your `.pqr` file avoids path truncation.

### Output Format (`.off`)

- Only a single file named `<pqrfile>-d<d_value>-c<c_value>-e<e_value>.off` is written (no temporary `.txt` or `fort.*` files are generated).
- Standard **OFF (Object File Format)** layout:
  - Line 1: `OFF`
  - Line 2: `<num_vertices> <num_triangles> 0`
  - Next `<num_vertices>` lines: `x y z` vertex coordinates
  - Next `<num_triangles>` lines: `3 v1 v2 v3` (0-indexed triangle vertex indices)
- The `.off` mesh can be visualized in **MeshLab**, **ParaView**, **VMD**, or **Blender**, and used directly in downstream BEM/FEM solvers.

## Citation

If you use TMSmesh 2.0 in your research, please cite:

```bibtex
@article{liu2018tmsmesh2,
  title     = {Efficient and Qualified Mesh Generation for Gaussian Molecular Surface Using Adaptive Partition and Piecewise Polynomial Approximation},
  author    = {Liu, Tiantian and Chen, Minxin and Lu, Benzhuo},
  journal   = {SIAM Journal on Scientific Computing},
  volume    = {40},
  number    = {2},
  pages     = {B507--B527},
  year      = {2018},
  publisher = {SIAM},
  doi       = {10.1137/16M1099704}
}
```

Additional references and official project links are listed in `docs/REFERENCE.md`.

## Attribution

TMSmesh 2.0 was developed by Benzhuo Lu's group (LSEC, Academy of Mathematics and Systems Science, Chinese Academy of Sciences). 
