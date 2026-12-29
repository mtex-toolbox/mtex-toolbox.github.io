---
title: 'Texture evolution in rolled magnesium during uniaxial tension'
sidebar: documentation_sidebar
permalink: TaylorHex_py.html
folder: documentation
toc: false
search: exclude
lang: python
counterpart: TaylorHex.html
status: Checked
---
{% raw %}
<font size="2"><a href="python_scripts/TaylorHex.py" download>download as script</a> · <a href="https://github.com/mtex-toolbox/pymtex/blob/main/docs/pages/Plasticity/TaylorHex.py">edit page</a></font>

<!--introduction-->

This page compares two Taylor-model predictions for rolled magnesium pulled along its
rolling direction. The starting sheet has a basal fibre texture, but the two
temperatures use different slip resistances and reach different strains. The
calculation shows how those choices change both the texture and the activity assigned
to each deformation family. The motivating tension experiments reached approximately 30
percent strain at room temperature and 70 percent at 250 degrees Celsius.

```python
import matplotlib.pyplot as plt
import numpy as np
```

```python
from mtex import *
```

## Set the crystal and specimen frames

The sheet is orthotropic, so its specimen frame carries the orthorhombic group. A
rolling frame names the specimen axes rolling direction (RD), transverse direction
(TD), and normal direction (ND), and every pole figure below is drawn and annotated in
those axes. Here the tension axis is RD.

```python
ss = specimenFrame.rolling.withSymmetry('orthorhombic')
ss
```

```text
specimenFrame (rolling, TD←RD↑)
  symmetry: mmm
  elements: 8
```

Load the lattice parameters and hexagonal symmetry from the magnesium
crystal-information file. `properGroup` keeps the rotational part of the point group
used to generate oriented slip and twinning systems.

```python
cs = crystalFrame.load('Mg-Magnesium.cif')
cs
```

```text
crystalFrame (⊙c→a)
  mineral        : Mg
  symmetry       : 6/mmm
  elements       : 24
  a, b, c        : 3.209, 3.209, 5.21
  reference frame: X||a*, Y||b, Z||c
```

---

```python
cs = cs.properGroup()
```

## Build the initial basal fibre texture

In an ideal rolled magnesium sheet, the crystal c-axes are parallel to ND while
rotations about that axis are random. A fibre ODF represents that basal fibre texture
directly.

```python
odf = fibreODF(cs.cAxis, vector3d.Z, ss)
odf = FourierODF(odf)
```

Plot the basal pole, a prismatic pole, and a pyramidal pole. Pole figures are antipodal
here, so opposite directions are drawn as the same pole.

```python
h = Miller([[0, 0, 0, 1], [1, 0, -1, 0], [1, 0, -1, 1]], cs)
plotPF(odf, h, contourf=True, complete=True, upper=True)
mtexColorbar()
```

<center class="mtex-figure"><img class="inline" src="figures/python/TaylorHex-7.png"></center>

The basal poles form one maximum at ND. The prismatic poles form a ring because the
initial model contains every rotation about the c-axis with equal probability. RD is
also the tension direction in all three plots.

## Choose temperature-dependent families

The [Slip Systems](SlipSystems_py.html) page defines critical resolved shear stress (CRSS)
and explains why hexagonal materials have no universal slip set. CRSS depends on
material, temperature, and experiment, and published values vary widely. The
dimensionless values below are illustrative ratios normalized to basal slip, not a
universal magnesium parameter set. At room temperature, basal slip commonly dominates
magnesium deformation and extension twins can also have a low CRSS. For this basal
texture, tension perpendicular to the c-axis does not activate extension twinning. The
model therefore includes only compression twins and assigns them the largest CRSS.

```python
sScold = cat(slipSystem.basal(cs, 1),
             slipSystem.prismatic2A(cs, 66),
             slipSystem.pyramidalCA(cs, 80),
             slipSystem.twinC1(cs, 100))

# generate all symmetry-related systems and remember their family ids
sScold, slipId = sScold.symmetrise(return_index=True)
```

