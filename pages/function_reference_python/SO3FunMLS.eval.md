---
title: 'SO3FunMLS.eval'
sidebar: function_reference_sidebar
permalink: SO3FunMLS.eval_py.html
folder: function_reference
toc: false
search: exclude
lang: python
counterpart: SO3FunMLS.eval.html
status: Reference
---
{% raw %}
A method of [SO3FunMLS](SO3FunMLS_index_py.html).

the values at the points x, one local fit for each

## Syntax

<div class="mx-form" markdown="1">

```python
values = f.eval(x)
values, fits = f.eval(x, withInfo=True)
```

</div>

## Input

| `x` | vector3d for a function on the sphere, orientation or rotation for one on SO(3) |

## Keywords

| keyword | default | description |
|---|---|---|
| `withInfo` | `False` | also return the local fits, MATLAB's second and third output |

## Output

| `values` | array of the shape of x, followed by the shape of a list of functions |
| `fits` | the local fits, arrays of the shape of x: numNodes the nodes in the support of radius delta, amplification how much more than their mean the fit amplifies noise in the values, regularisedAmplification that after the regularisation, LebesgueConstant the sum of the absolute weights of the values |

## See also

[S2FunMLS](S2FunMLS_index_py.html), [SO3FunMLS](SO3FunMLS_index_py.html)

MATLAB's [SO3FunMLS.eval](SO3FunMLS.eval.html)

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/functions/mls.py#L325">source</a></font>
{% endraw %}
