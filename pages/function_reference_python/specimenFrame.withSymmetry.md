---
title: 'specimenFrame.withSymmetry'
sidebar: function_reference_sidebar
permalink: specimenFrame.withSymmetry_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
A method of [specimenFrame](specimenFrame_index_py.html).

this frame in a sample symmetry, with its axes names and its plotting convention

## Syntax

<div class="mx-form" markdown="1">

```python
ss = specimenFrame.rolling.withSymmetry('mmm')
```

</div>

<div class="mx-form" markdown="1">

```python
ss = specimenFrame.rolling.withSymmetry('orthorhombic')
```

The same by the crystal system.

</div>

## Description

A group above orthorhombic is no sample symmetry and warns.

## Input

| `group` | a point group symbol, a crystal system or a symmetry |

## Output

| `ss` | specimenFrame |

## See also

[specimenFrame](specimenFrame_index_py.html), [referenceFrame.stripSym](referenceFrame.stripSym_py.html)

## Signature

<div class="mx-form" markdown="1">

```python
specimenFrame.withSymmetry(self, group)
```

</div>

## Used on

[OrientationStandard](OrientationStandard_py.html), [SpecimenSymmetry](SpecimenSymmetry_py.html), [TaylorHex](TaylorHex_py.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/geometry/frames/__init__.py#L1204">source</a></font>
{% endraw %}
