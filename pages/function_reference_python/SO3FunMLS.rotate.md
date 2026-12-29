---
title: 'SO3FunMLS.rotate'
sidebar: function_reference_sidebar
permalink: SO3FunMLS.rotate_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: SO3FunMLS.rotate.html
status: Reference
---
{% raw %}
A method of [SO3FunMLS](SO3FunMLS_index_py.html).

the function rotated by r from the left or the right, by its nodes; MATLAB's rotate

## Syntax

<div class="mx-form" markdown="1">

```python
SO3F = SO3F.rotate(r)
```

Rotated in specimen coordinates.

</div>

<div class="mx-form" markdown="1">

```python
SO3F = SO3F.rotate(r, side='right')
```

Rotated in crystal coordinates.

</div>

## Description

Where the rotation breaks the symmetry of a frame the equivalent nodes become nodes of
their own.

## Input

| `SO3F` | SO3FunMLS |
| `r` | rotation, or an orientation, which takes the function into its other frame |

## Keywords

| keyword | default | description |
|---|---|---|
| `side` | `'left'` | 'left', the specimen side, or 'right', the crystal side, as MATLAB's flag 'right' |

## Output

| `SO3F` | SO3FunMLS |

## See also

[SO3FunHarmonic.rotate](SO3FunHarmonic.rotate_py.html), [SO3FunRBF.rotate](SO3FunRBF.rotate_py.html)

MATLAB's [SO3FunMLS.rotate](SO3FunMLS.rotate.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/functions/mls.py#L740">source</a></font>
{% endraw %}