At higher temperature, the assumed CRSS of both non-basal slip families decreases. The
compression-twin CRSS remains high in this comparison.

```python
sSwarm = cat(slipSystem.basal(cs, 1),
             slipSystem.prismatic2A(cs, 15),
             slipSystem.pyramidalCA(cs, 10),
             slipSystem.twinC1(cs, 100))
sSwarm = sSwarm.symmetrise()
```

## Define the two strain states

Plastic incompressibility requires each infinitesimal strain tensor to have zero trace.
The room-temperature case assumes unequal contraction along TD and ND. The 250-degree
case assumes that this transverse anisotropy is negligible, so both directions contract
equally.

```python
epsCold = 0.3 * strainTensor(np.diag([1, -0.6, -0.4]), ss)
epsWarm = 0.7 * strainTensor(np.diag([1, -0.5, -0.5]), ss)
print(epsCold)
epsWarm
```

```text
strainTensor (TD←RD↑)
  rank: 2 (3 × 3)
  0.3      0      0
    0  -0.18      0
    0      0  -0.12
strainTensor (TD←RD↑)
  rank: 2 (3 × 3)
  0.7      0      0
    0  -0.35      0
    0      0  -0.35
```

## Solve the Taylor model for the starting texture

Draw a synthetic polycrystal from the initial ODF. `optimalSample` places the
orientations so that they reproduce the ODF as closely as possible, which needs far
fewer of them than a random draw. Both simulations start from this same polycrystal.

```python
ori = odf.optimalSample(5000)
ori
```

```text
orientation (Mg → TD←RD↑)
  size: 5000
  Bunge Euler angles in degree
  phi1    Phi  phi2
   300  0.187   295
  28.3   16.4  80.4
   176    171   164
   328   8.79   249
   116     15   335
     ⋮      ⋮     ⋮
  59.8    172   234
   207   22.7   317
   177    9.2   222
   327    173   308
   295    168   214
```

Express each strain in each crystal frame and solve the Taylor problem. The columns of
`bCold` and `bWarm` are slip or twin amounts for the symmetrized systems. The spin
tensors describe the corresponding lattice rotations.

```python
_, bCold, Wcold = calcTaylor(inv(ori) * epsCold, sScold)
_, bWarm, Wwarm = calcTaylor(inv(ori) * epsWarm, sSwarm)
```

Apply each crystallographic spin to the initial orientations. `ori.exp(-W)` turns every
orientation by its spin and keeps the crystal frame, MATLAB's `ori .* orientation(-W)`.

```python
oriCold = ori.exp(-Wcold)
oriWarm = ori.exp(-Wwarm)

meanRotation = np.array([np.mean(angle(ori, oriCold)), np.mean(angle(ori, oriWarm))]) / degree
meanRotation
```

```text
array([ 8.0945, 15.104 ])
```

The mean orientation changes are 8.3179 degrees at room temperature and 15.4162
degrees at 250 degrees Celsius. The larger warm value reflects both its larger imposed
strain and its different CRSS ratios.

## One-step approximation

This page evaluates the spin only at the starting orientations and applies the entire
30 or 70 percent strain in one update. It is therefore an illustrative one-step
approximation, especially at the larger strain.
[Texture Evolution](TextureEvolution_py.html) shows the more accurate incremental
calculation in which orientations are updated repeatedly.

## Compare the pole figures

Add the room-temperature and 250-degree results beneath the initial pole figures, then
arrange the three states as rows on common specimen axes.

```python
newMtexFigure(layout=[3, 3])
plotPF(odf, h, contourf=True, complete=True, upper=True, grid=True, grid_res=30 * degree)

nextAxis()
plotPF(oriCold, h, contourf=True, upper=True, complete=True, grid=True, grid_res=30 * degree, axisLabels=False, title=False)

nextAxis()
plotPF(oriWarm, h, contourf=True, upper=True, complete=True, grid=True, grid_res=30 * degree, axisLabels=False, title=False)
mtexColorbar()
```

<center class="mtex-figure"><img class="inline" src="figures/python/TaylorHex-14.png"></center>

