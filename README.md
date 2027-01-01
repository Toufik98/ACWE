# Active contours without edges (ACWE)

[Version française](README.fr.md)

A Python implementation of active contours without edges, after [Chan and Vese (2001)](https://doi.org/10.1109/83.902291).
The method separates an object from its background: a curve bends until each side has as uniform a shade as possible.

**The published script does not run as is.** See [Known issues](#known-issues).

Image processing project, Sorbonne Université, spring 2021. Pair work: program and slides.
The case study explains the method: [English](https://tferhat.com/me/en/projects/contours-actifs) · [French](https://tferhat.com/me/fr/projets/contours-actifs).

## What the code does

Everything is in `Active_Contour_Without_Edges.py`.

1. `initialize` draws the starting circle as a level set function, `phi`: positive inside, negative outside.
2. `acwe` computes the average shade on each side of the curve, then updates `phi` from the gap between each pixel and the two averages.
3. `curvature_central` computes the curvature, used to keep the curve smooth.

The slides show results on lab images. Those images are not in the repository.

## Running it

The script imports NumPy, Matplotlib, OpenCV, Pillow and SciPy. The last two are never used. No versions were recorded.

```bash
python Active_Contour_Without_Edges.py --image image.png --x_center 100 --y_center 100 --radius 50
```

This is the intended command. Today it stops with the first error below.

## Known issues

Tried on 1 January 2027 with Python 3.12, fixing one error at a time in a separate copy. The code here is unchanged.

Three errors stop the script, in this order:

| Line | Problem |
|---|---|
| 50 | A misplaced block of text causes an `IndentationError`. |
| 173 | `img.size` is a single number with OpenCV. The height and width are in `img.shape`. |
| 69 | `idx`, the list of pixels to update, is never defined, in any commit. |

Other errors affect the result:

- Lines 122 and 123: `fx`, `fy` and the input are the same array. The two gradients are mixed up, and `phi` is overwritten during the computation.
- Line 186: `mu=0` turns off the length penalty, so nothing keeps the curve smooth.
- Line 186: the values are fixed. The options `--time-step`, `--lambda1` and `--lambda2` have no effect.

There is no sample image, no expected result and no test.
