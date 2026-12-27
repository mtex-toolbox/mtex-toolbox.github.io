---
title: 'triadGeometry'
sidebar: function_reference_sidebar
permalink: triadGeometry_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
the reference frame indicator MTEX draws in the scale bar box and the import wizard in its
pictograms, with the text height t as its unit: an arrow per axis that has a direction on
screen, shortened by its tilt out of the plane, with its name beyond the head, and the name
of the axis along the view at the crossing the arrows leave from - a right handed frame
needs no symbol to tell out of the screen from into it. Every name stands the same gap off
its arrow, measured to its ink. Returns the arrows as polygons, the names with their
positions, and the bounding box (umin, umax, vmin, vmax)

## Syntax

<div class="mx-form" markdown="1">

```python
arrows, texts, bbox = triadGeometry(frameOnScreen(pl), ['x', 'y', 'z'])
```

In text heights.

</div>

<div class="mx-form" markdown="1">

```python
arrows, texts, bbox = triadGeometry(screen, labels, t=2.0)
```

Twice as large.

</div>

## Input

| `screen` | the (right, up, out) triples of the axes, frameOnScreen |
| `labels` | the name of every axis; an axis without one reserves no room |

## Keywords

| keyword | default | description |
|---|---|---|
| `t` | `1.0` | the height of the text, the unit of the drawing; the names are 0.8 t in size |
| `box` | `None` | the ink of a name about the point it is centred at, (left, right, bottom, top), as the drawing measures it; by default estimated from the number of letters |

## Output

| `arrows` | a list of polygons of shape (7, 2) |
| `texts` | a list of (position, name), the position the point a name is centred at |
| `bbox` | (umin, umax, vmin, vmax) of the arrows, the names' ink and the crossing |

## See also

[frameOnScreen](frameOnScreen_py.html), [scaleBar](scaleBar_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/plotting/maps.py#L471">source</a></font>
{% endraw %}