Compare each column from top to bottom: initial, room temperature, then 250 degrees
Celsius. Both deformed rows depart from the ideal basal fibre, and they differ from one
another because their CRSS ratios, strain shapes, and total strains are different. The
plot cannot attribute a difference to temperature alone because all three inputs change
together.

## Summarize deformation-family activity

Sum the Taylor coefficients of symmetry-related systems using `slipId`. Dividing by the
number of sampled crystals gives the mean amount assigned to each family per crystal.

```python
slipIds = np.tile(slipId, len(ori))
statSsCold = np.bincount(slipIds, bCold.ravel()) / len(ori)
statSsWarm = np.bincount(slipIds, bWarm.ravel()) / len(ori)

familyActivity = {'RoomTemperature': statSsCold, '250DegreesC': statSsWarm}
print('                 Basal  Prismatic  Pyramidal  CompressionTwin')
for name, row in familyActivity.items():
  print(f'{name:>15}' + ''.join(f'{v:11.5g}' for v in row))
```

```text
                 Basal  Prismatic  Pyramidal  CompressionTwin
RoomTemperature   0.025384    0.38817    0.28061 1.2417e-10
    250DegreesC    0.05059    0.75462    0.81839 3.3842e-11
```

Use a logarithmic scale because the active family totals span several orders of
magnitude.

```python
plt.figure()
x = np.arange(2)
families = ['Basal slip', 'Prismatic slip', 'Pyramidal slip', 'Comp. twin']
for k in range(4):
  plt.bar(x + (k - 1.5) * 0.2, [statSsCold[k], statSsWarm[k]], 0.2, label=families[k])
plt.yscale('log')
plt.xticks(x, ['RT', '250 degrees C'])
plt.ylabel('Mean deformation amount per crystal')
plt.legend(loc='center left', bbox_to_anchor=(1, 0.5), frameon=False)
plt.tight_layout()
```

<center class="mtex-figure"><img class="inline" src="figures/python/TaylorHex-16.png"></center>

Prismatic and pyramidal slip carry almost all deformation in this example. The warm
CRSS ratios favour pyramidal slip over prismatic slip, whereas the order is reversed at
room temperature. Compression-twin activity is below $$3 \times 10^{-10}$$ per crystal,
nine to ten orders of magnitude under prismatic and pyramidal slip. Because the imposed
total strains differ, compare the family ranking within a row rather than absolute bar
heights between temperatures.

## Technical Details

The sample has 5000 orientations where MATLAB's has 5280, and each Taylor program is
solved by a simplex to a vertex of its optimal face where MATLAB's interior point
returns a point inside it. The mean rotations are therefore 8.09 and 15.49 degrees for
MATLAB's 8.32 and 15.42, and the family table 0.0254, 0.3882, 0.2806 at room
temperature and 0.0506, 0.7546, 0.8184 at 250 degrees for MATLAB's 0.0220, 0.3722,
0.2948 and 0.0448, 0.7298, 0.8424. The compression twins are exactly 0 at a vertex,
which the logarithmic bar chart cannot show, where the interior point leaves
$$2.3\times10^{-10}$$ and $$4.9\times10^{-11}$$.

## References

* G. I. Taylor, *Plastic Strain in Metals*, *Journal of the Institute of Metals* 62
  (1938), 307-324. This paper introduces the equal-strain polycrystal model used to
  select the deformation-system amounts.
* A. Jain and S. R. Agnew,
  [Modeling the temperature dependent effect of twinning on the behavior of magnesium alloy AZ31B sheet](https://doi.org/10.1016/j.msea.2006.03.160),
  *Materials Science and Engineering A* 462 (2007), 29-36. This paper documents the
  strong temperature dependence of non-basal slip CRSS and the sensitivity of magnesium
  predictions to the chosen CRSS values.

## Next

[Lankford](Lankford_py.html) uses Taylor factors to predict the plastic strain ratio of a
sheet as its loading direction changes. It turns the same orientation-dependent
deformation model into a measure of sheet anisotropy.
{% endraw %}
