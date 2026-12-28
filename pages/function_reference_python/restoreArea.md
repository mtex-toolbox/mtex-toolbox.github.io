---
title: 'restoreArea'
sidebar: function_reference_sidebar
permalink: restoreArea_py.html
folder: function_reference
toc: false
search: exclude
lang: python
status: Reference
---
{% raw %}
the vertices V moved so that every outline encloses its area A0 again: each outline moves its
vertices along the gradient of its shoelace area by what the linearised area asks for, at most
step per coordinate, and they are held in their cells again, nSteps times; a fixed vertex stays

## Syntax

<div class="mx-form" markdown="1">

```python
restoreArea(V, loops, A0, fixed, step, project=_keep, nSteps=5)
```

</div>

<font size="2"><a href="https://github.com/mtex-toolbox/pymtex/blob/main/mtex/maps/smoothing/__init__.py#L400">source</a></font>
{% endraw %}
